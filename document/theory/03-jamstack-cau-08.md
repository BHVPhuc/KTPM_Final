# 03. JAMstack — Ôn tập Câu 8

> *Bám sát hai dự án thực nghiệm trong [04-micro-frontends-jamstack/jamstack/](../../04-micro-frontends-jamstack/README.md):*
> 1. **`blog-starter`** (Next.js SSG từ Markdown `_posts/*.md` qua `gray-matter` & `remark`) — xem [01-BLOG_STARTER_SSG_EXPLAINED.md](../../04-micro-frontends-jamstack/jamstack/01-BLOG_STARTER_SSG_EXPLAINED.md).
> 2. **`ScriptHammer`** (Next.js `output: 'export'` Static Site kết nối Headless Backend Supabase: Kong Gateway, GoTrue OAuth PKCE, PostgREST/PostgreSQL) — xem [02-SCRIPTHAMMER_OAUTH_AND_AUTH_PROCESS_VIEW.md](../../04-micro-frontends-jamstack/jamstack/02-SCRIPTHAMMER_OAUTH_AND_AUTH_PROCESS_VIEW.md).

---

## Câu 8 — Đặc tính chất lượng, cách kiểm tra & Logical View của JAMstack

**JAMstack** = **J**avaScript (chạy phía trình duyệt) + **A**PIs (dịch vụ động/Headless/Serverless) + **M**arkup (HTML/CSS tĩnh được **pre-render tại thời điểm build** và phân phối qua Edge CDN).

### 8.1. Đặc tính chất lượng mong muốn đạt được (kèm Trade-offs)
- **Performance (Tốc độ phản hồi cực nhanh):** HTML được tạo sẵn, phục vụ trực tiếp từ RAM/Edge CDN gần người dùng → **TTFB < 30–50ms** (so với SSR truyền thống 300–1500ms phải query DB mỗi request).
- **Scalability (Chịu tải tăng đột biến):** Mạng CDN hấp thụ gần như toàn bộ lưu lượng đọc tĩnh mà không chạm tới server gốc/DB.
- **Security (Bề mặt tấn công nhỏ):** Không có Web Server runtime hay kết nối Database trực tiếp ở các trang tĩnh → loại bỏ phần lớn nguy cơ SQLi/RCE trực tiếp trên tầng render.
- **Cost & Reliability / Maintainability:** Hosting tệp tĩnh rất rẻ/miễn phí (S3/Cloudflare/Vercel), tách bạch FE và Headless API (Git-based workflow, rollback tức thì về bản build cũ).
- **Trade-offs (Điểm hạn chế):** Không phù hợp với dữ liệu thay đổi từng giây cần SEO server-rendered tức thời; thời gian **build time** phình to nếu có hàng trăm nghìn trang tĩnh (cần giải quyết bằng ISR hoặc On-demand revalidation); logic động phức tạp phụ thuộc dịch vụ API bên ngoài (CORS, cold start, OAuth PKCE ở client).

### 8.2. Phương pháp kiểm tra các đặc tính chất lượng
| Đặc tính | Công cụ & cách kiểm tra cụ thể |
| :--- | :--- |
| **Performance / TTFB** | Chạy `curl -o /dev/null -s -w "TTFB: %{time_starttransfer}s\n" <URL>` so sánh trang SSG vs trang SSR; đo **Chrome Lighthouse** (FCP, LCP, Performance score). |
| **Scalability** | Dùng `k6` bắn tải đồng thời (VD 100–500 VUs) vào static site → kiểm tra RPS cao, latency ổn định, tỷ lệ lỗi 0%. |
| **Pre-rendering (đúng bản chất SSG)** | Chạy `npm run build` → kiểm tra thư mục đầu ra (`out/` hoặc `.next/server/app/*.html`) chứa sẵn HTML đầy đủ nội dung (tắt JavaScript trong trình duyệt vẫn đọc được bài viết). |
| **Security (cơ bản)** | Xác minh `view-source` không lộ secret key (`JWT_SECRET`, `GOOGLE_OAUTH_SECRET` chỉ nằm ở Backend); với `ScriptHammer`, kiểm tra luồng OAuth dùng **PKCE** (`code_verifier` + `code_challenge`) và Backend kiểm tra `uri_allow_list`. |

