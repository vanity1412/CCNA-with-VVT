# 02 - IPv4, CIDR, subnetting và VLSM

## Công thức nền

IPv4 có 32 bit. Prefix `/n` cho biết `n` bit mạng.

- Số địa chỉ: `2^(32-prefix)`.
- Host dùng được thông thường: `2^(32-prefix) - 2`.
- Network: host bit toàn 0; broadcast: host bit toàn 1.
- Usable range: network + 1 đến broadcast - 1.

Ngoại lệ thực tế: `/31` có thể dùng cho point-to-point, `/32` đại diện một host/route đơn.

## Bảng phải thuộc

| Prefix | Mask | Block size | Địa chỉ | Host thường dùng |
|---|---|---:|---:|---:|
| /24 | 255.255.255.0 | 256 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 4 | 2 |

Tại octet đáng quan tâm: `block size = 256 - giá trị mask`.

## Cách tính nhanh

Ví dụ `172.16.35.77/20`:

1. `/20` = `255.255.240.0`.
2. Block size ở octet 3: `256 - 240 = 16`.
3. Các mốc: 0, 16, 32, 48...; 35 thuộc 32-47.
4. Network `172.16.32.0`; broadcast `172.16.47.255`.
5. Host `172.16.32.1` đến `172.16.47.254`.

Nếu nghi ngờ, AND từng bit IP với mask.

## CIDR, classful và private IP

Class A/B/C lịch sử dùng `/8`, `/16`, `/24`; Class D multicast; Class E reserved/experimental. Mạng hiện đại dùng CIDR: prefix mới là thông tin quyết định, không đoán mask từ octet đầu.

Private ranges:

- `10.0.0.0/8`
- `172.16.0.0/12` (172.16-172.31)
- `192.168.0.0/16`

APIPA/link-local IPv4 `169.254.0.0/16` thường xuất hiện khi client không nhận DHCP.

## VLSM

1. Sắp nhu cầu host từ lớn tới nhỏ.
2. Chọn subnet nhỏ nhất đủ host.
3. Cấp block lớn trước, đúng ranh giới block.
4. Ghi network, prefix, first/last host, broadcast.
5. Kiểm tra không chồng lấn.

Ví dụ chia `10.10.0.0/24` cho 100, 50, 20 và 2 host:

- 100 → `/25`: `10.10.0.0-127`.
- 50 → `/26`: `10.10.0.128-191`.
- 20 → `/27`: `10.10.0.192-223`.
- 2 → `/30`: `10.10.0.224-227`.

## Route summarization

Viết các network ở binary, tìm số bit giống nhau liên tiếp từ trái. Số bit chung là prefix summary. Summary quá rộng có thể hút traffic tới mạng không tồn tại và gây black hole.

## Lỗi hay gặp

- Dùng network/broadcast làm IP host.
- Quên prefix có thể cắt ở octet 2 hoặc 3.
- Dùng tư duy classful trong bài CIDR.
- Cấp VLSM từ nhỏ tới lớn.
- Đặt hai interface router vào subnet chồng lấn.

## Tự luyện

Tính network, broadcast và host range:

1. `192.168.10.130/26`
2. `10.24.77.9/19`
3. `172.31.255.254/23`
4. Chia `192.168.50.0/24` cho 60, 30, 12 và 2 host.

Đáp án nhanh: (1) network `.128`, broadcast `.191`; (2) network `10.24.64.0`, broadcast `10.24.95.255`; (3) network `172.31.254.0`, broadcast `172.31.255.255`.

