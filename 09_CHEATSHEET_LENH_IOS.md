# 09 - Cheatsheet lệnh Cisco IOS

Các lệnh dưới đây là mẫu cú pháp. Thay interface, IP, VLAN, wildcard và area theo topology.

## Điều hướng và lưu cấu hình

```ios
enable
configure terminal
interface g0/0
exit
end
do show ip interface brief
copy running-config startup-config
show running-config | section router ospf
show running-config | include hostname
```

## Interface và kiểm tra kết nối

```ios
interface g0/0
 description TO-LAN
 ip address 192.168.10.1 255.255.255.0
 no shutdown
show ip interface brief
show interfaces g0/0
show arp
ping 192.168.10.10
traceroute 8.8.8.8
```

## VLAN, trunk và inter-VLAN

```ios
vlan 10
 name USERS
interface f0/1
 switchport mode access
 switchport access vlan 10
interface g0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
show vlan brief
show interfaces trunk
show interfaces f0/1 switchport
```

Router-on-a-stick:

```ios
interface g0/0.10
 encapsulation dot1q 10
 ip address 192.168.10.1 255.255.255.0
```

L3 switch:

```ios
ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
```

## STP và EtherChannel

```ios
spanning-tree mode rapid-pvst
spanning-tree vlan 10 root primary
interface f0/1
 spanning-tree portfast
 spanning-tree bpduguard enable
show spanning-tree vlan 10

interface range g0/1-2
 channel-group 1 mode active
interface port-channel 1
 switchport mode trunk
show etherchannel summary
show interfaces port-channel 1
```

## Static route và OSPF

```ios
ip route 10.20.0.0 255.255.0.0 192.0.2.2
ip route 0.0.0.0 0.0.0.0 192.0.2.1
show ip route
show ip route 10.20.30.40

router ospf 1
 router-id 1.1.1.1
 network 10.0.0.0 0.0.0.255 area 0
 passive-interface default
 no passive-interface g0/0
 default-information originate
show ip ospf neighbor
show ip ospf interface brief
show ip protocols
show ip route ospf
```

## HSRP

```ios
interface g0/1
 standby 10 ip 192.168.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track g0/0 20
show standby brief
```

## DHCP

```ios
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool USERS
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
show ip dhcp binding
show ip dhcp pool
```

Relay: `ip helper-address <server-ip>` trên interface gateway của client.

## ACL

```ios
ip access-list extended WEB
 10 permit tcp 192.168.10.0 0.0.0.255 host 10.10.10.10 eq 443
 20 deny ip any any log
interface g0/0
 ip access-group WEB in
show access-lists
show ip interface g0/0
```

## NAT/PAT

```ios
access-list 1 permit 192.168.10.0 0.0.0.255
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
ip nat inside source list 1 interface g0/1 overload
show ip nat translations
show ip nat statistics
```

## IPv6

```ios
ipv6 unicast-routing
interface g0/0
 ipv6 address 2001:db8:10::1/64
 ipv6 address fe80::1 link-local
 no shutdown
ipv6 route ::/0 2001:db8:12::2
show ipv6 interface brief
show ipv6 neighbors
show ipv6 route
```

## SSH và hardening

```ios
hostname R1
ip domain-name lab.local
username admin privilege 15 secret <mat-khau>
enable secret <mat-khau>
crypto key generate rsa modulus 2048
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
service password-encryption
show ip ssh
show users
```

## Port security và L2 security

```ios
interface f0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security mac-address sticky
 switchport port-security violation restrict
show port-security interface f0/1

ip dhcp snooping
ip dhcp snooping vlan 10
interface g0/1
 ip dhcp snooping trust
ip arp inspection vlan 10
show ip dhcp snooping binding
show ip arp inspection
```

## Quy tắc vàng

Mỗi cấu hình phải trả lời được ba câu: cấu hình ở mode/interface nào, traffic chiều nào chịu tác động, và lệnh `show` nào chứng minh nó hoạt động.

