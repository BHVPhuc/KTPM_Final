# 04. Event Sourcing & CQRS — Ôn tập Câu 9 đến Câu 12

> *Bám sát mã nguồn thật (zero-workaround: 2 file SQLite thật + 2 HTTP server thật) tại [05-event-sourcing-cqrs/](../../05-event-sourcing-cqrs/README.md).*

Các thành phần thật trong kho:
- **`command-service/server.js` (`:5001`)**: Write Model nhận Commands (`CreateWallet`, `DepositMoney`, `WithdrawMoney`).
- **`shared/wallet-aggregate.js`**: Domain Aggregate kiểm tra Business Invariants (chống thấu chi) và hàm `apply(event)`.
- **`shared/event-store.js` → `event-store.db`**: Append-only log (`event_stream` với `UNIQUE(stream_id, version)` + bảng `snapshots`).
- **`projector/projector.js`**: Chiếu (project) các sự kiện sang Read Model & chạy Event Replay.
- **`shared/read-db.js` → `read-model.db`**: Bảng phẳng `wallet_summary_view` & `transaction_audit_view`.
- **`query-service/server.js` (`:5002`)**: Read Model phục vụ `GET /api/wallets`, `GET /api/wallets/:id`, `GET /api/wallets/:id/audit`.

---

## Câu 9 — Đặc tính chất lượng, cách kiểm tra & Logical View

### 9.1. Đặc tính chất lượng mong muốn đạt được (kèm Trade-offs)
- **Auditability & Immutability (Truy vết tuyệt đối):** Mọi thay đổi được lưu nối tiếp như sổ cái kế toán, cấm `UPDATE`/`DELETE`; biết chính xác *ai làm gì, lúc nào, vì sao*.
- **Temporal Query & Time-travel (Du hành thời gian):** Tái tạo được trạng thái của ví tại bất kỳ `version` hay thời điểm nào trong quá khứ.
- **Fault Recovery / Recomputability:** Nếu Read DB bị hỏng/xóa hoặc cần báo cáo mới, chỉ cần **Replay** từ Event Store bất biến để dựng lại 100%.
- **Read/Write Scalability (khi kết hợp CQRS):** Tách nhánh Ghi (`:5001`) và Đọc (`:5002`); Read DB làm phẳng để truy vấn `O(1)` không `JOIN`.
- **Data Integrity (Chống xung đột đồng thời):** Dùng **Optimistic Concurrency Control (OCC)** qua ràng buộc `UNIQUE(stream_id, version)`.
- **Trade-offs:** Tăng độ phức tạp kiến trúc (2 DB + Projector), chấp nhận **Eventual Consistency** (độ trễ đồng bộ Write → Read), phải xử lý **Event Versioning/Schema Evolution** và **Snapshotting** khi stream quá dài.

### 9.2. Phương pháp kiểm tra (khớp 5 bước trong `demo-real-cqrs-eventsourcing.js`)
1. **Kiểm tra Business Invariant:** Gửi Command rút 50.000.000đ khi số dư chỉ có 1.200.000đ → xác nhận trả `HTTP 400` và không sinh thêm dòng nào trong `event_stream`.
2. **Kiểm tra OCC:** Giả lập 2 tiến trình ghi cùng `expectedVersion = 2` → SQLite chặn bởi `UNIQUE(stream_id, version)`, trả lỗi xung đột (`HTTP 409 Conflict`).
3. **Kiểm tra hiệu năng Read Model (CQRS):** Gọi `GET /api/wallets/:id` → đọc trực tiếp 1 dòng từ `wallet_summary_view` (`O(1)`).
4. **Kiểm tra Snapshot:** Lưu snapshot tại version 3, nạp lại Aggregate → chỉ đọc snapshot + các event `version > 3`.
5. **Kiểm tra Disaster Recovery (Event Replay):** Xóa sạch `read-model.db` (kiểm tra `GET` trả `404`), kích hoạt Replay từ `event-store.db` → Read Model phục hồi nguyên vẹn 100% (thực nghiệm: 5 sự kiện trong `33ms`).

### 9.3. Sơ đồ Logical View

