# BookVerse AI

Ứng dụng nhà sách trực tuyến kết hợp đọc Ebook, chợ sách cũ/mới, hệ thống gợi ý và trợ lý hỏi đáp sách bằng RAG. Phần web xây dựng trên Next.js 15 + PostgreSQL (Prisma, pgvector), tách riêng dịch vụ gợi ý viết bằng FastAPI.

## Công nghệ sử dụng

- **Web:** Next.js 15, React 19, TypeScript, Tailwind CSS, Auth.js (NextAuth)
- **Database:** PostgreSQL, Prisma ORM, pgvector
- **Recommendation / AI service:** FastAPI, Pandas, Scikit-learn, SQLAlchemy
- **Mobile:** React Native (Expo) trong thư mục `mobile/`
- **Chạy local & demo:** Docker Compose, PowerShell scripts

## Các tính năng chính

- Tài khoản & phân quyền theo 4 vai trò: Độc giả, Người bán, Kiểm duyệt viên, Quản trị viên.
- Tìm kiếm, lọc danh mục sách và xem chi tiết đầu sách.
- Gợi ý sách kết hợp độ phổ biến, nội dung và lịch sử tương tác (chạy qua FastAPI).
- Trợ lý AI hỏi đáp theo nội dung sách (RAG), tự fallback khi không cấu hình API key ngoài.
- Trình đọc Ebook trực tuyến: đọc thử, lưu vị trí đang đọc, bookmark và highlight.
- Gói hội viên mở khóa kho đọc theo thời hạn; chợ sách & trang Seller quản lý listing và đơn hàng.
- Giỏ hàng, quy trình thanh toán Sandbox/Demo và trang quản trị (người dùng, sách, đơn hàng, audit log).

## Kiến trúc

```text
Browser / Mobile (Expo)
        │
        ▼
Next.js 15 + React 19
  ├─ UI, Server Actions, Route Handlers
  ├─ Auth & RBAC
  └─ RAG Assistant
        │
        ├──────────────────► FastAPI Recommendation Service (:8800)
        │
        ▼
PostgreSQL + Prisma + pgvector (:55432)
```

## Cách chạy nhanh (môi trường demo cô lập)

Yêu cầu: Node.js 20+, PowerShell 7 (`pwsh`), Docker Desktop (Linux containers).

```powershell
git clone https://github.com/quoctuan364/bookverse-ai.git
cd bookverse-ai
npm run demo:bootstrap
npm run demo:start
```

Sau khi khởi động, truy cập web tại `http://127.0.0.1:3000` (AI service chạy ở `:8800`, PostgreSQL demo ở `:55432`). Không cần API key OpenAI/Gemini để chạy bản demo.

### Tài khoản demo

| Vai trò | Email | Mật khẩu |
|---|---|---|
| Độc giả | `reader.bookverse.demo@gmail.com` | `123456` |
| Người bán | `seller.bookverse.demo@gmail.com` | `123456` |
| Kiểm duyệt viên | `moderator.bookverse.demo@gmail.com` | `123456` |
| Quản trị viên | `admin.bookverse.demo@gmail.com` | `123456` |

## Kiểm thử

```powershell
npm run typecheck
npm run test:unit
npm run test:python
```

## Tài liệu chi tiết

- [Hướng dẫn cài đặt trên máy sạch](docs/INSTALL_CLEAN_MACHINE.md)
- [Kiến trúc hệ thống](docs/DEFENSE_ARCHITECTURE.md)
- [Hướng dẫn chạy demo](docs/DEMO_GUIDE.md)
- [Trạng thái kiểm chứng & giới hạn hiện tại](docs/CURRENT_STATUS.md)

## Lưu ý

- Luồng thanh toán chạy ở chế độ Sandbox/Demo, không xử lý giao dịch tiền thật.
- Phần lớn catalog, tương tác và nội dung Ebook minh họa là dữ liệu demo/synthetic phục vụ kiểm thử; chi tiết giới hạn được ghi rõ trong [`docs/CURRENT_STATUS.md`](docs/CURRENT_STATUS.md).
