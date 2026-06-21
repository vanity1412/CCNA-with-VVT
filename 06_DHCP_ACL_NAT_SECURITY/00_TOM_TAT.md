# 06 - DHCP, ACL, NAT và bảo mật

## DHCP

DORA: Discover (broadcast) → Offer → Request → Acknowledge. Client chưa có IP dùng UDP 68; server UDP 67.

Cisco router làm DHCP server:

```ios
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool USERS
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
 domain-name lab.local
```

DHCP server ở subnet khác cần relay trên gateway client:

```ios
interface g0/1
 ip helper-address 10.10.10.10
```

`ip helper-address` chuyển một số UDP broadcast thành unicast, gồm DHCP. Kiểm tra pool, excluded range, SVI/gateway, relay, route hai chiều và ACL.

## ACL: tư duy trước cú pháp

ACL xử lý từ trên xuống, first match wins, cuối có implicit deny. Một ACL mỗi protocol, mỗi hướng, mỗi interface. Standard ACL chỉ xét source IPv4; extended xét source, destination, protocol và port.

Wildcard: 0 = phải khớp, 1 = bỏ qua. `host 10.1.1.1` tương đương wildcard `0.0.0.0`; `any` tương đương `0.0.0.0 255.255.255.255`.

```ios
access-list 10 permit 192.168.10.0 0.0.0.255
interface g0/0
 ip access-group 10 in

ip access-list extended WEB_ONLY
 permit tcp 192.168.10.0 0.0.0.255 host 10.20.20.10 eq 443
 deny ip 192.168.10.0 0.0.0.255 any log
 permit ip any any
interface g0/1
 ip access-group WEB_ONLY out
```

Quy tắc thiết kế cổ điển: standard đặt gần destination; extended gần source. Nhưng chọn vị trí còn phụ thuộc vận hành và traffic chiều nào đi qua interface.

## NAT và PAT

Thuật ngữ:

- Inside local: IP private của inside host.
- Inside global: IP public đại diện inside host ra ngoài.
- Outside global: IP thật/được nhìn thấy của outside host.
- Outside local: cách inside nhìn outside; thường bằng outside global.

Static NAT ánh xạ 1:1; dynamic NAT lấy từ pool; PAT overload cho nhiều inside hosts dùng chung public IP bằng port.

PAT qua interface:

```ios
access-list 1 permit 192.168.10.0 0.0.0.255
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
ip nat inside source list 1 interface g0/1 overload
```

```ios
show ip nat translations
show ip nat statistics
clear ip nat translation *
```

NAT cần đúng inside/outside, ACL chọn đúng nguồn, route ra/về và traffic thực sự phát sinh.

## Threats và defense

Các nhóm tấn công: reconnaissance, spoofing, MITM, password attack, malware, phishing/social engineering, DoS/DDoS. Defense-in-depth kết hợp hardening, segmentation, least privilege, firewall/IPS, endpoint protection, AAA, logging, backup và đào tạo người dùng.

- Packet filter/ACL thường stateless; stateful firewall theo dõi phiên.
- IDS phát hiện/cảnh báo; IPS đứng inline và có thể chặn.
- Mã hóa đối xứng nhanh nhưng chia sẻ khóa khó; bất đối xứng giải quyết nhận dạng/trao đổi khóa nhưng chậm hơn; hash kiểm tra integrity.
- TLS dùng certificate/PKI để xác thực và thiết lập kênh mã hóa.
- Site-to-site VPN nối mạng; remote-access VPN nối user vào mạng.

## Hardening thiết bị Cisco

- Dùng `enable secret`, local user secret, SSH v2; tắt Telnet/HTTP/service không dùng.
- Giới hạn VTY bằng ACL quản trị; timeout phiên; banner cảnh báo.
- Dùng AAA tập trung khi phù hợp; phân quyền tối thiểu.
- Đồng bộ thời gian NTP, gửi syslog/SNMPv3, sao lưu config.
- Cổng switch không dùng: shutdown, đặt vào unused VLAN; cấu hình trunk tĩnh và native VLAN không dùng.
- PortFast chỉ cho edge, kèm BPDU Guard; dùng DHCP Snooping/DAI/port security.

`service password-encryption` chỉ che password kiểu cũ khỏi nhìn lướt, không thay cho secret mạnh.

## Tự kiểm tra

1. ACL có ba dòng permit nhưng vẫn chặn traffic nào không match vì sao?
2. PAT phân biệt các phiên dùng chung một public IP bằng gì?
3. DHCP relay đặt ở đâu?
4. IDS khác IPS ở vị trí/hành động nào?

