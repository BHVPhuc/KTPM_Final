# 02. Micro-Frontends — Ôn tập Câu 6 & Câu 7

> *Bám sát hệ thống thực nghiệm `rautio/micro-frontend-demo` tại [04-micro-frontends-jamstack/](../../04-micro-frontends-jamstack/README.md) và [LOGICAL_VIEW.md](../../04-micro-frontends-jamstack/LOGICAL_VIEW.md).*

Hệ thống mẫu **Fruit Store** gồm 3 ứng dụng React độc lập (Turborepo + Webpack 5 Module Federation):
- **`main` (`http://localhost:9001`)**: Host App Shell (Header, Navigation, nạp Dynamic Remotes).
- **`products` (`http://localhost:9002`)**: Remote Danh mục trái cây (`ProductsList`, `ProductCard`).
- **`cart` (`http://localhost:9003`)**: Remote Giỏ hàng & Thanh toán (`Cart`, `CheckoutPage`, Zustand Store).

---

## Câu 6 — Đặc tính chất lượng, cách kiểm tra, Logical View, cách kết hợp & giao tiếp UI

### 6.1. Đặc tính chất lượng mong muốn đạt được (kèm Trade-offs)
- **Independent Deployment & Team Autonomy:** Nhóm `products` sửa/deploy `products` mà không cần rebuild `main` hay `cart`.
- **Fault Isolation (Cô lập lỗi UI):** Remote `cart` hoặc `products` chết → `ErrorBoundary` bắt lỗi cục bộ, App Shell `main` vẫn sống.
- **Maintainability & Scalability (theo đội ngũ):** Chia nhỏ repo/module theo Bounded Context, tránh xung đột Git của Frontend Monolith.
- **Runtime Composition & Shared Dependencies:** Nạp module lúc chạy qua `remoteEntry.js`; chia sẻ duy nhất 1 bản `react` & `react-dom` (`singleton: true`, `eager: true`) tránh tải trùng thư viện & lỗi hook.
- **Trade-offs:** Tăng độ phức tạp cấu hình Webpack/CORS, nguy cơ lệch phiên bản thư viện, khó đồng nhất CSS/UX nếu thiếu Design System chung, tải thêm các HTTP request lấy remote chunks ban đầu.

### 6.2. Phương pháp kiểm tra các đặc tính chất lượng
| Đặc tính | Cách kiểm tra thực tế |
| :--- | :--- |
| **Fault Isolation** | Tắt server `products` (`:9002`) hoặc `cart` (`:9003`), reload `main` (`:9001`) → xác nhận khung App Shell vẫn hiển thị và `ErrorBoundary` hiện thông báo lỗi gọn thay vì trắng trang. |
| **Runtime Composition & Shared Singleton** | Mở Chrome DevTools → tab **Network**, kiểm tra request tải `remoteEntry.js` từ `:9002` và `:9003`; kiểm tra chỉ có 1 instance React chạy (không lỗi *Invalid hook call*). |
| **Independent Deployment** | Thay đổi 1 dòng text/giá trong `products`, chỉ rebuild & restart `products` → refresh `main` thấy giao diện cập nhật ngay. |
| **CSS/UI Isolation** | Kiểm tra class CSS sinh ra bởi MUI + Emotion (`@emotion/styled`) có hash riêng, không ghi đè style sang remote khác. |

### 6.3. Sơ đồ Logical View

```mermaid
flowchart TD
    User(["Khách mua hàng (Browser)"]) --> Main["main - Host App Shell (React, MUI, Router, :9001)"]

    subgraph Remotes ["Các Remote Micro-Frontends Độc Lập"]
        Prod["products - Catalog MFE (ProductsList, ProductCard, :9002)"]
        Cart["cart - Cart & Checkout MFE (Cart, CheckoutPage, Zustand Store, :9003)"]
    end

    Main -->|"Nạp lúc chạy (ErrorBoundary + React.Suspense)"| Prod
    Main -->|"Nạp lúc chạy (ErrorBoundary + React.Suspense)"| Cart

    Prod <==>|"PubSub Event Bus (window.fsEvents - Persisted Topics)"| Cart
```

### 6.4. Giải thích cách KẾT HỢP giao diện (Composition)
- Dùng **Client-side Runtime Integration** thông qua **Webpack 5 Module Federation**:
  - Mỗi Remote (`products`, `cart`) expose component của mình ra một file manifest **`remoteEntry.js`**.
  - Host `main` dùng `React.lazy` + Dynamic Remote Container nạp `remoteEntry.js` của `products` (`:9002`) và `cart` (`:9003`) **ngay trên trình duyệt lúc runtime**.
  - Bọc mỗi Remote bằng **`<ErrorBoundary>`** (chống sập dây chuyền) và **`<React.Suspense>`** (hiển thị fallback loading khi đang tải JS).
  - Khai báo `shared: { react: { singleton: true, eager: true }, "react-dom": { singleton: true, eager: true } }` để không nạp 2 bản React khác nhau.

