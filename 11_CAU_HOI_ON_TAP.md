# 11 - Câu hỏi active recall

Che phần đáp án. Trả lời thành tiếng, tối đa 30 giây/câu; với câu cấu hình, hãy viết lệnh ra giấy.

## Nền tảng và IP

1. Switch học bảng MAC từ địa chỉ nguồn hay đích?
2. Host gửi tới mạng xa sẽ ARP địa chỉ IP của ai?
3. Thành phần nào thay đổi qua mỗi router: MAC, IP, port?
4. TCP three-way handshake gồm gì?
5. DNS và ARP giải quyết hai bài toán khác nhau thế nào?
6. `192.168.10.130/26` có network và broadcast nào?
7. `/27` có bao nhiêu địa chỉ và host dùng được?
8. Vì sao VLSM nên cấp subnet lớn trước?
9. Ba private IPv4 ranges là gì?
10. Longest prefix match nghĩa là gì?

## Switching

11. Access port và trunk khác nhau ở đâu?
12. Native VLAN mismatch có thể gây vấn đề gì?
13. Vì sao loop L2 nguy hiểm hơn loop IP về TTL?
14. STP chọn root bridge bằng tiêu chí nào?
15. Root port và designated port khác nhau thế nào?
16. PortFast nên đặt ở đâu? BPDU Guard làm gì?
17. LACP active/passive có hình thành nếu cả hai passive không?
18. Ba điều cần khớp giữa các EtherChannel member là gì?
19. SVI VLAN 10 vì sao có thể administratively up nhưng line protocol down?
20. DHCP Snooping binding giúp DAI như thế nào?

## Routing và dịch vụ

21. Khi nào AD được so sánh? Khi nào metric được so sánh?
22. Floating static route là gì?
23. OSPF process ID hai neighbor có cần giống nhau không?
24. Các điều thường phải khớp để OSPF neighbor lên Full?
25. DROther thấy nhau ở 2-Way có luôn là lỗi không?
26. OSPF cost và interface bandwidth liên quan thế nào?
27. HSRP preempt làm gì? Tracking làm gì?
28. DORA viết tắt bốn bước DHCP nào?
29. `ip helper-address` đặt ở interface nào?
30. ACL xử lý nhiều ACE theo quy tắc nào?
31. Standard ACL và extended ACL khác nhau thế nào?
32. PAT cho nhiều host dùng chung public IP bằng cách nào?

## IPv6, security và automation

33. IPv6 có broadcast không? Dùng gì thay thế trong nhiều chức năng?
34. Link-local IPv6 có được router forward qua link khác không?
35. Policing và shaping xử lý traffic vượt ngưỡng khác nhau thế nào?
36. IDS khác IPS thế nào?
37. AAA là ba chữ gì?
38. YANG, NETCONF và RESTCONF giữ vai trò gì?
39. Northbound và southbound API nối những thành phần nào?
40. RAG thêm bước gì vào LLM workflow, và còn rủi ro gì?

<details>
<summary>Đáp án ngắn</summary>

1. Source MAC của frame đi vào.
2. IP của default gateway/next hop trong LAN.
3. MAC thay mỗi hop; IP và port thường giữ nguyên nếu không NAT.
4. SYN, SYN/ACK, ACK.
5. DNS tên → IP; ARP IPv4 next hop → MAC.
6. Network `192.168.10.128`, broadcast `192.168.10.191`.
7. 32 địa chỉ, 30 host thông thường.
8. Tránh phân mảnh không gian khiến block lớn không còn vùng liên tục/đúng ranh giới.
9. `10/8`, `172.16/12`, `192.168/16`.
10. Route có prefix dài/cụ thể nhất khớp destination thắng.
11. Access thuộc một VLAN; trunk mang nhiều VLAN, thường tag 802.1Q.
12. Traffic untagged vào sai VLAN, rò rỉ/đứt kết nối và cảnh báo STP/CDP.
13. Frame Ethernet không có TTL nên có thể nhân bản vô hạn tới khi bão hòa.
14. Bridge ID thấp nhất: priority rồi MAC.
15. Mỗi non-root có root port tốt nhất tới root; mỗi segment có designated port tốt nhất cho segment.
16. Edge port tới end host; BPDU Guard err-disable nếu nhận BPDU.
17. Không; cần ít nhất một active.
18. Ví dụ speed/duplex, access/trunk, VLAN/native/allowed.
19. VLAN chưa tồn tại hoặc không có L2 port hoạt động trong VLAN.
20. Cho biết IP-MAC-VLAN-interface hợp lệ để kiểm tra ARP.
21. AD giữa nguồn route khác nhau cho cùng prefix; metric giữa route cùng protocol.
22. Static route AD cao, chỉ nổi lên khi route ưu tiên mất.
23. Không, process ID là local.
24. Area, subnet, hello/dead, authentication, network type/MTU phù hợp; router ID unique.
25. Không trên broadcast network; DROther Full với DR/BDR, có thể 2-Way với nhau.
26. Cost mặc định tỉ lệ nghịch bandwidth/reference bandwidth.
27. Preempt giành lại active khi priority cao hơn; tracking hạ priority khi đối tượng/uplink lỗi.
28. Discover, Offer, Request, Acknowledge.
29. Interface gateway nhận broadcast từ client.
30. Từ trên xuống, first match wins, cuối implicit deny.
31. Standard xét source; extended xét source/destination/protocol/port.
32. Dịch port, theo dõi tuple phiên trong translation table.
33. Không; dùng multicast và ICMPv6 Neighbor Discovery.
34. Không.
35. Policing thường drop/re-mark ngay; shaping buffer rồi gửi chậm lại.
36. IDS chủ yếu phát hiện/cảnh báo ngoài luồng; IPS inline có thể chặn.
37. Authentication, Authorization, Accounting.
38. YANG là data model; NETCONF/RESTCONF là protocol/API thao tác dữ liệu model-driven.
39. Northbound controller-application; southbound controller-infrastructure/device.
40. Truy xuất context liên quan trước khi sinh; vẫn có thể retrieve sai, hallucinate hoặc bị prompt injection.

</details>

