
# 04: Chi Tiết Về Quốc Tế Hóa (i18n) Với next-intl

Tài liệu này giải thích chi tiết cách dự án triển khai đa ngôn ngữ (Internationalization - i18n) bằng thư viện **`next-intl`**.

## A. Tổng Quan Về Chức Năng

`next-intl` là một thư viện mạnh mẽ được thiết kế riêng cho Next.js App Router, cung cấp một giải pháp hoàn chỉnh cho i18n, bao gồm:

-   **Định tuyến dựa trên ngôn ngữ (Locale-based Routing):** Tự động xử lý các URL có chứa tiền tố ngôn ngữ (ví dụ: `/en/about`, `/fr/about`).
-   **Quản lý tệp dịch:** Cung cấp một cách có cấu trúc để quản lý các chuỗi văn bản dịch trong các tệp JSON.
-   **Render phía Server (SSR):** Hỗ trợ đầy đủ cho Server Components, giúp nội dung được dịch sẵn từ server, tốt cho SEO và hiệu suất.
-   **Hooks cho Client Components:** Cung cấp các React hooks để truy cập các bản dịch trong các component tương tác phía client.

## B. Cách Thức Tích Hợp và Cấu Hình

### 1. Cấu hình các ngôn ngữ được hỗ trợ

Các ngôn ngữ mà ứng dụng hỗ trợ được định nghĩa tập trung tại `src/libs/I18nRouting.ts`.

```typescript
export const routing = {
  // Danh sách tất cả các ngôn ngữ được hỗ trợ.
  locales: ['en', 'fr'],

  // Ngôn ngữ mặc định sẽ được sử dụng nếu không có ngôn ngữ nào được chỉ định.
  defaultLocale: 'en',
};
```

### 2. Quản lý các tệp dịch

Tất cả các chuỗi văn bản dịch được lưu trữ trong thư mục `src/locales/`. Mỗi ngôn ngữ có một tệp JSON riêng.

-   `src/locales/en.json`: Chứa các bản dịch tiếng Anh.
-   `src/locales/fr.json`: Chứa các bản dịch tiếng Pháp.

**Ví dụ về cấu trúc tệp `en.json`:**

```json
{
  "Index": {
    "title": "Hello world!",
    "description": "This is a sample description."
  },
  "About": {
    "title": "About Us",
    "description": "Information about our company."
  }
}
```

### 3. Tích hợp ở Middleware (`src/middleware.ts`)

Middleware đóng vai trò trung tâm trong việc xác định ngôn ngữ và định tuyến cho người dùng.

```typescript
import createMiddleware from 'next-intl/middleware';
import { routing } from './libs/I18nRouting';

// 1. Tạo ra một i18n middleware với cấu hình đã định nghĩa
const handleI18nRouting = createMiddleware(routing);

export default async function middleware(request: NextRequest) {
  // ... logic của Arcjet và Clerk chạy trước ...

  // 2. Sau khi các kiểm tra bảo mật và xác thực hoàn tất,
  // middleware của next-intl sẽ xử lý request.
  // Nó sẽ:
  // - Nhìn vào URL (ví dụ: /fr/dashboard) để xác định locale là 'fr'.
  // - Nếu URL không có locale (ví dụ: /dashboard), nó sẽ sử dụng locale mặc định ('en')
  //   và có thể chuyển hướng người dùng đến URL có locale (/en/dashboard).
  // - Thiết lập locale cho request để các Server Component sau đó có thể truy cập.
  return handleI18nRouting(request);
}
```

### 4. Sử dụng bản dịch trong Components

Cách bạn lấy và hiển thị chuỗi dịch phụ thuộc vào loại component (Server hay Client).

**a. Trong Server Components (ví dụ: `page.tsx`, `layout.tsx`)**

Server Components không thể sử dụng hooks. Thay vào đó, chúng ta sử dụng một hàm helper được tạo sẵn.

-   **Vị trí helper:** `src/libs/I18n.ts`
-   **Cách sử dụng:**
    ```tsx
    import { createI18nServer } from '@/libs/I18n';

    export default async function MyPage() {
      // Gọi hàm createI18nServer và truyền vào namespace (khóa cấp cao nhất trong file JSON)
      const { t } = await createI18nServer('Index');

      return (
        <div>
          {/* Sử dụng hàm t để lấy chuỗi dịch */}
          <h1>{t('title')}</h1>
          <p>{t('description')}</p>
        </div>
      );
    }
    ```

**b. Trong Client Components (ví dụ: các component có `"use client"`)**

Client Components sử dụng hook `useTranslations` do `next-intl` cung cấp.

-   **Cách sử dụng:**
    ```tsx
    'use client';

    import { useTranslations } from 'next-intl';

    export function MyInteractiveComponent() {
      // Gọi hook và truyền vào namespace
      const t = useTranslations('Index');

      return (
        <button onClick={() => alert(t('title'))}>
          Show Title
        </button>
      );
    }
    ```

### 5. Điều hướng (Navigation) đa ngôn ngữ

Để đảm bảo việc điều hướng giữa các trang vẫn giữ nguyên tiền tố ngôn ngữ trên URL, dự án sử dụng các phiên bản tùy chỉnh của `Link` và `useRouter`.

-   **Vị trí:** `src/libs/I18nNavigation.ts`
-   **Vấn đề:** Component `<Link href="/about">` mặc định của Next.js sẽ không tự động thêm `/en/` hay `/fr/` vào URL.
-   **Giải pháp:** `I18nNavigation.ts` export một phiên bản đã được "bọc" lại của `Link` và các hàm điều hướng khác. Phiên bản này sẽ tự động thêm `locale` hiện tại vào URL.
-   **Cách sử dụng:**
    ```tsx
    // Thay vì: import { Link } from 'next/navigation';
    import { Link } from '@/libs/I18nNavigation';

    function NavigationMenu() {
      return (
        <nav>
          {/* Link này sẽ tự động trỏ đến /en/about hoặc /fr/about
              tùy thuộc vào ngôn ngữ hiện tại của trang. */}
          <Link href="/about">About Us</Link>
        </nav>
      );
    }
    ```
