
# 05: Chi Tiết Về Cơ Sở Dữ Liệu Với Drizzle ORM

Tài liệu này giải thích cách dự án tương tác với cơ sở dữ liệu (database) bằng cách sử dụng **Drizzle ORM**, một Object-Relational Mapper (ORM) hiện đại và an toàn về kiểu dữ liệu (type-safe).

## A. Tổng Quan Về Chức Năng

Drizzle ORM cho phép lập trình viên làm việc với cơ sở dữ liệu SQL bằng cách sử dụng TypeScript, thay vì phải viết các chuỗi SQL thô. Lợi ích chính bao gồm:

-   **An toàn về kiểu (Type Safety):** Drizzle tự động suy ra các kiểu dữ liệu (types) từ schema của database. Nếu bạn cố gắng truy vấn một cột không tồn tại hoặc chèn sai kiểu dữ liệu, TypeScript sẽ báo lỗi ngay ở giai đoạn phát triển.
-   **Cú pháp gần với SQL:** Cú pháp của Drizzle được thiết kế để quen thuộc với những người đã biết SQL, giúp việc viết các truy vấn phức tạp trở nên dễ dàng hơn.
-   **Hiệu suất cao:** Drizzle là một ORM "mỏng", không có nhiều lớp trừu tượng phức tạp, giúp các truy vấn chạy nhanh và hiệu quả.
-   **Hỗ trợ Migration:** Cung cấp công cụ `drizzle-kit` để tự động tạo các tệp migration SQL dựa trên sự thay đổi trong schema.

## B. Cách Thức Tích Hợp và Cấu Hình

### 1. Cấu hình kết nối

-   **Biến môi trường:** URL kết nối đến cơ sở dữ liệu PostgreSQL được lưu trong biến môi trường `DATABASE_URL`.
-   **Tệp cấu hình Drizzle (`drizzle.config.ts`):** Tệp này chỉ định cho công cụ `drizzle-kit` biết nơi tìm schema, nơi lưu các tệp migration và thông tin kết nối DB.
    ```typescript
    export default defineConfig({
      schema: './src/models/Schema.ts', // Đường dẫn đến file định nghĩa schema
      dialect: 'postgresql',
      dbCredentials: {
        url: process.env.DATABASE_URL!, // Lấy chuỗi kết nối từ biến môi trường
      },
      migrations: {
        table: 'drizzle_migrations', // Tên bảng để theo dõi các migration đã chạy
        schema: 'public',
      },
    });
    ```

### 2. Định nghĩa Schema (`src/models/Schema.ts`)

Đây là nơi bạn định nghĩa cấu trúc của các bảng trong cơ sở dữ liệu bằng TypeScript. Drizzle sẽ sử dụng tệp này làm "nguồn chân lý".

-   Mỗi bảng được định nghĩa bằng cách sử dụng các hàm như `pgTable`.
-   Mỗi cột được định nghĩa với kiểu dữ liệu tương ứng (ví dụ: `serial`, `varchar`, `timestamp`).

**Ví dụ về định nghĩa bảng `users`:**

```typescript
import { pgTable, serial, varchar, timestamp } from 'drizzle-orm/pg-core';

export const users = pgTable('users', {
  id: serial('id').primaryKey(),
  clerkId: varchar('clerk_id', { length: 256 }).notNull().unique(),
  email: varchar('email', { length: 256 }).notNull().unique(),
  createdAt: timestamp('created_at').defaultNow().notNull(),
});
```

### 3. Tạo và Chạy Migrations

Khi bạn thay đổi schema (ví dụ: thêm một cột mới vào bảng `users`), bạn cần cập nhật cơ sở dữ liệu thực tế. Quá trình này được quản lý bằng migrations.

1.  **Tạo tệp Migration:**
    -   Bạn chạy lệnh: `npm run db:generate`
    -   `drizzle-kit` sẽ so sánh trạng thái hiện tại của `Schema.ts` với trạng thái cuối cùng đã được ghi nhận.
    -   Nó sẽ tự động tạo ra một tệp SQL mới trong thư mục `migrations/` chứa các lệnh cần thiết để cập nhật DB (ví dụ: `ALTER TABLE "users" ADD COLUMN "new_column" ...`).
2.  **Chạy Migration:**
    -   **Trong môi trường phát triển:** Bạn có thể chạy `npm run db:migrate` để áp dụng các tệp migration vào database.
    -   **Trong môi trường production:** Quá trình này được tự động hóa. Như đã đề cập trong tài liệu tổng quan, tệp `src/instrumentation.ts` sẽ tự động chạy logic migration (`src/utils/DBMigration.ts`) mỗi khi ứng dụng khởi động, đảm bảo database luôn được cập nhật.

### 4. Thực hiện Truy vấn (Query)

Logic truy vấn được đặt trong các tệp tương ứng, ví dụ như trong các API Routes.

-   **Khởi tạo instance DB:** Một instance của Drizzle được khởi tạo trong `src/libs/DB.ts` để có thể tái sử dụng.
-   **Cách viết truy vấn:**

**Ví dụ: Lấy một người dùng bằng `clerkId`**

```typescript
import { db } from '@/libs/DB';
import { users } from '@/models/Schema';
import { eq } from 'drizzle-orm';

async function getUserByClerkId(clerkId: string) {
  // db.select(): Chọn các cột cần lấy
  // .from(users): Từ bảng 'users'
  // .where(eq(users.clerkId, clerkId)): Với điều kiện cột 'clerkId' bằng với giá trị được cung cấp
  const userList = await db.select().from(users).where(eq(users.clerkId, clerkId));

  return userList[0]; // Trả về người dùng đầu tiên tìm thấy
}
```

**Ví dụ: Chèn một người dùng mới**

```typescript
async function createUser(clerkId: string, email: string) {
  const newUser = await db
    .insert(users) // Chèn vào bảng 'users'
    .values({     // Với các giá trị sau
      clerkId: clerkId,
      email: email,
    })
    .returning(); // Trả về bản ghi vừa được tạo

  return newUser[0];
}
```

-   **`eq`**: Là một "drizzle operator", tương đương với toán tử `=` trong SQL. Drizzle cung cấp nhiều operator khác như `gt` (lớn hơn), `lt` (nhỏ hơn), `like`, v.v.
