

### 1\. Kiến thức mạng cơ bản – OSI, IP, MAC

| Câu hỏi                          | Đáp án ngắn                                                                              |
| -------------------------------- | ---------------------------------------------------------------------------------------- |
| Mạng máy tính là gì?             | Là các thiết bị kết nối với nhau để trao đổi dữ liệu và chia sẻ tài nguyên.              |
| LAN là gì?                       | Mạng cục bộ, phạm vi nhỏ như phòng, nhà hoặc tòa nhà.                                    |
| WAN là gì?                       | Mạng diện rộng, kết nối các mạng ở khoảng cách địa lý lớn.                               |
| OSI có bao nhiêu tầng?           | 7 tầng.                                                                                  |
| Kể tên 7 tầng OSI?               | Application, Presentation, Session, Transport, Network, Data Link, Physical.             |
| Tầng nào truyền tín hiệu vật lý? | Tầng 1 – Physical.                                                                       |
| Tầng nào sử dụng địa chỉ MAC?    | Tầng 2 – Data Link.                                                                      |
| Tầng nào sử dụng địa chỉ IP?     | Tầng 3 – Network.                                                                        |
| Tầng nào sử dụng TCP và UDP?     | Tầng 4 – Transport.                                                                      |
| Tầng nào thực hiện định tuyến?   | Tầng 3 – Network.                                                                        |
| Frame thuộc tầng nào?            | Tầng 2.                                                                                  |
| Packet thuộc tầng nào?           | Tầng 3.                                                                                  |
| Segment thuộc tầng nào?          | Tầng 4, khi sử dụng TCP.                                                                 |
| MAC Address là gì?               | Địa chỉ vật lý của giao diện mạng ở tầng liên kết dữ liệu.                               |
| MAC Address dài bao nhiêu bit?   | Thông thường 48 bit.                                                                     |
| IP Address là gì?                | Địa chỉ logic dùng để xác định thiết bị trong mạng IP.                                   |
| IPv4 dài bao nhiêu bit?          | 32 bit.                                                                                  |
| IPv6 dài bao nhiêu bit?          | 128 bit.                                                                                 |
| Subnet Mask dùng để làm gì?      | Xác định phần Network và phần Host của địa chỉ IP.                                       |
| Default Gateway là gì?           | Địa chỉ router mà thiết bị gửi dữ liệu đến khi cần đi ra mạng khác.                      |
| Broadcast là gì?                 | Gửi dữ liệu đến tất cả thiết bị trong broadcast domain.                                  |
| Unicast là gì?                   | Gửi dữ liệu từ một thiết bị đến một thiết bị đích.                                       |
| Multicast là gì?                 | Gửi dữ liệu đến một nhóm thiết bị được đăng ký nhận.                                     |
| Quá trình đóng gói dữ liệu?      | Data → Segment → Packet → Frame → Bits.                                                  |
| Giải đóng gói là gì?             | Quá trình tháo các thông tin đóng gói khi dữ liệu đến thiết bị nhận.                     |
| TCP khác UDP thế nào?            | TCP có cơ chế đảm bảo truyền tin tin cậy; UDP đơn giản, không đảm bảo giao nhận như TCP. |

### 2\. Router, WAN và các loại dây mạng

Phần nên học thuộc

