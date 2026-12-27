# 06. Lambda & Kappa Architecture — Ôn tập Câu 17 & Câu 18

> [!IMPORTANT]
> **Lưu ý trung thực về kho mã nguồn:** Hiện tại kho `SWArchitect_Final` chưa có thư mục demo code riêng cho Lambda/Kappa. Tài liệu này trình bày đúng **kiến trúc chuẩn công nghiệp với công cụ thật** (không workaround) cho cả **Lambda** và **Kappa**. Khi vào phòng thi, bạn chỉ cần chọn **1 trong 2** đúng với bài thực hành của lớp/nhóm mình và chuẩn bị bản in (giao diện nhập liệu, cây thư mục, giao diện báo cáo + dữ liệu thô) từ chính bài thực hành đó.

### Nên chọn Lambda hay Kappa?
| Tiêu chí | Lambda Architecture | Kappa Architecture |
| :--- | :--- | :--- |
| **Số luồng xử lý mã nguồn** | **2 nhánh song song** (Batch Layer + Speed Layer) → trùng lặp logic (Maintainability khó hơn). | **1 nhánh duy nhất** (Stream Layer đọc lại log bất biến khi cần tính lại) → đơn giản, dễ bảo trì. |
| **Độ chính xác** | Rất cao (Batch Layer quét lại toàn bộ raw data định kỳ sửa sai cho Speed Layer). | Phụ thuộc vào engine stream (Flink hỗ trợ *exactly-once* + watermarking + replay). |
| **Khi nào dùng** | Hệ thống lịch sử khổng lồ cần tách rõ xử lý lô nặng (Spark/Hadoop) và real-time nhẹ. | Hệ thống event-stream hiện đại có log lưu giữ đủ lâu (Kafka) muốn giảm chi phí duy trì 2 codebase. |

---

## Câu 17 — Đặc tính chất lượng, cách kiểm tra & Logical View (Lambda / Kappa)

### 17.1. Đặc tính chất lượng mong muốn đạt được (kèm Trade-offs)
- **Low-latency Real-time Analytics (Độ trễ thấp):** Báo cáo/dashboard cập nhật gần như tức thì (vài trăm ms – vài giây) qua Speed/Stream Layer.
- **High Throughput & Scalability:** Tiếp nhận hàng chục nghìn sự kiện/giây nhờ phân vùng (Partition) của Kafka và xử lý phân tán của Spark/Flink.
- **Fault Tolerance & Human-Fault Tolerance (Chịu lỗi + khả năng tính toán lại):** Dữ liệu thô được lưu **bất biến (Immutable append-only)**; nếu code tính báo cáo có bug, chỉ cần sửa code rồi **recompute/replay** lại từ dữ liệu thô.
- **Accuracy (Độ chính xác):** Lambda bảo đảm chính xác tuyệt đối qua Batch View; Kappa đạt *event-time processing* & *exactly-once* qua Flink checkpointing.
- **Trade-offs:** Chi phí hạ tầng Big Data cao (Kafka/Spark/Flink/HDFS/ClickHouse); Lambda tốn công bảo trì 2 codebase & logic hợp nhất truy vấn ở Serving Layer; Kappa đòi hỏi lưu trữ log dài hạn trên Kafka/Tiered Storage và cấu hình watermarking/state backend kỹ.

### 17.2. Công cụ & các bước kiểm tra đặc tính chất lượng
| Đặc tính | Công cụ thật | Các bước kiểm tra |
| :--- | :--- | :--- |
| **Throughput & Ingestion** | Kafka Producer script / `kafka-producer-perf-test.sh` / `k6` | Bắn luồng sự kiện liên tục (VD 5.000 msg/s), đo throughput, lag trên **Kafka UI / AKHQ** hoặc `kafka-consumer-groups --describe`. |
| **Low-latency (Real-time)** | Kafka timestamp vs Serving DB timestamp / Grafana | So sánh `event_timestamp` với thời gian bản ghi xuất hiện trên Serving DB (ClickHouse/Postgres/Redis) → kiểm tra độ trễ Speed Layer (< 2s). |
| **Accuracy (Đối chiếu dữ liệu)** | SQL query trực tiếp trên Raw Data / Batch vs Serving View | Chạy truy vấn `SUM/COUNT` đối chiếu số liệu trên báo cáo với dữ liệu thô gốc (raw events) xem có sai lệch hay trùng lặp không. |
| **Fault Tolerance / Replay** | Docker CLI / Flink Web UI / Kafka | Dừng 1 worker Flink/Spark khi đang chạy tải → bật lại xác nhận khôi phục từ checkpoint, không mất/trùng bản ghi. Thử reset offset Kafka (Kappa) hoặc chạy lại job Spark (Lambda) để kiểm chứng recompute. |

### 17.3. Sơ đồ Logical View — **Phương án A: Lambda Architecture**

