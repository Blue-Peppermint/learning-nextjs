
# 07: Các Khái Niệm Nền Tảng Của Next.js và React

Tài liệu này giải thích các khái niệm, quy ước và cú pháp cốt lõi của Next.js và React được sử dụng trong dự án. Nó được thiết kế để giúp các lập trình viên mới (hoặc những người chuyển từ các framework khác) nhanh chóng nắm bắt được cách dự án được cấu trúc và hoạt động.

## Phần 1: Next.js App Router

Dự án này sử dụng **App Router**, một mô hình định tuyến và render mới của Next.js (từ phiên bản 13 trở đi).

### 1. Định tuyến dựa trên thư mục (File-based Routing)

-   **Khái niệm:** Mỗi trang trong ứng dụng của bạn tương ứng với một thư mục bên trong `src/app`.
-   **Tệp `page.tsx`:** Đây là tệp chứa UI chính cho một route. Ví dụ, `src/app/about/page.tsx` sẽ tạo ra route `http://<domain>/about`.
-   **Tệp `layout.tsx`:** Tệp này định nghĩa một UI chung được chia sẻ cho nhiều trang. Layout có thể được lồng vào nhau. Ví dụ, `src/app/layout.tsx` là layout gốc cho toàn bộ ứng dụng.

### 2. Server Components vs. Client Components

Đây là một trong những khái niệm quan trọng nhất của App Router.

-   **Server Components (Mặc định):**
    -   **Định nghĩa:** Là các component React được render **hoàn toàn trên máy chủ**. Mã nguồn của chúng không bao giờ được gửi đến trình duyệt.
    -   **Ưu điểm:**
        -   **Bảo mật:** Có thể truy cập trực tiếp vào backend (ví dụ: database, file hệ thống, API keys) mà không sợ lộ thông tin.
        -   **Hiệu suất:** Giảm lượng JavaScript cần tải về phía client, giúp trang tải nhanh hơn.
        -   **Tốt cho SEO:** Nội dung được render sẵn dưới dạng HTML.
    -   **Hạn chế:** **Không thể** sử dụng các hook tương tác như `useState`, `useEffect`, hoặc các sự kiện như `onClick`.
    -   **Cách nhận biết:** Mặc định, tất cả các tệp `.tsx` trong `src/app` đều là Server Components.

-   **Client Components:**
    -   **Định nghĩa:** Là các component React truyền thống mà bạn đã quen thuộc. Chúng được render trên server (để tải trang ban đầu nhanh) và sau đó được "hydrate" (thêm tương tác) trên trình duyệt.
    -   **Khi nào cần dùng:** Khi bạn cần sử dụng state, effects, hoặc bất kỳ tương tác nào từ người dùng.
    -   **Cách khai báo:** Bạn phải đặt chỉ thị `"use client";` ở **dòng đầu tiên** của tệp.
    -   **Ví dụ:** Một form có các ô nhập liệu, một nút bấm có sự kiện `onClick`.

**Quy tắc vàng:** Hãy giữ các component của bạn là Server Component cho đến khi bạn thực sự cần một tính năng chỉ có ở Client Component. Cố gắng đưa logic client xuống các component con nhỏ nhất có thể (ví dụ: một component `<Button>` là Client Component, nhưng trang chứa nó vẫn là Server Component).

### 3. Dynamic Segments (Segment Động)

-   **Khái niệm:** Cho phép bạn tạo các route từ dữ liệu động, ví dụ như ID của một bài viết hoặc tên của một sản phẩm.
-   **Cú pháp:** Đặt tên thư mục trong dấu ngoặc vuông `[]`.
-   **Ví dụ:** `src/app/portfolio/[slug]/page.tsx`
    -   Thư mục `[slug]` sẽ khớp với các URL như `/portfolio/project-a`, `/portfolio/project-b`.
    -   Giá trị của `slug` (`'project-a'`, `'project-b'`) sẽ được truyền vào component trang thông qua `props.params`.
    ```tsx
    // props.params sẽ là { slug: 'project-a' }
    export default function PortfolioPage(props: { params: { slug: string } }) {
      return <h1>Details for {props.params.slug}</h1>;
    }
    ```

### 4. Route Groups (Nhóm Route)

-   **Khái niệm:** Cho phép bạn tổ chức các route thành các nhóm logic mà **không** ảnh hưởng đến URL cuối cùng.
-   **Cú pháp:** Đặt tên thư mục trong dấu ngoặc đơn `()`.
-   **Ví dụ:** `src/app/(marketing)/about/page.tsx`
    -   Thư mục `(marketing)` chỉ dùng để tổ chức.
    -   URL cuối cùng vẫn là `/about`, không phải là `/marketing/about`.
-   **Lợi ích:** Thường được dùng để áp dụng một layout cụ thể cho một nhóm trang. Ví dụ, tất cả các trang trong nhóm `(marketing)` có thể chia sẻ cùng một `layout.tsx` đặt trong thư mục `(marketing)`.

## Phần 2: Các Khái Niệm React và Cú Pháp Hiện Đại

### 1. Hooks

-   **`useState`**: Dùng để quản lý trạng thái (state) bên trong một Client Component. Khi state thay đổi, component sẽ render lại.
-   **`useEffect`**: Dùng để thực hiện các "side effect" (tác dụng phụ) trong Client Components, ví dụ như gọi API, tương tác với DOM, hoặc thiết lập các subscription.
-   **`useContext`**: Cho phép truy cập vào một "context" (ngữ cảnh) được cung cấp bởi một component cha (Provider). Dự án này sử dụng nó rất nhiều, ví dụ như `<ClerkProvider>` và `<PostHogProvider>` cung cấp context cho các component con.

### 2. Cú pháp `async`/`await` trong Server Components

Vì Server Components chạy trên server và có thể thực hiện các tác vụ bất đồng bộ (như gọi DB), việc sử dụng `async`/`await` trực tiếp trong component là rất phổ biến.

```tsx
// Đây là một Server Component
export default async function Page() {
  // Dùng await để đợi kết quả từ một hàm bất đồng bộ
  const data = await fetchDataFromDatabase();

  return <div>{data.name}</div>;
}
```

### 3. TypeScript

Dự án được viết hoàn toàn bằng TypeScript, giúp tăng cường sự an toàn và dễ bảo trì cho mã nguồn.

-   **Type Inference:** TypeScript thường tự động suy ra kiểu dữ liệu.
-   **Interfaces & Types:** Sử dụng `interface` hoặc `type` để định nghĩa "hình dạng" của các đối tượng, giúp đảm bảo dữ liệu luôn có cấu trúc đúng.
-   **Generics:** Cho phép viết các hàm và component có thể hoạt động với nhiều kiểu dữ liệu khác nhau.
