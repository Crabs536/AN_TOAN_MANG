# FortiGate Lab Runbook (VMware) — SOC Demo

**Ngày:** 2025-12-18  
**Tài liệu:** Runbook cấu hình FortiGate + dựng web demo trên Ubuntu + demo ghi nhận/ chặn sự kiện bảo mật (IPS/Anomaly/AV) trong môi trường lab.

> Ghi chú an toàn: Nội dung dưới đây chỉ dùng cho **lab cách ly** (VMnet Host-only/NAT) phục vụ học tập. Các phần “tấn công” được mô tả **ở mức kiểm thử** và **không cung cấp payload/chuỗi khai thác cụ thể** để tránh lạm dụng. Bạn có thể thay bằng dữ liệu kiểm thử của chính bạn trong lab.

---

## 1) Tổng quan lab

### 1.1 Mục tiêu
- Dựng topo FortiGate 2–3 cổng trong VMware để:
  - Cho LAN/DMZ ra Internet qua NAT (port1).
  - Cho LAN ↔ DMZ truy cập dịch vụ web.
  - Gắn **Security Profiles** (IPS / AppControl / WebFilter / AV) và **Anomaly/DoS policy** để thấy log trong FortiGate.
- Dựng **Ubuntu web server** (Apache + PHP + MariaDB) làm “victim”/demo app.
- Thực hiện các kịch bản kiểm thử:
  - Web exploit (IPS): ví dụ truy vấn có dấu hiệu SQLi (IPS log “HTTP.URI.SQL.Injection”).
  - Network anomaly: SYN flood / port scan (Anomaly log).
  - Malware download test: dùng **EICAR** để kiểm thử AV (AV log).

### 1.2 Sơ đồ IP (tham chiếu theo lab của bạn)
- **FortiGate**
  - `port1 (WAN / VMnet8 NAT)`: `192.168.56.134/24`, GW `192.168.56.2`
  - `port2 (LAN / VMnet2 Host-only)`: `192.168.10.1/24`
  - `port3 (DMZ / VMnet3 Host-only – nếu dùng)`: `192.168.20.1/24`
- **Kali (LAN attacker/tester)**: `192.168.10.128/24`, GW `192.168.10.1`
- **Ubuntu (DMZ webserver)**: `192.168.20.133/24`, GW `192.168.20.1`
  - Web demo chạy Apache trên `:8080`

> Nếu bạn chỉ dùng 2 NIC (port1/port2) thì Ubuntu nằm trong `192.168.10.0/24` và không cần DMZ.

---

## 2) Tools Inventory

### 2.1 FortiGate (tính năng)
- Firewall Policy + NAT
- Security Profiles: IPS / Antivirus / Web Filter / Application Control
- DoS Policy / Anomaly (tcp_syn_flood, tcp_port_scan, tcp_src_session…)
- Log & Report → Security Events / Forward Traffic
- CLI diagnostics: routing, sniffer, sessions

### 2.2 Ubuntu (victim/server)
- `apache2`, `php`, `libapache2-mod-php`
- `mariadb-server`, `mariadb-client`
- `curl`, `ss`, `iproute2`, `ufw` (tuỳ chọn)

### 2.3 Kali (tester)
- `curl`, `nmap`
- (Tuỳ chọn trong lab) công cụ tạo tải kiểm thử (rate test) / brute-force *chỉ trong lab*

---

## 3) FortiGate CLI setup (Runbook) — kèm giải thích

### 3.1 Cấu hình interface (port1/port2/port3)
> **Mục tiêu:** đặt IP cho từng port và bật quyền quản trị cần thiết (ping/https/ssh).

```shell
config system interface
  edit "port1"
    set ip 192.168.56.134 255.255.255.0
    set allowaccess ping https ssh
  next
  edit "port2"
    set ip 192.168.10.1 255.255.255.0
    set allowaccess ping https ssh
  next
  edit "port3"
    set ip 192.168.20.1 255.255.255.0
    set allowaccess ping
  next
end
```

**Kiểm tra**
```shell
get system interface physical
get system interface | grep -f port
```

### 3.2 Default route ra WAN (port1)
> **Mục tiêu:** FortiGate biết đường ra Internet qua NAT network của VMware.

```shell
config router static
  edit 1
    set dst 0.0.0.0 0.0.0.0
    set gateway 192.168.56.2
    set device "port1"
  next
end
```

**Kiểm tra**
```shell
get router info routing-table all
execute ping 8.8.8.8
```

