
# Luồng Xử Lý Tổng Quan Của Ứng Dụng

Tài liệu này mô tả luồng xử lý chính của ứng dụng ở mức độ tổng quan, giúp người đọc hiểu được trình tự các sự kiện xảy ra từ khi người dùng gửi yêu cầu cho đến khi nhận được phản hồi.

## Sơ Đồ Luồng Dữ Liệu Cấp Cao

Sơ đồ dưới đây tóm tắt luồng xử lý chính của một yêu cầu (request) từ người dùng.

```mermaid
sequenceDiagram
    participant User as Người Dùng
    participant Middleware as Cổng Gác (Middleware)
    participant Next.js as Next.js App Router
    participant Server as Server-Side (API, DB)
    participant Client as Trình Duyệt (Browser)

    User->>Middleware: Gửi Request (ví dụ: truy cập /dashboard)
    Middleware->>Middleware: 1. Kiểm tra Bảo mật (Arcjet)
    Middleware->>Middleware: 2. Kiểm tra Xác thực (Clerk)
    Middleware->>Middleware: 3. Xử lý Ngôn ngữ (i18n)

    alt Request bị chặn
        Middleware-->>User: Phản hồi (ví dụ: 403 Forbidden / Chuyển hướng đến trang đăng nhập)
    else Request hợp lệ
        Middleware->>Next.js: Chuyển tiếp Request
        Next.js->>Server: Render các Server Component, lấy dữ liệu từ DB
        Next.js-->>Client: Gửi HTML, CSS, JS ban đầu
        Client->>Client: "Hydrate" các Client Component (thêm tương tác)
        Client-->>User: Hiển thị trang hoàn chỉnh
    end
```

## Các Giai Đoạn Chính Trong Luồng Xử Lý

### 1. Giai Đoạn Khởi Động Ứng Dụng

Khi ứng dụng được khởi động lần đầu trên máy chủ, một số tác vụ quan trọng sẽ được thực hiện một lần duy nhất:

-   **Đồng bộ Cơ sở dữ liệu:** Một script sẽ tự động chạy để đảm bảo cấu trúc (schema) của cơ sở dữ liệu luôn khớp với phiên bản mới nhất của mã nguồn.
-   **Khởi tạo Dịch vụ Giám sát:** Các dịch vụ theo dõi lỗi và hiệu suất (như Sentry) được thiết lập để sẵn sàng ghi lại bất kỳ sự cố nào xảy ra.

### 2. Giai Đoạn Xử Lý Yêu Cầu Tại Middleware (Cổng Gác)

Mỗi yêu cầu từ người dùng, trước khi đến được logic chính của ứng dụng, đều phải đi qua một "cổng gác" gọi là **Middleware**. Tại đây, các quyết định quan trọng được đưa ra:

-   **Kiểm tra Bảo mật:** Yêu cầu sẽ được quét để phát hiện các dấu hiệu tấn công hoặc truy cập từ các bot độc hại. Nếu không an toàn, yêu cầu sẽ bị chặn ngay lập tức.
-   **Kiểm tra Phiên đăng nhập (Xác thực):** Middleware kiểm tra xem người dùng có đang truy cập một trang yêu cầu đăng nhập hay không. Nếu trang được bảo vệ và người dùng chưa đăng nhập, họ sẽ được chuyển hướng đến trang đăng nhập.
-   **Xác định Ngôn ngữ:** Dựa trên URL (ví dụ: `/en/` hoặc `/fr/`), middleware sẽ xác định ngôn ngữ mà người dùng đang sử dụng để toàn bộ trang web có thể hiển thị nội dung tương ứng.

### 3. Giai Đoạn Render Giao Diện Bởi Next.js

Nếu yêu cầu vượt qua được Middleware, Next.js sẽ đảm nhận việc xây dựng và hiển thị giao diện:

-   **Render trên Server:** Next.js sẽ render trước một phần lớn giao diện trên máy chủ. Trong quá trình này, nó có thể truy vấn cơ sở dữ liệu để lấy dữ liệu cần thiết. Việc này giúp trang web tải nhanh hơn và tốt cho SEO.
-   **Gửi Phản hồi về Trình duyệt:** Một phiên bản HTML, CSS và JavaScript ban đầu sẽ được gửi về trình duyệt của người dùng.
-   **"Hydration" trên Client:** Tại trình duyệt, JavaScript sẽ được thực thi để "thổi hồn" vào trang HTML tĩnh, gắn các sự kiện (như click chuột) và làm cho các thành phần tương tác (như form, nút bấm) hoạt động.

### 4. Giai Đoạn Tương Tác và Xử Lý Phía Client

Sau khi trang đã được tải hoàn chỉnh, người dùng có thể tương tác:

-   **Tương tác Người dùng:** Khi người dùng thực hiện một hành động (ví dụ: nhấn nút "Lưu"), mã JavaScript trên trình duyệt sẽ xử lý sự kiện này.
-   **Gọi API:** Thông thường, hành động của người dùng sẽ tạo ra một yêu cầu đến API của máy chủ để xử lý logic (ví dụ: lưu dữ liệu vào cơ sở dữ liệu). Các yêu cầu API này cũng được bảo vệ bởi các lớp bảo mật và xác thực tương tự.
-   **Cập nhật Giao diện:** Sau khi API phản hồi, giao diện người dùng sẽ được cập nhật để phản ánh kết quả mà không cần tải lại toàn bộ trang.

---

*Để tìm hiểu chi tiết về cách từng công nghệ (như Clerk, Arcjet, Drizzle) hoạt động và được cấu hình, vui lòng tham khảo các tài liệu chi tiết khác trong thư mục này.*