### 8.3. Sơ đồ Logical View (Đủ cả Build-time lẫn Runtime)

```mermaid
flowchart LR
    subgraph BuildTime ["Giai đoạn Build-time (Pre-rendering / SSG)"]
        MD["Nguồn dữ liệu tĩnh (_posts/*.md, Frontmatter)"] --> Parse["Bộ đọc & tách (gray-matter trong src/lib/api.ts)"]
        Parse --> Compile["Biên dịch sang HTML (remark trong markdownToHtml.ts)"]
        Tpl["Khuôn giao diện (Next.js TSX: layout.tsx, posts/[slug]/page.tsx)"] --> Builder["Next.js Build (npm run build / output: 'export')"]
        Compile --> Builder
        Builder --> Static["Static Markup (HTML / CSS / JS trong out/ hoặc .next/)"]
    end

    Static -->|"Deploy"| CDN["Edge CDN (Cloudflare / Vercel / CloudFront)"]

    subgraph Runtime ["Giai đoạn Runtime (Client + Headless APIs)"]
        User(["Người dùng (Browser)"]) -->|"1. GET / (TTFB < 30-50ms)"| CDN
        CDN -->|"2. Trả HTML/CSS/JS tĩnh"| User
        User -->|"3. Hydration + gọi API động (HTTPS JSON / OAuth PKCE)"| API["Headless Backend / Serverless API (Supabase Kong + GoTrue + PostgREST)"]
        API --> DB[("PostgreSQL (dữ liệu động: user, cart, profile)")]
    end
```

*Ghi chú 3 ý Logical View:*
- **`_posts/*.md` + `api.ts` + `markdownToHtml.ts`**: đóng vai trò nguồn dữ liệu và bộ biến đổi Markdown → HTML lúc build (`blog-starter`, TypeScript).
- **Templates (`layout.tsx`, `page.tsx`, `posts/[slug]/page.tsx`)**: khuôn mẫu Next.js sinh ra toàn bộ file HTML tĩnh.
- **Edge CDN**: phân phối nội dung tĩnh gần người dùng.
- **Browser JS + Headless APIs (`ScriptHammer` ↔ Supabase)**: đảm nhiệm phần động (đăng nhập Google OAuth PKCE, lấy JWT, truy vấn PostgREST/PostgreSQL).

### 8.4. Cây thư mục mã nguồn tham chiếu (chuẩn bị bản in Q08)
```text
04-micro-frontends-jamstack/jamstack/
├── 01-BLOG_STARTER_SSG_EXPLAINED.md
├── 02-SCRIPTHAMMER_OAUTH_AND_AUTH_PROCESS_VIEW.md
├── ttfb-benchmark-compare.md
├── blog-starter/
│   ├── _posts/                        # Dữ liệu gốc Markdown (hello-world.md, ...)
│   ├── src/interfaces/post.ts         # Schema dữ liệu Post
│   ├── src/lib/api.ts                 # Đọc Markdown + gray-matter
│   ├── src/lib/markdownToHtml.ts      # Biên dịch Markdown -> HTML (remark)
│   └── src/app/                       # layout.tsx, page.tsx, posts/[slug]/page.tsx
└── ScriptHammer/
    ├── next.config.ts                 # output: 'export'
    ├── src/lib/supabase/client.ts     # Kết nối API & PKCE flow
    ├── src/components/auth/           # OAuthButtons, SignInForm, AuthGuard
    ├── src/app/auth/callback/page.tsx # Nhận SUPABASE_PKCE_CODE đổi lấy JWT
    └── docker/                        # Cấu hình Supabase (Kong, GoTrue, Postgres)
```

**Bản in Q08:** Giao diện hệ thống (`blog-starter` / `ScriptHammer`) và cây thư mục mã nguồn `jamstack/`.
