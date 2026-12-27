# Trung tâm Ôn thi Vấn đáp Cuối kỳ — Kiến trúc Phần mềm (2026)

Bộ tài liệu này được tổ chức theo đề cương **20 câu hỏi vấn đáp cuối kỳ — GV. TS. Ngô Huy Biên (2026)**, gắn trực tiếp với mã nguồn và thực nghiệm thật trong kho `SWArchitect_Final`.

---

## 📂 Cấu trúc thư mục `document/`

```text
document/
├── README.md                                  # Trang mục lục & bản đồ ánh xạ 20 câu hỏi
├── source-pdf/
│   ├── README.md                              # Nơi lưu file PDF đề cương gốc
│   └── cau-hoi-van-dap-2026.md                # Trích xuất nguyên văn đủ 7 trang PDF
├── theory/
│   ├── 00-nen-tang-quy-che-va-khung-tra-loi.md # Quy chế 10'+2'+5-10', WHAT/HOW/WHY/WHEN, QA & Trade-offs
│   ├── 01-microservices-cau-01-05.md          # Câu 1–5: Microservices, Docker, K8s, Istio, Observability
│   ├── 02-micro-frontends-cau-06-07.md        # Câu 6–7: Micro-Frontends (Module Federation)
│   ├── 03-jamstack-cau-08.md                  # Câu 8: JAMstack (SSG + Edge CDN + Headless APIs)
│   ├── 04-event-sourcing-cau-09-12.md         # Câu 9–12: Event Sourcing & CQRS
│   ├── 05-event-driven-cau-13-16.md           # Câu 13–16: Event-Driven Architecture (RabbitMQ, Saga, DLQ)
│   ├── 06-lambda-kappa-cau-17-18.md           # Câu 17–18: Lambda & Kappa Architecture
│   └── 07-llm-agent-cau-19-20.md              # Câu 19–20: LLM-based Agent (Arm Metis)
├── printouts/
│   └── checklist-ban-in-20-cau.md             # Checklist bản in bắt buộc (đánh mã Q01–Q20)
├── practice/
│   └── on-tap-van-dap.html                    # Ứng dụng HTML ôn tập & thi thử local (tải bài làm về máy)
└── submissions/
    └── README.md                              # Nơi lưu bài làm .md / .png / .json để gửi đánh giá
```

---

## 🚀 Quy trình ôn tập khép kín (4 bước)

1. **Đọc lý thuyết nền & từng cụm câu hỏi:** Bắt đầu từ [00-nen-tang-quy-che-va-khung-tra-loi.md](./theory/00-nen-tang-quy-che-va-khung-tra-loi.md), sau đó đọc theo nhóm chủ đề trong `theory/`.
2. **Chuẩn bị bộ bản in cá nhân:** Dựa trên [checklist-ban-in-20-cau.md](./printouts/checklist-ban-in-20-cau.md), in và đánh mã `Q01`–`Q20` góc trên bên phải mỗi tờ để chọn nhanh trong **2 phút**.
3. **Luyện viết & thi thử bằng app HTML local:** Mở trực tiếp tệp [on-tap-van-dap.html](./practice/on-tap-van-dap.html) bằng trình duyệt (chạy offline `file://`, không cần server hay internet).
   - Chế độ **Ôn tập tự do**: lọc theo chủ đề, viết câu trả lời 4 phần, vẽ sơ đồ tay trên Canvas, tự chấm checklist & xem gợi ý.
   - Chế độ **Thi thử vấn đáp**: bốc ngẫu nhiên 1 phiếu (đổi tối đa 2 lần, trừ 2đ/lần), bấm giờ 3 chặng (`10:00` viết kín → `02:00` chọn bản in → `08:00` luyện nói vấn đáp).
4. **Tải bài làm về & gửi lại đánh giá:** Bấm **Tải bài làm (.md)** (và **Tải sơ đồ (.png)** nếu có vẽ), lưu vào `submissions/` rồi gửi tệp đó lại vào cuộc trò chuyện để được chấm theo rubric 0 / ≤8 / >8–10 của Thầy Ngô Huy Biên và luyện hỏi vặn vấn đáp.

---

## 🗺️ Bản đồ ánh xạ 20 câu hỏi

