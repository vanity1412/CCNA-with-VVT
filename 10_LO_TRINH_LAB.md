# 10 - Lộ trình lab Packet Tracer

## Cách làm mỗi lab

1. Mở PDF `Lab Exercise` và `.pkt`; không mở Answer Key.
2. Chụp/ghi trạng thái đầu bằng các lệnh `show` phù hợp.
3. Lập bảng addressing/VLAN/route trước khi gõ.
4. Cấu hình theo từng khối nhỏ, kiểm tra ngay sau mỗi khối.
5. Test cả chiều đi và về; shutdown một link nếu bài có redundancy.
6. Lưu `.pkt` thành bản riêng. Chỉ sau đó so với Answer Key/config mẫu.

## Thứ tự đề nghị

| Bậc | Thư mục lab gốc | Kỹ năng chính | Xác minh tối thiểu |
|---:|---|---|---|
| 1 | `04 The IOS Operating System Lab Exercises` | Mode IOS, help, config management | `show run`, `show start` |
| 2 | `11 Cisco Device Functions Lab Exercises` | Router/switch, interface, MAC | `show ip int brief`, `show mac address-table` |
| 3 | `12 The Life of a Packet Lab Exercises` | DNS, ARP, encapsulation | `show arp`, ping/traceroute |
| 4 | `13 The Cisco Troubleshooting Methodology Lab Exercises` | Quy trình chẩn đoán | Ghi symptom/cause/fix |
| 5 | `14 Cisco Router and Switch Basics Lab Exercises` | Basic config, duplex, CDP/LLDP | `show interfaces`, neighbors |
| 6 | `15 Cisco Device Management Lab Exercises v2` | Boot, backup, image/config | `show version`, `show flash:` |
| 7 | `16 Routing Fundamentals Lab Exercises` | Connected/static/default route | `show ip route`, traceroute |
| 8 | `17 Dynamic Routing Protocols Lab Exercises` | Neighbor/route dynamics | `show ip protocols`, route |
| 9 | `18 Connectivity Troubleshooting Lab Exercises` | L1-L3 troubleshooting | ping từng hop |
| 10 | `19 IGP Fundamentals Configuration Lab Exercises` | RIP/EIGRP concepts/config | neighbor/topology/route |
| 11 | `20 OSPF Configuration Lab Exercises` | Single/multi-area, adjacency, DR/BDR | `show ip ospf neighbor` |
| 12 | `22 VLAN and Inter-VLAN Routing Configuration Lab Exercises` | VLAN/trunk/router-on-a-stick | VLAN, trunk, ping chéo VLAN |
| 13 | `23 DHCP Configuration Lab Exercises` | Pool, relay, client | binding/pool/client lease |
| 14 | `24 HSRP Configuration Lab Exercises` | Gateway redundancy | `show standby brief`, failover |
| 15 | `25-1 STP Troubleshooting Lab Exercises` | Tìm lỗi STP | root/role/state |
| 16 | `25-2 STP Configuration Lab Exercises v1.1` | Root, PortFast, guards | `show spanning-tree` |
| 17 | `26 EtherChannel Configuration Lab Exercises` | LACP/PAgP, L2/L3 bundle | `show etherchannel summary` |
| 18 | `27 Port Security Configuration Lab Exercises v2` | Sticky/violation | port-security/status |
| 19 | `28 ACL Configuration Lab Exercises` | Standard/extended ACL | hit counter + test permit/deny |
| 20 | `29 NAT Configuration Lab Exercises` | Static/dynamic/PAT | translations/statistics |
| 21 | `30 IPv6 Configuration Lab Exercises v2` | Address, SLAAC/static route | neighbor/route/ping IPv6 |
| 22 | `33 Cisco Device Security Configuration Lab Exercises` | SSH, AAA/hardening | SSH login + running config |
| 23 | `34 Network Device Management Lab Exercises` | Syslog/SNMP | log/trap/manager reachability |
| 24 | `37 Wireless Fundamentals Lab Exercises v3` | AP/WLC/SSID/security | client association + DHCP/ping |

Tất cả thư mục nằm dưới `../Lab Guide - External/` so với thư mục tổng hợp này.

## Lab tổng hợp tự dựng

Dựng 2 switch access, 2 multilayer/distribution switch, 2 router và 4 PC:

- VLAN 10/20 cho user, VLAN 99 management.
- Trunk + LACP EtherChannel giữa switch.
- Rapid PVST, chia root theo VLAN.
- Inter-VLAN routing, HSRP gateway.
- OSPF từ distribution ra router biên.
- DHCP cho VLAN 10/20, PAT ra mạng giả lập Internet.
- ACL chỉ cho VLAN 10 HTTPS tới server, chặn VLAN 20.
- SSH quản trị, port security ở access port.

Tiêu chí hoàn thành: rút một uplink mà kết nối phục hồi; client nhận đúng DHCP; Internet qua PAT; policy ACL đúng; mọi thiết bị quản trị qua SSH; giải thích được bảng MAC/ARP/route/NAT tại từng bước.

## Cách chấm bản thân

- 0: chỉ làm được khi chép Answer Key.
- 1: làm được nhưng không giải thích lệnh.
- 2: làm và xác minh được.
- 3: cố ý tạo lỗi, phát hiện và sửa được bằng bằng chứng.

Chỉ coi chủ đề “đã học” khi đạt ít nhất mức 2; mức 3 mới là lúc kiến thức bắt đầu có răng.