```mermaid
flowchart LR
    Src(["Nguồn dữ liệu / UI nhập liệu"]) -->|"Producer (HTTP -> Kafka)"| Ing["Apache Kafka (Ingestion Log - Immutable Topic)"]

    subgraph Batch_Layer ["Batch Layer (Độ chính xác cao)"]
        Ing --> Raw[("HDFS / MinIO / S3 (Raw Immutable Data Lake - Parquet/JSON)")]
        Raw --> SparkB["Apache Spark Batch Job (Chạy định kỳ giờ/ngày)"]
        SparkB --> BView[("Batch View (ClickHouse / PostgreSQL)")]
    end

    subgraph Speed_Layer ["Speed Layer (Độ trễ thấp)"]
        Ing --> FlinkS["Apache Flink / Spark Structured Streaming (Windowing)"]
        FlinkS --> RView[("Real-time View (Redis / ClickHouse)")]
    end

    subgraph Serving_Layer ["Serving Layer"]
        BView --> Qry["Query / API Service (Merge Batch + Real-time)"]
        RView --> Qry
        Qry --> UI["Dashboard Báo cáo (Superset / Grafana / Web UI)"]
    end
```

### 17.4. Sơ đồ Logical View — **Phương án B: Kappa Architecture**

```mermaid
flowchart LR
    Src(["Nguồn dữ liệu / UI nhập liệu"]) -->|"Producer"| Kafka["Apache Kafka (Immutable Long-Retention Event Log)"]
    Kafka -->|"Stream v1 (Live)"| Flink1["Apache Flink Stream Processor (State + Checkpointing)"]
    Kafka -.->|"Replay từ offset=0 khi nâng cấp logic (v2)"| Flink2["Flink Job v2 (Song song -> Cutover)"]
    Flink1 --> Serving[("Serving Layer (ClickHouse / Elasticsearch / PostgreSQL)")]
    Flink2 -.-> Serving
    Serving --> API["Reporting API"] --> UI["Dashboard Báo cáo (Grafana / Superset / Web UI)"]
```

**Bản in Q17:** *(Lấy từ bài thực hành riêng của bạn)* Giao diện nhập liệu vào hệ thống + cây thư mục mã nguồn dự án Lambda/Kappa.

---

## Câu 18 — Process View cho chức năng XUẤT BÁO CÁO THỐNG KÊ

Chọn use case cụ thể: **Xuất báo cáo tổng doanh thu & số giao dịch theo cửa hàng trong khoảng thời gian `[t1, t2]`**.

```mermaid
sequenceDiagram
    autonumber
    actor User as Quản lý / Analyst
    participant UI as Reporting UI (Grafana / Web)
    participant API as Query / Serving API (FastAPI / Node.js)
    participant BV as Batch View (PostgreSQL / ClickHouse)
    participant RV as Real-time View (Redis / ClickHouse)
    participant Raw as Raw Store (MinIO / HDFS / Kafka)

    Note over Raw,RV: Dữ liệu thô TransactionEvent { txId, storeId, amount, ts } đã được nạp & tổng hợp sẵn
    User->>UI: "1. Chọn khoảng thời gian [00:00 -> hiện tại], storeId='S01', bấm Xuất báo cáo"
    UI->>API: "2. GET /api/reports/revenue?storeId=S01&from=t1&to=t2"
    par Truy vấn song song (Lambda) — (Với Kappa chỉ query 1 Serving View)
        API->>BV: "3a. SELECT SUM(amount), COUNT(*) từ Batch View [t1 -> last_batch_ts]"
        BV-->>API: "4a. { revenue: 120.000.000, count: 400 } (dữ liệu chốt lịch sử)"
    and
        API->>RV: "3b. Lấy số liệu cửa sổ mới nhất [last_batch_ts -> t2]"
        RV-->>API: "4b. { revenue: 15.500.000, count: 52 } (dữ liệu real-time)"
    end
    API->>API: "5. Merge kết quả (cộng tổng, tránh trùng ở mốc cắt last_batch_ts)"
    API-->>UI: "6. HTTP 200 ReportResult { totalRevenue: 135.500.000, totalTx: 452, avg }"
    UI-->>User: "7. Hiển thị biểu đồ, bảng thống kê & nút đối chiếu dữ liệu thô"
```

*Chốt 3 ý Process View (theo lưu ý Thầy Biên):*
- **Dữ liệu đầu vào cụ thể:**
  - Tham số truy vấn báo cáo: `{ storeId: "S01", from: "2026-12-28T00:00:00Z", to: "2026-12-28T10:30:00Z" }` (*Report Query DTO*).
  - Dữ liệu sự kiện thô nền tảng (raw event): `{ txId: "TX-99", storeId: "S01", amount: 350000, ts: "2026-12-28T10:29:15Z" }` (*Immutable Event*).
- **Biến đổi & công cụ:**
  - *Lambda:* Batch job (**Spark**) đã gom các bản ghi lịch sử thành `Batch View`; Speed job (**Flink/Spark Streaming**) gom cửa sổ thời gian gần nhất thành `Real-time View`; **Serving API** truy vấn song song và **hợp nhất (merge)** theo mốc thời gian cắt `last_batch_ts` để không đếm thiếu/trùng.
  - *Kappa:* 1 job **Flink** duy nhất cập nhật bảng tổng hợp trên **ClickHouse/PostgreSQL**, Serving API chỉ cần 1 câu `SELECT`.
- **Giá trị đầu ra cụ thể:** JSON / bảng báo cáo `{ storeId: "S01", totalRevenue: 135500000, totalTx: 452, avgOrderValue: 299778 }` (*Report View Model*).

**Bản in Q18:** *(Lấy từ bài thực hành riêng của bạn)* Giao diện báo cáo thống kê **và** giao diện hiển thị dữ liệu thô của báo cáo (để giảng viên đối chiếu số liệu).
