# 08 - Automation, SDN và AI

## Vì sao tự động hóa mạng?

Cấu hình từng thiết bị bằng CLI chậm, dễ typo và tạo configuration drift. Automation giúp provisioning, chuẩn hóa cấu hình, kiểm tra compliance, thu thập trạng thái, nâng cấp và xử lý sự kiện có kiểm soát/versioning.

Nguyên tắc: source of truth rõ ràng, template có review, test trước, thay đổi nhỏ/idempotent, lưu log và có rollback. Tự động hóa một quy trình tệ chỉ giúp ta làm điều tệ nhanh hơn.

## Python, Git và CI/CD

- Python phù hợp gọi API, xử lý JSON/YAML và orchestration.
- Git lưu lịch sử, branch, diff và review; GitHub/GitLab là nền tảng cộng tác.
- CI kiểm tra lint/schema/unit test; CD đưa thay đổi qua các môi trường/phê duyệt tới production.

## Serialization

- JSON: object/array, phổ biến với REST API; key trong dấu nháy kép.
- YAML: dễ đọc, nhạy indentation, hay dùng playbook/config.
- XML: tag mở/đóng, namespace, dùng nhiều với NETCONF/YANG.

Ví dụ cùng dữ liệu:

```json
{"hostname":"R1","enabled":true,"interfaces":["G0/0","G0/1"]}
```

```yaml
hostname: R1
enabled: true
interfaces:
  - G0/0
  - G0/1
```

## API, CRUD và REST

CRUD: Create, Read, Update, Delete. REST thường ánh xạ HTTP: POST create, GET read, PUT/PATCH update, DELETE delete. Response code: 2xx thành công, 4xx lỗi request/auth, 5xx lỗi server.

REST thường stateless, dùng resource URI và JSON. SOAP nghiêm ngặt hơn, dùng XML/envelope. Authentication có thể API key, basic (phải qua TLS), token/OAuth tùy hệ thống.

## Model-driven programmability

- YANG mô tả schema dữ liệu/config/state.
- NETCONF dùng XML qua SSH, hỗ trợ datastore và RPC; port 830 thường gặp.
- RESTCONF cung cấp RESTful interface tới dữ liệu YANG, thường JSON/XML qua HTTPS.
- gRPC dùng RPC hiệu năng cao và Protocol Buffers trong nhiều hệ thống hiện đại.

SNMP thiên về monitoring kiểu MIB cũ; model-driven API có dữ liệu có cấu trúc và thao tác cấu hình tốt hơn.

## Ansible và Terraform

- Ansible thường agentless, dùng inventory + YAML playbook, phù hợp cấu hình/orchestration.
- Terraform khai báo desired infrastructure, dùng provider và state; mạnh với lifecycle tài nguyên/cloud.
- Idempotency nghĩa là chạy lại không tạo thay đổi nếu trạng thái đã đúng.

## SDN và nền tảng Cisco

SDN tách/đơn giản hóa control plane khỏi data plane và điều khiển tập trung bằng controller/policy.

- Northbound API: controller ↔ ứng dụng/business intent.
- Southbound API: controller ↔ thiết bị/infrastructure.
- Cisco Catalyst Center cung cấp automation, assurance và policy cho campus.
- SD-Access áp dụng fabric/segmentation/policy cho campus.
- SD-WAN quản WAN overlay tập trung, chọn đường theo policy/application.
- Meraki là cloud-managed networking.

Controller tập trung logic nhưng phải thiết kế high availability; data plane vẫn cần forward khi controller tạm mất tùy kiến trúc.

## AI, ML, GenAI và RAG

- AI là phạm vi rộng; ML học pattern từ dữ liệu; deep learning dùng neural network nhiều lớp.
- Supervised learning dùng dữ liệu gắn nhãn; unsupervised tìm cấu trúc; reinforcement learning học qua reward.
- GenAI tạo nội dung mới; LLM dự đoán token dựa trên ngữ cảnh, không phải cơ sở dữ liệu sự thật.
- RAG truy xuất tài liệu liên quan rồi đưa vào prompt để trả lời bám nguồn, cập nhật và đặc thù doanh nghiệp hơn.

Một pipeline RAG: ingest → chia đoạn → embedding → vector store → retrieve → ghép context → generate → đánh giá/citation.

Rủi ro: hallucination, dữ liệu nhạy cảm, prompt injection, bias, model drift và tự động hành động sai. Với network operations, AI nên có quyền tối thiểu, human approval cho thay đổi rủi ro, audit trail và giới hạn blast radius.

## AIOps

AIOps tương quan telemetry/log/event để phát hiện bất thường, rút ngắn root-cause analysis và đề xuất/remediate. Giá trị phụ thuộc chất lượng telemetry, baseline và topology/context; “AI nói vậy” không thay thế bằng chứng từ thiết bị.

## Tự kiểm tra

1. YANG là protocol hay data model?
2. PUT/PATCH khác GET ở mục đích nào?
3. Idempotency quan trọng vì sao?
4. RAG giảm hallucination nhưng có loại bỏ hoàn toàn không?

