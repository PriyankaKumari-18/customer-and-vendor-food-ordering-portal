<img width="1917" height="847" alt="Screenshot 2026-12-19 161828" src="https://github.com/user-attachments/assets/c855ba6a-8874-4d4b-b3f9-4ecf9e05fbe5" />
<img width="1897" height="857" alt="Screenshot 2026-12-19 161752" src="https://github.com/user-attachments/assets/f8838d29-20a0-4f90-9ee9-593b02165d70" />

# Spring Boot Backend

This backend lives in its own `backend/` folder so it stays separate from the Vite frontend.

## Stack included

- Spring Web for REST APIs
- Spring Security with stateless JWT authentication
- BCrypt password hashing
- Spring Data JPA with Hibernate
- H2 by default and optional MySQL profile
- Jakarta Validation on request DTOs
- Lombok in entity and DTO code
- Method-level security with `@PreAuthorize`
- CORS configured for local frontend development

## Main API routes

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `GET /api/shops`
- `GET /api/shops/{shopId}`
- `POST /api/orders`
- `GET /api/orders/me`
- `POST /api/orders/{orderId}/rating`
- `GET /api/vendor/orders`
- `PATCH /api/vendor/shops/{shopId}/status`
- `PATCH /api/vendor/orders/{orderId}/status`

## Demo users

- Customer: `customer@example.com` / `password123`
- Vendor: `vendor@example.com` / `password123`
- Admin: `admin@example.com` / `password123`

## Run

From the `backend/` folder:

```bash
mvn spring-boot:run
```

To use MySQL instead of H2:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=mysql
```

Update `src/main/resources/application-mysql.yml` with your real MySQL credentials first.

## Frontend integration notes

- Send the JWT as `Authorization: Bearer <token>`
- Local CORS is open for `http://localhost:5173` and `http://localhost:3000`
- Roles are `CUSTOMER`, `VENDOR`, and `ADMIN`
