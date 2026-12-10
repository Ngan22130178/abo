### TÀI LIỆU ÔN TẬP MÔN MẠNG MÁY TÍNH NÂNG CAO – HP214282

Tài liệu dưới đây tổng hợp nội dung cần ôn theo 10 chương trong đề cương học phần bạn đã gửi. Mình trình bày theo thứ tự từ kiến thức nền tảng đến cấu hình và kỹ thuật nâng cao, có giải thích khái niệm, thuật ngữ, công thức, lệnh Cisco và các điểm cần ghi nhớ.

Lưu ý về phạm vi: Đề cương xác định các chủ đề cần học nhưng không cung cấp toàn bộ nội dung giáo trình hay đáp án. Vì vậy, phần dưới đây có hai loại nội dung:

* Theo đề cương: Các chủ đề, giao thức, kỹ thuật và yêu cầu học tập được nêu trực tiếp.

* Kiến thức giải thích bổ sung: Những kiến thức mạng/Cisco cần thiết để hiểu và ôn các chủ đề đó. Mình sẽ không xem phần bổ sung là nguyên văn giáo trình của giảng viên.

### Mục lục

* Ôn tập kiến thức mạng cơ bản

* Mạng WAN và Router

* Các thao tác và cấu hình cơ bản trên Cisco Router

* Định tuyến và các giao thức định tuyến

* Access Control Lists (ACL)

* Xử lý sự cố mạng cơ bản

* Scaling IP Address – NAT và PAT

* Classless Routing – VLSM, RIPv2, EIGRP, OSPF

* Thiết kế LAN

* Switch và VLAN

### CHƯƠNG 1. ÔN TẬP KIẾN THỨC MẠNG CƠ BẢN

### 1.1. Mạng máy tính là gì?

Mạng máy tính (Computer Network) là tập hợp các thiết bị được kết nối với nhau để trao đổi dữ liệu và chia sẻ tài nguyên.

Các thành phần cơ bản:

| Thành phần         | Chức năng                             |
| ------------------ | ------------------------------------- |
| End Device         | Thiết bị đầu cuối: PC, laptop, server |
| NIC                | Card giao tiếp mạng                   |
| Switch             | Kết nối các thiết bị trong mạng LAN   |
| Router             | Kết nối các mạng IP khác nhau         |
| Transmission Media | Môi trường truyền dữ liệu             |
| Protocol           | Quy tắc giao tiếp giữa các thiết bị   |

Mục đích của mạng máy tính:

* Chia sẻ dữ liệu.

* Chia sẻ máy in và tài nguyên.

* Trao đổi thông tin.

* Kết nối các hệ thống ở nhiều vị trí.

* Truy cập Internet.

### 1.2. Phân loại mạng LAN và WAN

LAN – Local Area Network

Mạng cục bộ, phạm vi nhỏ như:

* Nhà ở.

* Phòng máy tính.

* Văn phòng.

* Tòa nhà.

Đặc điểm:

* Phạm vi địa lý nhỏ.

* Thường do một cá nhân hoặc tổ chức quản lý.

* Thường sử dụng Ethernet hoặc Wi-Fi.

WAN – Wide Area Network

Mạng diện rộng, kết nối các mạng ở khoảng cách địa lý lớn.

Ví dụ:

* Kết nối trụ sở chính với các chi nhánh.

* Kết nối mạng ở nhiều tỉnh thành.

* Kết nối các mạng qua nhà cung cấp dịch vụ Internet.

| Tiêu chí            | LAN                  | WAN                           |
| ------------------- | -------------------- | ----------------------------- |
| Phạm vi             | Nhỏ                  | Rộng                          |
| Kết nối             | Trong nhà, tòa nhà   | Giữa các khu vực địa lý       |
| Thiết bị thường gặp | Switch, Access Point | Router, thiết bị WAN          |
| Quản lý             | Cá nhân/tổ chức      | Có thể qua nhiều nhà cung cấp |

### 1.3. Mô hình OSI

OSI (Open Systems Interconnection) là mô hình tham chiếu gồm 7 tầng, mô tả quá trình truyền dữ liệu giữa các thiết bị mạng.