```mermaid
flowchart LR
    Client(["Client / UI / Postman"]) -->|"POST Commands :5001"| Cmd["command-service (Node.js HTTP Server)"]
    Cmd --> Agg["WalletAggregate (wallet-aggregate.js - Kiểm tra Invariant & Fold)"]
    Agg --> ES["EventStore (event-store.js -> event-store.db, OCC UNIQUE)"]
    ES -->|"Stream sự kiện mới"| Proj["WalletProjector (projector.js - Đồng bộ & Replay)"]
    Proj --> RDB["ReadDatabase (read-db.js -> read-model.db, Materialized Views)"]
    Client -.->|"GET Queries :5002"| Qry["query-service (Node.js HTTP Server)"]
    Qry -.->|"Đọc O(1) không JOIN"| RDB
```

*Chú ý trả lời câu hỏi vặn:* "Nếu nhập sai số tiền thì sửa thế nào khi cấm `UPDATE`/`DELETE`?" → Ghi thêm **Compensating Event (Sự kiện bù trừ)** như `MoneyCorrectionApplied`, giữ nguyên lịch sử gốc.

**Bản in Q09:** Giao diện nhập liệu/gửi Command (`:5001`) và cây thư mục `05-event-sourcing-cqrs/`.

---

## Câu 10 — Deployment View & các bước triển khai

### 10.1. Sơ đồ Deployment View

```mermaid
flowchart TD
    Client(["Web Browser / Postman / curl"])
    Client -->|"HTTP POST /api/wallets... :5001"| CmdNode["Process/Container: command-service (Node.js :5001)"]
    Client -->|"HTTP GET /api/wallets... :5002"| QryNode["Process/Container: query-service (Node.js :5002)"]

    CmdNode -->|"SQLite File I/O (node:sqlite)"| ESFile[("event-store.db (Persistent Volume / Disk)")]
    ProjNode["Process/Container: projector-worker (Node.js)"] -->|"Đọc sự kiện mới"| ESFile
    ProjNode -->|"Cập nhật bảng View"| RDBFile[("read-model.db (Persistent Volume / Disk)")]
    QryNode -->|"SQLite Read-Only Query"| RDBFile
```

*Ghi chú khi lên Production:* Thay SQLite cục bộ bằng **EventStoreDB** hoặc **PostgreSQL** cho Event Store (TCP `:5432`/`:2113`), và **PostgreSQL / Elasticsearch / MongoDB / Redis** cho Read DB; thêm **RabbitMQ/Kafka** giữa Event Store và Projector (mẫu Outbox) để đảm bảo tách rời tiến trình và HA.

### 10.2. Các bước triển khai & lệnh thực tế
1. Cài đặt **Node.js** hỗ trợ `node:sqlite` (Node 22+) hoặc dựng container EventStoreDB/Postgres.
2. Khởi chạy lần lượt Write Service (`:5001`), Projector Worker và Read Service (`:5002`) — các bảng trong `event-store.db` và `read-model.db` tự khởi tạo qua `initSchema()`.
   ```bash
   # Cách 1: Chạy kịch bản demo tự động 5 giai đoạn
   node 05-event-sourcing-cqrs/demo-real-cqrs-eventsourcing.js

   # Cách 2: Chạy từng tiến trình riêng biệt (3 terminals)
   node 05-event-sourcing-cqrs/command-service/server.js   # Port 5001
   node 05-event-sourcing-cqrs/projector/projector-worker.js
   node 05-event-sourcing-cqrs/query-service/server.js     # Port 5002
   ```
3. Kiểm chứng sau triển khai: gửi `POST` tạo ví tới `:5001`, sau đó `GET http://localhost:5002/api/wallets`.

**Bản in Q10:** Các câu lệnh khởi chạy trên (hoặc giao diện Docker/Cloud nếu bạn đóng gói container).

---

## Câu 11 — Process View cho chức năng XUẤT MỘT DANH SÁCH

Chọn use case cụ thể có sẵn trong `query-service/server.js`: **Lấy danh sách tất cả các ví (`GET /api/wallets`)** (hoặc danh sách lịch sử kiểm toán giao dịch **`GET /api/wallets/:id/audit`**).

