# 05. Event-Driven Architecture (EDA) — Ôn tập Câu 13 đến Câu 16

> *Bám sát cấu trúc [06-event-driven-architecture/](../../06-event-driven-architecture/README.md) với **RabbitMQ thật** (`broker-setup/docker-compose-rabbitmq.yml`, AMQP `:5672`, Management UI `:15672`).*

Các thành phần:
- **Producer:** `order-producer/producer.js` — nhận yêu cầu đặt hàng, phát sự kiện `OrderPlaced`.
- **Message Broker:** **RabbitMQ** (`rabbitmq:3.13-management-alpine`) — định tuyến Exchange/Queue, lưu đĩa bền vững (`rabbitmq_data`), hỗ trợ Retry & Dead Letter Queue (**DLQ**).
- **Consumers độc lập:** `inventory-consumer/` (trừ kho), `payment-consumer/` (thanh toán), `notification-consumer/` (gửi email/SMS).
- **Saga Orchestration (so sánh):** `orchestration-saga/saga-orchestrator-demo.js`.

---

## Câu 13 — Đặc tính chất lượng, cách kiểm tra & Logical View

### 13.1. Đặc tính chất lượng mong muốn đạt được (kèm Trade-offs)
- **Loose Coupling (Liên kết lỏng):** Producer không biết có bao nhiêu Consumer, ở IP nào hay viết bằng ngôn ngữ gì; chỉ phát `OrderPlaced` lên Exchange/Broker.
- **Fault Tolerance & Isolation (Chịu lỗi & cô lập sự cố):** `notification-consumer` sập hoàn toàn, `order-producer` vẫn trả `HTTP 201`, kho & thanh toán vẫn chạy; khi email sống lại tự kéo tin tồn đọng gửi bù.
- **Scalability & Throughput (Mở rộng bất đồng bộ):** Broker đóng vai trò bộ đệm chống sốc tải (load leveling); nhân bản nhiều instance Consumer để đọc song song từ queue.
- **Extensibility (Mở rộng tính năng):** Thêm `loyalty-consumer` (tích điểm) mới chỉ cần tạo queue & bind vào Exchange mà **không sửa code `order-producer`**.
- **Reliability (Độ tin cậy):** Durable Queue + Persistent Message + Manual ACK + **Retry (Exponential Backoff)** + **DLQ** (chống Head-of-Line Blocking) + **Idempotency** (`processed_event_ids` chống xử lý trùng khi at-least-once delivery).
- **Trade-offs:** Chấp nhận **Eventual Consistency**, khó debug/trace luồng bất đồng bộ hơn gọi REST đồng bộ, dễ bị lỗi trùng lặp/mất thứ tự message nếu thiếu Idempotency, và Broker có thể thành điểm nghẽn nếu không cluster.

### 13.2. Phương pháp kiểm tra
1. **Kiểm tra Loose Coupling & Fault Isolation:** Tắt `notification-consumer` → gửi `POST /api/orders` → xác nhận `HTTP 201` (< 20ms), kiểm tra kho & payment đã xử lý, xem RabbitMQ UI thấy tin nằm chờ trong `notification-queue` → bật lại `notification-consumer` thấy gửi mail bù đủ.
2. **Kiểm tra Idempotency:** Gửi 2 message giống hệt `eventId` → Consumer kiểm tra bảng `processed_event_ids` và bỏ qua lần 2 (không trừ tiền/tồn kho 2 lần).
3. **Kiểm tra Retry & DLQ:** Đẩy 1 message payload hỏng → quan sát consumer retry theo backoff (`1s → 2s → 4s`), sau số lần tối đa message chuyển sang **Dead Letter Queue (DLQ)** và các tin hợp lệ sau vẫn chạy bình thường.
4. **Kiểm tra Scalability:** Dùng `k6` bắn đơn hàng dồn dập → đo thời gian phản hồi Producer giữ thấp & quan sát queue depth giảm nhanh khi tăng số consumer.

