# 07 - IPv6, WAN, wireless, QoS và cloud

## IPv6

IPv6 có 128 bit, viết hexadecimal theo 8 nhóm. Bỏ số 0 đầu trong mỗi nhóm; dùng `::` đúng một lần để nén chuỗi nhóm 0 dài nhất.

Các loại quan trọng:

- Global unicast: `2000::/3`, định tuyến toàn cầu.
- Link-local: `FE80::/10`, tự có trên interface, không route qua link; dùng cho neighbor discovery/next hop.
- Unique local: `FC00::/7` (thực tế thường `FD00::/8`), nội bộ.
- Multicast: `FF00::/8`. IPv6 không dùng broadcast.
- Loopback `::1`, unspecified `::`.

Subnet IPv6 LAN thường `/64`: 64 bit network, 64 bit interface ID. Interface ID có thể cấu hình tay, EUI-64 hoặc tạo riêng tư/ngẫu nhiên.

```ios
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:db8:10::1/64
 ipv6 address fe80::1 link-local
 no shutdown
ipv6 route 2001:db8:20::/64 2001:db8:12::2
ipv6 route ::/0 2001:db8:12::2
```

SLAAC dùng Router Advertisement để host tự tạo địa chỉ/default route. DHCPv6 stateless có thể cấp thông tin bổ sung; stateful cấp địa chỉ. Neighbor Discovery dùng ICMPv6 thay ARP.

## WAN

WAN kết nối site qua hạ tầng nhà cung cấp. Lựa chọn gồm leased line, Metro Ethernet, MPLS, Internet broadband/cellular kết hợp VPN, và SD-WAN.

- Leased line: dedicated, dự đoán tốt, chi phí cao.
- MPLS: provider chuyển theo label, hỗ trợ VPN/QoS; không tự động đồng nghĩa mã hóa.
- Internet VPN: rẻ và phổ biến, hiệu năng phụ thuộc Internet; IPsec bảo vệ dữ liệu.
- PPPoE đóng PPP qua Ethernet, thường dùng broadband và có overhead/MTU cần chú ý.
- Topology: point-to-point, hub-and-spoke, full/partial mesh; đổi chi phí lấy dự phòng/đường tối ưu.

## Wireless

- AP nối client wireless vào distribution system có dây; infrastructure mode là mô hình thông thường.
- Autonomous AP tự quản lý; controller-based dùng WLC và CAPWAP để tập trung control/config.
- Lightweight AP tạo CAPWAP tunnel tới WLC; traffic có thể central/local switching tùy thiết kế.
- Switch port tới AP có thể access hoặc trunk tùy số SSID/VLAN và kiến trúc.

Radio:

- 2.4 GHz đi xa/xuyên vật tốt hơn nhưng ít kênh, nhiễu nhiều. Kênh không chồng lấn thường 1, 6, 11 (miền quy định có thể khác).
- 5 GHz có nhiều kênh và thường throughput tốt hơn nhưng phạm vi ngắn hơn.
- 6 GHz thuộc Wi-Fi 6E/7 ở thiết bị/quy định hỗ trợ, thêm spectrum sạch.
- Channel width rộng tăng tốc độ tiềm năng nhưng dùng nhiều spectrum và dễ nhiễu/co-channel contention.

Security: ưu tiên WPA2-AES hoặc WPA3; Enterprise dùng 802.1X/RADIUS. Tránh WEP, WPA/TKIP và PSK yếu. SSID không phải ranh giới bảo mật; ánh xạ SSID vào VLAN/policy phù hợp.

## QoS

QoS quản lý congestion, delay, jitter và loss; không tạo thêm bandwidth.

1. Classification nhận diện traffic.
2. Marking ghi giá trị CoS L2 hoặc DSCP L3.
3. Queuing/scheduling ưu tiên và chia bandwidth khi nghẽn.
4. Policing giới hạn, traffic vượt có thể drop/re-mark.
5. Shaping đệm traffic vượt và gửi chậm lại, làm tăng delay nhưng giảm drop.

Trust boundary nên gần nguồn được quản lý; không mù quáng tin marking từ endpoint không tin cậy. Voice nhạy delay/jitter, cần priority queue nhưng phải giới hạn để không bỏ đói traffic khác.

## Cloud và virtualization

- On-prem: tổ chức sở hữu/vận hành; colocation đặt thiết bị tại data center bên thứ ba.
- Virtualization tách workload khỏi phần cứng; hypervisor chạy nhiều VM, vSwitch nối NIC ảo.
- IaaS: thuê compute/storage/network; khách quản lý OS trở lên.
- PaaS: nhà cung cấp quản runtime/platform; khách tập trung ứng dụng/dữ liệu.
- SaaS: dùng ứng dụng hoàn chỉnh.
- Deployment: public, private, hybrid, community (tùy phân loại).

Lợi ích cloud: elasticity, triển khai nhanh, global reach, chuyển CapEx sang OpEx; đánh đổi gồm shared responsibility, lock-in, chi phí biến động, latency, compliance và yêu cầu thiết kế bảo mật.

## Tự kiểm tra

1. Vì sao IPv6 next hop thường hiện link-local?
2. MPLS có tự mã hóa dữ liệu không?
3. Policing khác shaping ở cách xử lý traffic vượt mức nào?
4. WPA3-Enterprise và VLAN/ACL đóng vai trò khác nhau ra sao?

