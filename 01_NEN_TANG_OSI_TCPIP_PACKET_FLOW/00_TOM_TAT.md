# 01 - Nền tảng: OSI, TCP/IP và vòng đời gói tin

## OSI và encapsulation

Mỗi lớp thêm thông tin điều khiển khi gửi và bỏ nó khi nhận.

| OSI | PDU | Việc chính | Định danh/thiết bị |
|---|---|---|---|
| 7-5 Application/Presentation/Session | Data | Dịch vụ ứng dụng, dữ liệu, phiên | HTTP, DNS, TLS |
| 4 Transport | Segment/Datagram | Chia dữ liệu, tin cậy, multiplex | TCP/UDP, port |
| 3 Network | Packet | Địa chỉ logic, chọn đường | IPv4/IPv6, router |
| 2 Data Link | Frame | Chuyển trong cùng LAN | Ethernet, MAC, switch |
| 1 Physical | Bits | Tín hiệu trên cáp/sóng | Cáp đồng/quang, radio |

TCP/IP thường gộp thành Application, Transport, Internet và Network Access.

## TCP và UDP

- TCP hướng kết nối, dùng sequence/acknowledgment, retransmission và flow control; phù hợp khi cần đúng và đủ.
- UDP không bắt tay, overhead thấp; phù hợp thời gian thực hoặc ứng dụng tự xử lý độ tin cậy.
- TCP three-way handshake: SYN → SYN/ACK → ACK.
- Port nguồn nhận diện phiên phía client; port đích nhận diện dịch vụ.

Port nên nhớ: FTP 20/21, SSH 22, Telnet 23, SMTP 25, DNS 53 TCP/UDP, DHCP 67/68 UDP, HTTP 80, POP3 110, IMAP 143, SNMP 161/162 UDP, HTTPS 443.

## Ethernet và switch

- Ethernet frame có destination MAC, source MAC, type/length, payload và FCS.
- Switch học `source MAC → cổng vào` trong MAC address table.
- Destination MAC đã biết: forward đúng cổng. Chưa biết: flood trong cùng VLAN. Broadcast cũng flood trong VLAN.
- Hub lặp bit ra mọi cổng và tạo một collision domain. Mỗi cổng switch là một collision domain riêng.
- Router chia broadcast domain; switch L2 chỉ chia khi dùng VLAN.

## ARP và DNS

DNS đổi tên thành IP. ARP đổi IPv4 của next hop trong cùng broadcast domain thành MAC.

- Đích cùng subnet: host ARP trực tiếp MAC đích.
- Đích khác subnet: host ARP MAC default gateway, không ARP host xa.
- Qua router, IP nguồn/đích thường giữ nguyên (trừ NAT), nhưng MAC được viết lại từng hop.
- Router giảm TTL; TTL về 0 thì loại gói và thường gửi ICMP Time Exceeded.

## Vòng đời gói tin mẫu

PC A truy cập server ở mạng khác:

1. Hỏi DNS để lấy IP server.
2. Dùng mask nhận ra server ở xa.
3. Tìm MAC gateway bằng ARP.
4. Tạo segment TCP/UDP, packet IP, frame Ethernet hướng tới MAC gateway.
5. Switch học MAC nguồn và forward theo MAC đích.
6. Router bỏ frame L2, tra route bằng destination IP, giảm TTL, đóng frame mới cho next hop.
7. Router cuối ARP MAC server và giao frame.
8. Server de-encapsulate; chiều trả lời tự tra đường riêng.

## Unicast, broadcast, multicast

- Unicast: một nguồn tới một đích.
- Broadcast IPv4: một nguồn tới mọi host trong subnet.
- Multicast: một nguồn tới nhóm đã tham gia; IPv4 Class D `224.0.0.0/4`.

## Cáp và vật lý

- Cáp đồng dùng tín hiệu điện; quang dùng ánh sáng, đi xa và chống nhiễu điện từ tốt hơn.
- Auto-MDIX giảm nhu cầu phân biệt straight-through/crossover trên thiết bị hiện đại.
- Duplex mismatch gây lỗi/hiệu năng kém; kiểm tra speed, duplex, counters và hai đầu link.

## Nhớ nhanh

Switch quyết định bằng MAC trong một VLAN. Router quyết định bằng IP giữa các mạng. ARP chỉ tìm next hop ở LAN hiện tại. DNS trả lời “IP nào?”, routing trả lời “đi đường nào?”, Ethernet trả lời “giao cho NIC nào ở hop này?”.

## Tự kiểm tra

1. Khi PC gửi tới Internet, destination MAC đầu tiên là của ai?
2. MAC có giữ nguyên qua router không? IP thì sao?
3. Switch làm gì với unknown unicast?
4. Vì sao DNS đúng nhưng vẫn không ping được host xa?

