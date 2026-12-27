# 01. Microservices — Ôn tập Câu 1 đến Câu 5

> *Bám sát mã nguồn thực tế trong [03-microservices-k8s-mesh/](../../03-microservices-k8s-mesh/) và [01-quality-attributes/](../../01-quality-attributes/).*

Trong repo có **2 cấp độ hệ thống Microservices thật** để làm ví dụ nhất quán khi thi:
1. **Cụm 4 dịch vụ E-Commerce Node.js** (`03-microservices-k8s-mesh/services/`): `auth-service:4001`, `catalog-service:4002`, `order-service:4003`, `payment-service:4004`, Dockerfile Multi-stage, K8s manifests, Istio YAML, Prometheus + Grafana.
2. **Google Cloud Online Boutique (11 Microservices đa ngôn ngữ)** (`03-microservices-k8s-mesh/microservices-demo/`): `frontend` (Go), `productcatalogservice` (Go), `currencyservice` (Node.js), `cartservice` (C# .NET + `redis-cart:6379`), `checkoutservice` (Go), `paymentservice` (Node.js), `shippingservice` (Go), `emailservice` (Python), `recommendationservice` (Python), `adservice` (Java), `loadgenerator` (Python Locust).

> **Mẹo phòng thi:** Chọn 1 hệ thống làm trục chính khi vẽ để khỏi rối (Online Boutique rất mạnh cho gRPC/polyglot; cụm 4 services rất gọn, dễ nhớ port và kết hợp trực tiếp `k8s/`, `istio/`, `observability/`).

---

## Câu 1 — Đặc tính chất lượng, cách kiểm tra, Deployment View & các bước triển khai

### 1.1. Đặc tính chất lượng mong muốn đạt được (kèm Trade-offs)
- **Scalability (Mở rộng độc lập):** Scale riêng dịch vụ chịu tải cao (`order-service` hoặc `currencyservice`) thay vì scale cả monolith.
- **Fault Isolation (Cô lập lỗi):** `payment-service` hoặc `adservice` sập không kéo sập `catalog-service` xem hàng.
- **Independent Deployment & Maintainability:** Mỗi service tách Bounded Context + Database riêng, deploy độc lập không ảnh hưởng service khác.
- **Polyglot Technology:** Dùng đúng ngôn ngữ/DB cho từng bài toán (Go hiệu năng cao, Python gợi ý, C# + Redis giỏ hàng).
- **Đánh đổi (Trade-offs):** Tăng độ trễ mạng (HTTP/gRPC thay vì in-process call), khó đảm bảo ACID xuyên service (phải dùng Saga/Eventual Consistency), chi phí vận hành cao (Docker/K8s/Istio/Observability).

### 1.2. Công cụ & các bước kiểm tra đặc tính chất lượng
| Đặc tính | Công cụ thật | Các bước kiểm tra |
| :--- | :--- | :--- |
| **Scalability / Latency** | `k6` (`01-quality-attributes/scalability-test/k6/`), `Locust` (`loadgenerator`) | Bước 1: Chạy `baseline.js` (tải thường) ghi p50/p95/p99, RPS. Bước 2: Chạy `stress.js`/`spike.js` tăng tải đột biến. Bước 3: Kiểm tra lỗi HTTP 5xx < 0.1%, p95 đạt ngưỡng & HPA tự tăng Pod. |
| **Fault Isolation** | Docker CLI / `kubectl` + `curl` / trình duyệt | Bước 1: Đang chạy tải, dừng riêng `notification`/`adservice`/`payment-service` (`docker stop` hoặc `kubectl scale --replicas=0`). Bước 2: Gửi request xem danh mục vẫn HTTP 200 (graceful degradation). |
| **Independent Deployment** | Docker Compose / `kubectl` | Sửa 1 service, chỉ rebuild + restart/rollout đúng service đó; kiểm tra uptime các service còn lại không gián đoạn. |
| **Security (cơ bản)** | `Semgrep`/SAST, OWASP ZAP, `curl` | Quét lỗ hổng mã nguồn & gửi request thiếu JWT để kiểm tra `HTTP 401`. |

### 1.3. Sơ đồ Deployment View (Docker / Kubernetes + Istio)

```mermaid
flowchart TD
    Client(["Client Browser / Locust"]) -->|"HTTP/HTTPS :80 / :443 / :8080"| Ingress["Ingress Gateway / API Gateway (Nginx / Istio Gateway)"]

    subgraph K8s_Cluster ["Kubernetes Cluster / Docker Network (micro-network)"]
        Ingress -->|"HTTP REST :4001"| Auth["Pod: auth-service (Node.js Container + Envoy Sidecar)"]
        Ingress -->|"HTTP REST :4002"| Cat["Pod: catalog-service (Node.js Container + Envoy Sidecar)"]
        Ingress -->|"HTTP REST :4003"| Ord["Pod: order-service (Node.js Container + Envoy Sidecar)"]
        Ingress -->|"HTTP REST :4004"| Pay["Pod: payment-service (Node.js Container + Envoy Sidecar)"]

        Ord -->|"HTTP / gRPC (mTLS)"| Cat
        Ord -->|"HTTP / gRPC (mTLS)"| Pay

        Auth --- AuthDB[("Auth DB (SQLite/Postgres)")]
        Cat --- CatDB[("Catalog DB")]
        Ord --- OrdDB[("Order DB")]
        Pay --- PayDB[("Payment DB")]
    end
```

*Ghi chú nếu vẽ theo Online Boutique:* `Browser --HTTP :8080--> frontend (Go container)` → gọi **gRPC (HTTP/2 + Protobuf)** qua mạng Docker/K8s nội bộ tới `productcatalogservice:3550` (Go), `currencyservice:7000` (Node.js), `cartservice:7070` (C# + TCP `:6379` `redis-cart`), `checkoutservice:5050` (Go), `paymentservice:50051` (Node.js), `shippingservice:50051` (Go), `emailservice:8080` (Python), `recommendationservice:8080` (Python), `adservice:9555` (Java).

### 1.4. Các bước triển khai & lệnh thực tế
1. **Build container image tối ưu** (Multi-stage trong `docker/Dockerfile.multistage`, chạy non-root user `appuser`).
2. **Triển khai cục bộ bằng Docker Compose:**
   ```bash
   docker compose -f 03-microservices-k8s-mesh/docker/docker-compose.yml up -d --build
   # Hoặc Online Boutique (12 containers):
   docker compose -f 03-microservices-k8s-mesh/microservices-demo/docker-compose.yml up -d
   docker compose ps
   ```
3. **Triển khai lên Kubernetes + Istio (môi trường cluster):**
   ```bash
   kubectl apply -f 03-microservices-k8s-mesh/k8s/order-deployment.yaml
   kubectl apply -f 03-microservices-k8s-mesh/istio/canary-traffic-routing.yaml
   kubectl apply -f 03-microservices-k8s-mesh/istio/circuit-breaking.yaml
   kubectl get pods,svc,hpa
   ```
4. **Kiểm tra sau triển khai:** `curl http://localhost:4002/products`, `curl http://localhost:4003/metrics`, hoặc mở `http://localhost:8080`.
5. **Kiểm tra đặc tính chất lượng bằng `k6`:**
   ```bash
   k6 run 01-quality-attributes/scalability-test/k6/baseline.js
   k6 run 01-quality-attributes/scalability-test/k6/stress.js
   ```

**Bản in Q01:** Giao diện hệ thống (`:8080` / API), lệnh kiểm tra chất lượng (`k6`), lệnh triển khai (`docker compose` / `kubectl`).

---

## Câu 2 — Logical View, Inter-Service Communication & Process View (1 Use Case)

### 2.1. Sơ đồ Logical View & công cụ cài đặt

```mermaid
flowchart TD
    User(["Khách hàng (Web Browser)"]) -->|"HTTP :8080"| FE["frontend (Go) - API Gateway / BFF, HTML template, Cookie session"]
    FE -->|"gRPC :3550"| Cat["productcatalogservice (Go) - Danh mục & tìm kiếm SP"]
    FE -->|"gRPC :7000"| Cur["currencyservice (Node.js) - Quy đổi tiền tệ"]
    FE -->|"gRPC :7070"| Cart["cartservice (C# .NET) - Quản lý giỏ hàng"]
    FE -->|"gRPC :8080"| Rec["recommendationservice (Python) - Gợi ý SP"]
    FE -->|"gRPC :9555"| Ad["adservice (Java) - Quảng cáo ngữ cảnh"]
    FE -->|"gRPC :5050"| Chk["checkoutservice (Go) - Saga Orchestrator đặt hàng"]
    Cart -->|"TCP :6379"| Redis[("redis-cart (Redis) - Lưu giỏ hàng theo userId")]
    Chk -->|"gRPC"| Cart
    Chk -->|"gRPC :50051"| Ship["shippingservice (Go) - Tính phí & tạo vận đơn"]
    Chk -->|"gRPC :50051"| Pay["paymentservice (Node.js) - Xử lý thẻ"]
    Chk -->|"gRPC :8080"| Mail["emailservice (Python) - Gửi email xác nhận"]
```

### 2.2. Giải thích Inter-Service Communication
- **Giao thức đồng bộ (Synchronous):**
  - *Online Boutique:* **gRPC trên HTTP/2 + Protocol Buffers (nhị phân)** theo file hợp đồng `.proto` dùng chung → serialize nhỏ hơn, nhanh hơn JSON, hỗ trợ strong typing đa ngôn ngữ (Go gọi Node.js/C#/Python/Java).
  - *Cụm 4 services (`services/`):* **REST/HTTP + JSON** (`order-service` gọi `http://catalog-service:3000` và `http://payment-service:3000`).
- **Service Discovery:** Không hardcode IP pod; gọi qua tên DNS nội bộ của **Docker DNS** hoặc **Kubernetes CoreDNS** (`ClusterIP`).
- **Kiểm soát lỗi liên dịch vụ:** Timeout, retry, và Istio `DestinationRule` Circuit Breaker (`circuit-breaking.yaml`) để tránh lỗi dây chuyền (Cascading Failure).
- **Database-per-Service:** `checkoutservice` muốn lấy giỏ hàng **bắt buộc** gọi gRPC `GetCart()` tới `cartservice`, không được truy cập trực tiếp `redis-cart`.

### 2.3. Process View cho Use Case: Đặt hàng (`Place Order`)

```mermaid
sequenceDiagram
    autonumber
    actor U as Khách hàng
    participant FE as frontend (Go)
    participant CHK as checkoutservice (Go)
    participant CART as cartservice (C#) + Redis
    participant CAT as productcatalogservice (Go)
    participant CUR as currencyservice (Node.js)
    participant SHIP as shippingservice (Go)
    participant PAY as paymentservice (Node.js)
    participant MAIL as emailservice (Python)

    U->>FE: "POST /cart/checkout (Input: address, email, creditCard, user_currency)"
    FE->>CHK: "gRPC PlaceOrder(PlaceOrderRequest)"
    CHK->>CART: "GetCart(user_id)"
    CART-->>CHK: "Cart { items: [product_id, qty] }"
    loop Từng item trong giỏ
        CHK->>CAT: "GetProduct(product_id)"
        CAT-->>CHK: "Product { price_usd }"
        CHK->>CUR: "Convert(price_usd, user_currency)"
        CUR-->>CHK: "Money đã quy đổi"
    end
    CHK->>SHIP: "GetQuote(address, items)"
    SHIP-->>CHK: "shipping_cost"
    CHK->>PAY: "Charge(total_amount, creditCard)"
    PAY-->>CHK: "transaction_id"
    CHK->>SHIP: "ShipOrder(address, items)"
    SHIP-->>CHK: "shipping_tracking_id"
    CHK->>CART: "EmptyCart(user_id)"
    CHK->>MAIL: "SendOrderConfirmation(email, order)"
    CHK-->>FE: "PlaceOrderResponse { order_id, shipping_tracking_id, items }"
    FE-->>U: "HTTP 200 HTML trang xác nhận đơn hàng"
```

*Chốt 3 ý Process View theo lưu ý Thầy Biên:*
- **Đầu vào cụ thể:** Form checkout `{ user_id, email, street_address, credit_card_number, user_currency }` → *PlaceOrderRequest DTO*.
- **Biến đổi:** `frontend` đọc session cookie & map sang protobuf; `checkoutservice` điều phối tính tổng giá, quy đổi tiền tệ, tính ship, trừ tiền, tạo vận đơn, làm rỗng giỏ, gửi mail.
- **Đầu ra cụ thể:** `{ order_id, shipping_tracking_id, shipping_cost, items }` → *OrderResult* render thành trang HTML xác nhận.

**Bản in Q02:** Giao diện các bước của use case Đặt hàng **và dự phòng** đoạn mã/lệnh cài đặt nguồn (theo lưu ý Mẫu 2 trang 5 của PDF).

---

## Câu 3 — Security View & Scalability View

### 3.1. Sơ đồ Security View

```mermaid
flowchart TD
    Ext(["Internet User / Attacker"]) -->|"HTTPS / TLS 1.3 :443"| WAF["API Gateway / Ingress / WAF (Rate Limit, TLS Termination)"]
    WAF -->|"Kiểm tra JWT"| Auth["auth-service (Node.js) - Cấp/Verify JWT, Hash password"]
    subgraph Trust_Boundary ["Zero-Trust Service Mesh Boundary (Istio + K8s)"]
        direction LR
        App1["order-service (Non-root appuser)"] <-->|"localhost"| P1["Envoy Sidecar"]
        P1 <-->|"mTLS (X.509 cert tự xoay vòng)"| P2["Envoy Sidecar"]
        P2 <-->|"localhost"| App2["payment-service (Non-root appuser)"]
        AuthPolicy["Istio AuthorizationPolicy (RBAC cho phép service nào gọi service nào)"] -.-> P1
        AuthPolicy -.-> P2
    end
    Secrets["K8s Secrets / Env (JWT_SECRET, DB creds)"] -.-> App1
    Secrets -.-> Auth
    WAF --> P1
```

*Điểm bảo mật từng tầng (công cụ thật):*
- **Edge/Mạng:** TLS 1.3 tại Ingress/Gateway, Rate Limiting chống brute-force/DDoS, WAF chặn SQLi/XSS.
- **Xác thực/Phân quyền người dùng:** `auth-service` (`:4001`) xác thực và cấp **JWT**; thiếu/sai token trả `HTTP 401/403`.
- **Giao tiếp nội bộ (Zero Trust):** **Istio mTLS** (Envoy Sidecar tự cấp chứng chỉ X.509, mã hóa hai chiều) + `AuthorizationPolicy` giới hạn chỉ `order-service` mới được gọi `payment-service`.
- **Container hardening:** `Dockerfile.multistage` dùng image `alpine` tối giản + tạo user thường `appuser` (non-root) để giảm bề mặt CVE.
- **Bí mật & Dữ liệu:** `K8s Secrets` (không commit secret vào Git), DB cô lập trong private network, mã hóa at-rest.

### 3.2. Sơ đồ Scalability View

```mermaid
flowchart TD
    Load(["Lưu lượng tăng đột biến (k6 / Locust)"]) --> LB["Ingress / Load Balancer (Nginx / Cloud LB)"]
    LB --> Svc["Kubernetes Service (ClusterIP - Round Robin)"]
    subgraph AutoScaling ["Horizontal Scaling (Stateless Pods)"]
        Svc --> P1["order-service Pod 1"]
        Svc --> P2["order-service Pod 2"]
        Svc --> PN["order-service Pod N (tự tạo khi CPU > 70%)"]
    end
    Metrics["metrics-server (Thu thập CPU/RAM Pods)"] --> HPA["HorizontalPodAutoscaler (HPA: min=2, max=10)"]
    HPA -.->|"Điều chỉnh replicas"| AutoScaling
    AutoScaling --> Cache["Redis Cache / Cluster (Giảm tải DB)"]
    AutoScaling --> DB["Primary DB (Write) -> Read Replicas (Read)"]
```

### 3.3. Các lệnh thiết lập và thực hiện mở rộng
```bash
# Triển khai deployment kèm requests/limits CPU (bắt buộc cho HPA)
kubectl apply -f 03-microservices-k8s-mesh/k8s/order-deployment.yaml

# Thiết lập tự động mở rộng (HPA)
kubectl autoscale deployment order-service --cpu-percent=70 --min=2 --max=10

# Mở rộng thủ công khi biết trước chiến dịch Flash Sale
kubectl scale deployment order-service --replicas=5

# Theo dõi trạng thái HPA & Pods
kubectl get hpa -w
kubectl get pods -l app=order-service

# Bắn tải kiểm chứng việc scale
k6 run 01-quality-attributes/scalability-test/k6/stress.js
```

**Bản in Q03:** Giao diện/bằng chứng bảo mật (Kiali mTLS / phản hồi 401/JWT / báo cáo SAST) + lệnh `kubectl autoscale`, `kubectl scale`, `kubectl get hpa`, file `k8s/order-deployment.yaml`.

---

## Câu 4 — Observability View (Logging, Tracing & Metrics)

```mermaid
flowchart LR
    subgraph Pods ["Microservices Pods"]
        S1["frontend / order-service"]
        S2["catalog / payment-service"]
        S1 -->|"HTTP/gRPC + header traceparent"| S2
    end

    subgraph Metrics_Stack ["Trụ cột 1: Metrics (Pull/Scrape)"]
        Prom["Prometheus Server (scrape /metrics mỗi 15s)"]
        Graf["Grafana Dashboard (Biểu đồ RED: Rate, Errors, Duration)"]
        Prom --> Graf
    end

    subgraph Log_Stack ["Trụ cột 2: Centralized Logging"]
        Agent["Fluent Bit / Promtail (gom stdout JSON logs)"]
        LogDB["Loki / Elasticsearch"]
        LogUI["Grafana Explore / Kibana"]
        Agent --> LogDB --> LogUI
    end

    subgraph Trace_Stack ["Trụ cột 3: Distributed Tracing"]
        OTel["OpenTelemetry SDK / Collector (W3C traceparent)"]
        Jaeger["Jaeger / Tempo (Waterfall Span UI)"]
        OTel --> Jaeger
    end

    S1 -.->|"/metrics"| Prom
    S2 -.->|"/metrics"| Prom
    S1 -.->|"JSON stdout (traceId)"| Agent
    S2 -.->|"JSON stdout (traceId)"| Agent
    S1 -.->|"OTLP gRPC :4317"| OTel
    S2 -.->|"OTLP gRPC :4317"| OTel
```

- **Metrics (RED):** Tham chiếu `03-microservices-k8s-mesh/observability/prometheus.yml` và `grafana-dashboard.json`. Xuất tại `http://localhost:4003/metrics`:
  - **Rate:** `http_requests_total`
  - **Errors:** `http_request_errors_total`
  - **Duration:** `http_request_duration_ms_sum` (tính trung bình / phân vị p50, p95, p99).
- **Logging:** Mọi service ghi log **JSON có cấu trúc** ra `stdout` kèm `timestamp`, `level`, `service`, `traceId`, `orderId`. Gom tập trung về Loki/Elasticsearch để truy vấn 1 chỗ thay vì SSH từng container.
- **Tracing:** Gắn **OpenTelemetry SDK** sinh `trace_id` duy nhất ở service đầu vào (`frontend`/`order-service`), truyền tiếp qua HTTP header `traceparent` (hoặc gRPC metadata) sang mọi service con. Trên **Jaeger** nhìn thấy cây **waterfall span** biết chính xác bước nào chậm (VD `paymentservice` tốn 450ms).

### Câu lệnh xem kết quả giám sát
```bash
# 1. Xem raw Prometheus RED metrics
curl http://localhost:4003/metrics

# 2. Xem log trực tiếp container / Pod
docker logs -f order-service
kubectl logs -l app=order-service --tail=50 -f

# 3. Truy vấn PromQL (trên Prometheus UI :9090 hoặc Grafana :3000)
# Rate:   rate(http_requests_total[1m])
# Errors: rate(http_request_errors_total[1m]) / rate(http_requests_total[1m])
```

**Bản in Q04:** Các lệnh trên, output thực tế của `curl /metrics` hoặc `docker logs`, và ảnh chụp **Grafana Dashboard** (`observability/grafana-dashboard.json`) / **Jaeger Trace**.

---

## Câu 5 — Development View, Storage View & Ví dụ thêm mới / sửa thành phần

### 5.1. Sơ đồ Development View (cây thư mục thực tế)

```mermaid
flowchart TD
    Root["03-microservices-k8s-mesh/"]
    Root --> Svc["services/ (Mã nguồn 4 bounded contexts độc lập)"]
    Svc --> Auth["auth-service/ (JWT & Auth)"]
    Svc --> Cat["catalog-service/ (Sản phẩm)"]
    Svc --> Ord["order-service/ (Đơn hàng & /metrics)"]
    Svc --> Pay["payment-service/ (Thanh toán)"]
    Root --> Doc["docker/ (Dockerfile.multistage, docker-compose.yml)"]
    Root --> K8s["k8s/ (order-deployment.yaml: Deployment, Service, Probes)"]
    Root --> Ist["istio/ (canary-traffic-routing.yaml, circuit-breaking.yaml)"]
    Root --> Obs["observability/ (prometheus.yml, grafana-dashboard.json)"]
    Root --> Demo["microservices-demo/ (Google Cloud Online Boutique: src/*, protos, k8s)"]
```

### 5.2. Sơ đồ Storage View (Database-per-Service)

```mermaid
erDiagram
    AUTH_USER {
        string user_id PK
        string email
        string password_hash
        string role
    }
    PRODUCT {
        string product_id PK
        string name
        number price_usd
        int stock
    }
    ORDER_RECORD {
        string order_id PK
        string user_id "Logical ref (không FK xuyên DB)"
        string product_id "Logical ref (không FK xuyên DB)"
        string status
        number total_amount
        string transaction_id "Logical ref từ Payment"
    }
    PAYMENT_TX {
        string transaction_id PK
        string order_id "Logical ref"
        number amount
        string status
        timestamp created_at
    }
    REDIS_CART {
        string key_user_id PK
        json cart_items
    }
```

*Nguyên tắc vàng:* Không có khóa ngoại (Foreign Key) xuyên giữa DB của 2 service khác nhau; chỉ lưu **ID tham chiếu logic** (`order_id`, `user_id`) và truy vấn qua API/gRPC.

### 5.3. Ví dụ cụ thể: Thêm & kiểm thử 1 thành phần mới (`review-service`)
1. Tạo thư mục mới `services/review-service/` (gồm `server.js`, `package.json`, DB riêng của Review).
2. Tái sử dụng `docker/Dockerfile.multistage`, thêm service `review-service` (port `4005:3000`) vào `docker/docker-compose.yml` cùng mạng `micro-network`.
3. Khai báo route `/reviews` trên API Gateway / `frontend` (hoặc tạo Deployment/Service K8s mới).
4. **Build, chạy & kiểm thử:**
   ```bash
   docker compose -f 03-microservices-k8s-mesh/docker/docker-compose.yml up -d --build review-service
   curl -X POST http://localhost:4005/reviews -H "Content-Type: application/json" -d '{"productId":"P1","rating":5}'
   curl http://localhost:4005/reviews/P1
   ```

### 5.4. Ví dụ cụ thể: Thay đổi 1 thành phần đã có (Nâng cấp `order-service` v1 → v2 qua Canary)
1. Sửa logic trong `services/order-service/server.js` (ví dụ thêm trường giảm giá/VAT).
2. Build & gắn tag image phiên bản mới `order-service:v2` (không đụng tới container v1 đang phục vụ).
3. Triển khai song song Deployment `v2`, điều hướng **90% traffic v1 / 10% traffic v2** bằng `istio/canary-traffic-routing.yaml`.
4. Theo dõi Error Rate & Latency trên Grafana; ổn thì tăng lên 100%, lỗi thì rollback tức thì về v1:
   ```bash
   docker compose -f 03-microservices-k8s-mesh/docker/docker-compose.yml up -d --build order-service
   # Trên K8s + Istio:
   kubectl apply -f 03-microservices-k8s-mesh/istio/canary-traffic-routing.yaml
   kubectl rollout status deployment/order-service
   # Nếu lỗi, rollback:
   kubectl rollout undo deployment/order-service
   ```

**Bản in Q05:** Cây thư mục `03-microservices-k8s-mesh/`, lệnh build & test service mới, lệnh sửa/rollout/Canary service cũ.