![Clear and well-structured explanation of the OSI model with easy-to-understand breakdowns of each layer.
Good use of real-world connections (like switches and routers) to support learning.
Improve by… | Carrie Nyamekye Ntiako](https://images.openai.com/static-rsc-4/EBdWx7C2Ypo9opdjvJz1mMgvkgdNpiQe1W9a92kZS0YRI47Ih-rAcLH0d_4h-ztfw-Wuj8LFXbwcXJF1xyYApXiwlb_O_j-96I_OAscM6GAxhxeL3noYn7WbYfzTiGdxcLOZCcectuxsiJXAHkUHSCSrHyYhB2k0Zxo87IeBHQMXXYYj7frLynpLbNFBCioj?purpose=fullsize)

| Tầng | Tên tiếng Anh | Chức năng                                       |
| ---- | ------------- | ----------------------------------------------- |
| 7    | Application   | Cung cấp dịch vụ mạng cho ứng dụng              |
| 6    | Presentation  | Biểu diễn, mã hóa, nén dữ liệu                  |
| 5    | Session       | Thiết lập, duy trì, kết thúc phiên              |
| 4    | Transport     | Truyền dữ liệu đầu cuối, kiểm soát lỗi và luồng |
| 3    | Network       | Địa chỉ IP và định tuyến                        |
| 2    | Data Link     | Địa chỉ MAC, Frame, phát hiện lỗi ở liên kết    |
| 1    | Physical      | Truyền bit qua môi trường vật lý                |

### Tầng 1 – Physical

Chức năng:

* Truyền các bit 0 và 1.

* Quy định tín hiệu điện, quang hoặc vô tuyến.

* Quy định đầu nối và đặc tính vật lý.

Ví dụ:

* Cáp mạng.

* Cáp quang.

* Hub.

* Repeater.

Đơn vị dữ liệu: Bit.

### Tầng 2 – Data Link

Chức năng:

* Đóng gói dữ liệu thành Frame.

* Sử dụng địa chỉ MAC.

* Kiểm soát truy cập môi trường truyền.

* Phát hiện lỗi ở mức liên kết.

Ví dụ:

* Ethernet.

* MAC Address.

* Switch Layer 2.

Đơn vị dữ liệu: Frame.

### Tầng 3 – Network

Chức năng:

* Địa chỉ hóa logic bằng IP.

* Xác định đường đi giữa các mạng.

* Định tuyến Packet.

Ví dụ:

* IPv4.

* IPv6.

* Router.

* ICMP.

Đơn vị dữ liệu: Packet.

### Tầng 4 – Transport

Chức năng:

* Truyền dữ liệu giữa các tiến trình.

* Phân đoạn và ghép dữ liệu.

* Sử dụng Port Number.

* Kiểm soát luồng và độ tin cậy tùy giao thức.

Hai giao thức quan trọng:

TCP (Transmission Control Protocol)

* Có kết nối.

* Đảm bảo dữ liệu được truyền tin cậy.

* Có đánh số thứ tự và xác nhận.

* Có cơ chế truyền lại khi cần.

UDP (User Datagram Protocol)

* Không thiết lập kết nối trước.

* Không đảm bảo giao nhận như TCP.

* Ít thông tin điều khiển hơn.

* Thường phù hợp với ứng dụng cần độ trễ thấp.

Đơn vị dữ liệu: Segment (TCP) hoặc Datagram (UDP).

### Tầng 5 – Session

Chức năng:

* Thiết lập phiên giao tiếp.

* Duy trì phiên.

* Kết thúc phiên.

### Tầng 6 – Presentation

Chức năng:

* Chuyển đổi định dạng dữ liệu.

* Mã hóa và giải mã.

* Nén và giải nén.

### Tầng 7 – Application

Chức năng: Cung cấp dịch vụ mạng cho ứng dụng của người dùng.

Một số giao thức:

* HTTP/HTTPS: Truy cập web.

* FTP: Truyền file.

* SMTP: Gửi email.

* DNS: Phân giải tên miền.

* DHCP: Cấp phát địa chỉ IP tự động.

* SSH: Truy cập thiết bị từ xa an toàn.

### 1.4. Mô hình TCP/IP

TCP/IP là mô hình giao tiếp mạng được sử dụng rộng rãi trên Internet.

![TCP/IP Model](https://images.openai.com/static-rsc-4/optr1QytulV7ibf0KrAkln37C98CMLV955AqHCeO5763eyEDbF0zlXoFS1NJJd5PPREZ62Hicb_0CqgO2bHfM2rSsFyeAwSr41U8DxeaQ9o6J7yKvvXlPVhhblp9tynKoY-v2Ds8mSPh3G1C_GxAC6xZy5MET_c6fXyZCtZceMj71-AHxlvDV_c44PJpa7sK?purpose=fullsize)

| TCP/IP         | Các tầng OSI tương ứng |
| -------------- | ---------------------- |
| Application    | 7, 6, 5                |
| Transport      | 4                      |
| Internet       | 3                      |
| Network Access | 2, 1                   |

Cần nhớ:

* OSI có 7 tầng.

* TCP/IP thường được trình bày với 4 tầng.

* OSI chủ yếu là mô hình tham chiếu.

* TCP/IP là bộ giao thức được triển khai thực tế trên Internet.

### 1.5. Địa chỉ MAC

MAC Address (Media Access Control Address) là địa chỉ vật lý được sử dụng ở tầng Data Link.

Đặc điểm:

* Thường dài 48 bit đối với Ethernet.

* Viết bằng 12 chữ số hệ thập lục phân.

* Thường được biểu diễn thành 6 cặp.

Ví dụ:

`00:1A:2B:3C:4D:5E`

Cấu trúc thường gặp:

* 24 bit đầu: OUI, xác định nhà sản xuất theo dải được cấp.

* 24 bit sau: Phần nhận dạng giao diện mạng.

MAC Address được Switch sử dụng để chuyển tiếp Frame trong LAN.

### 1.6. Địa chỉ IPv4

IPv4 là địa chỉ logic ở tầng Network.

Đặc điểm:

* Dài 32 bit.

* Gồm 4 octet.

* Mỗi octet có giá trị từ 0 đến 255.

* Viết dưới dạng thập phân có dấu chấm.

Ví dụ:

`192.168.1.10`

Địa chỉ IP gồm hai phần:

* Network ID: Phần nhận diện mạng.

* Host ID: Phần nhận diện thiết bị trong mạng.

Subnet Mask giúp xác định phần Network và phần Host.

### 1.7. Subnet Mask

Subnet Mask có độ dài 32 bit, cho biết bit nào thuộc Network và bit nào thuộc Host.

Ví dụ:

| Prefix | Subnet Mask     |
| ------ | --------------- |
| /8     | 255.0.0.0       |
| /16    | 255.255.0.0     |
| /24    | 255.255.255.0   |
| /25    | 255.255.255.128 |
| /26    | 255.255.255.192 |
| /27    | 255.255.255.224 |
| /28    | 255.255.255.240 |
| /29    | 255.255.255.248 |
| /30    | 255.255.255.252 |

Công thức:

\\text{Số bit Host}=32-\\text{Prefix}

Số địa chỉ trong một subnet:

2^h

Số địa chỉ Host có thể cấp thông thường trong subnet IPv4 truyền thống:

2^h-2

Trong đó:

* : số bit Host.

* Trừ 2 vì thông thường có một địa chỉ Network và một địa chỉ Broadcast không cấp cho Host.

Ví dụ: `/24`

* Số bit Network: 24.

* Số bit Host: 8.

* Tổng số địa chỉ: .

* Số địa chỉ Host thông thường: .

### 1.8. Network Address, Broadcast Address và Host

Ví dụ:

IP: `192.168.1.10/24`

Subnet Mask: `255.255.255.0`

* Network Address: `192.168.1.0`

* First Host: `192.168.1.1`

* Last Host: `192.168.1.254`

* Broadcast Address: `192.168.1.255`

Ý nghĩa:

* Network Address: Địa chỉ đại diện cho mạng.

* Host Address: Địa chỉ cấp cho thiết bị.

* Broadcast Address: Địa chỉ gửi đến tất cả Host trong subnet.

### 1.9. Quá trình đóng gói dữ liệu – Encapsulation

Khi dữ liệu đi từ máy gửi đến máy nhận, nó được đóng gói qua các tầng.

![Network Protocols Run the Internet - by Alex Xu](https://images.openai.com/static-rsc-4/qM7CIhyb1W06Jd3yd52XyZDyCWx9g1c5rQtiaz8PNMHlQ8N6BJDLnwDXRajpJ-cDZbfpw-5Omlb8lmewFco1nSo1423fMmGRJvK7SksBaU9jFgurpjGGOw0_QLpjlWU_hRFNbQX7LJbTal_2CQ70zcXUVGpsFYBTAO6mFyhd_Go9zpD0C8zqc2dWrCkeIM9l?purpose=fullsize)

Quá trình đóng gói:

* Application tạo dữ liệu.

* Transport thêm thông tin TCP/UDP, tạo Segment hoặc Datagram.

* Network thêm IP Header, tạo Packet.

* Data Link thêm MAC Header và Trailer, tạo Frame.

* Physical chuyển Frame thành các bit để truyền đi.

Quá trình giải đóng gói (Decapsulation) diễn ra ngược lại ở thiết bị nhận.

Thứ tự cần nhớ:

`Data → Segment → Packet → Frame → Bits`

### 1.10. So sánh MAC và IP

| MAC Address                        | IP Address                           |
| ---------------------------------- | ------------------------------------ |
| Địa chỉ tầng 2                     | Địa chỉ tầng 3                       |
| Nhận diện giao diện mạng trong LAN | Nhận diện vị trí logic trong mạng IP |
| Dùng trong Frame                   | Dùng trong Packet                    |
| Switch sử dụng để chuyển Frame     | Router sử dụng để định tuyến         |

Điểm quan trọng: Khi truyền dữ liệu qua Router, địa chỉ MAC của Frame có thể thay đổi theo từng chặng, trong khi địa chỉ IP nguồn và đích thường giữ nguyên từ đầu đến cuối, ngoại trừ các trường hợp như NAT.

### 1.11. Những nội dung cần thuộc chương 1

* OSI có 7 tầng và chức năng từng tầng.

* TCP/IP có 4 tầng trong mô hình thường dùng.

* Router hoạt động chủ yếu ở Layer 3.

* Switch Layer 2 hoạt động ở Layer 2.

* MAC dài 48 bit, IPv4 dài 32 bit.

* TCP và UDP khác nhau như thế nào.

* Phân biệt Frame, Packet, Segment.

* Quá trình Encapsulation và Decapsulation.

* Cách xác định Network, Host, Broadcast.

* Cách đọc Subnet Mask và Prefix.

### CHƯƠNG 2. MẠNG WAN VÀ ROUTER

### 2.1. Mạng WAN là gì?

WAN là mạng diện rộng, kết nối các mạng LAN ở các vị trí địa lý khác nhau.

Ví dụ:

Một công ty có:

* Trụ sở tại TP.HCM.

* Chi nhánh tại Hà Nội.

* Chi nhánh tại Đà Nẵng.

Mỗi chi nhánh có LAN riêng. WAN giúp kết nối các LAN này để trao đổi dữ liệu.

### 2.2. Vai trò của Router

Router là thiết bị mạng dùng để chuyển tiếp Packet giữa các mạng IP khác nhau.

Các chức năng chính:

* Kết nối nhiều mạng.

* Định tuyến dữ liệu.

* Chọn đường đi dựa trên bảng định tuyến.

* Kết nối LAN với WAN.

* Có thể thực hiện NAT, ACL và một số chức năng bảo mật khác.

### 2.3. Router hoạt động như thế nào?

Khi Router nhận được một Frame:

* Nhận Frame tại Interface.

* Kiểm tra và xử lý Frame.

* Lấy Packet IP bên trong.

* Đọc địa chỉ IP đích.

* Tra cứu Routing Table.

* Chọn đường đi phù hợp.

* Giảm TTL của IPv4.

* Đóng gói Packet thành Frame mới.

* Gửi ra Interface tương ứng.

Router sử dụng địa chỉ IP đích để quyết định hướng chuyển tiếp.

### 2.4. Các thành phần vật lý của Router Cisco

Các thành phần thường gặp:

| Thành phần   | Chức năng                               |
| ------------ | --------------------------------------- |
| CPU          | Xử lý hoạt động của Router              |
| RAM          | Lưu bảng định tuyến, cấu hình đang chạy |
| ROM          | Chứa chương trình khởi động cơ bản      |
| NVRAM        | Lưu startup-config                      |
| Flash        | Lưu Cisco IOS                           |
| Interfaces   | Kết nối mạng                            |
| Console Port | Quản trị trực tiếp                      |
| AUX Port     | Cổng quản trị phụ trên thiết bị hỗ trợ  |

### Các bộ nhớ cần phân biệt

RAM

* Chứa Running Configuration.

* Chứa bảng định tuyến.

* Mất dữ liệu khi mất điện hoặc khởi động lại.

NVRAM

* Chứa Startup Configuration.

* Giữ cấu hình sau khi khởi động lại.

Flash

* Thường chứa Cisco IOS.

* Có thể lưu các file khác tùy thiết bị.

ROM

\- Chứa chương trình khởi động và chức năng chẩn đoán cơ bản.

### 2.5. Các chế độ hoạt động của Router

Một số chế độ quan trọng:

* User EXEC Mode.

* Privileged EXEC Mode.

* Global Configuration Mode.

* Interface Configuration Mode.

* Line Configuration Mode.

* Router Configuration Mode.

### 2.6. Công nghệ WAN

Một số công nghệ thường được nhắc đến trong kiến thức WAN:

* Leased Line.

* Circuit Switching.

* Packet Switching.

* Frame Relay.

* MPLS.

* VPN.

* Ethernet WAN.

Đặc điểm chung:

* WAN kết nối các mạng ở khoảng cách xa.

* Có thể sử dụng hạ tầng của nhà cung cấp dịch vụ.

* Cần thiết bị định tuyến và giao diện phù hợp.

### 2.7. Những nội dung cần nhớ

* LAN và WAN khác nhau về phạm vi.

* Router kết nối các mạng IP khác nhau.

* Router tra cứu bảng định tuyến để chuyển Packet.

* RAM, ROM, NVRAM, Flash có chức năng khác nhau.

* Console Port dùng để quản trị Router trực tiếp.

* Phân biệt các chế độ hoạt động của Router.

### CHƯƠNG 3. CÁC THAO TÁC VÀ CẤU HÌNH CƠ BẢN TRÊN CISCO ROUTER

### 3.1. Cisco IOS là gì?

Cisco IOS (Internetwork Operating System) là hệ điều hành mạng được sử dụng trên nhiều thiết bị Cisco.

Chức năng:

* Quản lý thiết bị.

* Cung cấp giao diện CLI.

* Cấu hình Interface.

* Cấu hình định tuyến.

* Cấu hình bảo mật.

* Kiểm tra và giám sát hoạt động mạng.

### 3.2. Giao diện CLI

CLI (Command Line Interface) là giao diện dòng lệnh cho phép quản trị viên cấu hình và kiểm tra thiết bị.

Ví dụ:

```text
Router>
Router#
Router(config)#
Router(config-if)#
```

### 3.3. Các chế độ CLI quan trọng

| Chế độ                  | Dấu nhắc               | Chức năng                          |
| ----------------------- | ---------------------- | ---------------------------------- |
| User EXEC               | Router>                | Lệnh kiểm tra cơ bản               |
| Privileged EXEC         | Router#                | Lệnh quản trị và kiểm tra nâng cao |
| Global Configuration    | Router(config)#        | Cấu hình toàn cục                  |
| Interface Configuration | Router(config-if)#     | Cấu hình cổng                      |
| Line Configuration      | Router(config-line)#   | Cấu hình console/VTY               |
| Router Configuration    | Router(config-router)# | Cấu hình giao thức định tuyến      |

### 3.4. Di chuyển giữa các chế độ

Vào Privileged EXEC:

```text
Router> enable
Router#
```

Vào Global Configuration:

```text
Router# configure terminal
Router(config)#
```

Vào Interface Configuration:

```text
Router(config)# interface gigabitEthernet 0/0
Router(config-if)#
```

Quay về chế độ trước:

```text
Router(config-if)# exit
```

Quay về Privileged EXEC:

```text
Router(config)# end
```

### 3.5. Trợ giúp CLI

Một số cách sử dụng:

```text
?
```

Hiển thị các lệnh có thể sử dụng ở chế độ hiện tại.

```text
show ?
```

Hiển thị các tùy chọn sau lệnh `show`.

```text
interface ?
```

Hiển thị các loại Interface có thể cấu hình.

Phím tắt:

* Tab: Hoàn thành lệnh.

* `?`: Trợ giúp.

* Mũi tên lên/xuống: Xem lại lệnh đã nhập.

* `Ctrl + A`: Về đầu dòng.

* `Ctrl + E`: Đến cuối dòng.

### 3.6. Cấu hình Hostname

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)#
```

Lệnh `hostname` thay đổi tên thiết bị.

### 3.7. Cấu hình mật khẩu

Mật khẩu vào Privileged EXEC:

```text
R1(config)# enable secret 123456
```

Cấu hình mật khẩu Console:

```text
R1(config)# line console 0
R1(config-line)# password 123456
R1(config-line)# login
R1(config-line)# exit
```

Cấu hình mật khẩu truy cập từ xa qua VTY:

```text
R1(config)# line vty 0 4
R1(config-line)# password 123456
R1(config-line)# login
R1(config-line)# exit
```

Lưu ý: Đây là ví dụ cú pháp cơ bản phục vụ học tập. Khi triển khai thực tế, nên dùng `enable secret` và SSH thay cho Telnet, đồng thời sử dụng mật khẩu mạnh.

### 3.8. Cấu hình Banner MOTD

Banner MOTD (Message of the Day) hiển thị thông báo khi người dùng truy cập thiết bị.

```text
R1(config)# banner motd #Unauthorized access prohibited#
```

### 3.9. Cấu hình Interface

Ví dụ cấu hình địa chỉ IP cho cổng GigabitEthernet 0/0:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

Ý nghĩa:

* `interface`: Chọn cổng cần cấu hình.

* `ip address`: Gán IP và Subnet Mask.

* `no shutdown`: Bật cổng.

Kiểm tra:

```text
R1# show ip interface brief
```

### 3.10. Lưu cấu hình

Có hai loại cấu hình quan trọng:

Running Configuration

* Cấu hình đang chạy trong RAM.

* Thay đổi ngay khi nhập lệnh.

Startup Configuration

* Cấu hình được lưu để sử dụng sau khi Router khởi động lại.

* Lưu trong NVRAM.

Lưu cấu hình:

```text
R1# copy running-config startup-config
```

Hoặc:

```text
R1# write memory
```

Xem cấu hình đang chạy:

```text
R1# show running-config
```

Xem cấu hình đã lưu:

```text
R1# show startup-config
```

Khôi phục cấu hình đã lưu thường được thực hiện bằng cách khởi động lại thiết bị và sử dụng startup-config theo quá trình boot.

### 3.11. Quá trình khởi động Router

Quá trình khởi động cơ bản:

* POST kiểm tra phần cứng.

* Bootstrap được thực thi.

* Router tìm và tải Cisco IOS.

* IOS được nạp vào RAM.

* Router tìm Startup Configuration trong NVRAM.

* Nạp cấu hình và vận hành.

Nếu không có Startup Configuration, Router có thể chuyển sang chế độ cấu hình ban đầu (setup mode), tùy nền tảng và phiên bản.

### 3.12. Các lệnh kiểm tra quan trọng

```text
show version
show running-config
show startup-config
show ip interface brief
show interfaces
show ip route
show flash:
```

Ý nghĩa:

* `show version`: Thông tin thiết bị và IOS.

* `show running-config`: Cấu hình đang chạy.

* `show startup-config`: Cấu hình khởi động.

* `show ip interface brief`: Trạng thái Interface.

* `show interfaces`: Chi tiết Interface.

* `show ip route`: Bảng định tuyến.

* `show flash:`: Nội dung Flash.

### 3.13. Nội dung cần thuộc

* Phân biệt các chế độ CLI.

* Cách vào và thoát từng chế độ.

* Cách cấu hình hostname, password, banner.

* Cách cấu hình IP cho Interface.

* Tác dụng của `no shutdown`.

* Phân biệt Running và Startup Configuration.

* Cách lưu cấu hình.

* Trình tự khởi động Router.

### CHƯƠNG 4. ĐỊNH TUYẾN VÀ CÁC GIAO THỨC ĐỊNH TUYẾN

### 4.1. Routing là gì?

Routing (định tuyến) là quá trình xác định đường đi để chuyển Packet từ mạng nguồn đến mạng đích.

Router sử dụng Routing Table để quyết định chuyển tiếp Packet.

### 4.2. Routing Table

Routing Table là bảng chứa thông tin về các mạng mà Router có thể tiếp cận.

Xem bảng định tuyến:

```text
R1# show ip route
```

Các ký hiệu thường gặp:

| Ký hiệu | Ý nghĩa                 |
| ------- | ----------------------- |
| C       | Connected               |
| L       | Local                   |
| S       | Static                  |
| R       | RIP                     |
| D       | EIGRP                   |
| O       | OSPF                    |
| *       | Candidate default route |

Ví dụ:

```text
C 192.168.1.0/24 is directly connected
L 192.168.1.1/32 is directly connected
S 192.168.2.0/24 via 10.0.0.2
```

### 4.3. Static Routing

Static Routing là định tuyến tĩnh, quản trị viên tự cấu hình đường đi.

Cú pháp:

```text
ip route [network] [subnet-mask] [next-hop]
```

Ví dụ:

```text
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

Ý nghĩa:

* Mạng đích: `192.168.2.0`.

* Subnet Mask: `255.255.255.0`.

* Next Hop: `10.0.0.2`.

Ưu điểm:

* Dễ kiểm soát.

* Không cần trao đổi thông tin định tuyến.

* Phù hợp mạng nhỏ hoặc đường đi ổn định.

Nhược điểm:

* Phải cấu hình thủ công.

* Khó mở rộng khi mạng lớn.

* Không tự động thích ứng khi cấu trúc mạng thay đổi.

### 4.4. Default Routing

Default Route là tuyến mặc định được sử dụng khi không có tuyến cụ thể phù hợp trong bảng định tuyến.

Cú pháp:

```text
ip route 0.0.0.0 0.0.0.0 [next-hop]
```

Ví dụ:

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.254
```

Ý nghĩa:

* `0.0.0.0`: Mọi địa chỉ mạng đích.

* `0.0.0.0`: Subnet Mask biểu diễn tuyến mặc định.

* `192.168.1.254`: Router tiếp theo.

### 4.5. Dynamic Routing

Dynamic Routing là định tuyến động.

Router sử dụng giao thức định tuyến để trao đổi thông tin mạng và cập nhật Routing Table.

Ưu điểm:

* Tự động học đường đi.

* Có thể thích ứng với thay đổi topology.

* Phù hợp mạng lớn.

Nhược điểm:

* Tốn tài nguyên xử lý.

* Cấu hình phức tạp hơn.

* Cần thời gian hội tụ sau khi mạng thay đổi.

### 4.6. Phân loại giao thức định tuyến

### Distance Vector

Router trao đổi thông tin định tuyến với Router láng giềng dựa trên các thông tin như khoảng cách và hướng đi.

Ví dụ:

* RIP.

* IGRP.

### Link-State

Router xây dựng thông tin về topology mạng và tính toán đường đi ngắn nhất.

Ví dụ:

\- OSPF.

### Advanced Distance Vector / Hybrid

EIGRP thường được phân loại là Advanced Distance Vector.

### 4.7. RIP

RIP (Routing Information Protocol) là giao thức định tuyến động sử dụng Hop Count làm Metric.

Đặc điểm:

* Distance Vector.

* Maximum Hop Count là 15.

* 16 Hop được xem là không thể tiếp cận.

* RIP sử dụng chu kỳ cập nhật định tuyến.

* RIPv1 là giao thức classful.

* RIPv2 hỗ trợ classless routing.

### RIPv1

Đặc điểm:

* Không gửi Subnet Mask trong thông tin cập nhật.

* Không hỗ trợ VLSM.

* Không hỗ trợ CIDR theo cách classless.

* Thường sử dụng Broadcast để cập nhật.

Ví dụ cấu hình:

```text
Router(config)# router rip
Router(config-router)# version 1
Router(config-router)# network 192.168.1.0
```

### RIPv2

Đặc điểm:

* Hỗ trợ Subnet Mask trong cập nhật.

* Hỗ trợ VLSM.

* Hỗ trợ CIDR.

* Sử dụng Multicast `224.0.0.9`.

Ví dụ:

```text
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# no auto-summary
Router(config-router)# network 192.168.1.0
```

### 4.8. IGRP

IGRP (Interior Gateway Routing Protocol) là giao thức định tuyến động do Cisco phát triển.

Đặc điểm:

* Distance Vector.

* Là giao thức classful.

* Không hỗ trợ VLSM.

* Sử dụng nhiều yếu tố để tính Metric, trong đó có Bandwidth và Delay.

* Là giao thức đời cũ, đã được thay thế trong thực tế bởi các giải pháp mới hơn như EIGRP.

### 4.9. Administrative Distance và Metric

Hai khái niệm này không giống nhau.

Administrative Distance (AD):

Độ tin cậy tương đối của nguồn thông tin định tuyến khi có nhiều nguồn cùng cung cấp tuyến đến một mạng.

Một số giá trị mặc định thường gặp:

| Nguồn          | AD  |
| -------------- | --- |
| Connected      | 0   |
| Static         | 1   |
| EIGRP Internal | 90  |
| OSPF           | 110 |
| RIP            | 120 |
| EIGRP External | 170 |

Metric:

Giá trị mà một giao thức định tuyến dùng để lựa chọn tuyến tốt hơn trong phạm vi giao thức đó.

Ví dụ:

* RIP: Hop Count.

* OSPF: Cost.

* EIGRP: Metric tổng hợp, chủ yếu dựa trên Bandwidth và Delay theo công thức mặc định.

Cần nhớ: AD dùng để so sánh nguồn tuyến khác nhau; Metric dùng để lựa chọn tuyến trong cùng một giao thức.

### 4.10. Những nội dung cần thuộc

* Khái niệm Routing.

* Routing Table.

* Static, Default và Dynamic Routing.

* Distance Vector và Link-State.

* RIPv1 và RIPv2 khác nhau thế nào.

* IGRP là giao thức gì.

* Metric và Administrative Distance khác nhau thế nào.

* Lệnh `show ip route`.

### CHƯƠNG 5. ACCESS CONTROL LISTS – ACL

### 5.1. ACL là gì?

ACL (Access Control List) là danh sách các điều kiện được dùng để cho phép hoặc từ chối lưu lượng mạng.

ACL có thể được sử dụng để:

* Lọc dữ liệu.

* Hạn chế truy cập.

* Kiểm soát lưu lượng.

* Xây dựng một số chức năng Firewall trên Router.

* Hạn chế kết nối quản trị như Telnet.

### 5.2. Nguyên lý hoạt động

Router kiểm tra Packet với các dòng ACL theo thứ tự từ trên xuống.

* Nếu khớp điều kiện đầu tiên: Thực hiện Permit hoặc Deny.

* Nếu không khớp: Kiểm tra dòng tiếp theo.

* Nếu không có dòng nào khớp: Bị từ chối bởi Implicit Deny ở cuối ACL.

Implicit Deny: Mặc định từ chối những lưu lượng không khớp với bất kỳ dòng ACL nào.

### 5.3. Phân loại ACL

### Standard ACL

Chỉ kiểm tra địa chỉ IP nguồn.

Cú pháp:

```text
access-list [number] permit|deny [source] [wildcard]
```

Ví dụ:

```text
access-list 10 permit 192.168.1.0 0.0.0.255
```

Cho phép địa chỉ nguồn thuộc mạng `192.168.1.0/24`.

### Extended ACL

Có thể kiểm tra:

* IP nguồn.

* IP đích.

* Giao thức.

* Cổng nguồn.

* Cổng đích.

Ví dụ:

```text
access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq 80
```

Cho phép TCP từ mạng nguồn `192.168.1.0/24` đến bất kỳ đích nào sử dụng cổng đích 80.

### 5.4. Wildcard Mask

Wildcard Mask xác định bit nào được kiểm tra khi so khớp địa chỉ.

Quy tắc:

* Bit 0: Phải khớp.

* Bit 1: Bỏ qua.

Wildcard Mask thường được tính bằng:

\\text{Wildcard}=255.255.255.255-\\text{Subnet Mask}

Ví dụ:

Subnet Mask:

`255.255.255.0`

Wildcard Mask:

`0.0.0.255`

Một số giá trị cần nhớ:

| Prefix | Subnet Mask     | Wildcard Mask |
| ------ | --------------- | ------------- |
| /24    | 255.255.255.0   | 0.0.0.255     |
| /25    | 255.255.255.128 | 0.0.0.127     |
| /26    | 255.255.255.192 | 0.0.0.63      |
| /27    | 255.255.255.224 | 0.0.0.31      |
| /28    | 255.255.255.240 | 0.0.0.15      |
| /30    | 255.255.255.252 | 0.0.0.3       |

### 5.5. Cấu hình Standard ACL

Ví dụ chỉ cho phép mạng `192.168.1.0/24`:

```text
Router(config)# access-list 10 permit 192.168.1.0 0.0.0.255
```

Gắn ACL vào Interface:

```text
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip access-group 10 in
```

* `in`: Kiểm tra lưu lượng đi vào Interface.

* `out`: Kiểm tra lưu lượng đi ra Interface.

### 5.6. Cấu hình Extended ACL

Ví dụ cho phép mạng `192.168.1.0/24` truy cập HTTP:

```text
Router(config)# access-list 100 permit tcp 192.168.1.0 0.0.0.255 any eq 80
```

Từ chối lưu lượng TCP khác:

```text
Router(config)# access-list 100 deny tcp 192.168.1.0 0.0.0.255 any
```

Cho phép các lưu lượng còn lại:

```text
Router(config)# access-list 100 permit ip any any
```

### 5.7. Giới hạn Telnet bằng ACL

Ví dụ chỉ cho phép máy `192.168.1.10` truy cập VTY:

```text
Router(config)# access-list 10 permit host 192.168.1.10
Router(config)# line vty 0 4
Router(config-line)# access-class 10 in
```

### 5.8. Vị trí đặt ACL

Quy tắc thường dùng:

* Standard ACL: Đặt gần mạng đích vì chỉ lọc theo IP nguồn.

* Extended ACL: Đặt gần nguồn lưu lượng vì có khả năng lọc chi tiết hơn.

Đây là quy tắc thiết kế thông dụng, không phải điều kiện bắt buộc trong mọi trường hợp.

### 5.9. Lệnh kiểm tra ACL

```text
show access-lists
show ip access-lists
show running-config
```

### 5.10. Những nội dung cần thuộc

* ACL dùng để làm gì?

* Standard và Extended ACL khác nhau thế nào?

* Wildcard Mask là gì?

* Cách tính Wildcard Mask.

* Implicit Deny là gì?

* Permit và Deny.

* Inbound và Outbound.

* Cách áp dụng ACL vào Interface.

* Cách giới hạn Telnet bằng ACL.

### CHƯƠNG 6. XỬ LÝ SỰ CỐ MẠNG CƠ BẢN

### 6.1. Quy trình xử lý sự cố

Khi không thể kết nối mạng, không nên sửa cấu hình ngay mà cần kiểm tra theo từng bước.

Quy trình:

* Kiểm tra kết nối vật lý.

* Kiểm tra trạng thái Interface.

* Kiểm tra địa chỉ IP và Subnet Mask.

* Kiểm tra Default Gateway.

* Kiểm tra ARP.

* Kiểm tra khả năng Ping.

* Kiểm tra Routing Table.

* Sử dụng Traceroute để tìm vị trí lỗi.

* Kiểm tra cấu hình Router và Switch.

### 6.2. Kiểm tra địa chỉ IP

Trên Windows:

```text
ipconfig
```

Hiển thị thông tin:

* IPv4 Address.

* Subnet Mask.

* Default Gateway.

* DNS Server.

Trên Cisco Router:

```text
show ip interface brief
```

### 6.3. ARP

ARP (Address Resolution Protocol) dùng để tìm MAC Address tương ứng với IPv4 Address trong mạng cục bộ.

Ví dụ:

Máy A muốn gửi dữ liệu đến `192.168.1.20`.

Nếu chưa biết MAC của thiết bị đích, máy A gửi ARP Request để hỏi MAC tương ứng.

Thiết bị có IP `192.168.1.20` phản hồi bằng ARP Reply.

Các lệnh:

```text
arp -a
```

Trên Cisco:

```text
show ip arp
```

### 6.4. Ping

Ping sử dụng ICMP Echo Request và Echo Reply để kiểm tra khả năng liên lạc IP.

Ví dụ:

```text
ping 192.168.1.1
```

Nếu nhận được Reply, điều đó cho thấy thiết bị đích phản hồi ICMP Echo Request tại thời điểm kiểm tra.

Lưu ý: Ping thất bại không nhất thiết có nghĩa thiết bị đích đã tắt. Có thể ICMP bị chặn bởi Firewall hoặc ACL.

### 6.5. Traceroute

Traceroute giúp xác định các Router trung gian trên đường đi đến đích.

Trên Windows:

```text
tracert 8.8.8.8
```

Trên Cisco:

```text
traceroute 8.8.8.8
```

Nó hữu ích khi cần xác định điểm mà Packet không thể tiếp tục đi đến đích.

### 6.6. Kiểm tra Interface

```text
show interfaces
```

Một số trạng thái thường gặp:

| Trạng thái            | Ý nghĩa                                                      |
| --------------------- | ------------------------------------------------------------ |
| up/up                 | Interface và giao thức hoạt động                             |
| administratively down | Interface bị tắt bằng cấu hình                               |
| down/down             | Có thể lỗi vật lý hoặc không có kết nối                      |
| up/down               | Lớp vật lý hoạt động nhưng lớp liên kết/giao thức gặp vấn đề |

Lệnh bật Interface:

```text
interface gigabitEthernet 0/0
no shutdown
```

### 6.7. CDP

CDP (Cisco Discovery Protocol) là giao thức độc quyền của Cisco giúp thiết bị Cisco khám phá thiết bị Cisco lân cận được kết nối trực tiếp.

Các lệnh:

```text
show cdp neighbors
show cdp neighbors detail
```

### 6.8. Kiểm tra Routing Table

```text
show ip route
```

Cần kiểm tra:

* Có mạng đích trong bảng định tuyến không?

* Có Default Route không?

* Next Hop có chính xác không?

* Interface ra có hoạt động không?

### 6.9. Default Gateway

Default Gateway là địa chỉ Router mà Host gửi lưu lượng đến khi đích nằm ngoài mạng cục bộ.

Ví dụ:

Máy tính:

* IP: `192.168.1.10`

* Mask: `255.255.255.0`

* Gateway: `192.168.1.1`

Khi muốn truy cập `8.8.8.8`, máy tính gửi Packet đến Router `192.168.1.1`.

Nếu Gateway sai, máy tính có thể liên lạc được với các thiết bị trong LAN nhưng không thể đi đến mạng bên ngoài.

### 6.10. Những nội dung cần thuộc

* ARP là gì?

* Ping sử dụng giao thức nào?

* Traceroute có chức năng gì?

* Cách đọc `show ip route`.

* Cách kiểm tra Default Gateway.

* Phân biệt `up/up`, `down/down`, `administratively down`.

* CDP dùng để làm gì?

* Quy trình xử lý sự cố mạng.

### CHƯƠNG 7. SCALING IP ADDRESS – NAT VÀ PAT

### 7.1. Private IP và Public IP

### Private IP

Địa chỉ IP riêng được sử dụng trong mạng nội bộ.

Các dải IPv4 Private:

| Dải địa chỉ                   | Subnet Mask mặc định |
| ----------------------------- | -------------------- |
| 10.0.0.0 – 10.255.255.255     | /8                   |
| 172.16.0.0 – 172.31.255.255   | /12                  |
| 192.168.0.0 – 192.168.255.255 | /16                  |

Đặc điểm:

* Không được định tuyến trực tiếp trên Internet công cộng.

* Có thể sử dụng lại ở nhiều mạng riêng khác nhau.

* Thường được chuyển đổi sang Public IP khi truy cập Internet thông qua NAT.

### Public IP

Địa chỉ IPv4 công cộng:

* Có khả năng định tuyến trên Internet.

* Được phân bổ và quản lý theo hệ thống cấp phát địa chỉ Internet.

* Không được tự ý sử dụng một địa chỉ công cộng đang thuộc về người khác.

### 7.2. NAT là gì?

NAT (Network Address Translation) là kỹ thuật chuyển đổi địa chỉ IP trong quá trình truyền dữ liệu.

Mục đích:

* Cho phép nhiều thiết bị dùng IP riêng truy cập Internet.

* Tiết kiệm địa chỉ IPv4 công cộng.

* Che giấu cấu trúc địa chỉ nội bộ ở một mức độ nhất định.

### 7.3. Các loại NAT

### Static NAT

Ánh xạ một địa chỉ Private IP với một địa chỉ Public IP cố định.

Ví dụ:

`192.168.1.10 ↔ 203.0.113.10`

### Dynamic NAT

Ánh xạ địa chỉ Private IP với một địa chỉ trong Pool Public IP.

Địa chỉ công cộng được chọn từ Pool khi cần.

### PAT – Port Address Translation

PAT cho phép nhiều thiết bị Private IP sử dụng chung một Public IP bằng cách phân biệt các phiên kết nối thông qua Port Number.

Ví dụ:

| Thiết bị | Private IP   | Public IP sau PAT |
| -------- | ------------ | ----------------- |
| PC1      | 192.168.1.10 | 203.0.113.1       |
| PC2      | 192.168.1.11 | 203.0.113.1       |
| PC3      | 192.168.1.12 | 203.0.113.1       |

Các phiên được phân biệt bằng thông tin cổng và giao thức.

### 7.4. So sánh NAT và PAT

| NAT                              | PAT                                                      |
| -------------------------------- | -------------------------------------------------------- |
| Chuyển đổi địa chỉ IP            | Chuyển đổi địa chỉ IP và sử dụng Port để phân biệt phiên |
| Có thể ánh xạ 1:1 hoặc theo Pool | Nhiều thiết bị có thể dùng chung một Public IP           |
| Có thể cần nhiều Public IP       | Tiết kiệm Public IP hơn                                  |

### 7.5. Cấu hình Static NAT

Ví dụ:

```text
Router(config)# ip nat inside source static 192.168.1.10 203.0.113.10
```

Đánh dấu Interface bên trong:

```text
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip nat inside
```

Đánh dấu Interface bên ngoài:

```text
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip nat outside
```

### 7.6. Cấu hình PAT

Ví dụ cho phép mạng `192.168.1.0/24` truy cập Internet thông qua địa chỉ IP của Interface ngoài:

```text
Router(config)# access-list 1 permit 192.168.1.0 0.0.0.255
```

```text
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip nat inside
```

```text
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip nat outside
```

```text
Router(config)# ip nat inside source list 1 interface gigabitEthernet 0/1 overload
```

`overload` là từ khóa quan trọng để bật PAT.

### 7.7. Kiểm tra NAT

```text
show ip nat translations
show ip nat statistics
```

Xóa bảng NAT động:

```text
clear ip nat translation *
```

### 7.8. Những nội dung cần thuộc

* Private IP và Public IP.

* Ba dải Private IPv4.

* NAT là gì?

* Static NAT, Dynamic NAT và PAT.

* PAT sử dụng Port Number như thế nào?

* Ý nghĩa của `ip nat inside`.

* Ý nghĩa của `ip nat outside`.

* Từ khóa `overload`.

* Cách kiểm tra bảng NAT.

### CHƯƠNG 8. CLASSLESS ROUTING – VLSM, RIPv2, EIGRP, OSPF

Đây là chương rất quan trọng vì kết hợp kiến thức chia mạng con với định tuyến động.

### 8.1. Classful và Classless Addressing

### Classful

IPv4 truyền thống được chia thành các lớp A, B, C, D và E.

| Class | Dải địa chỉ                 | Subnet Mask mặc định |
| ----- | --------------------------- | -------------------- |
| A     | 1.0.0.0 – 126.255.255.255   | /8                   |
| B     | 128.0.0.0 – 191.255.255.255 | /16                  |
| C     | 192.0.0.0 – 223.255.255.255 | /24                  |
| D     | 224.0.0.0 – 239.255.255.255 | Multicast            |
| E     | 240.0.0.0 – 255.255.255.255 | Reserved             |

Lưu ý:

* `127.0.0.0/8` dành cho Loopback.

* Classful không hỗ trợ VLSM theo cách phân bổ Subnet Mask khác nhau trong cùng mạng.

### Classless

Classless sử dụng Prefix Length để xác định phần Network.

Ví dụ:

* `192.168.1.0/24`

* `192.168.1.0/26`

* `10.0.0.0/20`

Ưu điểm:

* Sử dụng địa chỉ IP linh hoạt.

* Hỗ trợ VLSM.

* Hỗ trợ CIDR.

* Giảm lãng phí địa chỉ.

### 8.2. CIDR

CIDR (Classless Inter-Domain Routing) sử dụng Prefix Length để biểu diễn mạng.

Ví dụ:

`192.168.1.0/24`

Số 24 cho biết 24 bit đầu tiên là Network Bits.

### 8.3. VLSM

VLSM (Variable Length Subnet Mask) là kỹ thuật chia mạng thành các subnet có kích thước khác nhau.

Mục đích:

* Phân bổ IP theo nhu cầu thực tế.

* Hạn chế lãng phí địa chỉ.

* Tận dụng không gian địa chỉ.

### 8.4. Công thức VLSM

Số địa chỉ cần thiết cho một subnet:

2^h \\geq N+2

Trong đó:

* : số bit Host.

* : số Host cần cấp.

* `+2`: địa chỉ Network và Broadcast trong subnet IPv4 thông thường.

Prefix:

/(32-h)

Số Host dùng được thông thường:

2^h-2

### 8.5. Bảng Subnet cần nhớ

| Prefix | Subnet Mask     | Tổng IP | Host dùng được |
| ------ | --------------- | ------- | -------------- |
| /24    | 255.255.255.0   | 256     | 254            |
| /25    | 255.255.255.128 | 128     | 126            |
| /26    | 255.255.255.192 | 64      | 62             |
| /27    | 255.255.255.224 | 32      | 30             |
| /28    | 255.255.255.240 | 16      | 14             |
| /29    | 255.255.255.248 | 8       | 6              |
| /30    | 255.255.255.252 | 4       | 2              |

### 8.6. Ví dụ chia subnet VLSM

Cho mạng:

`192.168.1.0/24`

Yêu cầu:

* LAN A: 100 Host.

* LAN B: 50 Host.

* LAN C: 20 Host.

* WAN: 2 Host.

Bước 1: Sắp xếp từ mạng có nhiều Host đến ít Host.

Bước 2: Tính Prefix phù hợp.

| Mạng  | Host yêu cầu | Prefix | Host dùng được |
| ----- | ------------ | ------ | -------------- |
| LAN A | 100          | /25    | 126            |
| LAN B | 50           | /26    | 62             |
| LAN C | 20           | /27    | 30             |
| WAN   | 2            | /30    | 2              |

Bước 3: Phân bổ địa chỉ.

| Mạng  | Network          | Dải Host    | Broadcast |
| ----- | ---------------- | ----------- | --------- |
| LAN A | 192.168.1.0/25   | .1 – .126   | .127      |
| LAN B | 192.168.1.128/26 | .129 – .190 | .191      |
| LAN C | 192.168.1.192/27 | .193 – .222 | .223      |
| WAN   | 192.168.1.224/30 | .225 – .226 | .227      |

Các địa chỉ còn lại có thể tiếp tục phân bổ khi cần.

### 8.7. RIPv2

RIPv2 là giao thức định tuyến Distance Vector.

Đặc điểm:

* Hỗ trợ VLSM.

* Hỗ trợ CIDR.

* Sử dụng Hop Count.

* Tối đa 15 Hop.

* 16 Hop được xem là không thể tiếp cận.

* Sử dụng Multicast `224.0.0.9`.

* Có hỗ trợ xác thực.

Cấu hình:

```text
Router(config)# router rip
Router(config-router)# version 2
Router(config-router)# no auto-summary
Router(config-router)# network 192.168.1.0
```

### 8.8. EIGRP

EIGRP (Enhanced Interior Gateway Routing Protocol) là giao thức định tuyến do Cisco phát triển.

Đặc điểm:

* Advanced Distance Vector.

* Sử dụng thuật toán DUAL.

* Hỗ trợ VLSM.

* Hỗ trợ cập nhật từng phần.

* Sử dụng Neighbor và Topology Table.

* Metric mặc định dựa chủ yếu trên Bandwidth và Delay.

Một số bảng quan trọng:

| Bảng           | Chức năng               |
| -------------- | ----------------------- |
| Neighbor Table | Lưu Router láng giềng   |
| Topology Table | Lưu các tuyến học được  |
| Routing Table  | Lưu tuyến được lựa chọn |

Ví dụ cấu hình EIGRP kiểu classic trên Cisco IOS:

```text
Router(config)# router eigrp 100
Router(config-router)# network 192.168.1.0 0.0.0.255
```

Số `100` là Autonomous System Number trong cấu hình này. Các Router EIGRP cần thống nhất AS tương ứng để hình thành quan hệ láng giềng trong kiểu cấu hình classic.

### 8.9. OSPF

OSPF (Open Shortest Path First) là giao thức định tuyến Link-State.

Đặc điểm:

* Sử dụng thuật toán Dijkstra SPF.

* Hỗ trợ VLSM.

* Hỗ trợ CIDR.

* Sử dụng Cost làm Metric.

* Chia mạng thành Area.

* Area 0 là Backbone Area.

Ví dụ cấu hình OSPF:

```text
Router(config)# router ospf 1
Router(config-router)# network 192.168.1.0 0.0.0.255 area 0
```

Trong đó:

* `1`: Process ID cục bộ.

* `192.168.1.0`: Mạng cần quảng bá.

* `0.0.0.255`: Wildcard Mask.

* `area 0`: Backbone Area.

### 8.10. So sánh RIPv2, EIGRP và OSPF

| Tiêu chí   | RIPv2           | EIGRP                    | OSPF                            |
| ---------- | --------------- | ------------------------ | ------------------------------- |
| Loại       | Distance Vector | Advanced Distance Vector | Link-State                      |
| Thuật toán | Bellman-Ford    | DUAL                     | Dijkstra SPF                    |
| Metric     | Hop Count       | Composite Metric         | Cost                            |
| VLSM       | Có              | Có                       | Có                              |
| CIDR       | Có              | Có                       | Có                              |
| Đặc điểm   | Đơn giản        | Hội tụ nhanh, linh hoạt  | Phù hợp mạng lớn, phân cấp Area |

### 8.11. Những nội dung cần thuộc

* Classful và Classless khác nhau thế nào?

* CIDR là gì?

* VLSM là gì?

* Cách tính số Host.

* Cách xác định Prefix.

* Cách phân bổ VLSM từ mạng lớn đến mạng nhỏ.

* RIPv2 hỗ trợ VLSM.

* EIGRP sử dụng DUAL.

* OSPF sử dụng Dijkstra.

* OSPF có Area 0.

* Phân biệt Metric của các giao thức.

### CHƯƠNG 9. THIẾT KẾ LAN

### 9.1. Mục tiêu thiết kế LAN

Một mạng LAN được thiết kế tốt cần:

* Đáp ứng nhu cầu sử dụng.

* Có hiệu suất tốt.

* Dễ quản lý.

* Dễ mở rộng.

* Có độ tin cậy cao.

* Có khả năng bảo mật.

* Tối ưu chi phí.

### 9.2. Những điều cần quan tâm

Khi thiết kế LAN cần xem xét:

* Số lượng người dùng.

* Số lượng thiết bị.

* Vị trí các phòng ban.

* Nhu cầu truy cập Internet.

* Nhu cầu sử dụng Server.

* Băng thông.

* Khả năng mở rộng.

* Khả năng dự phòng.

* Bảo mật.

* Chi phí thiết bị và vận hành.

### 9.3. Phương pháp thiết kế LAN

Quy trình cơ bản:

* Thu thập yêu cầu.

* Khảo sát hiện trạng.

* Thiết kế sơ đồ mạng logic.

* Thiết kế sơ đồ mạng vật lý.

* Lựa chọn thiết bị.

* Phân bổ địa chỉ IP.

* Thiết kế VLAN và định tuyến.

* Triển khai.

* Kiểm thử.

* Tài liệu hóa và bảo trì.

### 9.4. Thiết kế Layer 1

Layer 1 là Physical Layer.

Cần xem xét:

* Loại cáp.

* Chiều dài cáp.

* Đầu nối.

* Tốc độ đường truyền.

* Vị trí thiết bị.

* Hệ thống đi dây.

* Nhiễu điện từ.

* Nguồn điện và làm mát.

Ví dụ:

* Cáp đồng Ethernet.

* Cáp quang.

* Patch Panel.

* Rack.

* Connector RJ45.

### 9.5. Thiết kế Layer 2

Layer 2 là Data Link Layer.

Cần xem xét:

* Switch.

* MAC Address.

* VLAN.

* Trunk.

* STP.

* Port Security.

* Broadcast Domain.

* Redundancy.

Mục tiêu:

* Phân chia mạng hợp lý.

* Hạn chế Broadcast không cần thiết.

* Tránh Loop Layer 2.

* Tăng khả năng bảo mật.

### 9.6. Thiết kế Layer 3

Layer 3 là Network Layer.

Cần xem xét:

* IP Addressing.

* Subnetting.

* VLSM.

* Routing.

* Default Gateway.

* Static Routing.

* Dynamic Routing.

* ACL.

Mục tiêu:

* Cho phép các mạng liên lạc.

* Tối ưu đường đi.

* Phân chia mạng hợp lý.

* Kiểm soát lưu lượng.

### 9.7. Mô hình phân cấp mạng LAN

Mô hình truyền thống gồm ba tầng:

![Three Tier Architecture Cisco](https://images.openai.com/static-rsc-4/DyjyHGyoEop_zck2CjT_yWJYGjLsQbplg61ffvWBr6hmmUlAncS0CNOJsD41bt0GCUBlI7KSNl9mcEU29L9o13Zm0u0IsaWd0n3q9OKuth7iWo7w2xDm65KhxhR9z6ZkirYDaZk1ffL-HdOixk51wqvdAqfRa7XykZRTkPiGJE-PXHVguY9NWOOmkoqv1Lvg?purpose=fullsize)

### Access Layer

Tầng truy cập:

* Kết nối PC, Laptop, Printer, IP Phone.

* Cung cấp kết nối cho người dùng.

* Có thể triển khai VLAN và Port Security.

### Distribution Layer

Tầng phân phối:

* Kết nối nhiều Access Layer.

* Thực hiện định tuyến giữa VLAN.

* Áp dụng ACL và chính sách mạng.

* Tổng hợp kết nối.

### Core Layer

Tầng lõi:

* Kết nối các khu vực mạng lớn.

* Chuyển tiếp lưu lượng tốc độ cao.

* Tập trung vào độ tin cậy và khả năng sẵn sàng.

### 9.8. Những nội dung cần thuộc

* Mục tiêu thiết kế LAN.

* Các bước thiết kế LAN.

* Thiết kế Layer 1, Layer 2 và Layer 3.

* Mô hình Access, Distribution, Core.

* Vai trò của từng tầng.

* Tại sao phải phân cấp mạng?

* Tại sao cần dự phòng và khả năng mở rộng?

### CHƯƠNG 10. SWITCH VÀ VLAN

### 10.1. Switch là gì?

Switch là thiết bị mạng dùng để kết nối các thiết bị trong LAN.

Switch Layer 2 hoạt động chủ yếu ở Data Link Layer và chuyển tiếp Frame dựa trên MAC Address.

### 10.2. Nguyên lý hoạt động của Switch

Switch học MAC Address bằng cách đọc MAC nguồn của Frame đến.

Quá trình:

* Nhận Frame.

* Đọc Source MAC.

* Ghi Source MAC vào MAC Address Table cùng với cổng nhận.

* Kiểm tra Destination MAC.

* Nếu biết MAC đích: Chuyển Frame ra cổng tương ứng.

* Nếu chưa biết MAC đích: Flood Frame đến các cổng phù hợp trong cùng VLAN, ngoại trừ cổng nhận.

Nếu Frame là Broadcast, Switch chuyển tiếp trong phạm vi Broadcast Domain tương ứng.

### 10.3. MAC Address Table

MAC Address Table lưu thông tin:

| MAC Address       | Interface | VLAN |
| ----------------- | --------- | ---- |
| AA:AA:AA:AA:AA:AA | Fa0/1     | 10   |
| BB:BB:BB:BB:BB:BB | Fa0/2     | 10   |
| CC:CC:CC:CC:CC:CC | Fa0/3     | 20   |

Lệnh kiểm tra:

```text
show mac address-table
```

### 10.4. Cấu hình Switch cơ bản

Đặt hostname:

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
```

Cấu hình mật khẩu:

```text
SW1(config)# enable secret 123456
```

Cấu hình địa chỉ IP quản trị trên SVI:

```text
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
```

Cấu hình Default Gateway trên Switch Layer 2:

```text
SW1(config)# ip default-gateway 192.168.1.1
```

Địa chỉ IP trên SVI phục vụ quản trị Switch Layer 2; nó không tự biến Switch Layer 2 thành thiết bị định tuyến.

### 10.5. VLAN là gì?

VLAN (Virtual Local Area Network) là mạng LAN ảo, cho phép chia một mạng vật lý thành nhiều mạng logic.

Ví dụ:

Một công ty có ba phòng ban:

* Kế toán.

* Nhân sự.

* Kỹ thuật.

Có thể chia thành:

| VLAN    | Phòng ban | Network         |
| ------- | --------- | --------------- |
| VLAN 10 | Kế toán   | 192.168.10.0/24 |
| VLAN 20 | Nhân sự   | 192.168.20.0/24 |
| VLAN 30 | Kỹ thuật  | 192.168.30.0/24 |

Các thiết bị cùng VLAN thường thuộc cùng Broadcast Domain ở Layer 2.

### 10.6. Lợi ích của VLAN

* Phân chia mạng theo phòng ban.

* Giảm phạm vi Broadcast Domain.

* Tăng khả năng quản lý.

* Tách biệt lưu lượng.

* Hỗ trợ bảo mật và kiểm soát truy cập.

* Linh hoạt khi thay đổi vị trí người dùng.

### 10.7. Access Port

Access Port thường kết nối với thiết bị đầu cuối thuộc một VLAN.

Ví dụ cấu hình cổng FastEthernet 0/1 thuộc VLAN 10:

```text
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

### 10.8. Trunk Port

Trunk Port cho phép truyền lưu lượng của nhiều VLAN qua một liên kết giữa các thiết bị mạng.

Trunk Ethernet thường sử dụng IEEE 802.1Q để gắn thẻ VLAN.

Ví dụ:

```text
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
```

### 10.9. So sánh Access và Trunk

| Access Port                                          | Trunk Port                                   |
| ---------------------------------------------------- | -------------------------------------------- |
| Thường thuộc một VLAN                                | Mang nhiều VLAN                              |
| Thường kết nối PC, Printer                           | Thường kết nối Switch với Switch hoặc Router |
| Frame đầu cuối thường không gắn tag trên Access Link | Sử dụng VLAN Tag theo chuẩn 802.1Q           |

### 10.10. Cấu hình VLAN

Tạo VLAN 10:

```text
Switch(config)# vlan 10
Switch(config-vlan)# name ACCOUNTING
```

Tạo VLAN 20:

```text
Switch(config)# vlan 20
Switch(config-vlan)# name HR
```

Gán cổng vào VLAN:

```text
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
```

Kiểm tra VLAN:

```text
Switch# show vlan brief
```

### 10.11. Giao tiếp giữa các VLAN

Các thiết bị thuộc các VLAN khác nhau không thể giao tiếp trực tiếp qua chuyển mạch Layer 2 thông thường.

Cần thiết bị hoặc chức năng định tuyến Layer 3.

Hai phương pháp thường gặp:

Router-on-a-Stick

* Dùng một Interface vật lý Router kết nối với Switch.

* Tạo các Subinterface trên Router.

* Mỗi Subinterface xử lý một VLAN.

* Liên kết Switch–Router phải là Trunk.

Ví dụ:

```text
Router(config)# interface gigabitEthernet 0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
```

Layer 3 Switch

* Sử dụng Switch có khả năng định tuyến.

* Tạo SVI cho các VLAN.

* Bật chức năng định tuyến Layer 3.

Ví dụ:

```text
Switch(config)# ip routing
```

### 10.12. Port Security

Port Security là chức năng bảo vệ cổng Switch bằng cách giới hạn MAC Address được phép sử dụng.

Ví dụ:

```text
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 2
Switch(config-if)# switchport port-security mac-address sticky
```

Một số chế độ vi phạm:

| Mode     | Hành vi                                                            |
| -------- | ------------------------------------------------------------------ |
| Protect  | Bỏ Frame vi phạm, không gửi thông báo vi phạm theo cơ chế mặc định |
| Restrict | Bỏ Frame vi phạm và ghi nhận vi phạm                               |
| Shutdown | Đưa cổng vào trạng thái error-disabled                             |

### 10.13. Những nội dung cần thuộc

* Switch học MAC như thế nào?

* MAC Address Table là gì?

* VLAN là gì?

* Broadcast Domain là gì?

* Access Port và Trunk Port.

* IEEE 802.1Q.

* Cách tạo VLAN.

* Cách gán cổng vào VLAN.

* Cách kiểm tra VLAN.

* Cách giao tiếp giữa các VLAN.

* Port Security và các chế độ vi phạm.

### PHẦN TỔNG HỢP – BẢNG LỆNH CISCO CẦN ÔN

Đây là nhóm lệnh bạn nên nhận diện và hiểu tác dụng, vì chúng xuất hiện xuyên suốt các chương cấu hình Router, định tuyến, ACL, NAT và Switch.

| Lệnh                               | Công dụng                         |
| ---------------------------------- | --------------------------------- |
| enable                             | Vào Privileged EXEC               |
| configure terminal                 | Vào Global Configuration          |
| hostname R1                        | Đổi tên Router                    |
| enable secret ...                  | Đặt mật khẩu Privileged EXEC      |
| interface g0/0                     | Chọn Interface                    |
| ip address ... ...                 | Cấu hình địa chỉ IP               |
| no shutdown                        | Bật Interface                     |
| shutdown                           | Tắt Interface                     |
| exit                               | Thoát chế độ hiện tại             |
| end                                | Trở về Privileged EXEC            |
| copy running-config startup-config | Lưu cấu hình                      |
| show running-config                | Xem cấu hình đang chạy            |
| show startup-config                | Xem cấu hình đã lưu               |
| show ip interface brief            | Xem trạng thái Interface          |
| show ip route                      | Xem bảng định tuyến               |
| ip route ...                       | Cấu hình Static Route             |
| router rip                         | Cấu hình RIP                      |
| router eigrp ...                   | Cấu hình EIGRP                    |
| router ospf ...                    | Cấu hình OSPF                     |
| access-list ...                    | Tạo ACL                           |
| ip access-group ... in/out         | Áp dụng ACL vào Interface         |
| ip nat inside                      | Đánh dấu Interface phía trong NAT |
| ip nat outside                     | Đánh dấu Interface phía ngoài NAT |
| show ip nat translations           | Xem bảng NAT                      |
| vlan 10                            | Tạo VLAN                          |
| switchport mode access             | Chuyển cổng sang Access           |
| switchport mode trunk              | Chuyển cổng sang Trunk            |
| switchport access vlan 10          | Gán cổng vào VLAN 10              |
| show vlan brief                    | Xem danh sách VLAN                |
| show mac address-table             | Xem bảng MAC                      |
| show cdp neighbors                 | Xem thiết bị Cisco lân cận        |

### PHẦN CÔNG THỨC VÀ KIẾN THỨC PHẢI THUỘC

### 1\. Công thức Subnetting

h=32-\\text{Prefix}\\text{Tổng địa chỉ}=2^h\\text{Host dùng được}=2^h-2\\text{Wildcard}=255.255.255.255-\\text{Subnet Mask}

Ví dụ:

* `/24`: 254 Host.

* `/25`: 126 Host.

* `/26`: 62 Host.

* `/27`: 30 Host.

* `/28`: 14 Host.

* `/29`: 6 Host.

* `/30`: 2 Host.

### 2\. Những giao thức cần phân biệt

| Giao thức | Chức năng chính                          |
| --------- | ---------------------------------------- |
| ARP       | Tìm MAC tương ứng với IPv4 trong LAN     |
| ICMP      | Thông báo lỗi và hỗ trợ kiểm tra kết nối |
| TCP       | Truyền dữ liệu tin cậy, có kết nối       |
| UDP       | Truyền dữ liệu không thiết lập kết nối   |
| IP        | Địa chỉ hóa và chuyển tiếp Packet        |
| RIP       | Định tuyến Distance Vector               |
| EIGRP     | Định tuyến Advanced Distance Vector      |
| OSPF      | Định tuyến Link-State                    |
| DHCP      | Cấp phát IP tự động                      |
| DNS       | Phân giải tên miền                       |
| HTTP      | Truyền tải nội dung Web                  |
| SSH       | Quản trị từ xa an toàn                   |

### 3\. Các cặp khái niệm dễ nhầm lẫn

| Cặp khái niệm             | Điểm khác biệt                                                        |
| ------------------------- | --------------------------------------------------------------------- |
| MAC và IP                 | MAC ở Layer 2, IP ở Layer 3                                           |
| Switch và Router          | Switch chuyển Frame, Router định tuyến Packet                         |
| TCP và UDP                | TCP tin cậy, UDP không đảm bảo giao nhận                              |
| Static và Dynamic Routing | Cấu hình thủ công và học tuyến tự động                                |
| RIPv1 và RIPv2            | RIPv1 classful, RIPv2 classless                                       |
| Metric và AD              | Metric chọn tuyến trong giao thức, AD so sánh nguồn tuyến             |
| Standard và Extended ACL  | Standard lọc IP nguồn, Extended lọc thêm đích và giao thức/cổng       |
| NAT và PAT                | PAT dùng Port để phân biệt nhiều phiên                                |
| Access và Trunk           | Access mang một VLAN, Trunk mang nhiều VLAN                           |
| Running và Startup Config | Cấu hình đang chạy và cấu hình lưu khi khởi động                      |
| VLSM và FLSM              | VLSM dùng kích thước subnet khác nhau, FLSM dùng kích thước bằng nhau |

### THỨ TỰ ƯU TIÊN ÔN THI

Theo đề cương, giữa kỳ là trắc nghiệm, tập trung CLO1–CLO6; cuối kỳ là trắc nghiệm, bao phủ cả CLO1–CLO10. Điểm cuối kỳ chiếm 60%, trong đó CLO4–CLO9 có tỷ trọng đáng chú ý.

Mình đề xuất thứ tự ôn như sau:

| Ưu tiên | Nội dung  | Lý do                            |
| ------- | --------- | -------------------------------- |
| 1       | Chương 1  | Nền tảng cho toàn bộ môn         |
| 2       | Chương 3  | Phải hiểu và đọc được lệnh Cisco |
| 3       | Chương 4  | Kiến thức định tuyến quan trọng  |
| 4       | Chương 5  | ACL và Wildcard Mask             |
| 5       | Chương 6  | Phân tích tình huống lỗi mạng    |
| 6       | Chương 7  | NAT và PAT                       |
| 7       | Chương 8  | VLSM và giao thức định tuyến     |
| 8       | Chương 10 | Switch, VLAN, Port Security      |
| 9       | Chương 2  | WAN và Router                    |
| 10      | Chương 9  | Thiết kế LAN                     |

Một lưu ý: Bảng trên là thứ tự học đề xuất để xây nền tảng và luyện kỹ năng, không phải thứ tự hay tỷ lệ câu hỏi chính thức của đề thi.

### CÁCH SỬ DỤNG TÀI LIỆU NÀY

Mỗi chương bạn nên học theo trình tự:

* Đọc và hiểu khái niệm.

* Học bảng so sánh và thuật ngữ.

* Ghi nhớ công thức và lệnh.

* Tự làm bài tập tính toán hoặc cấu hình.

* Làm trắc nghiệm không xem đáp án.

* Ôn lại các câu sai.

Đặc biệt, đừng chỉ học thuộc lệnh. Bạn cần hiểu khi nào sử dụng lệnh, lệnh được nhập ở chế độ nào, và kết quả của lệnh có ý nghĩa gì.

Tài liệu này là bản ôn tập tổng hợp theo đề cương và kiến thức nền Cisco/CCNA bổ trợ; không thay thế toàn bộ slide, bài giảng hoặc tài liệu thực hành của giảng viên.
