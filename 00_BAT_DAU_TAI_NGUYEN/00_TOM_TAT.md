# Bắt đầu và lộ trình học

## Chuẩn bị

- Cài Cisco Packet Tracer và mở thử một tệp `.pkt`.
- Cài Anki, import gói `.apkg` trong `Anki Flashcards` nếu muốn ôn cách quãng.
- Tạo một “sổ lỗi”: mỗi lab sai, ghi hiện tượng, nguyên nhân, lệnh phát hiện và cách sửa.

## Chu trình cho mỗi buổi 90 phút

1. 10 phút: trả lời flashcard/câu hỏi cũ, không nhìn tài liệu.
2. 30 phút: học một khối lý thuyết trong bộ tổng hợp.
3. 40 phút: làm lab hoặc tự dựng topology nhỏ.
4. 10 phút: ghi 3 điều đã hiểu, 1 điều còn nhầm và các lệnh `show` đã dùng.

## Lộ trình 6 tuần

| Tuần | Trọng tâm | Kết quả cần đạt |
|---|---|---|
| 1 | OSI/TCP-IP, Ethernet, ARP, DNS, IOS | Giải thích được gói tin đi từ PC A tới PC B; cấu hình cơ bản router/switch |
| 2 | IPv4 và subnetting | Tính subnet /24 đến /30 và VLSM không cần đáp án |
| 3 | VLAN, trunk, inter-VLAN, STP | Dựng LAN nhiều VLAN, xác định root/port role và sửa lỗi trunk |
| 4 | Static route, OSPF, HSRP, EtherChannel | Kết nối nhiều mạng, tạo dự phòng và kiểm tra hội tụ |
| 5 | DHCP, ACL, NAT, IPv6, security | Cấp IP, lọc lưu lượng, PAT ra Internet, cấu hình SSH/port security |
| 6 | WAN, wireless, QoS, cloud, automation/AI | Nắm đúng khái niệm CCNA, làm lại toàn bộ lab yếu và thi thử |

## Mốc tự đánh giá

- Nhìn IP/prefix và nói được network/broadcast/host range.
- Nhìn topology và dự đoán ARP table, MAC table, routing table.
- Cấu hình VLAN + router-on-a-stick + DHCP mà không chép lệnh.
- Cấu hình single-area OSPF, default route và kiểm tra neighbor.
- Xử lý một lab “máy không ping được” bằng quy trình, không sửa mò.

## Những phần nên ưu tiên

Subnetting, VLAN/trunk, STP, EtherChannel, routing table, OSPF, ACL, NAT, DHCP, IPv6 và wireless là các khối có nhiều quan hệ chéo. Automation/AI nên học sau khi phần mạng lõi đã chắc; nếu học quá sớm, từ khóa sẽ trôi như nước qua switch chưa học MAC.

