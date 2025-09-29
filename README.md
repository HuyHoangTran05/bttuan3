# Spring Boot JWT RBAC Demo (Users & Blogs)

Dự án demo REST API với Spring Boot + Spring Security + JWT, quản lý phân quyền theo role:
- ROLE_USER: chỉ được gọi các API GET và cập nhật blog của chính mình
- ROLE_ADMIN: được toàn quyền (GET, POST, PUT, DELETE)

Tài nguyên chính: users và blogs. Có kèm script PowerShell để test nhanh.

---

## Công nghệ
- Java 17, Spring Boot 3
- Spring Web, Spring Security, Spring Data JPA
- H2 (in-memory) làm CSDL
- JJWT (HS512)

---

## Chạy nhanh
Yêu cầu: JDK 17.

Windows (cmd.exe):
```bat
C:\Users\Asus\IdeaProjects\bttuan3\mvnw.cmd clean package -DskipTests
C:\Users\Asus\IdeaProjects\bttuan3\mvnw.cmd spring-boot:run
```
Ứng dụng lắng nghe tại http://localhost:8080

Khởi tạo tài khoản mẫu:
```bat
curl -X POST http://localhost:8080/api/auth/init
```
Tạo sẵn:
- admin/admin123 (ROLE_ADMIN)
- user/user123 (ROLE_USER)

Test nhanh bằng PowerShell script (tùy chọn):
```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\test-api.ps1
```

---

## Xác thực & Cấp token
- Login: `POST /api/auth/login`
  - Request
    ```json
    { "username": "admin", "password": "admin123" }
    ```
  - Response
    ```json
    { "token": "<JWT>" }
    ```
- Dùng token cho các API khác: thêm header
  - `Authorization: Bearer <JWT>`

Khởi tạo user mẫu để test: `POST /api/auth/init`

Cấu hình JWT (xem `src/main/resources/application.properties`):
- `jwt.secret`: khóa bí mật (đã dài >= 64 bytes cho HS512)
- `jwt.expirationMs`: thời gian sống của token (ms)

---

## Phân quyền & Quy tắc ownership
- Users
  - ADMIN: có thể xem danh sách tất cả users, tạo/sửa/xóa users
  - USER: có thể xem thông tin của chính mình (`/api/users/me` hoặc `/api/users/{id}` nếu {id} là của chính mình)
- Blogs
  - ADMIN: có quyền đầy đủ (GET/POST/PUT/DELETE), có thể gán owner của blog
  - USER: chỉ được xem danh sách/chi tiết và cập nhật blog mà mình sở hữu
    - Không được tạo mới hoặc xóa blog (mặc định trong demo này)
- Lưu ý: role trong DB lưu dạng `ROLE_USER`, `ROLE_ADMIN` (chuẩn Spring Security). Khi check dùng `hasRole('ADMIN')` là đúng.

---

## API Users
Base path: `/api/users`

- GET `/api/users` (ADMIN)
- GET `/api/users/me` (USER, ADMIN) – trả về thông tin của user hiện tại
- GET `/api/users/{id}` (USER, ADMIN) – USER chỉ xem được nếu {id} là của chính mình
- POST `/api/users` (ADMIN)
  - Body (ví dụ):
    ```json
    {
      "username": "alice",
      "password": "alice123",
      "roles": ["ROLE_USER"]
    }
    ```
  - Ghi chú: password sẽ được mã hóa trước khi lưu nếu bạn gửi plain text.
- PUT `/api/users/{id}` (ADMIN)
- DELETE `/api/users/{id}` (ADMIN)

Response cho Users API sử dụng DTO `UserSummary` (id, username, roles) – không trả về password.

---

## API Blogs
Base path: `/api/blogs`

- GET `/api/blogs` (USER, ADMIN)
  - USER: chỉ thấy danh sách blog do chính mình sở hữu
  - ADMIN: thấy tất cả
- GET `/api/blogs/{id}` (USER, ADMIN)
  - USER: chỉ xem được nếu là blog của chính mình
  - ADMIN: xem được tất cả
- POST `/api/blogs` (ADMIN)
  - Body (ví dụ):
    ```json
    { "title": "First blog", "content": "Hello", "ownerUsername": "user" }
    ```
  - Nếu không truyền `ownerUsername`, mặc định owner là người tạo (admin).
- PUT `/api/blogs/{id}` (USER, ADMIN)
  - USER: chỉ cập nhật được blog do mình sở hữu
  - ADMIN: cập nhật được tất cả, và có thể thay đổi owner