### 13.3. Sơ đồ Logical View

```mermaid
flowchart LR
    Client(["Client / Web App"]) -->|"HTTP POST /api/orders"| Prod["Order Producer (order-producer)"]
    Prod -->|"Publish: OrderPlaced (AMQP)"| Ex{{"RabbitMQ Exchange (Fanout / Topic)"}}
    Ex --> Q1["inventory-queue"] --> C1["Inventory Consumer (Trừ kho)"]
    Ex --> Q2["payment-queue"] --> C2["Payment Consumer (Thanh toán)"]
    Ex --> Q3["notification-queue"] --> C3["Notification Consumer (Email/SMS)"]
    C1 -.->|"Lỗi > max retry"| DLQ[("Dead Letter Queue (DLQ)")]
    C2 -.->|"Lỗi > max retry"| DLQ
    C3 -.->|"Lỗi > max retry"| DLQ
```

*Ghi chú khi vấn đáp:* Phân biệt ngắn **Choreography** (các service tự lắng nghe sự kiện — loose coupling cao, hợp luồng 2–4 bước) vs **Orchestration** (có 1 `Saga Orchestrator` trung tâm phát command & bồi hoàn — dễ theo dõi luồng dài/phức tạp nhưng cần tránh SPOF).

**Bản in Q13:** Giao diện nhập liệu/đặt hàng (kèm RabbitMQ UI nếu có) và cây thư mục `06-event-driven-architecture/`.

---

## Câu 14 — Deployment View & các bước triển khai

### 14.1. Sơ đồ Deployment View

```mermaid
flowchart TD
    Client(["Client Browser / Postman"]) -->|"HTTP REST :3000"| Prod["Container/Process: order-producer (Node.js)"]
    Prod -->|"AMQP TCP :5672 (Persistent Msg)"| RMQ["Docker Container: rabbitmq-broker (rabbitmq:3.13-management-alpine)"]
    RMQ --- Vol[("Docker Volume: rabbitmq_data (/var/lib/rabbitmq)")]
    Admin(["Dev / Ops Browser"]) -->|"HTTP :15672 (Management UI)"| RMQ

    RMQ -->|"AMQP :5672 (Manual ACK)"| C1["Process/Container: inventory-consumer + Inventory DB"]
    RMQ -->|"AMQP :5672 (Manual ACK)"| C2["Process/Container: payment-consumer + Payment DB"]
    RMQ -->|"AMQP :5672 (Manual ACK)"| C3["Process/Container: notification-consumer"]
```

### 14.2. Các bước triển khai & lệnh thực tế
1. **Khởi động Message Broker (RabbitMQ thật):**
   ```bash
   docker compose -f 06-event-driven-architecture/broker-setup/docker-compose-rabbitmq.yml up -d
   docker ps --filter "name=rabbitmq-broker"
   ```
2. **Truy cập RabbitMQ Management Dashboard:** mở `http://localhost:15672` (tài khoản `admin` / `admin123` theo file compose), tạo/xác nhận Exchange, các Queue (`inventory-queue`, `payment-queue`, `notification-queue`) và **Dead Letter Exchange / DLQ** (`x-dead-letter-exchange`).
3. **Khởi chạy Producer & các Consumer độc lập** (hoặc chạy demo kiểm chứng vòng đời):
   ```bash
   node 06-event-driven-architecture/eda-full-lifecycle-demo.js
   # Hoặc chạy từng service/worker kết nối AMQP_URL=amqp://admin:admin123@localhost:5672
   ```
4. **Kiểm chứng triển khai:** gửi 1 đơn hàng, quan sát tốc độ Publish/Ack & trạng thái Queue trên `:15672`.

**Bản in Q14:** Các lệnh trên và/hoặc ảnh chụp **RabbitMQ Management UI (`:15672`)**.

---

