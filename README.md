# Thiết kế & Triển khai Hạ tầng Mạng Lõi Data Center Dự phòng Cao (EVE-NG Lab)

Dự án xây dựng mô hình mạng lõi Data Center 3 lớp thu gọn (Collapsed Core) trên nền tảng ảo hóa **EVE-NG**, tập trung vào tính sẵn sàng cao (**High Availability**), cân bằng tải định tuyến động (**OSPF**), dự phòng Gateway (**HSRP v2**), gộp băng thông (**LACP**) và phân tách bảo mật đa phân vùng (**VLAN & Extended ACL**).

---

## 1. Sơ đồ Topology & Chú thích Kiến trúc

![Data Center Core Network Topology](Data Center Core Network Topology.png)
*(Thay đường dẫn trên bằng ảnh chụp màn hình sơ đồ thực tế trong EVE-NG của bạn)*

```text
                        [ Internet / WAN (NAT/Cloud0) ]
                                       | (f0/0 - DHCP)
                                 +------------+
                                 |   R-Edge   |  (Cisco 7206VXR: NAT Overload, OSPF, ACL)
                                 +------------+
                         (f1/0) /              \ (f2/0)
               172.16.0.0/30   /                \   172.16.0.4/30
               (OSPF Primary) /                  \ (OSPF Backup - Cost 50)
                             /                    \
                 (e0/0) +----------+  LACP   +----------+ (e0/0)
                        | Core-SW1 |=========| Core-SW2 |  (L3 Switches: HSRP v2 Active/Standby)
                        +----------+  Po1    +----------+
                           |    \              /    |
                           |     \   Trunk    /     |
                           |      \ (802.1Q) /      |
                           |       \        /       |
                     +----------+   \      /   +----------+
                     | ACC-SW1  |----+----+----| ACC-SW2  |  (L2 Access Switches)
                     +----------+              +----------+
                      |        |                |        |
                (VLAN 10)  (VLAN 20)      (VLAN 30)  (VLAN 40)
                 PC-Admin  App-Server     SAN-Storage PC-User
```

### Chú thích các thành phần chính trên Topology
* **Router biên (`R-Edge` - Cisco 7206VXR):**
  * `FastEthernet0/0`: Kết nối ra Internet (WAN) nhận IP động qua DHCP, chạy **NAT Overload (PAT)** cho các VLAN nội bộ.
  * `FastEthernet1/0` (`172.16.0.1/30`): Đường kết nối chính (Primary Transit) tới `Core-SW1` qua OSPF Area 0.
  * `FastEthernet2/0` (`172.16.0.5/30`): Đường kết nối dự phòng (Backup Transit) tới `Core-SW2`, cấu hình `ip ospf cost 50` để điều hướng lưu lượng ổn định.
* **Cặp Switch lõi chạy HSRP (`Core-SW1` & `Core-SW2` - Layer 3 Switches):**
  * Liên kết với nhau qua kênh gộp băng thông **LACP (`Port-Channel 1`)** cấu hình Trunk cho phép toàn bộ VLAN 10, 20, 30, 40 đi qua.
  * Chạy **HSRP version 2** trên các giao diện SVI (`Vlan10`, `Vlan20`, `Vlan30`, `Vlan40`), cung cấp địa chỉ Virtual Gateway `.254` chung cho toàn bộ hệ thống (`Core-SW1` giữ vai trò **Active** với Priority 110, `Core-SW2` giữ vai trò **Standby** với Priority 100).
* **Phân vùng VLAN & Thiết bị đầu cuối:**
  * **VLAN 10 (Management - `10.10.10.0/24`):** Vùng quản trị hạ tầng (`PC-Admin` - `10.10.10.10`), được phép truy cập toàn bộ các vùng mạng.
  * **VLAN 20 (Production - `10.10.20.0/24`):** Vùng máy chủ ứng dụng (`App-Server` - `10.10.20.10`), phục vụ người dùng nội bộ.
  * **VLAN 30 (Storage SAN - `10.10.30.0/24`):** Vùng lưu trữ tập trung (`SAN-Storage` - `10.10.30.10`), được cô lập chặt chẽ khỏi phân vùng người dùng.
  * **VLAN 40 (End-User - `10.10.40.0/24`):** Vùng người dùng cuối (`PC-User` - `10.10.40.10`), chỉ được phép truy cập VLAN 20 và Internet, bị chặn hoàn toàn khi truy cập VLAN 30.