- DELETE `/api/blogs/{id}` (ADMIN)

Ghi chú: Nếu bạn muốn cho USER được tạo blog của chính mình, có thể đổi `@PreAuthorize` của POST `/api/blogs` thành `hasAnyRole('USER','ADMIN')` và trong controller tự động gán `ownerUsername` = username hiện tại khi người gọi là USER.

---

## Ví dụ cURL (Windows cmd)
1) Đăng nhập lấy token (admin):
```bat
curl -X POST "http://localhost:8080/api/auth/login" -H "Content-Type: application/json" -d "{\"username\":\"admin\",\"password\":\"admin123\"}"
set ADMIN_TOKEN=eyJhbGciOi...
```

2) Admin tạo blog (gán cho user):
```bat
curl -X POST "http://localhost:8080/api/blogs" ^
  -H "Authorization: Bearer %ADMIN_TOKEN%" ^
  -H "Content-Type: application/json" ^
  -d "{\"title\":\"User Owned Blog\",\"content\":\"Owned by user\",\"ownerUsername\":\"user\"}"
```

3) Đăng nhập user và xem/cập nhật blog của chính mình:
```bat
curl -X POST "http://localhost:8080/api/auth/login" -H "Content-Type: application/json" -d "{\"username\":\"user\",\"password\":\"user123\"}"
set USER_TOKEN=eyJhbGciOi...

REM USER chỉ thấy blog của mình
curl -X GET "http://localhost:8080/api/blogs" -H "Authorization: Bearer %USER_TOKEN%"

REM USER cập nhật blog của mình (ví dụ id=2)
curl -X PUT "http://localhost:8080/api/blogs/2" ^
  -H "Authorization: Bearer %USER_TOKEN%" ^
  -H "Content-Type: application/json" ^
  -d "{\"title\":\"User Blog (edited)\",\"content\":\"Updated content\"}"
```

4) USER thử cập nhật blog của admin (sẽ 403):
```bat
curl -X PUT "http://localhost:8080/api/blogs/1" ^
  -H "Authorization: Bearer %USER_TOKEN%" ^
  -H "Content-Type: application/json" ^
  -d "{\"title\":\"Hacked\",\"content\":\"Hacked\"}"
```

5) ADMIN xem users và xóa user:
```bat
curl -X GET "http://localhost:8080/api/users" -H "Authorization: Bearer %ADMIN_TOKEN%"
curl -X DELETE "http://localhost:8080/api/users/2" -H "Authorization: Bearer %ADMIN_TOKEN%"
```

---

## Lỗi thường gặp
- 401 Unauthorized: Thiếu hoặc token sai/expired. Hãy login lại để lấy token mới và gắn header `Authorization: Bearer <JWT>`.
- 403 Forbidden: Không đủ quyền (ví dụ USER cập nhật blog không phải của mình, hoặc gọi POST/DELETE blogs, hoặc truy cập danh sách users khi không phải ADMIN).
- Dữ liệu mất sau khi restart: do dùng H2 in-memory; gọi lại `/api/auth/init` để seed.

---

## Cấu hình hữu ích
`src/main/resources/application.properties`
```properties
spring.jpa.hibernate.ddl-auto=update
spring.h2.console.enabled=false
jwt.secret=<khóa bí mật đủ dài>
jwt.expirationMs=3600000
```
Muốn bật H2 console phục vụ debug: chuyển `spring.h2.console.enabled=true` và truy cập `/h2-console` (đã được permitAll trong SecurityConfig).

---

## Cấu trúc chính
```
src/main/java/org/example/bttuan3
  ├── controller
  │   ├── AuthController.java
  │   ├── BlogController.java
  │   └── UsersController.java
  ├── dto
  │   ├── LoginRequest.java
  │   ├── LoginResponse.java
  │   └── UserSummary.java
  ├── model (User, Blog, ...)
  ├── repository (UserRepository, BlogRepository)
  ├── security (SecurityConfig, JwtUtil, JwtAuthenticationFilter, ...)
  └── service (BlogService, ...)
```

---

## Postman
Bạn có thể tạo các request tương tự như phần cURL. Nhớ thêm header `Authorization: Bearer <JWT>` sau khi đăng nhập.

---

## Ghi chú khác
- Mật khẩu được mã hóa bằng BCrypt khi tạo/cập nhật user (trong `UsersController`).
- Roles trong DB cần prefix `ROLE_` để tương thích với Spring Security.
- Có kèm `scripts/test-api.ps1` để smoke-test nhanh toàn bộ luồng.