## Câu 15 — Process View cho chức năng NHẬP DỮ LIỆU (Validate + Ghi dữ liệu)

Chọn use case: **Nhập đơn hàng mới (`POST /api/orders`)**. Phải làm rõ **2 chặng bắt buộc theo đề**: *(1) kiểm tra tính hợp lệ đầu vào*, *(2) quá trình ghi dữ liệu nếu hợp lệ*.

```mermaid
sequenceDiagram
    autonumber
    actor User as Khách hàng / Client
    participant API as order-producer (API + Validator)
    participant RMQ as RabbitMQ Broker (AMQP :5672)
    participant Con as inventory / payment Consumer
    participant DB as Consumer DB (Orders/Stock + processed_event_ids)
    participant DLQ as Dead Letter Queue (DLQ)

    User->>API: "1. POST /api/orders { orderId, userId, items, totalAmount }"
    API->>API: "2. Validate schema & business rules (Zod/Joi/JSON Schema)"
    alt Dữ liệu KHÔNG hợp lệ (vd: amount <= 0, items rỗng)
        API-->>User: "3a. HTTP 400 Bad Request { errors } (KHÔNG phát event)"
    else Dữ liệu HỢP LỆ
        API->>API: "3b. Sinh event OrderPlaced { eventId, correlationId, payload, timestamp }"
        API->>RMQ: "4. Publish vào Exchange (delivery_mode=2 persistent, Publisher Confirm)"
        RMQ-->>API: "5. Broker Confirm (đã ghi hàng đợi bền vững)"
        API-->>User: "6. HTTP 201 Created / 202 Accepted { orderId, eventId }"
        RMQ->>Con: "7. Deliver message (AMQP, autoAck=false)"
        Con->>Con: "8. Validate lại schema event & kiểm tra Idempotency (eventId)"
        alt Chưa xử lý & ghi DB thành công
            Con->>DB: "9a. Transaction: lưu nghiệp vụ + insert processed_event_ids(eventId)"
            Con->>RMQ: "10a. basic.ack (xóa message khỏi queue)"
        else Lỗi tạm thời (DB timeout)
            Con->>RMQ: "9b. Retry với Exponential Backoff (1s -> 2s -> 4s)"
        else Payload lỗi / vượt max retry
            Con->>DLQ: "9c. Route sang DLQ (nack requeue=false)"
        end
    end
```

*Chốt đúng 3 ý Process View (theo lưu ý Thầy Biên):*
- **Giá trị đầu vào cụ thể:** JSON `{ "orderId": "ORD-101", "userId": "U1", "items": [{"sku": "SP1", "qty": 2}], "totalAmount": 500000 }` → *Command / Input DTO*.
- **Công cụ & từng bước kiểm tra tính hợp lệ:**
  - *Tại Producer (Fast-fail đồng bộ):* dùng **Zod / Joi / JSON Schema** kiểm tra kiểu dữ liệu, trường bắt buộc (`orderId`, `userId`, `items.length > 0`), miền giá trị (`qty > 0`, `totalAmount > 0`), format email/phone. Sai → trả `HTTP 400` ngay, bảo vệ Broker khỏi rác.
  - *Tại Consumer (Defense in depth):* validate lại contract/schema sự kiện (tránh Poison Message) + kiểm tra `processed_event_ids` đảm bảo **Idempotency**.
- **Quá trình ghi dữ liệu & đầu ra:** Producer lưu trạng thái `PENDING` (hoặc qua Outbox) + phát `OrderPlaced` bền vững (Publisher Confirm + `persistent: true`) → trả `HTTP 201/202 { orderId, eventId, status: "ACCEPTED" }`. Consumer ghi kết quả vào DB riêng **trong cùng 1 transaction** với bảng `processed_event_ids` rồi mới gửi **`ACK`** về RabbitMQ.

---

## Câu 16 — Observability View (Logging, Tracing & Monitoring) cho EDA

