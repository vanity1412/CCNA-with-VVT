# 05 - Routing, OSPF và HSRP

## Router chọn đường thế nào?

Routing table chứa connected, local, static và dynamic routes. Quyết định theo thứ tự:

1. Longest prefix match: route cụ thể nhất thắng.
2. Nếu cùng prefix từ nguồn khác nhau: Administrative Distance thấp hơn thắng.
3. Nếu cùng protocol/prefix: metric tốt hơn thắng.
4. Nếu bằng nhau và được hỗ trợ: ECMP cài nhiều next hop.

AD thường gặp: connected 0, static 1, eBGP 20, EIGRP 90, OSPF 110, RIP 120. AD chỉ so giữa các nguồn route trên cùng router, không truyền đi như metric.

## Static route

```ios
ip route 192.168.20.0 255.255.255.0 10.0.0.2
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip route 192.168.20.0 255.255.255.0 10.0.1.2 10
```

Dòng cuối là floating static route vì AD 10 cao hơn route chính. Next hop phải recursively reachable. Luôn có route chiều về; ping một chiều không đủ.

## Dynamic routing

- Distance vector quảng bá góc nhìn về route cho neighbor; link state quảng bá trạng thái liên kết để mọi router xây LSDB.
- IGP dùng trong một autonomous system; EGP/BGP giữa các AS.
- RIP metric hop count, tối đa 15 hop; phù hợp học/lab hơn mạng lớn.
- EIGRP dùng composite metric chủ yếu bandwidth và delay, hội tụ nhanh; có neighbor và topology table.
- Passive interface vẫn quảng bá connected network nhưng không gửi hello/formed neighbor trên cổng đó.
- Loopback ổn định, hữu ích làm router ID và endpoint quản trị.

## OSPF: bức tranh lớn

OSPF là link-state, chuẩn mở, dùng SPF/Dijkstra. Chu trình: discover neighbor → adjacency → đồng bộ LSDB → tính SPF → cài route → phản ứng thay đổi.

Packet types: Hello, DBD, LSR, LSU, LSAck. Neighbor state thường đi Down, Init, 2-Way, ExStart, Exchange, Loading, Full. Trên broadcast multiaccess, DROther có thể dừng 2-Way với nhau nhưng Full với DR/BDR; đó không nhất thiết là lỗi.

## Cấu hình OSPF

```ios
router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.255 area 0
 passive-interface default
 no passive-interface g0/0
```

Process ID chỉ có ý nghĩa local, không cần trùng neighbor. Wildcard là phần đảo của subnet mask. Có thể cấu hình trực tiếp trên interface:

```ios
interface g0/0
 ip ospf 1 area 0
```

## Area, cost, DR/BDR

- Backbone là area 0; các area khác nên kết nối logic với area 0.
- OSPF cost mặc định dựa trên reference bandwidth / interface bandwidth. Nên chỉnh reference bandwidth nhất quán nếu mạng có link nhanh.
- Có thể chỉnh `ip ospf cost` hoặc bandwidth dùng cho metric; `clock rate` là tốc độ phát clock trên DCE serial, không đồng nghĩa với bandwidth metric.
- DR/BDR giảm adjacency/flooding trên broadcast network. Bầu theo OSPF interface priority, rồi router ID. Priority 0 không làm DR/BDR.
- Bầu chọn không preempt mặc định; router tốt hơn xuất hiện sau không tự giành DR.

## Neighbor không lên: kiểm tra

Hai đầu thường phải khớp area, subnet, hello/dead timers, authentication, network type và MTU phù hợp; router ID phải unique. Interface không được passive và ACL không được chặn OSPF protocol 89.

```ios
show ip ospf neighbor
show ip ospf interface brief
show ip ospf interface g0/0
show ip protocols
show ip route ospf
show ip ospf database
```

## Default route trong OSPF

Router biên cần có default route trong routing table, sau đó `default-information originate`. Tùy chọn `always` quảng bá ngay cả khi default route không tồn tại, nên dùng có chủ đích.

## HSRP

FHRP cung cấp virtual default gateway. HSRP có active/standby, virtual IP và virtual MAC.

```ios
interface g0/1
 ip address 10.10.10.2 255.255.255.0
 standby 1 ip 10.10.10.1
 standby 1 priority 110
 standby 1 preempt
 standby 1 track g0/0 20
```

Priority cao hơn thắng; mặc định 100. `preempt` cho router ưu tiên cao giành lại active khi phục hồi. Tracking hạ priority khi uplink lỗi để tránh router vẫn active nhưng mất đường ra.

## Thiết kế STP + HSRP

Nên căn STP root và HSRP active cùng distribution switch cho một VLAN để traffic không đi vòng qua inter-switch link. Có thể chia tải: switch A active/root VLAN 10, switch B active/root VLAN 20.

## Tự kiểm tra

1. Vì sao `/24` thắng default route dù AD cao hơn?
2. OSPF process ID có phải khớp neighbor không?
3. Neighbor DROther ở 2-Way có luôn là lỗi không?
4. HSRP preempt và tracking giải quyết hai vấn đề nào?