### 3.3 Firewall policies (3 policy limit trên bản free)
Bạn đang bị giới hạn số entry, nên nên giữ **3 policy cốt lõi**:

- **LAN → WAN** (port2 → port1) + NAT
- **DMZ → WAN** (port3 → port1) + NAT
- **LAN → DMZ** (port2 → port3) + UTM/Log để demo IPS/Anomaly/AV

Ví dụ cấu trúc (tên policy theo ảnh của bạn):

```shell
config firewall policy
  edit 1
    set name "LAN_to_DMZ"
    set srcintf "port2"
    set dstintf "port3"
    set action accept
    set srcaddr "all"
    set dstaddr "all"
    set schedule "always"
    set service "ALL"
    set utm-status enable
    set av-profile "default"
    set webfilter-profile "default"
    set ips-sensor "default"
    set application-list "default"
    set logtraffic all
  next

  edit 2
    set name "LAN_to_WAN"
    set srcintf "port2"
    set dstintf "port1"
    set action accept
    set srcaddr "all"
    set dstaddr "all"
    set schedule "always"
    set service "ALL"
    set nat enable
    set logtraffic all
  next

  edit 3
    set name "DMZ_to_WAN"
    set srcintf "port3"
    set dstintf "port1"
    set action accept
    set srcaddr "all"
    set dstaddr "all"
    set schedule "always"
    set service "ALL"
    set nat enable
    set logtraffic all
  next
end
```

**Giải thích nhanh**
- `utm-status enable`: cho phép áp profile NGFW (IPS/AV/WF/AppControl) trên policy đó.
- `logtraffic all`: ghi log session (forward traffic) + làm dữ liệu cho FortiView/Security Events.
- `nat enable`: bắt buộc cho traffic từ mạng private ra WAN qua port1.



### 3.4 Lưu ý lỗi “certificate-inspect” / SSL-SSH profile không tồn tại
Bạn từng gặp:
- `entry not found in datasource` khi set `ssl-ssh-profile "certificate-inspect"`

**Nguyên nhân thường gặp**
- Firmware/Feature-set khác (FortiOS build) hoặc profile tên khác trong hệ thống.

**Cách xử lý an toàn**
- Liệt kê trước profile hợp lệ rồi chọn đúng tên:

```shell
show firewall ssl-ssh-profile
```

Sau đó dùng đúng entry name đang có. Nếu bạn demo HTTP thuần (không TLS), có thể **không cần** SSL inspection.

### 3.5 DoS Policy / Anomaly (để bắt SYN flood / port scan)
> **Mục tiêu:** ghi nhận/ block hành vi bất thường theo ngưỡng trên interface/service (ví dụ TCP 8080 trên port3).

Ví dụ theo cấu hình bạn đã áp:
```shell
config firewall DoS-policy
  edit 1
    set interface "port3"
    set srcaddr "all"
    set dstaddr "all"
    set service "TCP_8080"
    config anomaly
      edit "tcp_syn_flood"
        set status enable
        set threshold 5
      next
      edit "tcp_port_scan"
        set status enable
        set threshold 5
      next
      edit "tcp_src_session"
        set status enable
        set log enable
        set action block
        set threshold 5
      next
    end
  next
end
```

**Kiểm tra DoS policy**
```shell
show firewall DoS-policy
diagnose firewall dos-policy list   # tùy FortiOS có/không
```

> Nếu lệnh `diagnose firewall dos-policy statistics` báo parse error, đó là do **FortiOS build khác**. Hãy dựa vào **Log & Report → Security Events → Anomaly** để xác nhận.

---

## 4) Ubuntu web_server setup — lệnh + giải thích + kiểm tra

### 4.1 IP tĩnh + default gateway
Bạn đã có ví dụ thành công:
- IP: `192.168.10.133/24` (hoặc DMZ `192.168.20.133/24`)
- GW: FortiGate port tương ứng (`192.168.10.1` hoặc `192.168.20.1`)

**Kiểm tra**
```bash
ip -4 a
ip r
ping -c 3 192.168.20.1
ping -c 3 8.8.8.8
```

### 4.2 Cài Apache + PHP và chạy cổng 8080
```bash
sudo apt update
sudo apt install apache2 php libapache2-mod-php -y
```

Cấu hình Apache nghe `:8080`:
- Thêm `Listen 8080` vào `/etc/apache2/ports.conf`
- Sửa VirtualHost sang `*:8080` trong `/etc/apache2/sites-available/000-default.conf`

