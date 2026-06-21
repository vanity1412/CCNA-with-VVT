# 03 - Cisco IOS, quản trị thiết bị và xử lý sự cố

## Các mode IOS

| Prompt | Mode | Mục đích |
|---|---|---|
| `Router>` | User EXEC | Kiểm tra cơ bản |
| `Router#` | Privileged EXEC | Show/copy/debug |
| `Router(config)#` | Global config | Cấu hình toàn thiết bị |
| `Router(config-if)#` | Interface config | Cấu hình cổng |
| `Router(config-line)#` | Line config | Console/VTY |

Di chuyển bằng `enable`, `configure terminal`, `interface`, `exit`, `end`. Dùng `?`, Tab và viết tắt không mơ hồ. Trong config mode, dùng `do show ...`.

## Cấu hình khởi đầu

```ios
enable
configure terminal
hostname R1
no ip domain-lookup
enable secret <mat-khau>
service password-encryption
banner motd #Authorized access only#
line console 0
 logging synchronous
 exec-timeout 10 0
 password <mat-khau>
 login
exit
interface g0/0
 description LAN
 ip address 192.168.10.1 255.255.255.0
 no shutdown
end
copy running-config startup-config
```

`running-config` ở RAM và đang có hiệu lực; `startup-config` ở NVRAM, được nạp khi boot. Quên `copy run start` thì reload sẽ mất thay đổi.

## Boot và image/config

Trình tự khái quát: POST → bootstrap từ ROM → tìm/nạp IOS → nạp startup-config. Kiểm tra bằng `show version`, `show flash:`, `show startup-config`. Trước khi nâng IOS phải kiểm tra model, RAM/flash, checksum và boot variable.

Factory reset thường xóa startup-config rồi reload; switch có thể cần xóa VLAN database tùy nền tảng. Password recovery liên quan boot/config-register và cần quyền truy cập hợp lệ.

## CDP, LLDP và SSH

- CDP là Cisco proprietary; LLDP là chuẩn mở.
- `show cdp neighbors detail` / `show lldp neighbors detail` cho biết thiết bị và cổng hai đầu.
- Không bật discovery không cần thiết trên cổng hướng ra ngoài.

SSH an toàn hơn Telnet:

```ios
hostname R1
ip domain-name lab.local
username admin privilege 15 secret <mat-khau>
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 exec-timeout 10 0
```

AAA = Authentication (ai), Authorization (được làm gì), Accounting (đã làm gì); có thể dùng local, RADIUS hoặc TACACS+.

## Syslog và SNMP

- Syslog gửi sự kiện; severity 0 Emergency đến 7 Debugging, số nhỏ nghiêm trọng hơn.
- `terminal monitor` hiện log trên VTY; `logging synchronous` tránh log cắt ngang console.
- SNMP manager trao đổi với agent qua MIB/OID; trap là thông báo chủ động.
- SNMPv3 có authentication/privacy, an toàn hơn community string v2c.

## Phương pháp troubleshooting

Xác định vấn đề → lập giả thuyết → kiểm tra → lập kế hoạch/sửa → xác minh → ghi lại.

Thứ tự thực dụng:

1. Scope: một host, một VLAN, một site hay tất cả?
2. L1: nguồn, cáp, LED, status/protocol, errors.
3. L2: VLAN access/trunk, STP, MAC table, EtherChannel.
4. L3: IP/mask/gateway, ARP, route, longest prefix.
5. Policy/service: ACL, NAT, DHCP, DNS, port ứng dụng.
6. So sánh với cổng/thiết bị tốt; chỉ đổi một biến mỗi lần.

```ios
show ip interface brief
show interfaces
show running-config
show cdp neighbors detail
show mac address-table
show arp
show ip route
ping <ip>
traceroute <ip>
```

`up/up` thường tốt; `administratively down/down` cần `no shutdown`; `up/down` gợi ý L2/keepalive/đầu xa; nhiều CRC gợi ý vật lý hoặc duplex.

## Nhớ nhanh

Đừng sửa ngay khi thấy triệu chứng. Trước hết chứng minh lớp nào hỏng. Mỗi thay đổi cần trạng thái trước, thay đổi cụ thể, lệnh xác minh và đường quay lại.

