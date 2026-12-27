# 00. Nền tảng Quy chế Thi Vấn đáp & Khung Trả lời Điểm Cao

> *Tài liệu nền bắt buộc đọc trước khi ôn 20 câu — bám sát đề cương GV. TS. Ngô Huy Biên (2026) và phần `01-quality-attributes/`, `02-architecture-representation/`.*

---

## 1. Chiến thuật phòng thi theo đúng timeline

### 1.1. Bốc phiếu & quyết định đổi phiếu
- Nhận 1 lá phiếu ngẫu nhiên → ghi ngay **Họ tên** và **MSSV**.
- Đổi phiếu tối đa **2 lần**, mỗi lần trừ **2 điểm** trực tiếp vào điểm cuối cùng (đổi 1 lần còn tối đa 8đ; đổi 2 lần còn tối đa 6đ).
- **Nguyên tắc:** Chỉ đổi phiếu khi thật sự trắng tay (< 2đ dự kiến). Với mọi câu đã có khung sơ đồ + công cụ thật + bản in đủ, **giữ phiếu** luôn có lợi hơn.

### 1.2. Phân bổ đúng **10 phút viết giấy A4** (KHÔNG dùng tài liệu / KHÔNG xem bản in)

| Thời gian | Việc cần làm trên tờ A4 |
| :--- | :--- |
| **0:00 – 1:00** | Đọc kỹ gạch chân từng ý hỏi (nhiều câu có 3–4 yêu cầu con, sót 1 ý sẽ mất điểm). Chia đôi tờ A4: **nửa trên vẽ sơ đồ**, **nửa dưới gạch đầu dòng**. |
| **1:00 – 5:00** | Vẽ sơ đồ sạch, rõ mũi tên, **ghi chú trực tiếp trên sơ đồ**: tên thành phần + công cụ/ngôn ngữ + giao thức/port. Nếu đề yêu cầu 2 sơ đồ (vd Câu 2, 3, 5, 12), vẽ nhỏ gọn cạnh nhau hoặc mặt sau tờ A4. |
| **5:00 – 9:00** | Viết gạch đầu dòng cực gọn cho từng yêu cầu: đặc tính chất lượng (tên + cách đo), các bước triển khai, giải thích luồng `Input → Biến đổi → Output`, ví dụ thật từ bài thực hành. |
| **9:00 – 10:00** | Soát lại từng mệnh đề trong lá phiếu xem đã tick đủ chưa; khoanh đậm các từ khóa kỹ thuật quan trọng. |

### 1.3. **2 phút chọn bản in** (KHÔNG ghi thêm lên giấy A4)
- Rút nhanh các tờ bản in theo mã **`Q01`–`Q20`** đã đánh sẵn ở góc trên bên phải (xem [checklist-ban-in-20-cau.md](../printouts/checklist-ban-in-20-cau.md)).
- Tuyệt đối không lấy dư những tờ không liên quan (đề ghi rõ: nộp bản in không liên quan vẫn bị trần tối đa 8đ).

### 1.4. **5 – 10 phút trả lời vấn đáp**
- Nói **to, mạch lạc, đúng thứ tự trên giấy A4**, chỉ thẳng vào sơ đồ và bản in đã nộp kèm.
- Tránh suy diễn chung chung ("theo em nghĩ chắc nó sẽ…"). Luôn bám vào **sự thật thực nghiệm**: tên file, tên service, port, công cụ, lệnh đã chạy, output đã thấy.

---

## 2. 4 Khung Trả Lời Bắt Buộc (theo 6 lưu ý của Thầy Biên)

### 2.1. Khái niệm / phương pháp tổng quát → **WHAT – HOW – WHY – WHEN**
- **WHAT:** Định nghĩa 1 câu ngắn gọn, đúng bản chất.
- **HOW:** Thực hiện theo từng bước (Bước 1 → Bước 2 → Bước 3) kèm công cụ thật.
- **WHY:** Lợi ích đạt được **và** đánh đổi/khó khăn (Trade-offs).
- **WHEN:** Khi nào nên dùng, khi nào **không** nên dùng.

### 2.2. Góc nhìn Logic (**Logical View**)
Mỗi thành phần trên sơ đồ phải trả lời được 3 ý:
1. **Trách nhiệm chức năng** (nó làm gì, *không* làm gì).
2. **Quan hệ/giao tiếp** với thành phần nào khác.
3. **Công nghệ, ngôn ngữ, thư viện** hiện thực hóa trong bài thực hành.

### 2.3. Góc nhìn Triển khai (**Deployment View**)
Mỗi node trên sơ đồ phải trả lời được 3 ý:
1. Là **phần cứng hay phần mềm** nào (Docker container, K8s Pod, VM, Edge CDN, Redis server, DB file…).
2. Chứa **artifact / sản phẩm biên dịch / module** nào (image Node.js, binary Go, static bundle `out/`, `remoteEntry.js`…).
3. Liên lạc với node khác qua **giao thức & cổng nào** (HTTPS `:443`, HTTP `:8080`, gRPC/HTTP2 `:5050`, AMQP `:5672`, TCP `:6379`…).