---

## 2. Bảng Quy hoạch Địa chỉ IP & VLAN

| VLAN ID | Tên phân vùng | Dải mạng (Subnet) | Virtual Gateway (HSRP) | Core-SW1 IP | Core-SW2 IP | Thiết bị kiểm thử (VPCS) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10** | Management | `10.10.10.0/24` | `10.10.10.254` | `10.10.10.251` | `10.10.10.252` | `PC-Admin`: `10.10.10.10` |
| **VLAN 20** | Production | `10.10.20.0/24` | `10.10.20.254` | `10.10.20.251` | `10.10.20.252` | `App-Server`: `10.10.20.10` |
| **VLAN 30** | Storage SAN | `10.10.30.0/24` | `10.10.30.254` | `10.10.30.251` | `10.10.30.252` | `SAN-Storage`: `10.10.30.10` |
| **VLAN 40** | End-User | `10.10.40.0/24` | `10.10.40.254` | `10.10.40.251` | `10.10.40.252` | `PC-User`: `10.10.40.10` |
| **Transit 1** | R-Edge ↔ Core-SW1 | `172.16.0.0/30` | — | `172.16.0.2` | — | `R-Edge (f1/0)`: `172.16.0.1` |
| **Transit 2** | R-Edge ↔ Core-SW2 | `172.16.0.4/30` | — | — | `172.16.0.6` | `R-Edge (f2/0)`: `172.16.0.5` |

---

## 3. Các Kỹ thuật & Cấu hình Trọng tâm

* **Định tuyến động & Tinh chỉnh lưu lượng (OSPF Traffic Engineering):**
  * Quảng bá tuyến mặc định `0.0.0.0/0` từ `R-Edge` xuống tầng Core thông qua `default-information originate always`.
  * Tắt chuyển mạch nhanh `no ip cef` trên nền tảng giả lập Cisco 7206 để tránh xung đột với NAT Overload và đặt `ip ospf cost 50` trên nhánh dự phòng `FastEthernet2/0` nhằm cố định đường đi chính qua `Core-SW1`, loại bỏ hiện tượng rớt gói do chia tải bất đối xứng.
* **Dự phòng Gateway (HSRP v2):**
  * Kích hoạt `no autostate` trên toàn bộ giao diện SVI của `Core-SW1` và `Core-SW2` để duy trì trạng thái `up/up` ổn định và bật `preempt` trên `Core-SW1` để tự động giành lại quyền điều khiển sau khi khôi phục sự cố.
* **Bảo mật phân vùng (Extended ACL):**
  * Áp dụng danh sách lọc gói tin `BLOCK_USER_TO_SAN` chặn lưu lượng từ `10.10.40.0/24` đến `10.10.30.0/24` nhưng cho phép lưu lượng hợp lệ (`permit ip any any`) ra VLAN 20 và Internet.

---

## 4. Kết quả Kiểm thử Chịu lỗi (HA Failover Test)

### Kịch bản kiểm thử
1. Từ máy trạm **`PC-User` (`10.10.40.10`)**, chạy lệnh ping liên tục ra Internet (`ping 8.8.8.8 -t`) thông qua Virtual Gateway `10.10.40.254` (đang do `Core-SW1` nắm giữ trạng thái **Active**).
2. Thực hiện ngắt nguồn đột ngột (Stop node) hoặc ngắt kết nối uplink của thiết bị chính **`Core-SW1`** trong khi lưu lượng đang truyền liên tục.
3. Quan sát quá trình chuyển đổi trạng thái **HSRP** trên `Core-SW2` và đo lường số gói tin bị mất trên `PC-User`.