```mermaid
sequenceDiagram
    autonumber
    actor User as Người dùng / Client
    participant Qry as query-service (Node.js :5002)
    participant RDB as read-model.db (wallet_summary_view)

    Note over RDB: Tiền điều kiện: Projector đã chiếu sự kiện từ event-store.db sang read-model.db từ trước
    User->>Qry: "1. HTTP GET /api/wallets (hoặc /api/wallets/WAL-VN-888/audit)"
    Qry->>Qry: "2. Parse URL route & method (req.method === 'GET')"
    Qry->>RDB: "3. readDb.getAllWallets() -> SELECT * FROM wallet_summary_view"
    RDB-->>Qry: "4. Trả về mảng bản ghi đã làm phẳng (rows)"
    Qry->>Qry: "5. Đóng gói JSON { success: true, total, data: wallets }"
    Qry-->>User: "6. HTTP 200 OK (JSON danh sách ví)"
```

*Chốt đúng 3 ý Process View của Thầy Biên:*
- **Giá trị đầu vào cụ thể:** HTTP request `GET http://localhost:5002/api/wallets` (không có body; với audit trail có tham số đường dẫn `walletId = "WAL-VN-888"`) → tương ứng khái niệm **Query**.
- **Biến đổi & công nghệ:** `query-service/server.js` (Node.js `http`) định tuyến yêu cầu, gọi `ReadDatabase.getAllWallets()` truy vấn SQL phẳng trong `read-model.db` (tuyệt đối **không đọc lại `event-store.db`** hay tính tổng lại từ lịch sử). Nếu danh sách ví cần lọc/phân trang, xử lý trực tiếp bằng `WHERE`/`LIMIT`/`OFFSET` trên bảng view đã đánh index.
- **Giá trị đầu ra cụ thể:** `HTTP 200` với payload:
  ```json
  {
    "success": true,
    "total": 1,
    "data": [{ "wallet_id": "WAL-VN-888", "owner": "Nguyễn Văn An", "balance": 1200000, "version": 3 }]
  }
  ```
  → tương ứng khái niệm **Read Model / View Model (DTO)**.

*(Nhấn mạnh thêm khi vấn đáp: Vì dữ liệu lấy từ Read Model đồng bộ bất đồng bộ qua Projector nên chấp nhận **Eventual Consistency** nhẹ đổi lại tốc độ đọc `O(1)`.)*

**Bản in Q11:** Giao diện xem danh sách (màn hình bảng danh sách ví hoặc kết quả JSON `GET /api/wallets` & `/audit`).

---

## Câu 12 — Sơ đồ lưu trữ, Luồng dữ liệu đầu→cuối & Cơ chế tái tạo trạng thái

### 12.1. Sơ đồ lưu trữ (Storage View)

```mermaid
erDiagram
    EVENT_STREAM {
        integer event_id PK "AUTOINCREMENT (thứ tự toàn cục)"
        text stream_id "Mã Aggregate (vd: WAL-VN-888)"
        text stream_type "Loại thực thể (vd: Wallet)"
        integer version "Số phiên bản (UNIQUE cùng stream_id)"
        text event_type "WalletCreated / MoneyDeposited / ..."
        text payload "JSON dữ liệu sự kiện"
        text metadata "JSON metadata (user, correlationId)"
        text timestamp "ISO-8601 UTC"
    }
    SNAPSHOTS {
        text stream_id PK "Mã Aggregate"
        integer version "Phiên bản tại lúc chụp snapshot"
        text state "JSON trạng thái tổng hợp"
        text timestamp "ISO-8601 UTC"
    }
    WALLET_SUMMARY_VIEW {
        text wallet_id PK "Trong read-model.db"
        text owner
        integer balance
        integer last_version
        text updated_at
    }
    TRANSACTION_AUDIT_VIEW {
        integer id PK "Trong read-model.db"
        text wallet_id
        text event_type
        integer amount
        text description
        integer version
        text timestamp
    }
    EVENT_STREAM ||--o| SNAPSHOTS : "tối ưu nạp Aggregate"
    EVENT_STREAM ||--o{ WALLET_SUMMARY_VIEW : "Projector chiếu thành"
    EVENT_STREAM ||--o{ TRANSACTION_AUDIT_VIEW : "Projector chiếu thành"
```