```bash
sudo nano /etc/apache2/ports.conf
sudo nano /etc/apache2/sites-available/000-default.conf
sudo systemctl restart apache2
sudo ss -lntp | grep ':8080'
```

**Expected result**
- Thấy apache LISTEN `*:8080`

### 4.3 Cài MariaDB + tạo DB/user webapp
```bash
sudo apt install mariadb-server -y
sudo systemctl enable --now mariadb
```

Tạo DB + user:
```bash
sudo mariadb -e "CREATE DATABASE IF NOT EXISTS test;"
sudo mariadb -e "CREATE USER IF NOT EXISTS 'webapp'@'localhost' IDENTIFIED BY 'Webapp@123';"
sudo mariadb -e "GRANT ALL PRIVILEGES ON test.* TO 'webapp'@'localhost';"
sudo mariadb -e "FLUSH PRIVILEGES;"
```

Tạo bảng users:
```bash
sudo mariadb test -e "
CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL,
  password VARCHAR(255) NOT NULL
);
INSERT INTO users(username,password) VALUES
  ('admin','admin123'),
  ('user','user123');
"
```

**Kiểm tra**
```bash
sudo mariadb -e "SELECT user,host,plugin FROM mysql.user WHERE user='webapp';"
sudo mariadb -e "SHOW TABLES FROM test;"
sudo mariadb test -e "SELECT * FROM users;"
php -m | grep -i mysqli || echo "NO mysqli"
```

### 4.4 Web demo tối thiểu (login.php) + cấu hình connect
Trong `/var/www/html/login.php` (ví dụ tối giản, dễ demo log):

```php
<?php
$conn = mysqli_connect("localhost", "webapp", "Webapp@123", "test");
if (!$conn) { http_response_code(500); die("DB connect failed"); }

$username = $_POST['username'] ?? '';
$password = $_POST['password'] ?? '';

/* Lưu ý: Đây là demo. Trong thực tế phải dùng prepared statements + hash password */
$sql = "SELECT * FROM users WHERE username='$username' AND password='$password'";
$res = mysqli_query($conn, $sql);

if ($res && mysqli_num_rows($res) > 0) echo "<h2>Login SUCCESS</h2>";
else echo "Sai tài khoản hoặc mật khẩu";
?>
```

**Kiểm tra local**
```bash
curl -i http://127.0.0.1:8080/login.php
sudo tail -n 80 /var/log/apache2/error.log
```

**Lỗi bạn từng gặp & ý nghĩa**
- `script ... login.php not found`: file chưa nằm đúng `/var/www/html/`
- `Access denied for user 'root'@'localhost'`: code connect DB dùng `root` sai. Dùng user `webapp` như bạn đã sửa.

---

## 5) Web_exploit runbook (Kali) — lệnh + giải thích + kiểm tra

### 5.1 Cấu hình IP + gateway (LAN port2)
```bash
sudo ip addr add 192.168.10.128/24 dev eth0
sudo ip route add default via 192.168.10.1
ip a
ip r
```

### 5.2 Kiểm tra reachability tới web server
```bash
curl -I http://192.168.20.133:8080/
curl -i -X POST http://192.168.20.133:8080/login.php -d "username=admin&password=Th4nhtH13n.536"
```

### 5.3 Demo IPS (SQLi “pattern-based”)
- Mục tiêu: tạo request có dấu hiệu tấn công để IPS nhận diện (ví dụ HTTP URI / parameter abnormal).
- Kết quả mong đợi: FortiGate ghi log **Intrusion Prevention** với signature kiểu `HTTP.URI.SQL.Injection` và **Action = Dropped** (tuỳ policy/IPS action).

> Bạn đã quan sát thấy `HTTP.URI.SQL.Injection (Dropped)` trong Security Events → IPS. Như vậy pipeline IPS đang hoạt động.

### 5.4 Demo Anomaly: SYN flood / port scan
- Port scan: dùng `nmap` để quét 1–n port vào DMZ server, mục tiêu là trigger `tcp_port_scan`.
- SYN flood: tạo lượng SYN cao để trigger `tcp_syn_flood` / `tcp_src_session`.

> Bạn đã thấy Anomaly dashboard có `tcp_src_session`, `tcp_syn_flood`, `tcp_port_scan`. Điều đó xác nhận DoS policy/anomaly đang ghi nhận đúng.

---

## 6) Download/Test-download runbook — AV (EICAR) + kiểm tra log