| Câu | Chủ đề | Trọng tâm đề hỏi | Tài liệu lý thuyết | Thư mục thực hành trong repo | Bản in bắt buộc |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Q01** | Microservices | Đặc tính CL, cách kiểm tra, Deployment View & bước triển khai | [01-microservices-cau-01-05.md](./theory/01-microservices-cau-01-05.md) | `03-microservices-k8s-mesh/`, `01-quality-attributes/` | Giao diện, lệnh kiểm tra CL, lệnh triển khai |
| **Q02** | Microservices | Logical View, inter-service comm, Process View (1 use case) | [01-microservices-cau-01-05.md](./theory/01-microservices-cau-01-05.md) | `03-microservices-k8s-mesh/` | Giao diện use case *(+ lệnh cài đặt mã nguồn theo Mẫu 2 trang 5)* |
| **Q03** | Microservices | Security View & Scalability View | [01-microservices-cau-01-05.md](./theory/01-microservices-cau-01-05.md) | `03-microservices-k8s-mesh/istio/`, `k8s/`, `docker/` | Giao diện bảo mật, lệnh thiết lập & mở rộng |
| **Q04** | Microservices | Observability View (Logging & Tracing + Metrics) | [01-microservices-cau-01-05.md](./theory/01-microservices-cau-01-05.md) | `03-microservices-k8s-mesh/observability/` | Lệnh xem giám sát, output lệnh, biểu đồ |
| **Q05** | Microservices | Development View, Storage View, thêm mới & sửa thành phần | [01-microservices-cau-01-05.md](./theory/01-microservices-cau-01-05.md) | `03-microservices-k8s-mesh/` | Cây thư mục, lệnh thêm & test mới, lệnh sửa cũ |
| **Q06** | Micro-Frontends | Đặc tính CL, cách kiểm tra, Logical View, kết hợp & giao tiếp UI | [02-micro-frontends-cau-06-07.md](./theory/02-micro-frontends-cau-06-07.md) | `04-micro-frontends-jamstack/micro-frontend-demo/` | Giao diện MFE rời & giao diện tổng hợp |
| **Q07** | Micro-Frontends | Deployment View & các bước triển khai | [02-micro-frontends-cau-06-07.md](./theory/02-micro-frontends-cau-06-07.md) | `04-micro-frontends-jamstack/micro-frontend-demo/` | Lệnh triển khai hệ thống |
| **Q08** | JAMstack | Đặc tính CL, cách kiểm tra, Logical View | [03-jamstack-cau-08.md](./theory/03-jamstack-cau-08.md) | `04-micro-frontends-jamstack/jamstack/` | Giao diện hệ thống, cây thư mục nguồn |
| **Q09** | Event Sourcing | Đặc tính CL, cách kiểm tra, Logical View | [04-event-sourcing-cau-09-12.md](./theory/04-event-sourcing-cau-09-12.md) | `05-event-sourcing-cqrs/` | Giao diện nhập liệu, cây thư mục nguồn |
| **Q10** | Event Sourcing | Deployment View & các bước triển khai | [04-event-sourcing-cau-09-12.md](./theory/04-event-sourcing-cau-09-12.md) | `05-event-sourcing-cqrs/` | Lệnh hoặc giao diện công cụ trực tuyến triển khai |
| **Q11** | Event Sourcing | Process View chức năng xuất một danh sách | [04-event-sourcing-cau-09-12.md](./theory/04-event-sourcing-cau-09-12.md) | `05-event-sourcing-cqrs/query-service/` | Giao diện xem một danh sách |
| **Q12** | Event Sourcing | Storage View, luồng dữ liệu đầu→cuối, tái tạo trạng thái | [04-event-sourcing-cau-09-12.md](./theory/04-event-sourcing-cau-09-12.md) | `05-event-sourcing-cqrs/shared/`, `replay-snapshot-demo/` | *(Đề không bắt buộc, nhưng nên chuẩn bị sơ đồ/lệnh dự phòng)* |
| **Q13** | Event-Driven | Đặc tính CL, cách kiểm tra, Logical View | [05-event-driven-cau-13-16.md](./theory/05-event-driven-cau-13-16.md) | `06-event-driven-architecture/` | Giao diện nhập liệu, cây thư mục nguồn |
| **Q14** | Event-Driven | Deployment View & các bước triển khai | [05-event-driven-cau-13-16.md](./theory/05-event-driven-cau-13-16.md) | `06-event-driven-architecture/broker-setup/` | Lệnh hoặc giao diện công cụ trực tuyến triển khai |
| **Q15** | Event-Driven | Process View chức năng nhập dữ liệu (validate + ghi) | [05-event-driven-cau-13-16.md](./theory/05-event-driven-cau-13-16.md) | `06-event-driven-architecture/order-producer/` | *(Đề không bắt buộc, nên nhớ rõ input/output cụ thể)* |
| **Q16** | Event-Driven | Observability View (logging, tracing, monitoring sự kiện) | [05-event-driven-cau-13-16.md](./theory/05-event-driven-cau-13-16.md) | `06-event-driven-architecture/` | Lệnh xem giám sát, giao diện hiển thị kết quả |
| **Q17** | Lambda / Kappa | Đặc tính CL, cách kiểm tra, Logical View | [06-lambda-kappa-cau-17-18.md](./theory/06-lambda-kappa-cau-17-18.md) | *(Chưa có lab riêng — tham chiếu khung chuẩn công nghiệp)* | Giao diện nhập liệu, cây thư mục nguồn |
| **Q18** | Lambda / Kappa | Process View chức năng xuất báo cáo thống kê | [06-lambda-kappa-cau-17-18.md](./theory/06-lambda-kappa-cau-17-18.md) | *(Chưa có lab riêng — tham chiếu khung chuẩn công nghiệp)* | Giao diện báo cáo, giao diện dữ liệu thô |
| **Q19** | LLM-based Agent | Đặc tính CL, cách kiểm tra, Logical View | [07-llm-agent-cau-19-20.md](./theory/07-llm-agent-cau-19-20.md) | `02-architecture-representation/metis-architecture-documentation.md` | Giao diện hệ thống, cây thư mục nguồn |
| **Q20** | LLM-based Agent | Deployment View & các bước triển khai | [07-llm-agent-cau-19-20.md](./theory/07-llm-agent-cau-19-20.md) | `02-architecture-representation/metis-architecture-documentation.md` | Lệnh hoặc giao diện công cụ trực tuyến triển khai |
