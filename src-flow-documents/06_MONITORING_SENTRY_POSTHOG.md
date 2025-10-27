
# 06: Chi Tiết Về Giám Sát Với Sentry và PostHog

Tài liệu này mô tả cách dự án sử dụng hai công cụ chính để giám sát và phân tích: **Sentry** để theo dõi lỗi và hiệu suất, và **PostHog** để phân tích hành vi người dùng.

## Phần 1: Theo Dõi Lỗi và Hiệu Suất với Sentry

### A. Tổng Quan Về Chức Năng

**Sentry** là một nền tảng giám sát ứng dụng giúp các nhà phát triển chẩn đoán, sửa chữa và tối ưu hóa hiệu suất của mã nguồn.

-   **Theo dõi lỗi tự động:** Tự động bắt và báo cáo các lỗi chưa được xử lý (unhandled exceptions) ở cả môi trường server-side (Node.js, Edge) và client-side (trình duyệt).
-   **Báo cáo lỗi theo ngữ cảnh:** Mỗi báo cáo lỗi đều đi kèm với thông tin ngữ cảnh phong phú như stack trace, thông tin thiết bị, phiên bản release, và các sự kiện đã xảy ra trước khi lỗi xuất hiện ("breadcrumbs").
-   **Giám sát hiệu suất:** Theo dõi các chỉ số hiệu suất quan trọng như Core Web Vitals, thời gian tải trang, và hiệu suất của các giao dịch backend.
-   **Tích hợp với Source Maps:** Giúp hiển thị stack trace từ mã nguồn gốc (TypeScript) thay vì mã đã được biên dịch, giúp việc gỡ lỗi dễ dàng hơn.

### B. Cách Thức Tích Hợp và Cấu Hình

#### 1. Cấu hình Biến Môi Trường

-   `NEXT_PUBLIC_SENTRY_DSN`: Đây là "Data Source Name", một URL định danh duy nhất cho dự án Sentry của bạn. Sentry SDK sử dụng DSN này để biết nơi gửi dữ liệu.
-   `NEXT_PUBLIC_SENTRY_DISABLED`: Một biến tùy chọn để vô hiệu hóa Sentry, hữu ích trong một số trường hợp nhất định.

#### 2. Khởi tạo Sentry (`src/instrumentation.ts`)

Sentry được khởi tạo ngay khi ứng dụng khởi động thông qua tệp `instrumentation.ts`. Điều này đảm bảo Sentry có thể bắt được các lỗi xảy ra sớm trong vòng đời của ứng dụng.

```typescript
import * as Sentry from '@sentry/nextjs';

export async function register() {
  if (!process.env.NEXT_PUBLIC_SENTRY_DISABLED) {
    // Sentry được khởi tạo cho cả môi trường Node.js và Edge
    // tùy thuộc vào nơi mã đang chạy.
    if (process.env.NEXT_RUNTIME === 'nodejs') {
      Sentry.init(/* ...sentryOptions */);
    }

    if (process.env.NEXT_RUNTIME === 'edge') {
      Sentry.init(/* ...sentryOptions */);
    }
  }
}
```

-   **`tracesSampleRate: 1`**: Cấu hình này cho phép Sentry ghi lại 100% các "giao dịch" (ví dụ: tải trang, gọi API) để phân tích hiệu suất. Trong môi trường production thực tế, con số này thường được giảm xuống để tiết kiệm tài nguyên.
-   **`spotlight`**: Bật tính năng Sentry Spotlight trong môi trường development, một công cụ gỡ lỗi cục bộ.

#### 3. Bắt lỗi trong Global Error Handler

Next.js cung cấp một tệp `global-error.tsx` để xử lý các lỗi không mong muốn trên toàn ứng dụng. Sentry được tích hợp ở đây để đảm bảo các lỗi này được báo cáo.

## Phần 2: Phân Tích Hành Vi Người Dùng với PostHog

### A. Tổng Quan Về Chức Năng

**PostHog** là một nền tảng phân tích sản phẩm (product analytics) mã nguồn mở, giúp bạn hiểu người dùng đang tương tác với ứng dụng của bạn như thế nào.

-   **Theo dõi sự kiện (Event Tracking):** Ghi lại các hành động của người dùng, từ việc xem một trang (pageview) đến việc nhấp vào một nút cụ thể.
-   **Phân tích Phễu (Funnel Analysis):** Giúp bạn hiểu hành trình của người dùng qua các bước quan trọng (ví dụ: từ trang chủ -> trang giá -> đăng ký).
-   **Ghi lại Phiên (Session Recording):** (Có thể bật) Ghi lại video các phiên tương tác của người dùng để xem lại chính xác cách họ sử dụng sản phẩm.
-   **Quản lý Cờ Tính Năng (Feature Flags):** Cho phép bật/tắt các tính năng cho một nhóm người dùng nhất định mà không cần triển khai lại mã.

### B. Cách Thức Tích Hợp và Cấu Hình

#### 1. Cấu hình Biến Môi Trường

-   `NEXT_PUBLIC_POSTHOG_KEY`: Khóa công khai (public key) của dự án PostHog.
-   `NEXT_PUBLIC_POSTHOG_HOST`: URL của instance PostHog (ví dụ: `https://app.posthog.com`).

#### 2. Cung Cấp Ngữ Cảnh với `<PostHogProvider>`

PostHog cần được khởi tạo ở phía client. Điều này được thực hiện bằng cách bọc toàn bộ ứng dụng trong một Provider.

-   **Vị trí Provider:** `src/components/analytics/PostHogProvider.tsx`
-   **Vị trí sử dụng:** Provider này được dùng trong layout gốc (`src/app/[locale]/layout.tsx`) để bao bọc toàn bộ ứng dụng.

**Logic trong `PostHogProvider.tsx`:**

```typescript
'use client';

import posthog from 'posthog-js';
import { PostHogProvider as PHProvider } from 'posthog-js/react';
import { useEffect } from 'react';

export const PostHogProvider = (props: { children: React.ReactNode }) => {
  useEffect(() => {
    // Chỉ khởi tạo PostHog nếu có key được cung cấp
    if (Env.NEXT_PUBLIC_POSTHOG_KEY) {
      posthog.init(Env.NEXT_PUBLIC_POSTHOG_KEY, {
        api_host: Env.NEXT_PUBLIC_POSTHOG_HOST,
        // Tắt tính năng tự động bắt pageview, vì chúng ta sẽ tự quản lý nó
        capture_pageview: false,
        capture_pageleave: true, // Bắt sự kiện khi người dùng rời trang
      });
    }
  }, []);

  // ...
  return (
    <PHProvider client={posthog}>
      {/* Component để theo dõi pageview một cách thủ công */}
      <SuspendedPostHogPageView />
      {props.children}
    </PHProvider>
  );
};
```

-   **`capture_pageview: false`**: Chúng ta tắt tính năng mặc định vì Next.js App Router có cách hoạt động khác với các trang web truyền thống. Việc chuyển trang không phải lúc nào cũng tải lại toàn bộ trang.
-   **`<SuspendedPostHogPageView />`**: Đây là một component tùy chỉnh được tạo ra để lắng nghe sự thay đổi URL của Next.js (sử dụng hook `usePathname`) và gọi `posthog.capture('$pageview')` một cách thủ công mỗi khi người dùng điều hướng đến một trang mới. Điều này đảm bảo việc theo dõi pageview chính xác hơn.
