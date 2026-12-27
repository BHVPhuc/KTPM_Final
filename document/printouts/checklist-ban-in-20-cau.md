# Checklist Bản In Nộp Kèm — 20 Câu Hỏi Vấn Đáp (2026)

> **Quy chế sống còn từ PDF (trang 5–7):**
> - Mỗi sinh viên tự chuẩn bị **1 tờ giấy trắng A4 + 1 cây bút** và **bản in cá nhân** (KHÔNG mượn người khác/nhóm khác).
> - Trong **10 phút viết giấy A4**, **KHÔNG** được mở xem bản in.
> - Sau 10 phút, có đúng **2 phút** để rút bản in tương ứng câu hỏi ra kẹp cùng tờ A4 (KHÔNG viết thêm trong 2 phút này).
> - **Mẹo bắt buộc:** Ghi đậm mã **`Q01` … `Q20`** ở góc trên bên phải mỗi tờ in để rút trong 10 giây.
> - Thiếu bản in bắt buộc hoặc nộp nhầm bản in không liên quan sẽ bị **trần tối đa 8 điểm** dù trả lời miệng tốt.

| Mã | Chủ đề | Bản in bắt buộc theo đề PDF | Gợi ý nguồn lấy trong repo / thực hành | Đánh dấu góc tờ | Xong |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Q01** | Microservices | 1) Một số giao diện hệ thống<br>2) Một số câu lệnh kiểm tra đặc tính chất lượng<br>3) Một số câu lệnh triển khai hệ thống | Ảnh `http://localhost:8080` (Online Boutique); lệnh `k6 run` (`01-quality-attributes/scalability-test/k6/`), `docker compose -f microservices-demo/docker-compose.yml up -d`, `kubectl apply` | `Q01` | [ ] |
| **Q02** | Microservices | 1) Một số giao diện trong use case vừa vẽ *(trang 1)*<br>2) *(Dự phòng theo Mẫu 2 trang 5)* Một số câu lệnh cài đặt mã nguồn hệ thống | Ảnh các bước Trang chủ → Giỏ hàng → Place Order → Order Confirmation; đoạn code/lệnh cài đặt `frontend` & `checkoutservice` / `order-service` | `Q02` | [ ] |
| **Q03** | Microservices | 1) Một số giao diện liên quan đến bảo mật<br>2) Một số câu lệnh thiết lập và thực hiện mở rộng hệ thống | Ảnh Kiali/mTLS hoặc kết quả JWT auth/401/SAST report; lệnh `kubectl autoscale`, `kubectl scale`, `kubectl get hpa`, file `k8s/order-deployment.yaml` | `Q03` | [ ] |
| **Q04** | Microservices | 1) Một số câu lệnh xem kết quả giám sát<br>2) Kết quả thu được từ câu lệnh<br>3) Giao diện báo cáo trực quan dạng biểu đồ | Lệnh `curl localhost:4003/metrics`, `kubectl logs`, query PromQL; output thực tế; ảnh Dashboard Grafana (`observability/grafana-dashboard.json`) & Jaeger trace | `Q04` | [ ] |
| **Q05** | Microservices | 1) Cấu trúc thư mục mã nguồn hệ thống<br>2) Lệnh cài đặt & kiểm thử thành phần mới<br>3) Lệnh dùng để thay đổi thành phần đã có | Output `tree`/`Get-ChildItem` của `03-microservices-k8s-mesh/`; lệnh build/run/curl test service mới; lệnh sửa & rollout (`docker compose build`, `kubectl rollout`/`istio/canary-traffic-routing.yaml`) | `Q05` | [ ] |
| **Q06** | Micro-Frontends | 1) Giao diện một số Micro-Frontend chạy rời<br>2) Một số giao diện tổng hợp của toàn hệ thống | Ảnh `products` (`:9002`), `cart` (`:9003`), và `main` App Shell tổng hợp (`:9001`) trong `04-micro-frontends-jamstack/micro-frontend-demo/` | `Q06` | [ ] |
| **Q07** | Micro-Frontends | 1) Một số câu lệnh cần thiết để triển khai hệ thống | Lệnh build Turborepo/Webpack (`npm run build`), lệnh chạy/deploy 3 app `main`, `products`, `cart` (Docker/Nginx/Vercel CLI) | `Q07` | [ ] |
| **Q08** | JAMstack | 1) Giao diện hệ thống<br>2) Cây thư mục mã nguồn hệ thống | Ảnh giao diện `blog-starter` hoặc `ScriptHammer`; output cây thư mục `04-micro-frontends-jamstack/jamstack/` | `Q08` | [ ] |
| **Q09** | Event Sourcing | 1) Giao diện nhập dữ liệu vào hệ thống<br>2) Cây thư mục mã nguồn hệ thống | Ảnh form/UI hoặc Postman/Swagger/curl nhập Command vào `:5001`; cây thư mục `05-event-sourcing-cqrs/` | `Q09` | [ ] |
| **Q10** | Event Sourcing | 1) Một số câu lệnh cần thiết, hoặc giao diện công cụ trực tuyến, để triển khai | Lệnh khởi chạy `command-service`, `query-service`, `projector`, hoặc `docker compose up`, tạo DB `event-store.db` & `read-model.db` | `Q10` | [ ] |
| **Q11** | Event Sourcing | 1) Giao diện xem một danh sách của hệ thống | Ảnh UI/JSON danh sách từ `GET http://localhost:5002/api/wallets` và `/audit` | `Q11` | [ ] |
| **Q12** | Event Sourcing | *(Đề không yêu cầu bản in bắt buộc)* | Nên chuẩn bị sẵn 1 tờ schema SQL & output Replay (`node 05-event-sourcing-cqrs/demo-real-cqrs-eventsourcing.js`) để tự ôn | `Q12 (dự phòng)` | [ ] |
| **Q13** | Event-Driven | 1) Giao diện nhập dữ liệu vào hệ thống<br>2) Cây thư mục mã nguồn hệ thống | Ảnh form đặt hàng / Postman `POST /api/orders` + RabbitMQ UI; cây thư mục `06-event-driven-architecture/` | `Q13` | [ ] |
| **Q14** | Event-Driven | 1) Một số câu lệnh cần thiết, hoặc giao diện công cụ trực tuyến, để triển khai | Lệnh `docker compose -f 06-event-driven-architecture/broker-setup/docker-compose-rabbitmq.yml up -d`, lệnh chạy producer & consumers | `Q14` | [ ] |
| **Q15** | Event-Driven | *(Đề không yêu cầu bản in bắt buộc)* | Ôn kỹ ví dụ payload hợp lệ/không hợp lệ và các bước validate + ACK/DLQ | `Q15 (dự phòng)` | [ ] |
| **Q16** | Event-Driven | 1) Một số câu lệnh cần thiết để xem kết quả giám sát<br>2) Một số giao diện hiển thị kết quả | Lệnh `docker logs`, `rabbitmqctl list_queues`, PromQL; ảnh RabbitMQ Management UI (`:15672`), Jaeger trace, Grafana queue metrics | `Q16` | [ ] |
| **Q17** | Lambda / Kappa | 1) Giao diện nhập dữ liệu vào hệ thống<br>2) Cây thư mục mã nguồn hệ thống | Lấy từ bài thực hành Lambda/Kappa của riêng bạn/nhóm (UI/CLI nạp dữ liệu + cây thư mục repo) | `Q17` | [ ] |
| **Q18** | Lambda / Kappa | 1) Giao diện báo cáo<br>2) Giao diện hiển thị dữ liệu thô của báo cáo | Lấy từ bài thực hành Lambda/Kappa (màn hình dashboard báo cáo + màn hình bảng raw events / MinIO / Kafka / SQL) | `Q18` | [ ] |
| **Q19** | LLM-based Agent | 1) Giao diện hệ thống<br>2) Cây thư mục mã nguồn hệ thống | Ảnh giao diện/CLI của dự án LLM Agent (ví dụ Arm Metis) + cây thư mục mã nguồn (`02-architecture-representation/metis` hoặc project nhóm) | `Q19` | [ ] |
| **Q20** | LLM-based Agent | 1) Một số câu lệnh cần thiết, hoặc giao diện công cụ trực tuyến, để triển khai | Lệnh cài đặt, cấu hình API key/Ollama, chạy Docker/CLI cho hệ thống LLM Agent | `Q20` | [ ] |

---

## Checklist mang theo vào phòng thi

- [ ] 1 tờ giấy trắng A4 (không viết trước)
- [ ] 1–2 cây bút bi/bút mực viết rõ nét
- [ ] Tập bản in cá nhân đã kẹp gọn & đánh số `Q01`–`Q20` góc trên bên phải
- [ ] Thẻ sinh viên