| Câu hỏi                                   | Đáp án ngắn                                                                           |
| ----------------------------------------- | ------------------------------------------------------------------------------------- |
| Router là gì?                             | Thiết bị định tuyến, kết nối các mạng IP khác nhau.                                   |
| Router có chức năng gì?                   | Chọn đường đi và chuyển tiếp Packet đến mạng đích.                                    |
| Router hoạt động chủ yếu ở tầng nào?      | Tầng 3 – Network.                                                                     |
| Router dựa vào địa chỉ nào để định tuyến? | Địa chỉ IP đích.                                                                      |
| Router có chia broadcast domain không?    | Có, mỗi interface Layer 3 kết nối một mạng riêng có thể tạo broadcast domain riêng.   |
| Switch là gì?                             | Thiết bị chuyển mạch, kết nối các thiết bị trong mạng LAN.                            |
| Switch Layer 2 dựa vào địa chỉ nào?       | MAC Address.                                                                          |
| Hub là gì?                                | Thiết bị kết nối mạng đơn giản, phát tín hiệu nhận được ra các cổng khác.             |
| Modem là gì?                              | Thiết bị điều chế và giải điều chế tín hiệu để kết nối đường truyền của nhà cung cấp. |
| Access Point là gì?                       | Thiết bị cung cấp kết nối mạng không dây Wi-Fi.                                       |
| NIC là gì?                                | Card mạng, giúp thiết bị kết nối vào mạng.                                            |
| WAN dùng để làm gì?                       | Kết nối các mạng LAN ở những địa điểm xa nhau.                                        |
| Router có những cổng nào?                 | Có thể có Ethernet, Serial, Console, AUX tùy model.                                   |
| Cổng Console dùng để làm gì?              | Cấu hình và quản trị Router/Switch trực tiếp.                                         |
| Cổng AUX dùng để làm gì?                  | Hỗ trợ truy cập quản trị ngoài băng (out-of-band), tùy thiết bị.                      |
| Cổng Ethernet dùng để làm gì?             | Kết nối mạng LAN hoặc đường truyền Ethernet.                                          |

### Các loại dây kết nối thường gặp

Lưu ý: Đề cương có đề cập đến WAN, Router và thiết kế LAN nhưng không liệt kê cụ thể từng loại dây. Bảng dưới đây là kiến thức bổ trợ thường gặp trong thực hành mạng.