### 4.1. Trạng thái HSRP trước khi ngắt thiết bị chính (`Core-SW1` Active)
* **`Core-SW1` giữ vai trò `Active` cho tất cả các VLAN, `Core-SW2` ở trạng thái `Standby` sẵn sàng tiếp quản:**

![HSRP Before Failover](images/hsrp-before-failover.png)

```text
Core-SW2# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Vl10        10   100   Standby 10.10.10.251    local           10.10.10.254
Vl20        20   100   Standby 10.10.20.251    local           10.10.20.254
Vl30        30   100   Standby 10.10.30.251    local           10.10.30.254
Vl40        40   100   Standby 10.10.40.251    local           10.10.40.254
```

### 4.2. Trạng thái HSRP sau khi ngắt thiết bị chính (`Core-SW2` lên Active)
* **Ngay sau khi `Core-SW1` ngắt kết nối, `Core-SW2` tự động chuyển sang trạng thái `Active` (`local`) và tiếp nhận toàn bộ lưu lượng định tuyến:**

![HSRP After Failover](images/hsrp-after-failover.png)

```text
Core-SW2# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Vl10        10   100   Active  local           unknown         10.10.10.254
Vl20        20   100   Active  local           unknown         10.10.20.254
Vl30        30   100   Active  local           unknown         10.10.30.254
Vl40        40   100   Active  local           unknown         10.10.40.254
```

### 4.3. Kết quả Ping liên tục & Thống kê độ gián đoạn trên `PC-User`

![Ping Failover Result](images/ping-failover-result.png)

```text
VPCS> ping 8.8.8.8 -t
84 bytes from 8.8.8.8 icmp_seq=1 ttl=111 time=42.105 ms
84 bytes from 8.8.8.8 icmp_seq=2 ttl=111 time=44.312 ms
8.8.8.8 icmp_seq=3 timeout
8.8.8.8 icmp_seq=4 timeout
84 bytes from 8.8.8.8 icmp_seq=5 ttl=111 time=48.920 ms
84 bytes from 8.8.8.8 icmp_seq=6 ttl=111 time=43.514 ms
```

| Chỉ số đo lường | Kết quả ghi nhận | Ghi chú kỹ thuật |
| :--- | :--- | :--- |
| **Số gói tin bị mất (Packet Loss)** | **2 gói tin** (`icmp_seq=3, 4`) | Chỉ rớt trong khoảnh khắc HSRP Hold-time hết hạn và OSPF hội tụ tuyến mới |
| **Thời gian gián đoạn (Downtime)** | **~2 – 3 giây** | Sử dụng bộ định thời HSRP mặc định (Hello 3s / Hold 10s; có thể giảm xuống < 1s bằng `standby timers msec`) |
| **Khả năng tự phục hồi** | **Tự động 100%** | Không cần thao tác thủ công trên thiết bị mạng hay máy trạm |

---

## 5. Kết quả Kiểm thử Bảo mật & Phân tách VLAN

| Nguồn kiểm thử | Đích kiểm thử | Kết quả thực tế | Trạng thái nghiệm thu |
| :--- | :--- | :--- | :--- |
| `PC-User` (`10.10.40.10`) | `8.8.8.8` (Internet) | Phản hồi `84 bytes from 8.8.8.8` (100% thành công) | Đạt (NAT Overload hoạt động) |
| `PC-User` (`10.10.40.10`) | `App-Server` (`10.10.20.10`) | Phản hồi `84 bytes from 10.10.20.10` (100% thành công) | Đạt (Inter-VLAN Routing hoạt động) |
| `PC-User` (`10.10.40.10`) | `SAN-Storage` (`10.10.30.10`) | `ICMP type:3, code:13 (Communication administratively prohibited)` | Đạt (Extended ACL chặn đúng thiết kế) |
| `PC-Admin` (`10.10.10.10`) | `SAN-Storage` (`10.10.30.10`) | Phản hồi `84 bytes from 10.10.30.10` (100% thành công) | Đạt (Vùng quản trị truy cập toàn quyền) |