### 12.2. Công cụ & các bước cài đặt sơ đồ lưu trữ
- **Công cụ:** `node:sqlite` (`DatabaseSync`) trong demo, hoặc **PostgreSQL / EventStoreDB** khi production.
- **Bước 1:** Tạo file DB tách biệt `event-store.db` (Write) và `read-model.db` (Read).
- **Bước 2:** Chạy DDL tạo bảng `event_stream` kèm **ràng buộc sống còn `UNIQUE(stream_id, version)`** (đảm bảo OCC chống ghi đè).
- **Bước 3:** Tạo index `CREATE INDEX IF NOT EXISTS idx_stream_lookup ON event_stream(stream_id, version);` để tăng tốc truy vấn theo stream.
- **Bước 4:** Tạo bảng `snapshots` (`stream_id` làm khóa chính lưu bản chụp mới nhất).
- **Bước 5:** Trên `read-model.db`, tạo các bảng phẳng tối ưu theo từng màn hình truy vấn (`wallet_summary_view`, `transaction_audit_view`).

### 12.3. Sơ đồ luồng dữ liệu từ trạng thái ban đầu → trạng thái cuối cùng

```mermaid
flowchart LR
    S0["State 0 (Ban đầu)\n{ balance: 0, v: 0 }"]
    -->|"E1: WalletCreated\n+500.000đ"| S1["State 1\n{ balance: 500.000đ, v: 1 }"]
    -->|"E2: MoneyDeposited\n+1.000.000đ"| S2["State 2\n{ balance: 1.500.000đ, v: 2 }"]
    -->|"E3: MoneyWithdrawn\n-300.000đ"| S3["State 3 (Snapshot)\n{ balance: 1.200.000đ, v: 3 }"]
    -->|"E4: Command rút 50tr\n(BỊ CHẶN bởi Invariant)"| Reject["HTTP 400 (Không ghi event)"]
    S3 -->|"E4..En tiếp theo"| SF["State cuối cùng\nFold(Snapshot, Events > v3)"]
```

### 12.4. Cơ chế tái tạo trạng thái hiện tại & các bước thực hiện
- **Nguyên lý toán học (Fold / Left-Reduce):**
  $$\text{CurrentState} = \text{Fold}(\text{InitialState},\ [E_1, E_2, \dots, E_n])$$
  Mỗi sự kiện $E_i$ đi qua hàm thuần túy `apply(state, event)` của `WalletAggregate` để chuyển sang trạng thái mới.
- **Tối ưu bằng Snapshot (tránh đọc hàng trăm nghìn event):**
  $$\text{CurrentState} = \text{Fold}(\text{Snapshot}_{k},\ [E_{k+1}, \dots, E_n])$$
- **Hai trường hợp tái tạo thật:**
  1. **Tái tạo Aggregate (Write side):** Đọc snapshot mới nhất của `stream_id` từ bảng `snapshots` → đọc tiếp các dòng `event_stream` có `version > snapshot.version` sắp xếp `ORDER BY version ASC` → gọi `apply()` từng event.
  2. **Tái tạo Read Model (Disaster Recovery / Replay):** Xóa/truncate các bảng trong `read-model.db` → đọc toàn bộ `event_stream ORDER BY event_id ASC` từ `event_id = 1` → chạy lại `WalletProjector.project(event)` để dựng lại toàn bộ view.
- **Công cụ & bước thực hiện:** Chạy bằng `shared/event-store.js`, `shared/wallet-aggregate.js`, `projector/projector.js`, hoặc kiểm chứng ngay bằng lệnh:
  ```bash
  node 05-event-sourcing-cqrs/demo-real-cqrs-eventsourcing.js
  node 05-event-sourcing-cqrs/replay-snapshot-demo/demo-replay-and-snapshot.js
  ```

*(Câu 12 không bắt buộc bản in theo đề, nhưng nắm chắc schema SQL `UNIQUE(stream_id, version)` và ví dụ số dư 500k → 1.500k → 1.200k là ăn trọn điểm.)*