![WHAT SOLUTIONS DO WE OFFER?-Fiber Optic & Network Products Manufacturer | HY](https://images.openai.com/static-rsc-4/85vIibSx5cD1Uuj3KzQKq9-eQ0aIuuit6pIr389lQNQl7_maz7-aFQdj7tO5Ou6S19D8DeWFP1MFWvr0IyICmLYPRUE5pUID21kJpzmgAX7vdy0hAoG58A68pZDGjzbtTIwXqTGuNxD145enYTceNo8Z8UO8nrbO8sKJcxMGr2_WPY9SSJNKir6EZXK4JTvd?purpose=fullsize)

1\. Cáp thẳng (Straight-through)

Dùng kết nối các thiết bị khác loại, ví dụ PC – Switch, Router – Switch.

![RJ45 Cat5e Cross-Wired Patch Cable](https://images.openai.com/static-rsc-4/l9IlhbpdIjKnpz_OZ_Nxh_-pRmqvmYy5fS4hnxOy-uWw31J5-bAq7vUC9WPvTKsrPCihUfZFdr7MHDxBWPsOBC6UBMr-2ms3sJTO8VOCWf1qDYqBlHe5gszQ-lj9Byzt1PrdTizbAHzymV8y-Zdk-g3j1TOoLKJ1KtOOlSrqiOeexBsZnCrNfkg-Q2EfmUZg?purpose=fullsize)

2\. Cáp chéo (Crossover)

Theo quy tắc Ethernet truyền thống, dùng kết nối các thiết bị cùng loại, ví dụ PC – PC, Switch – Switch. Thiết bị có Auto-MDI/MDIX có thể tự nhận dạng nên thường không cần cáp chéo.

![StarTech.com 6 ft Cisco Console Rollover Cable - RJ45 M/M - 1 x RJ-45 Male Network - Blue - ROLLOVERMM6 | Novatech](https://images.openai.com/static-rsc-4/pBERpgQEItECgpmYOGd2psvOVrbAjOLFwqs4qQmlqnGjXw2rppNLYGKbqvqXM--dfvW5IaTRtAu3dYULwCetC4YV1LnSXNe75NLFLu2DuLfy0tHnpjw3qfRhezfiHsHznxbPMaPsj1m5H0jIdbSdtdZzWGa7HYCT9Cb7DNJqAEtFkPxxEosJ9DFzEmcJd2Hu?purpose=fullsize)

3\. Cáp Console (Rollover)

Dùng kết nối máy tính với cổng Console của Router hoặc Switch để cấu hình.

![3m LC To LC Multimode Fiber Patch Cable 10 Gigabit Fiber Optic Jumper](https://images.openai.com/static-rsc-4/PlRVsm7axw7g9Ugsqk4z_PHxzPxSBtlO5XOQ02XcaecbCtvI-UhRkD9mYrK2N77TgDic-Gju-B4-HD1I1Q--nM0OBDzRigje7lc_JgdMomA3IODUgTo1KdRTz5A5xKvUvU4qRN2yhVJQkwsUh1OIbMUvt8Bb6BrgaZZ0x3mRwR5nW03-IdprjgMRraNadaCx?purpose=fullsize)

4\. Cáp quang Multimode

Truyền dữ liệu bằng ánh sáng, thường dùng trong khoảng cách ngắn đến trung bình.

![LC-LC Fiber Patch Cord Single Mode Simplex UPC](https://images.openai.com/static-rsc-4/iI98zmcZbkvhEzcfbiOqlTmZ_bJzvpqinxH9hw3NaB-5YIroQqI83Hz9uhN82IydwL3rC1l0Tqbq7Isl4XfVbE8FlBF9bG5WKO42R8zYmbd7iW8yqax2mc_7x2wgJiHmVwqSP6g2TV36UfYPII3cBcrPW5mPoxx3UbXop8yL_irM2lrc2SKWsPpb8enTgzx-?purpose=fullsize)

5\. Cáp quang Single-mode

Thường dùng truyền dữ liệu khoảng cách xa, suy hao thấp.

![CAB-SS-V35MT - Cisco CAB-SS-V35MT=](https://images.openai.com/static-rsc-4/H4V_5b6uJZScsGl4v2wg2N16_MB85AtuHzPIcpTJzjsODhKqcewT-abT3SPC9qXaU4tPT0YSuxIgpCSlMRacfducLfEFQ0T1uYoIco6wGCbHnyVPTYgyU98hy-jOnXkFbDxBUnYvvzaR0icxycVi-oMV_S_z9UOAu16Nv_et7KWxCJwmegthmvvzjIW8Qxrq?purpose=fullsize)

6\. Cáp Serial DTE/DCE

Dùng trong một số mô hình WAN Serial truyền thống để kết nối Router với thiết bị đầu kia.

Các câu hỏi dễ gặp về dây mạng:

| Câu hỏi                                                    | Đáp án                                                             |
| ---------------------------------------------------------- | ------------------------------------------------------------------ |
| PC nối Switch dùng dây gì theo quy tắc truyền thống?       | Straight-through.                                                  |
| Switch nối Switch dùng dây gì theo quy tắc truyền thống?   | Crossover.                                                         |
| PC nối PC trực tiếp dùng dây gì theo quy tắc truyền thống? | Crossover.                                                         |
| Máy tính nối cổng Console Router dùng dây gì?              | Console/Rollover.                                                  |
| Cáp mạng Ethernet đầu RJ45 thường có bao nhiêu chân?       | 8 chân.                                                            |
| Cáp quang truyền dữ liệu bằng gì?                          | Ánh sáng.                                                          |
| Dây UTP là gì?                                             | Cáp xoắn đôi không chống nhiễu bằng lớp bọc kim loại.              |
| Dây STP là gì?                                             | Cáp xoắn đôi có lớp chống nhiễu.                                   |
| Dây đồng và cáp quang khác nhau thế nào?                   | Dây đồng truyền tín hiệu điện; cáp quang truyền tín hiệu ánh sáng. |
| DTE và DCE thường gặp trong đâu?                           | Kết nối WAN Serial truyền thống.                                   |

### 3\. Cisco IOS và cấu hình Router

| Câu hỏi                                 | Đáp án ngắn                                                     |
| --------------------------------------- | --------------------------------------------------------------- |
| Cisco IOS là gì?                        | Hệ điều hành mạng của nhiều thiết bị Cisco.                     |
| CLI là gì?                              | Giao diện dòng lệnh dùng để quản trị thiết bị.                  |
| Có thể cấu hình Router bằng cách nào?   | Console, Telnet, SSH hoặc các phương thức quản trị được hỗ trợ. |
| User EXEC có dấu nhắc gì?               | Router>                                                         |
| Privileged EXEC có dấu nhắc gì?         | Router#                                                         |
| Global Configuration có dấu nhắc gì?    | Router(config)#                                                 |
| Interface Configuration có dấu nhắc gì? | Router(config-if)#                                              |
| Lệnh vào chế độ đặc quyền?              | enable                                                          |
| Lệnh vào cấu hình toàn cục?             | configure terminal                                              |
| Lệnh đặt tên Router?                    | hostname R1                                                     |
| Lệnh cấu hình IP cho interface?         | ip address IP subnet-mask                                       |
| Lệnh bật interface?                     | no shutdown                                                     |
| Lệnh tắt interface?                     | shutdown                                                        |
| Lệnh thoát một cấp cấu hình?            | exit                                                            |
| Lệnh thoát về chế độ đặc quyền?         | end                                                             |
| Lệnh xem cấu hình đang chạy?            | show running-config                                             |
| Lệnh xem cấu hình khởi động?            | show startup-config                                             |
| Lệnh lưu cấu hình?                      | copy running-config startup-config                              |
| RAM dùng để làm gì?                     | Lưu cấu hình đang chạy và dữ liệu hoạt động.                    |
| NVRAM dùng để làm gì?                   | Thường lưu startup-config.                                      |
| Flash dùng để làm gì?                   | Thường lưu file Cisco IOS.                                      |
| ROM dùng để làm gì?                     | Chứa chương trình khởi động và các thành phần hệ thống cơ bản.  |
| Lệnh trợ giúp CLI?                      | ?                                                               |
| MOTD Banner là gì?                      | Thông báo hiển thị khi người dùng truy cập thiết bị.            |
| Vì sao phải lưu cấu hình?               | Để thay đổi được giữ lại sau khi khởi động lại.                 |

### 4\. Định tuyến – Routing

| Câu hỏi                              | Đáp án ngắn                                                    |
| ------------------------------------ | -------------------------------------------------------------- |
| Routing là gì?                       | Quá trình tìm và lựa chọn đường đi cho gói tin.                |
| Router dựa vào đâu để chọn đường đi? | Bảng định tuyến (Routing Table).                               |
| Routing Table là gì?                 | Bảng lưu thông tin các mạng đích và đường đi đến chúng.        |
| Static Routing là gì?                | Định tuyến do quản trị viên cấu hình thủ công.                 |
| Dynamic Routing là gì?               | Router tự học và cập nhật đường đi bằng giao thức định tuyến.  |
| Default Routing là gì?               | Tuyến mặc định dùng khi không có tuyến cụ thể phù hợp.         |
| Default Route IPv4 có dạng gì?       | 0.0.0.0 0.0.0.0                                                |
| RIP là gì?                           | Giao thức định tuyến Distance Vector.                          |
| RIPv1 là classful hay classless?     | Classful.                                                      |
| RIPv1 có hỗ trợ VLSM không?          | Không.                                                         |
| Metric mặc định của RIP là gì?       | Hop Count.                                                     |
| RIP tối đa bao nhiêu hop?            | 15 hop; 16 được xem là không thể đến.                          |
| IGRP là gì?                          | Giao thức định tuyến Distance Vector cũ của Cisco.             |
| IGRP có hỗ trợ VLSM không?           | Không.                                                         |
| AD là gì?                            | Administrative Distance, độ tin cậy tương đối của nguồn route. |
| Metric là gì?                        | Giá trị đo chi phí để chọn đường đi trong một giao thức.       |
| OSPF thuộc loại giao thức nào?       | Link State.                                                    |
| EIGRP thuộc nhóm nào?                | Advanced Distance Vector.                                      |
| OSPF sử dụng thuật toán gì?          | Dijkstra (SPF).                                                |
| EIGRP sử dụng thuật toán gì?         | DUAL.                                                          |

### 5\. ACL – Access Control List

| Câu hỏi                                    | Đáp án ngắn                                                       |
| ------------------------------------------ | ----------------------------------------------------------------- |
| ACL là gì?                                 | Danh sách điều kiện cho phép hoặc từ chối lưu lượng mạng.         |
| ACL dùng để làm gì?                        | Lọc dữ liệu và kiểm soát truy cập.                                |
| ACL có mấy loại cơ bản trong nội dung học? | Standard ACL và Extended ACL.                                     |
| Standard ACL lọc dựa trên gì?              | Chủ yếu địa chỉ IP nguồn.                                         |
| Extended ACL lọc dựa trên gì?              | IP nguồn, IP đích, giao thức và port.                             |
| Wildcard Mask là gì?                       | Mặt nạ xác định bit nào cần kiểm tra và bit nào bỏ qua trong ACL. |
| Wildcard của 255.255.255.0 là gì?          | 0.0.0.255                                                         |
| Wildcard của 255.255.255.128 là gì?        | 0.0.0.127                                                         |
| ACL được xét theo thứ tự nào?              | Từ trên xuống.                                                    |
| Implicit Deny là gì?                       | Mặc định từ chối lưu lượng không khớp dòng permit nào.            |
| Permit nghĩa là gì?                        | Cho phép.                                                         |
| Deny nghĩa là gì?                          | Từ chối.                                                          |
| ACL inbound là gì?                         | Lọc gói tin khi gói đi vào interface.                             |
| ACL outbound là gì?                        | Lọc gói tin khi gói đi ra interface.                              |
| Lệnh xem ACL?                              | show access-lists                                                 |
| ACL có thể giới hạn Telnet không?          | Có, có thể dùng access-class trên line VTY.                       |

### 6\. Xử lý sự cố mạng

| Câu hỏi                                      | Đáp án ngắn                                                             |
| -------------------------------------------- | ----------------------------------------------------------------------- |
| Ping dùng để làm gì?                         | Kiểm tra khả năng liên lạc giữa hai thiết bị bằng ICMP.                 |
| Ping sử dụng giao thức nào?                  | ICMP.                                                                   |
| Traceroute dùng để làm gì?                   | Kiểm tra đường đi và các Router trung gian đến đích.                    |
| ARP dùng để làm gì?                          | Tìm địa chỉ MAC tương ứng với địa chỉ IPv4 trong mạng cục bộ.           |
| ARP Table là gì?                             | Bảng lưu ánh xạ địa chỉ IP và MAC.                                      |
| CDP là gì?                                   | Giao thức Cisco Discovery Protocol để phát hiện thiết bị Cisco lân cận. |
| Default Gateway sai gây ra lỗi gì?           | Máy có thể liên lạc trong LAN nhưng không đi được đến mạng khác.        |
| show ip route dùng làm gì?                   | Xem bảng định tuyến.                                                    |
| show interfaces dùng làm gì?                 | Kiểm tra trạng thái và thông tin interface.                             |
| show ip interface brief dùng làm gì?         | Xem nhanh địa chỉ IP và trạng thái interface.                           |
| up/up nghĩa là gì?                           | Interface và line protocol đều hoạt động.                               |
| administratively down nghĩa là gì?           | Interface bị tắt bằng lệnh cấu hình.                                    |
| Lệnh bật cổng Router?                        | no shutdown                                                             |
| ipconfig dùng làm gì?                        | Xem cấu hình IP trên Windows.                                           |
| Nếu ping gateway không được thì kiểm tra gì? | Cáp, cổng, IP, subnet mask, VLAN và gateway.                            |

### 7\. Private IP, Public IP, NAT và PAT

| Câu hỏi                               | Đáp án ngắn                                                  |
| ------------------------------------- | ------------------------------------------------------------ |
| Private IP là gì?                     | Địa chỉ IP dùng trong mạng nội bộ.                           |
| Public IP là gì?                      | Địa chỉ IP có thể định tuyến trên Internet công cộng.        |
| NAT là gì?                            | Network Address Translation – chuyển đổi địa chỉ IP.         |
| NAT dùng để làm gì?                   | Chuyển đổi địa chỉ private và public theo cấu hình.          |
| PAT là gì?                            | Port Address Translation.                                    |
| PAT còn được gọi là gì?               | NAT Overload.                                                |
| PAT phân biệt kết nối bằng gì?        | Số port kết hợp với thông tin địa chỉ IP.                    |
| Static NAT là gì?                     | Ánh xạ cố định một địa chỉ private với một địa chỉ public.   |
| Dynamic NAT là gì?                    | Ánh xạ địa chỉ từ một pool public IP.                        |
| NAT Inside là gì?                     | Interface hướng vào mạng nội bộ.                             |
| NAT Outside là gì?                    | Interface hướng ra mạng bên ngoài.                           |
| PAT có ưu điểm gì?                    | Nhiều thiết bị nội bộ có thể chia sẻ một địa chỉ public IP.  |
| NAT có đồng nghĩa với Firewall không? | Không. NAT chuyển đổi địa chỉ; Firewall kiểm soát lưu lượng. |

Các dải Private IPv4 cần thuộc:

| Dải địa chỉ                   | Subnet |
| ----------------------------- | ------ |
| 10.0.0.0 – 10.255.255.255     | /8     |
| 172.16.0.0 – 172.31.255.255   | /12    |
| 192.168.0.0 – 192.168.255.255 | /16    |

### 8\. Classless Routing và VLSM

| Câu hỏi                                | Đáp án ngắn                                                            |
| -------------------------------------- | ---------------------------------------------------------------------- |
| Classful là gì?                        | Cách phân chia địa chỉ IP theo lớp A, B, C truyền thống.               |
| Classless là gì?                       | Định tuyến không phụ thuộc ranh giới lớp địa chỉ, sử dụng prefix.      |
| CIDR là gì?                            | Classless Inter-Domain Routing.                                        |
| VLSM là gì?                            | Variable-Length Subnet Mask – sử dụng subnet mask có độ dài khác nhau. |
| VLSM dùng để làm gì?                   | Chia mạng theo số lượng host cần thiết để tiết kiệm IP.                |
| Khi chia VLSM nên chia mạng nào trước? | Mạng cần nhiều host nhất.                                              |
| Công thức số host sử dụng được?        | , với subnet IPv4 thông thường.                                        |
| h là gì?                               | Số bit dành cho phần Host.                                             |
| Prefix được tính thế nào?              | đối với IPv4.                                                          |
| /24 có bao nhiêu host dùng được?       | 254.                                                                   |
| /25 có bao nhiêu host dùng được?       | 126.                                                                   |
| /26 có bao nhiêu host dùng được?       | 62.                                                                    |
| /27 có bao nhiêu host dùng được?       | 30.                                                                    |
| /28 có bao nhiêu host dùng được?       | 14.                                                                    |
| /29 có bao nhiêu host dùng được?       | 6.                                                                     |
| /30 có bao nhiêu host dùng được?       | 2.                                                                     |
| RIPv2 có hỗ trợ VLSM không?            | Có.                                                                    |
| RIPv2 khác RIPv1 thế nào?              | RIPv2 hỗ trợ classless và gửi thông tin subnet mask.                   |
| OSPF sử dụng metric gì?                | Cost.                                                                  |
| OSPF có Area 0 là gì?                  | Backbone Area – vùng xương sống.                                       |
| EIGRP có những bảng nào?               | Neighbor Table, Topology Table và Routing Table.                       |

### 9\. Thiết kế LAN

| Câu hỏi                            | Đáp án ngắn                                                                      |
| ---------------------------------- | -------------------------------------------------------------------------------- |
| Thiết kế LAN nhằm mục đích gì?     | Xây dựng mạng đáp ứng yêu cầu hiệu năng, bảo mật, mở rộng và quản lý.            |
| Layer 1 trong thiết kế LAN là gì?  | Thiết kế vật lý: cáp, cổng, tủ mạng, thiết bị.                                   |
| Layer 2 trong thiết kế LAN là gì?  | Thiết kế chuyển mạch, VLAN và liên kết dữ liệu.                                  |
| Layer 3 trong thiết kế LAN là gì?  | Thiết kế địa chỉ IP, subnet và định tuyến.                                       |
| Access Layer là gì?                | Lớp kết nối thiết bị đầu cuối.                                                   |
| Distribution Layer là gì?          | Lớp tập trung kết nối Access và thực hiện chính sách mạng.                       |
| Core Layer là gì?                  | Lớp xương sống chuyển tiếp lưu lượng tốc độ cao.                                 |
| Vì sao cần thiết kế mạng phân cấp? | Dễ quản lý, mở rộng, bảo trì và xử lý sự cố.                                     |
| Khi thiết kế LAN cần quan tâm gì?  | Số lượng người dùng, thiết bị, băng thông, bảo mật, chi phí và khả năng mở rộng. |

### 10\. Switch và VLAN

| Câu hỏi                                   | Đáp án ngắn                                                                      |
| ----------------------------------------- | -------------------------------------------------------------------------------- |
| Switch có chức năng gì?                   | Kết nối thiết bị trong LAN và chuyển tiếp Frame.                                 |
| Switch Layer 2 học địa chỉ nào?           | MAC Address.                                                                     |
| MAC Address Table là gì?                  | Bảng lưu địa chỉ MAC và cổng tương ứng.                                          |
| Switch học MAC bằng cách nào?             | Đọc địa chỉ MAC nguồn của Frame nhận được.                                       |
| Flooding là gì?                           | Gửi Frame ra nhiều cổng trong VLAN khi chưa biết MAC đích hoặc khi là broadcast. |
| Forwarding là gì?                         | Chuyển Frame đến cổng phù hợp.                                                   |
| VLAN là gì?                               | Virtual LAN – mạng LAN ảo.                                                       |
| VLAN có tác dụng gì?                      | Chia một mạng vật lý thành các broadcast domain logic riêng.                     |
| VLAN khác subnet thế nào?                 | VLAN là phân đoạn Layer 2; subnet là phân đoạn địa chỉ IP Layer 3.               |
| Access Port là gì?                        | Cổng switch thường gắn với một VLAN cho thiết bị đầu cuối.                       |
| Trunk Port là gì?                         | Cổng mang lưu lượng của nhiều VLAN.                                              |
| Chuẩn gắn thẻ VLAN phổ biến là gì?        | IEEE 802.1Q.                                                                     |
| Inter-VLAN Routing là gì?                 | Định tuyến giữa các VLAN.                                                        |
| Muốn hai VLAN khác nhau giao tiếp cần gì? | Router hoặc Layer 3 Switch.                                                      |
| Router-on-a-Stick là gì?                  | Dùng một interface vật lý Router với nhiều subinterface để định tuyến giữa VLAN. |
| SVI là gì?                                | Switch Virtual Interface – giao diện VLAN logic trên Switch.                     |
| Port Security là gì?                      | Cơ chế giới hạn hoặc kiểm soát MAC Address trên cổng Switch.                     |
| Sticky MAC là gì?                         | Cơ chế học và ghi nhớ MAC Address tự động trên port security.                    |
| Lệnh xem VLAN?                            | show vlan brief                                                                  |
| Lệnh xem bảng MAC?                        | show mac address-table                                                           |

### 11\. 20 câu hỏi cực ngắn nên học thuộc trước

Đây là phần mình ưu tiên để bạn ôn nhanh trước khi thi:

* Router có chức năng gì? → Định tuyến và kết nối các mạng IP.

* Switch có chức năng gì? → Kết nối thiết bị trong LAN, chuyển Frame theo MAC.

* Hub có chức năng gì? → Phát tín hiệu nhận được ra các cổng.

* Router hoạt động tầng nào? → Tầng 3.

* Switch Layer 2 hoạt động tầng nào? → Tầng 2.

* OSI có mấy tầng? → 7 tầng.

* MAC dài bao nhiêu bit? → 48 bit.

* IPv4 dài bao nhiêu bit? → 32 bit.

* Dây PC – Switch theo quy tắc truyền thống? → Straight-through.

* Dây Switch – Switch theo quy tắc truyền thống? → Crossover.

* Dây cấu hình Router? → Console/Rollover.

* Router dùng địa chỉ nào để định tuyến? → IP đích.

* Switch dựa vào địa chỉ nào để chuyển Frame? → MAC đích.

* ACL dùng để làm gì? → Cho phép hoặc chặn lưu lượng.

* NAT dùng để làm gì? → Chuyển đổi địa chỉ IP.

* PAT dùng để làm gì? → Cho nhiều máy chia sẻ public IP bằng port.

* Ping dùng giao thức gì? → ICMP.

* VLSM là gì? → Chia subnet với độ dài subnet mask khác nhau.

* VLAN dùng để làm gì? → Chia broadcast domain logic.

* Trunk dùng để làm gì? → Mang nhiều VLAN qua một liên kết.

Gợi ý ôn tập: Học thuộc phần 11 trước, sau đó học các phần 2, 3, 4, 5, 7 và 10. Đây là các phần có nhiều câu hỏi định nghĩa, chức năng, phân biệt và lệnh cấu hình cơ bản. Đề cương ghi giữa kỳ tập trung CLO1–CLO6, còn cuối kỳ bao quát CLO1–CLO10.

Nếu muốn, mình có thể tiếp tục làm một bộ 100 câu trắc nghiệm A/B/C/D kèm đáp án theo đúng 10 chương này để bạn luyện thi.
