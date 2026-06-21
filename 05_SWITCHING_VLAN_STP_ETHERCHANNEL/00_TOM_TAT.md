# 04 - Switching, VLAN, STP và EtherChannel

## VLAN và campus

VLAN tạo broadcast domain logic. Access layer nối end host; distribution tổng hợp/policy; core ưu tiên tốc độ và dự phòng. Mạng nhỏ có thể collapsed core/distribution; data center thường gặp spine-leaf.

```ios
vlan 10
 name USERS
interface f0/1
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable

interface g0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
```

- Access mang một data VLAN; trunk 802.1Q mang nhiều VLAN bằng tag.
- Native VLAN thường đi untagged; native/allowed VLAN phải nhất quán hai đầu.
- Nên cấu hình mode tĩnh; DTP có thể tạo trunk ngoài ý muốn.
- VTP phân phối VLAN database nhưng sai domain/version/mode/revision có thể gây sự cố lớn.

## Inter-VLAN routing

Ba cách: mỗi VLAN một physical router interface; router-on-a-stick; hoặc SVI trên L3 switch.

```ios
interface g0/0.10
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1q 20
 ip address 192.168.20.1 255.255.255.0
```

Với L3 switch: tạo `interface vlan 10`, gán IP và bật `ip routing`. SVI thường chỉ up/up khi VLAN tồn tại và có cổng L2 hoạt động trong VLAN.

## STP

Frame L2 không có TTL. Loop gây broadcast storm, MAC instability và duplicate frame. STP block đường dư nhưng giữ dự phòng.

1. Root bridge có Bridge ID thấp nhất: priority trước, MAC sau.
2. Mỗi non-root chọn một root port có path cost tốt nhất.
3. Mỗi segment chọn designated port quảng bá đường tốt nhất tới root.
4. Cổng dư thành alternate/blocking.

Tie-break: root ID → root path cost → sender bridge ID → sender port ID.

```ios
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root primary
spanning-tree vlan 10 root secondary
```

- PortFast: edge port vào forwarding nhanh.
- BPDU Guard: err-disable edge port nhận BPDU.
- Root Guard: chặn cổng nhận superior BPDU trở thành đường tới root.
- Loop Guard: chống non-designated port chuyển forwarding khi mất BPDU.
- BPDU Filter có thể làm mất bảo vệ STP; dùng cực kỳ thận trọng.

## EtherChannel

Gộp link vật lý thành logical port-channel; STP xem như một link. Member phải khớp speed, duplex, access/trunk, VLAN/native/allowed.

- LACP: active/passive; ít nhất một đầu active.
- PAgP: desirable/auto; ít nhất một đầu desirable.
- `on`: tĩnh, không thương lượng.

```ios
interface range g0/1-2
 switchport mode trunk
 channel-group 1 mode active
exit
interface port-channel 1
 switchport mode trunk
```

Layer 3 EtherChannel dùng `no switchport` và đặt IP trên port-channel.

## Switch security

- Port security giới hạn/học MAC; violation protect/restrict/shutdown; sticky lưu MAC học được.
- DHCP Snooping chỉ tin DHCP server message trên trusted port và tạo binding table.
- DAI kiểm tra ARP dựa vào DHCP snooping bindings.
- 802.1X gồm supplicant, authenticator và authentication server.

## Xác minh

```ios
show vlan brief
show interfaces trunk
show interfaces switchport
show mac address-table
show spanning-tree
show etherchannel summary
show port-security interface f0/1
show ip dhcp snooping
show ip arp inspection
```

Checklist “hai PC không ping”: IP/mask → access VLAN → VLAN tồn tại → trunk allowed/native → STP → gateway/SVI/subinterface → route về → ACL.

