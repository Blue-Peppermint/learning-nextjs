
# 03: Chi Tiết Về Bảo Mật Với Arcjet

Tài liệu này cung cấp cái nhìn sâu về cách **Arcjet** được sử dụng trong dự án để tăng cường bảo mật, chống lại các cuộc tấn công tự động và các mối đe dọa web phổ biến.

## A. Tổng Quan Về Chức Năng

Arcjet là một dịch vụ bảo mật giúp bảo vệ ứng dụng web ở lớp rìa (edge), trước khi các yêu cầu độc hại có thể tiếp cận logic nghiệp vụ của bạn. Các chức năng chính được sử dụng trong dự án này bao gồm:

-   **Phát hiện và Chặn Bot:** Tự động xác định và chặn các bot độc hại (ví dụ: spam bots, content scrapers), trong khi vẫn cho phép các bot hữu ích (ví dụ: Googlebot, các dịch vụ giám sát).
-   **Bảo vệ khỏi các cuộc tấn công phổ biến (OWASP Top 10):** Tính năng `shield` giúp bảo vệ chống lại các lỗ hổng như Cross-Site Scripting (XSS), SQL Injection (SQLi), v.v.
-   **Giới hạn Tần suất (Rate Limiting):** (Có thể cấu hình thêm) Giúp chống lại các cuộc tấn công từ chối dịch vụ (DDoS) hoặc brute-force bằng cách giới hạn số lượng yêu cầu từ một địa chỉ IP.

## B. Cách Thức Tích Hợp và Cấu Hình

Arcjet chủ yếu được tích hợp ở hai nơi chính: khởi tạo và middleware.

### 1. Cấu hình Biến Môi Trường

-   `ARCJET_KEY`: Đây là khóa bí mật (site key) của bạn từ trang quản trị Arcjet. Khóa này là bắt buộc để Arcjet có thể xác thực và áp dụng các quy tắc bảo mật cho trang web của bạn.

### 2. Khởi Tạo và Cấu Hình Tập Trung (`src/libs/Arcjet.ts`)

Một file cấu hình tập trung được tạo để thiết lập các quy tắc chung của Arcjet cho toàn bộ ứng dụng.

```typescript
import arcjet, { shield } from '@arcjet/next';

export default arcjet({
  // Lấy khóa từ biến môi trường
  key: process.env.ARCJET_KEY ?? '',

  // Xác định đặc điểm của request để phân tích
  // Ở đây, chúng ta chỉ định Arcjet phân tích dựa trên địa chỉ IP nguồn
  characteristics: ['ip.src'],

  // Danh sách các quy tắc bảo mật sẽ được áp dụng
  rules: [
    // Bật tính năng Shield để bảo vệ khỏi các tấn công phổ biến
    shield({
      mode: 'LIVE', // 'LIVE' = Chặn request, 'DRY_RUN' = Chỉ ghi log
    }),
  ],
});
```

-   **`characteristics`**: Giúp Arcjet hiểu "ai" đang tạo ra request. `ip.src` là lựa chọn phổ biến nhất.
-   **`rules`**: Là một mảng chứa các quy tắc bảo mật.
    -   **`shield`**: Là một quy tắc dựng sẵn để chống lại các cuộc tấn công trong danh sách OWASP Top 10. `mode: 'LIVE'` có nghĩa là Arcjet sẽ chủ động **chặn** các request mà nó cho là độc hại.

### 3. Áp Dụng Quy Tắc trong Middleware (`src/middleware.ts`)

Middleware là nơi lý tưởng để triển khai Arcjet vì nó chạy trước tất cả các logic khác.

1.  **Thêm quy tắc phát hiện Bot:**
    -   Quy tắc `shield` được cấu hình chung, nhưng chúng ta có thể thêm các quy tắc cụ thể hơn cho middleware, ví dụ như `detectBot`.
    -   `arcjet.withRule()` được sử dụng để tạo một instance mới của Arcjet với các quy tắc bổ sung.

    ```typescript
    const aj = arcjet.withRule(
      detectBot({
        mode: 'LIVE',
        // Cho phép các bot hữu ích
        allow: [
          'CATEGORY:SEARCH_ENGINE', // Google, Bing,...
          'CATEGORY:PREVIEW',       // Slack, Discord khi tạo preview link
          'CATEGORY:MONITOR',       // Dịch vụ giám sát uptime
        ],
      }),
    );
    ```
    -   Quy tắc này sẽ chặn tất cả các bot, **ngoại trừ** những bot được liệt kê trong mảng `allow`.

2.  **Thực thi bảo vệ:**
    -   Bên trong hàm `middleware`, `aj.protect(request)` được gọi.
    -   Đây là lúc Arcjet phân tích request dựa trên tất cả các quy tắc đã được cấu hình (`shield` và `detectBot`).
    -   `protect()` sẽ trả về một `decision` (quyết định).

    ```typescript
    export default async function middleware(request: NextRequest) {
      if (process.env.ARCJET_KEY) {
        const decision = await aj.protect(request);

        if (decision.isDenied()) {
          // Nếu Arcjet quyết định từ chối
          return NextResponse.json({ error: 'Forbidden' }, { status: 403 });
        }
      }

      // ... logic của Clerk và i18n
    }
    ```
    -   **`decision.isDenied()`**: Nếu hàm này trả về `true`, có nghĩa là request đã bị một trong các quy tắc của Arcjet chặn lại.
    -   Trong trường hợp đó, chúng ta sẽ trả về một response `403 Forbidden` và dừng việc xử lý request ngay lập tức, không cho nó đi tiếp đến Clerk hay Next.js.

## C. Luồng Hoạt Động Điển Hình

1.  **Một bot spam cố gắng gửi form:**
    -   Request `POST` được gửi đến server.
    -   Request đi vào `middleware.ts`.
    -   `aj.protect(request)` được gọi.
    -   Arcjet phân tích `user-agent` và các đặc điểm khác của request, quy tắc `detectBot` xác định đây là một bot không mong muốn.
    -   `decision.isDenied()` trả về `true`.
    -   Middleware trả về response `403 Forbidden`.
    -   Request không bao giờ đến được API route, cơ sở dữ liệu không bị ảnh hưởng.
2.  **Googlebot crawl trang web:**
    -   Request `GET` từ Googlebot đi vào `middleware.ts`.
    -   `aj.protect(request)` được gọi.
    -   Quy tắc `detectBot` nhận diện đây là một bot thuộc `CATEGORY:SEARCH_ENGINE`.
    -   Vì `CATEGORY:SEARCH_ENGINE` nằm trong danh sách `allow`, quy tắc này sẽ bỏ qua request.
    -   Quy tắc `shield` cũng không phát hiện thấy dấu hiệu tấn công nào.
    -   `decision.isDenied()` trả về `false`.
    -   Request được chuyển tiếp đến các logic xử lý tiếp theo (Clerk, i18n, Next.js).