### 6.5. Giải thích cách GIAO TIẾP giữa các giao diện (Cross-MFE Communication)
- **Nguyên tắc:** Không import trực tiếp state nội bộ của nhau (Loose Coupling).
- **Cơ chế thật trong bài thực hành:** Sử dụng **PubSub Event Bus (`window.fsEvents`)** kết hợp **Zustand Store** (ở `cart`) hỗ trợ **Persisted Topics**:
  1. Khách bấm *"Add to Cart"* trên `ProductCard` (thuộc `products`).
  2. `products` **publish** sự kiện (VD: thêm/bớt 1 quả Táo) lên `window.fsEvents`.
  3. `cart` đã **subscribe** topic đó → cập nhật `Zustand Store`, tính lại tổng số món & tổng tiền.
  4. `cart` phát ngược sự kiện trạng thái giỏ hàng hiện tại → `ProductCard` cập nhật lại con số đang có trong giỏ.
  - *Mở rộng (so sánh ngắn khi vấn đáp):* Ngoài PubSub/CustomEvent còn có thể giao tiếp qua URL query/route params hoặc shared state store ở shell (nhưng dễ gây coupling hơn).

**Bản in Q06:** Giao diện `products` (`:9002`) chạy rời, `cart` (`:9003`) chạy rời, và giao diện tổng hợp `main` (`:9001`).

---

## Câu 7 — Deployment View & các bước triển khai Micro-Frontends

### 7.1. Sơ đồ Deployment View

```mermaid
flowchart TD
    Browser(["Trình duyệt người dùng"])
    Browser -->|"1. HTTPS GET / (HTML + main bundle)"| HostServer["Web Server / CDN: main (Static Host / Nginx / Docker :9001)"]
    Browser -->|"2. HTTPS GET /remoteEntry.js (CORS allowed)"| ProdServer["Web Server / CDN: products (Static Host / Nginx / Docker :9002)"]
    Browser -->|"3. HTTPS GET /remoteEntry.js (CORS allowed)"| CartServer["Web Server / CDN: cart (Static Host / Nginx / Docker :9003)"]

    subgraph CI_CD ["Pipeline Độc Lập (3 Build Jobs riêng / Turborepo)"]
        Repo["Monorepo / Multi-repo (Git)"] --> B1["Build main -> dist/"]
        Repo --> B2["Build products -> dist/remoteEntry.js"]
        Repo --> B3["Build cart -> dist/remoteEntry.js"]
        B1 --> HostServer
        B2 --> ProdServer
        B3 --> CartServer
    end
```

*Ghi chú 3 ý Deployment View (theo lưu ý Thầy Biên):*
- Mỗi MFE là 1 **static deployment unit** riêng biệt (có thể đặt trên 3 container Nginx/Docker, 3 bucket S3+CloudFront, hoặc 3 project Vercel khác nhau).
- **Artifact bên trong:** `index.html`, JS chunks đã hash (`*.js`), và riêng các Remote có thêm **`remoteEntry.js`**.
- **Giao thức:** HTTP/HTTPS. **Bắt buộc cấu hình CORS header** (`Access-Control-Allow-Origin`) trên server của `products` và `cart` vì `main` khác origin (khác port hoặc subdomain).

### 7.2. Các bước triển khai & lệnh mẫu
1. **Cài đặt dependencies** (dùng Turborepo tại gốc `micro-frontend-demo/`).
2. **Cấu hình URL của Remote** trong biến môi trường/config của `main` (VD trỏ tới `http://localhost:9002/remoteEntry.js` khi dev, hoặc domain CDN khi production).
3. **Build độc lập từng gói (hoặc toàn bộ):**
   ```bash
   cd 04-micro-frontends-jamstack/micro-frontend-demo
   npm install
   npm run build                  # Build qua Turborepo ra dist/ của từng app
   # Hoặc build riêng 1 remote:
   # npm run build --filter=products
   ```
4. **Chạy / Triển khai từng MFE lên 3 origin độc lập:**
   ```bash
   npm run dev                    # Dev local: main :9001, products :9002, cart :9003
   # Production: copy dist/ từng app lên Nginx/S3/Vercel/Netlify hoặc docker build/up từng container
   ```
5. **Kiểm chứng:** Mở `http://localhost:9001`, kiểm tra DevTools thấy 2 file `remoteEntry.js` trả về `HTTP 200`, thêm/bớt trái cây đồng bộ giữa `products` và `cart`.
6. **Cache busting / Rollback:** File chunk gắn content hash; `remoteEntry.js` đặt `Cache-Control: no-cache` để client luôn lấy manifest phiên bản mới nhất khi Remote release độc lập.

**Bản in Q07:** Các lệnh build & triển khai (`npm install`, `npm run build`, `npm run dev` / lệnh Docker/Nginx/Vercel CLI và cấu hình URL remote).