### 6.1 Ý tưởng kịch bản
- **Kali đóng vai trò “client/victim”** (tải file).
- Ubuntu (DMZ) làm **web server** host file kiểm thử.
- FortiGate (policy LAN→DMZ) gắn **AV profile**.
- Khi Kali tải file EICAR qua HTTP, FortiGate có thể:
  - **Inline scan** và **block** (tuỳ AV profile/action).
  - Ghi log trong **Security Events → AntiVirus**.

> AV trên FortiGate hoạt động như “content inspection”: nó sẽ **quét luồng (stream/file transfer)** theo protocol được hỗ trợ. Nếu policy/profile cấu hình block, FortiGate sẽ chặn và log lại.

### 6.2 Chuẩn bị file kiểm thử EICAR (an toàn)
**Cách 1 (khuyến nghị):** tạo file EICAR trên Ubuntu để Kali tải nội bộ (không cần Internet).
- Trên Ubuntu:
```bash
cd /var/www/html
printf 'X5O!P%%@AP[4\\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' | sudo tee eicar.com.txt >/dev/null
sudo ls -l /var/www/html/eicar.com.txt
```

- Trên Kali:
```bash
curl -v http://192.168.20.133:8080/eicar.com.txt -o /tmp/eicar.com.txt
```

**Expected result**
- Nếu AV block: curl nhận lỗi/HTML block page; FortiGate log “AntiVirus” hiển thị signature EICAR.
- Nếu AV chỉ log/monitor: file tải thành công nhưng vẫn có log detect (tuỳ cấu hình).

### 6.3 Xem log AV và giải thích các field quan trọng
Vào **Log & Report → Security Events → AntiVirus** (hoặc FortiView liên quan) và kiểm tra:

- **Date/Time**: thời gian phát hiện
- **Source**: IP máy tải (Kali)
- **Destination**: IP server (Ubuntu)
- **Protocol/Service**: HTTP/8080 (hoặc HTTP)
- **Action**: `Blocked / Quarantined / Pass` (tuỳ profile)
- **Virus Name**: thường là `EICAR_TEST_FILE` (tuỳ signature name)
- **Policy ID / Policy Name**: policy nào xử lý (LAN_to_DMZ…)
- **Interface**: cổng vào/ra (port2/port3)
- **Session ID**: dùng để correlate với forward traffic

**Đối chiếu nhanh bằng CLI (tuỳ FortiOS)**
```shell
execute log filter category 2
execute log display
```

---

## 7) Checklist troubleshooting (khi không chạy được)

### 7.1 Network layer
- Kali/Ubuntu có IP đúng subnet và GW đúng FortiGate?
```bash
ip a
ip r
ping -c 3 192.168.10.1
ping -c 3 192.168.20.1
```
- FortiGate có default route ra port1?
```shell
get router info routing-table all
execute ping 8.8.8.8
```

### 7.2 Web server
- Apache có lắng nghe đúng port?
```bash
sudo ss -lntp | grep ':8080'
sudo tail -n 80 /var/log/apache2/error.log
```
- UFW có chặn không?
```bash
sudo ufw status
```

### 7.3 FortiGate policy + profile
- Policy order đúng chưa? (LAN→DMZ phải match trước)
```shell
show firewall policy
diagnose firewall session list
```

### 7.4 Sniffer để xác nhận flow đi đúng
```shell
diagnose sniffer packet any "host 192.168.10.128 and (tcp port 8080)" 4 0 a
```

---

## Phụ lục A — Gợi ý “đổi mật khẩu user webapp” (DB)
Nếu bạn muốn đổi password user DB `webapp` (dùng cho `mysqli_connect`):

```bash
sudo mariadb -e "ALTER USER 'webapp'@'localhost' IDENTIFIED BY 'NewStrongPass!234'; FLUSH PRIVILEGES;"
```

Sau đó cập nhật lại trong PHP:
```php
$conn = mysqli_connect("localhost", "webapp", "NewStrongPass!234", "test");
```

---

## Phụ lục B — Về việc “Application Control Pass nhưng không bị chặn”
- **AppControl** chủ yếu phân loại ứng dụng (HTTP.BROWSER, Web.Client…), action mặc định thường là **Pass**.
- Muốn chặn phải cấu hình **Application Control profile** với rule **Block** cho category/app cụ thể, và gắn profile đó vào đúng policy.
- Với brute-force/login spam: AppControl thường **không phải** cơ chế chính để chặn. Nên dùng:
  - DoS policy/anomaly (tcp_src_session) để block theo session-rate
  - IPS signatures phù hợp
  - WAF / rate limiting ở web server (nginx/apache/mod_security) nếu muốn thực tế hơn

