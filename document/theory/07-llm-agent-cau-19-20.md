# 07. LLM-based Agent — Ôn tập Câu 19 & Câu 20

> *Bám sát kiến trúc hệ thống thực tế **Arm Metis** đã tái tạo chi tiết tại [metis-architecture-documentation.md](../../02-architecture-representation/metis-architecture-documentation.md) và [agentic-loop-demo.js](../../02-architecture-representation/architecture-recovery/agentic-loop-demo.js).*

**Arm Metis** là framework AI Agent rà soát an ninh mã nguồn (kết hợp **LLM Reasoning** + bằng chứng tất định cục bộ từ **Tree-sitter CodeGraph** + **Vector Store** + đầu ra chuẩn **SARIF**). Kiến trúc này minh họa đầy đủ mọi khối chuẩn của một **LLM-based Agent**: *Orchestrator / Execution Graph, Planner & Prompt Engine, LLM Provider (Cloud/Local), Deterministic Tools, Memory/RAG, Guardrails/Triage & UI/CLI*.

---

## Câu 19 — Đặc tính chất lượng, cách kiểm tra & Logical View

### 19.1. Đặc tính chất lượng mong muốn đạt được (kèm Trade-offs)
- **Accuracy & Reduced Hallucination (Độ chính xác / giảm cảnh báo giả):** Không hỏi LLM mù quáng từ mã nguồn thô; kết hợp **Grounding bằng công cụ tất định** (Tree-sitter Call Graph, Reachability, RAG) + bước `triage` kiểm chứng lại trước khi xuất kết quả.
- **Extensibility / Modifiability (Mở rộng plugin):** Kiến trúc **Language Plugin** (20+ ngôn ngữ) & **Multi-LLM Provider** (Claude, OpenAI, Gemini, Bedrock, Ollama/vLLM) qua interface trừu tượng — đổi model không phải viết lại core engine.
- **Security & Data Privacy (Bảo mật dữ liệu):** Cho phép chạy **Local LLM (Ollama/vLLM)** để mã nguồn nhạy cảm không rời khỏi mạng nội bộ; cô lập việc thực thi tool trong sandbox; kiểm soát prompt injection.
- **Observability & Traceability:** Ghi vết từng bước trong Execution Graph (`initialize → review → triage`), log prompt/tool-call/output, token sử dụng và độ trễ mỗi bước.
- **Trade-offs:** Tốn thời gian phản hồi (nhiều vòng gọi LLM + tool), chi phí token/GPU cao, kết quả mang tính xác suất (non-deterministic — cùng input có thể lệch nhẹ giữa các lần chạy), khó kiểm thử tự động hơn phần mềm truyền thống.

### 19.2. Phương pháp kiểm tra đặc tính chất lượng
| Đặc tính | Phương pháp & công cụ kiểm tra |
| :--- | :--- |
| **Accuracy / False Positives** | Chạy trên **Golden Dataset** (bộ mã nguồn đã biết trước lỗ hổng thật và đoạn code an toàn) → đo Precision, Recall, F1 và so sánh với SAST thuần (`Semgrep`). |
| **Deterministic Tooling & Graph** | Unit test các plugin Tree-sitter/parser & tool gọi hàm (xác nhận trả JSON đúng schema, trích xuất đúng call graph). |
| **Security & Privacy** | Kiểm thử **Prompt Injection** (chèn chỉ thị độc trong comment mã nguồn); kiểm tra không có outbound network tới cloud API khi chọn provider **Ollama local**; kiểm tra sandbox giới hạn quyền file/shell của tool. |
| **Latency & Cost** | Đo thời gian từng pha `initialize / review / triage`, tổng token input/output và số lần retry/vòng lặp Agent trên mỗi repo. |

### 19.3. Sơ đồ Logical View (theo Arm Metis & mẫu Agentic Loop)

```mermaid
flowchart TD
    User(["Kỹ sư / Developer (CLI / Web UI)"]) --> Orch["Orchestrator & Execution Graph Engine (YAML: initialize -> review -> triage)"]
    Orch --> Prompt["Prompt Manager & Context Builder (Hệ thống hóa ngữ cảnh)"]
    Orch --> Tools["Deterministic Tool Layer & Language Plugins (Tree-sitter CodeGraph / Static Analyzers)"]
    Orch --> Mem["Memory / Knowledge Base (Vector DB Embeddings: Chroma / Qdrant / PGVector)"]
    Orch --> LLM["LLM Provider Adapter (Interface thống nhất)"]
    LLM --> Cloud["Cloud LLM API (Claude / OpenAI / Gemini / Bedrock)"]
    LLM --> Local["Local LLM Server (Ollama / vLLM / llama.cpp)"]
    Orch --> Guard["Triage / Guardrails & Output Validator (Chấm độ tin cậy, lọc False Positives)"]
    Guard --> Out["Report Formatter (SARIF / JSON / Markdown UI)"]
```

