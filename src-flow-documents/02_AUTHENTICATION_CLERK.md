
# 02: Chi Tiết Về Xác Thực Với Clerk

Tài liệu này giải thích sâu về cách hệ thống xác thực người dùng được triển khai trong dự án bằng dịch vụ **Clerk**.

## A. Tổng Quan Về Chức Năng

Clerk là một dịch vụ quản lý người dùng toàn diện, giúp xử lý tất cả các khía cạnh của việc xác thực và quản lý người dùng, bao gồm:

-   **Giao diện người dùng (UI) dựng sẵn:** Cung cấp các component React cho trang đăng nhập, đăng ký, và quản lý hồ sơ người dùng (`<SignIn>`, `<SignUp>`, `<UserProfile>`).
-   **Quản lý phiên đăng nhập:** Tự động quản lý session và token một cách an toàn.
-   **Bảo vệ Route:** Cung cấp các công cụ (middleware) để dễ dàng bảo vệ các trang hoặc API routes chỉ cho phép người dùng đã đăng nhập truy cập.
-   **Tích hợp đa ngôn ngữ:** Hỗ trợ tùy chỉnh ngôn ngữ cho các giao diện của Clerk.
-   **Đăng nhập qua mạng xã hội (Social Login):** Dễ dàng cấu hình để cho phép người dùng đăng nhập bằng Google, Facebook, GitHub, v.v.

## B. Cách Thức Tích Hợp và Cấu Hình

Clerk được tích hợp vào ứng dụng ở nhiều cấp độ khác nhau.

### 1. Cấu hình Biến Môi Trường

Các khóa API của Clerk được lưu trữ trong các biến môi trường để đảm bảo an toàn.

-   `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`: Khóa công khai, an toàn để sử dụng phía client.
-   `CLERK_SECRET_KEY`: Khóa bí mật, chỉ được sử dụng ở phía server.
-   `NEXT_PUBLIC_CLERK_SIGN_IN_URL`: `/sign-in`
-   `NEXT_PUBLIC_CLERK_SIGN_UP_URL`: `/sign-up`
-   `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL`: `/dashboard`
-   `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL`: `/dashboard`

### 2. Tích Hợp ở Middleware (`src/middleware.ts`)

Middleware là nơi Clerk thực hiện vai trò "người gác cổng" cho các trang cần bảo vệ.

-   **`createRouteMatcher`**: Hàm này được dùng để định nghĩa những URL nào cần được bảo vệ.
    ```typescript
    const isProtectedRoute = createRouteMatcher([
      '/dashboard(.*)',
      '/:locale/dashboard(.*)', // Hỗ trợ cả URL đa ngôn ngữ
    ]);
    ```
-   **`clerkMiddleware`**: Đây là "trái tim" của Clerk ở phía server.
    -   Nó sẽ kiểm tra mọi request đi qua.
    -   Nếu request khớp với `isProtectedRoute` (ví dụ: người dùng truy cập `/dashboard`), nó sẽ kiểm tra xem người dùng đã đăng nhập hay chưa (dựa vào cookie).
    -   **`auth().protect()`**: Nếu người dùng chưa đăng nhập, hàm này sẽ tự động chuyển hướng họ đến URL đăng nhập đã được cấu hình. URL này cũng được tùy chỉnh để bao gồm cả `locale` (ngôn ngữ).
    ```typescript
    export default clerkMiddleware(async (auth, req) => {
      if (isProtectedRoute(req)) {
        const locale = /* ...lấy locale từ URL... */;
        const signInUrl = new URL(`${locale}/sign-in`, req.url);

        await auth.protect({
          unauthenticatedUrl: signInUrl.toString(),
        });
      }
      // ...
    });
    ```

### 3. Cung Cấp Ngữ Cảnh (Context) với `<ClerkProvider>`

Để các component phía client có thể truy cập thông tin người dùng (ví dụ: `useUser`), toàn bộ ứng dụng (hoặc ít nhất là các phần cần xác thực) phải được bọc trong `<ClerkProvider>`.

-   **Vị trí:** `src/app/[locale]/(auth)/layout.tsx`
-   **Chức năng:**
    -   Nó cung cấp một React Context chứa tất cả thông tin về trạng thái xác thực của người dùng.
    -   Bất kỳ component con nào trong layout này đều có thể sử dụng các hook của Clerk như `useUser()` hoặc `useAuth()`.
-   **Cấu hình đa ngôn ngữ:**
    -   `ClerkProvider` được cấu hình với thuộc tính `localization` và các URL (`signInUrl`, `signUpUrl`) để đảm bảo giao diện và luồng chuyển hướng của Clerk hoạt động đúng với ngôn ngữ người dùng đã chọn.
    ```tsx
    <ClerkProvider
      localization={clerkLocale}
      signInUrl={signInUrlWithLocale}
      // ...các URL khác
    >
      {props.children}
    </ClerkProvider>
    ```

### 4. Hiển Thị Giao Diện Người Dùng (UI Components)

Clerk cung cấp các component React dựng sẵn để bạn không cần phải tự xây dựng các trang đăng nhập/đăng ký phức tạp.

-   **Vị trí:**
    -   `src/app/[locale]/(auth)/(center)/sign-in/[[...sign-in]]/page.tsx`
    -   `src/app/[locale]/(auth)/(center)/sign-up/[[...sign-up]]/page.tsx`
    -   `src/app/[locale]/(auth)/dashboard/user-profile/[[...user-profile]]/page.tsx`
-   **Cách hoạt động:**
    -   Chỉ cần đặt component `<SignIn />`, `<SignUp />`, hoặc `<UserProfile />` vào trong trang, Clerk sẽ tự động render toàn bộ giao diện và xử lý logic tương ứng.
    -   Cấu trúc `[[...sign-in]]` là một quy ước của Next.js để bắt tất cả các sub-path (ví dụ: `/sign-in/factor-one`), cho phép Clerk xử lý các luồng xác thực đa bước (multi-step authentication).

## C. Luồng Hoạt Động Điển Hình

1.  **Người dùng chưa đăng nhập truy cập `/dashboard`:**
    -   Request đi vào `middleware.ts`.
    -   `isProtectedRoute` trả về `true`.
    -   `clerkMiddleware` được kích hoạt.
    -   `auth().protect()` phát hiện người dùng chưa có phiên đăng nhập.
    -   Người dùng bị chuyển hướng đến `/sign-in`.
2.  **Người dùng hoàn thành đăng nhập:**
    -   Trang `<SignIn />` xử lý thông tin đăng nhập và giao tiếp với máy chủ của Clerk.
    -   Sau khi thành công, Clerk sẽ tạo một phiên đăng nhập và lưu thông tin (dưới dạng token) vào cookie của trình duyệt.
    -   Clerk tự động chuyển hướng người dùng đến `afterSignInUrl`, trong trường hợp này là `/dashboard`.
3.  **Người dùng đã đăng nhập truy cập lại `/dashboard`:**
    -   Request đi vào `middleware.ts`.
    -   `isProtectedRoute` trả về `true`.
    -   `clerkMiddleware` kiểm tra cookie, xác thực phiên đăng nhập là hợp lệ.
    -   Request được cho phép đi tiếp đến trang dashboard.
4.  **Truy cập thông tin người dùng trong Component:**
    -   Trong một component ở trang dashboard, lập trình viên có thể gọi hook `useUser()`.
    -   Hook này đọc thông tin từ `<ClerkProvider>` và trả về dữ liệu của người dùng như `user.fullName`, `user.imageUrl`, v.v.
