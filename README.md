# customer-and-vendor-food-ordering-portal
Food ordering web app with separate Customer and Vendor portals, built using Spring Boot, JWT authentication, H2/MySQL, and React (Vite)
<img width="1917" height="847" alt="Screenshot 2026-12-19 161828" src="https://github.com/user-attachments/assets/30a87a67-df55-4800-b836-098aae9ead2c" />
<img width="1897" height="857" alt="Screenshot 2026-12-19 161752" src="https://github.com/user-attachments/assets/5a5333a8-bc4d-4af9-a95e-c040aa45c3c9" />

# customer-and-vendor-food-ordering-portal

Full-stack food ordering web app with separate Customer and Vendor portals, built using Spring Boot, JWT authentication, H2/MySQL, and React (Vite).

<!-- Keep your two uploaded screenshot links right here -->

## Key Features
- **Role-Based Authentication:** Separate Customer and Vendor login/registration secured with Spring Security and JWT.
- **Customer Portal:** Browse shops and menus, add items to the cart, place orders, track active order status, and rate completed orders.
- **Vendor Portal:** Manage shop availability (open/closed) and update incoming order statuses in the shop queue.
- **Database Flexibility:** Runs out of the box with an in-memory H2 database, with a MySQL configuration profile included.

## Tech Stack
- **Backend:** Java 21, Spring Boot, Spring Security (JWT), Spring Data JPA, Hibernate, Maven
- **Frontend:** React, Vite, React Router
- **Database:** H2 (default) / MySQL

## How to Run Locally

### Prerequisites
- Java 21 (JDK)
- Apache Maven
- Node.js & npm

### 1. Start the Backend
```bash
cd backend
mvn spring-boot:run
```
- The backend runs on `http://localhost:8080`.
- H2 Console is available at `http://localhost:8080/h2-console` (JDBC URL: `jdbc:h2:mem:foodapp`, User: `SA`).

### 2. Start the Frontend
Open a second terminal:
```bash
cd Frontend
npm install
npm run dev
```
- Open `http://localhost:5173` in your browser.

## Demo Login
Use the **Customer Demo** or **Vendor Demo** buttons on the login page to quickly test both portals.