*Giải thích ngắn 3 ý Logical View:*
- **Orchestrator / Execution Graph:** điều phối vòng lặp Agent (`Plan → Call Tool → Observe → Reason → Triage`), giới hạn số bước tránh lặp vô tận.
- **Tool Layer (`Tree-sitter` / MCP / scripts):** thực hiện các phép phân tích chính xác 100%, cấp bằng chứng cụ thể cho LLM.
- **Vector Store (RAG):** lưu embeddings đoạn mã/tri thức liên quan để truy vấn ngữ cảnh đúng chỗ thay vì nhồi cả repo vào context window.
- **LLM Adapter:** tách rời logic nghiệp vụ khỏi nhà cung cấp model.

### 19.4. Cây thư mục mã nguồn tham chiếu (Arm Metis — cho bản in Q19)
Tham khảo mục ánh xạ mã nguồn trong [metis-architecture-documentation.md](../../02-architecture-representation/metis-architecture-documentation.md) (các thành phần chính: `engine/` hoặc workflow YAML, `plugins/` theo ngôn ngữ, `providers/` kết nối Cloud/Local LLM, `vector_store/` hoặc `indexing/`, `prompts/`, `cli/` & báo cáo `SARIF`).

**Bản in Q19:** Giao diện hệ thống (Web UI/CLI + báo cáo kết quả) và cây thư mục mã nguồn của dự án LLM Agent thực hành.

---

## Câu 20 — Deployment View & các bước triển khai LLM-based Agent

### 20.1. Sơ đồ Deployment View

```mermaid
flowchart TD
    User(["Người dùng / CI/CD GitHub Actions"]) -->|"CLI / HTTPS :8080"| Agent["Docker Container: Agent Runtime (Python/Node.js Orchestrator + Guardrails)"]
    Agent -->|"Local Subprocess / Isolated Sandbox"| Tools["Tool Runtime & Parser (Tree-sitter, Repo Volume Mount Read-Only)"]
    Agent -->|"HTTP/gRPC :6333 / :8000"| VDB["Container: Vector Database (Qdrant / Chroma / PGVector) + Persistent Volume"]

    subgraph LLM_Options ["Lựa chọn triển khai LLM (qua biến môi trường / Secrets)"]
        Cloud["Cloud LLM API (OpenAI / Anthropic / Gemini)"]
        Local["GPU Host / Container: Ollama / vLLM (HTTP :11434)"]
    end

    Agent -->|"HTTPS TLS 1.3 + API Key"| Cloud
    Agent -->|"HTTP nội bộ :11434 (Bảo mật nguồn nội bộ)"| Local

    Agent -->|"Export SARIF / JSON"| Out["GitHub Code Scanning / Web UI / Local Report"]
    Agent -.->|"OTLP / JSON Logs"| Obs["Logging & Tracing (Langfuse / OpenTelemetry / Console)"]
```

*Chốt 3 ý Deployment View (theo lưu ý Thầy Biên):*
- **Node & phần mềm:** Máy trạm/CI runner hoặc container Docker chạy **Agent Runtime**; container **Vector DB** lưu volume đĩa bền vững; máy chủ **Cloud LLM API** bên ngoài hoặc **GPU server chạy Ollama/vLLM** nội bộ.
- **Artifact / module bên trong:** Mã nguồn Python/Node.js của Agent + file YAML cấu hình workflow + các plugin ngôn ngữ + repo mục tiêu được mount **read-only**.
- **Giao thức & cổng mạng:** HTTPS/TLS 1.3 (API key) khi gọi Cloud LLM; HTTP nội bộ `:11434` khi gọi Ollama; HTTP/gRPC nội bộ tới Vector DB (`:6333` Qdrant / `:8000` Chroma).

### 20.2. Các bước triển khai & lệnh mẫu
1. **Chuẩn bị môi trường:** Cài Docker/Python/Node.js; chuẩn bị API Key (biến môi trường `.env`, **không** commit vào Git) hoặc kéo model cục bộ với Ollama.
   ```bash
   # Nếu chạy Local LLM bằng Ollama (bảo mật mã nguồn)
   ollama pull qwen2.5-coder:7b
   ollama serve    # lắng nghe :11434
   ```
2. **Cấu hình biến môi trường & workflow YAML:** Thiết lập `LLM_PROVIDER` (`ollama` / `openai` / `gemini` / `anthropic`), `MODEL_NAME`, API key (nếu dùng cloud), đường dẫn Vector DB và giới hạn vòng lặp/token.
3. **Khởi chạy dịch vụ phụ trợ & Agent:**
   ```bash
   # Cài đặt dependencies & build/chạy container hoặc CLI
   pip install -e .                  # hoặc: docker compose up -d
   metis --codebase-path ./target-repo --output report.sarif
   ```
4. **Kiểm chứng sau triển khai:** Xác nhận Vector DB đã lập chỉ mục repo, log hiện đủ 3 pha `initialize → review → triage`, và xuất được báo cáo đầu ra (SARIF/JSON/UI).

*(Trong repo này có sẵn script minh họa vòng lặp Agentic Loop: `node 02-architecture-representation/architecture-recovery/agentic-loop-demo.js`.)*

**Bản in Q20:** Các câu lệnh cài đặt, cấu hình `.env`/provider, lệnh chạy Ollama/Docker/CLI hoặc giao diện công cụ trực tuyến triển khai.