### 2.4. Góc nhìn Tiến trình (**Process View**)
Gắn vào **1 use case cụ thể**, luôn có 3 cột mốc:
1. **Giá trị đầu vào cụ thể** + tương ứng với khái niệm nào (VD: JSON `{ "cart": [...], "currency": "USD" }` → *Command / DTO / Request*).
2. **Biến đổi tại từng thành phần** + công nghệ/ngôn ngữ (kiểm tra gì, tính toán gì, gọi ai, đồng bộ hay bất đồng bộ).
3. **Giá trị đầu ra cụ thể** + tương ứng với khái niệm nào (VD: `{ "order_id": "ORD-123", "status": "CREATED" }` → *Event / View Model / Response*).

---

## 3. Khung đặc tính chất lượng (6 yếu tố SEI) & Thước đo nhanh

Tham chiếu [01-quality-attributes/README.md](../../01-quality-attributes/README.md). Khi đề hỏi *"Liệt kê đặc tính chất lượng & cách kiểm tra"*, luôn nhớ mẫu **6 yếu tố**:

```mermaid
flowchart LR
    S["1. Source (Nguồn tác động)"] --> St["2. Stimulus (Tác nhân)"]
    St --> A["3. Artifact (Thành phần bị tác động)"]
    E["4. Environment (Môi trường)"] -.-> A
    A --> R["5. Response (Phản hồi hệ thống)"]
    R --> M["6. Measure (Thước đo định lượng)"]
```

| Đặc tính chất lượng | Thước đo cụ thể thường dùng khi trả lời | Công cụ kiểm tra thật |
| :--- | :--- | :--- |
| **Scalability / Performance** | RPS, p50/p95/p99 latency, TTFB, CPU/RAM | `k6`, `Locust`, `curl -w`, Chrome Lighthouse |
| **Availability / Fault Tolerance** | Tỷ lệ HTTP 5xx, downtime, thời gian tự phục hồi | Tắt container (`docker stop`), `kubectl delete pod`, Circuit Breaker test |
| **Security** | Chặn 100% SQLi/unauthorized (401/403), mã hóa mTLS | `Semgrep`/SAST, OWASP ZAP, `curl` không JWT, kiểm tra chứng chỉ mTLS |
| **Maintainability / Modifiability** | Thời gian thêm/sửa 1 service, bán kính ảnh hưởng | Git diff, build/test độc lập 1 service không động service khác |
| **Observability** | Có đủ Metric/Log/Trace, tìm được nguyên nhân trong < 5 phút | Prometheus, Grafana, Jaeger/OTel, `kubectl logs`, RabbitMQ UI |
| **Auditability / Consistency** | 100% sự kiện truy vết được, OCC chặn ghi đè, Replay khớp | Truy vấn `event_stream`, test `HTTP 409 Conflict`, xóa Read DB & Replay |

---

## 4. Bản đồ 4+1 Views & Lý do 4 mô hình tĩnh là chưa đủ

Tham chiếu [02-architecture-representation/README.md](../../02-architecture-representation/README.md):
- **View ≠ UML Model:** *View* là góc nhìn theo mối quan tâm của một nhóm bên liên quan (Dev, Ops, QA, Security, Business); *UML Model* chỉ là ký hiệu vẽ.
- **4 mô hình tĩnh** (Package, Component, Deployment, Artifact) **chưa đủ** vì thiếu: luồng thực thi động (**Process View**), mô hình dữ liệu (**Storage/DB View**), ranh giới bảo mật (**Security View**), và kịch bản sử dụng (**+1 Scenarios**).
- **Quy tắc đủ:** Đủ khi Dev/Ops bắt tay làm không còn điểm mờ kỹ thuật và Stakeholders không còn thắc mắc chi phí/pháp lý/chất lượng.

---

## 5. Thang điểm tự đánh giá nhanh

| Mức điểm | Điều kiện theo PDF (trang 6–7) |
| :--- | :--- |
| **0 điểm** | Không nộp A4 / bỏ trống / viết lạc đề / không trả lời được câu nào của giảng viên. |
| **Tối đa 8 điểm** | Trả lời được một phần, **hoặc thiếu bản in bắt buộc, hoặc bản in không liên quan**. |
| **> 8 đến 10 điểm** | Trả lời đầy đủ các câu hỏi của giảng viên **và** nộp kèm đầy đủ bản in đúng yêu cầu. |
| **Điểm cuối** | `Điểm vấn đáp - (2 × số lần đổi phiếu)` (tối đa đổi 2 lần). |