Vì EDA chạy **bất đồng bộ qua Broker**, thách thức lớn nhất là **đứt gãy ngữ cảnh (context propagation)** — log của Producer và Consumer rời rạc không biết cùng thuộc 1 đơn hàng.

```mermaid
flowchart LR
    Prod["order-producer\n(Pino JSON Log + OTel SDK)"] -->|"AMQP Headers:\ntraceparent, correlationId, eventId"| RMQ["RabbitMQ Broker\n(:5672 / :15672 / :15692 metrics)"]
    RMQ -->|"Extract traceparent"| C1["inventory-consumer"]
    RMQ -->|"Extract traceparent"| C2["payment-consumer"]
    RMQ -->|"Extract traceparent"| C3["notification-consumer"]

    Prod -.->|"OTLP"| Jaeger["Jaeger / Tempo (Distributed Tracing)"]
    C1 -.->|"OTLP"| Jaeger
    C2 -.->|"OTLP"| Jaeger
    C3 -.->|"OTLP"| Jaeger

    Prod -.->|"JSON stdout"| LogAgg["Promtail/Fluent Bit -> Loki / ELK"]
    C1 -.->|"JSON stdout"| LogAgg
    C2 -.->|"JSON stdout"| LogAgg

    RMQ -.->|"rabbitmq_prometheus (/metrics)"| Prom["Prometheus"]
    Prom --> Graf["Grafana Dashboard (Queue Depth, Unacked, DLQ Count, Rate)"]
```

### Các bước thực hiện log, trace & monitor từ lúc phát sinh → lúc xử lý
1. **Khi phát sinh sự kiện (Producer):**
   - Sinh `correlationId` (nếu chưa có) và `eventId` duy nhất.
   - **Tracing:** OpenTelemetry SDK tạo root span (`order.place`), **inject** W3C `traceparent` + `correlationId` + `eventId` vào **AMQP Message Headers** (không chỉ body).
   - **Logging:** Ghi structured JSON log `{ eventId, correlationId, traceId, eventType: "OrderPlaced", status: "PUBLISHED" }`.
2. **Khi sự kiện đi qua Broker (RabbitMQ):**
   - Bật plugin `rabbitmq_prometheus` (`:15692/metrics`) để Prometheus thu thập các chỉ số sống còn: **Queue depth (messages ready)**, **Messages unacknowledged**, **Publish/Consume rate**, **Consumer count**, và **DLQ message count** (cảnh báo ngay khi `DLQ > 0`).
3. **Khi sự kiện được xử lý (Consumers):**
   - **Tracing:** **Extract** `traceparent` từ AMQP headers làm **parent context**, mở child span (`inventory.reserve`, `payment.charge`, `notification.send`) và gửi về Jaeger → nhìn thấy trọn vẹn 1 cây trace xuyên suốt cả phần đồng bộ lẫn bất đồng bộ!
   - **Logging:** Mọi log (`RECEIVED`, `PROCESSED`, `RETRY`, `MOVED_TO_DLQ`) đều in kèm `eventId`, `correlationId`, `traceId`, `durationMs`, `retryCount`.

### Câu lệnh xem kết quả giám sát
```bash
# 1. Kiểm tra số lượng tin tồn đọng trong mọi queue (kể cả DLQ)
docker exec rabbitmq-broker rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers

# 2. Xem log sự kiện của broker & services
docker logs -f rabbitmq-broker
docker logs order-producer | findstr "EVT-ORD"

# 3. Xem chỉ số Prometheus của RabbitMQ (nếu đã bật plugin rabbitmq_prometheus)
curl http://localhost:15692/metrics | findstr "rabbitmq_queue_messages"
```

**Bản in Q16:** Các lệnh giám sát trên + ảnh chụp **RabbitMQ Management UI (`:15672`)** (biểu đồ Queue/Rates), **Jaeger trace**, hoặc **Grafana Dashboard**.
