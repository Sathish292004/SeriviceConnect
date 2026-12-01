# 🛠️ ServiceConnect

An on-demand local services marketplace that connects customers with verified trade and home service professionals (plumbing, electrical, cleaning, carpentry, painting and more). Customers discover providers, request bookings, chat, pay and review. Providers manage their business and bookings. Support agents and admins run the platform.

## ✨ Features

### 👤 Customer
- Register, login, email verification and password reset
- Browse and search the service catalog by keyword and category
- Provider directory with ratings and an **interactive map** (Leaflet) with nearby-provider distance filtering
- Provider profiles with working hours, portfolio photos, services, prices and reviews
- Book a service within a provider's working hours, with **idempotent submission** and a **price snapshot** locked at booking time
- Booking lifecycle tracking: `Pending → Accepted → Completed` (or `Rejected` / `Cancelled`)
- **Chat with providers** and receive **quotes** for variable-price services
- Online payment with **Razorpay**, with success, failed and pending states
- Rate and review completed bookings (one review per booking)
- Support tickets and a searchable Help Center
- Notification center and browser **push notifications**

### 🧰 Provider
- Business registration and guided onboarding
- Profile and geolocation management
- Catalog management: create, edit, activate/deactivate and delete services with price and duration
- Weekly availability and shift scheduling
- Portfolio photo upload (JPG / PNG / WEBP, up to 5 MB)
- Accept, reject and complete incoming bookings
- Chat and quote customers, and view reviews and ratings

### 🎧 Support Agent
- Assigned ticket queue with priority and status badges
- Threaded conversations and ticket resolution

### 🛡️ Admin
- Dashboard with platform KPIs
- Approve, suspend and manage providers
- Oversee all support tickets
- Create and manage Help Center articles and categories
- Audit logs

### 🔒 Security
- JWT access and refresh tokens with role-based access control (`CUSTOMER`, `PROVIDER`, `SUPPORT_AGENT`, `ADMIN`)
- Redis-backed **rate limiting** and circuit breaking at the API gateway
- **Chat safety filter** that masks phone numbers, emails and prohibited content
- Request-ID logging across services

## 🏗️ Architecture

```
React (Vite) ──► API Gateway :8080 ──► Eureka discovery :8761
                       │
   ┌───────┬───────┬───┴────┬─────────┬─────────┬─────────┬─────────┐
 auth    user    admin   provider   booking   catalog   review   payment
 :8081   :8082   :8083    :8084     :8085     :8086     :8087    :8088
```

Each service has its own PostgreSQL database and Flyway migrations.

| Service | Port | Responsibility |
|---------|------|----------------|
| `service-discovery` | 8761 | Eureka server |
| `api-gateway` | 8080 | Routing, rate limiting (Redis), circuit breaker |
| `auth-service` | 8081 | Registration, login, JWT, refresh tokens, verification, password reset |
| `user-service` | 8082 | Customer profiles |
| `admin-service` | 8083 | Support tickets, Help Center, audit logs, dashboard |
| `provider-service` | 8084 | Provider profiles, availability, portfolio |
| `booking-service` | 8085 | Bookings, chat, quotes, notifications, push |
| `catalog-service` | 8086 | Service catalog and search |
| `review-service` | 8087 | Ratings and reviews |
| `payment-service` | 8088 | Razorpay order creation and verification |

## 🛠️ Tech Stack

**Backend:** Java 21, Spring Boot 4.1, Spring Cloud (Gateway, Eureka, Resilience4j), Spring Security, JWT (jjwt), Spring Data JPA, PostgreSQL, Flyway, Redis, SpringDoc OpenAPI, Brevo (email/SMS), Razorpay, Maven

**Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Radix UI, TanStack Query, Zustand, React Hook Form + Zod, Axios, React Router, Leaflet, Recharts

## 📁 Project Structure

```
ServiceConnect/
├── Back-End-Services/
│   ├── service-discovery/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── user-service/
│   ├── admin-service/
│   ├── provider-service/
│   ├── booking-service/
│   ├── catalog-service/
│   ├── review-service/
│   └── payment-service/
├── Front-End/
│   ├── src/ (pages, components, api, store, hooks, layouts)
│   └── screenshots/
├── documentation.md                     # Full technical documentation
└── ServiceConnect_Complete_Features.md  # Detailed feature list
```

## 📋 Prerequisites

- JDK 21
- Node.js 18+
- PostgreSQL
- Redis (used by the gateway rate limiter)
- Razorpay test keys
- Brevo API key (optional; email/SMS fall back to logging)

## 🚀 Getting Started

### 1. Clone
```bash
git clone https://github.com/Sathish292004/SeriviceConnect.git
cd SeriviceConnect
```

### 2. Create databases
Create one PostgreSQL database per service: `serviceconnect_auth`, `serviceconnect_user`, `serviceconnect_provider`, `serviceconnect_catalog`, `serviceconnect_booking`, `serviceconnect_review`, `serviceconnect_payment` and `serviceconnect_admin`. Flyway creates the tables on startup.

### 3. Set environment variables

| Variable | Used by | Purpose |
|----------|---------|---------|
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | All DB services | PostgreSQL connection |
| `JWT_SECRET` | auth, gateway and all services | Token signing key (must be identical everywhere) |
| `JWT_ISSUER` | auth | Defaults to `serviceconnect-auth` |
| `REDIS_HOST`, `REDIS_PORT` | api-gateway | Rate limiter (default `localhost:6379`) |
| `EUREKA_SERVER_URL` | All services | Defaults to `http://localhost:8761/eureka/` |
| `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` | payment-service | Razorpay credentials |
| `BREVO_API_KEY`, `BREVO_SENDER_EMAIL` | auth, booking | Email/SMS delivery |

### 4. Start the backend (in this order)
```bash
cd Back-End-Services/service-discovery && ./mvnw spring-boot:run
# then: auth-service, user-service, provider-service, catalog-service,
# review-service, payment-service, booking-service, admin-service, api-gateway
```

### 5. Start the frontend
```bash
cd Front-End
cp .env.example .env     # add your Razorpay key ID
npm install
npm run dev
```
The dev server runs on `http://localhost:3000` and proxies API calls to the gateway and services.

## 🔄 Main Flow

```
Customer → Browse services → Pick provider → Chat / get quote → Book
        → Provider accepts → Service completed → Pay → Review

Customer → Create support ticket → Support agent replies → Resolved
```

## 📖 Documentation

- [`documentation.md`](documentation.md): architecture, full API reference, database schemas, RBAC matrix, booking state machine
- [`ServiceConnect_Complete_Features.md`](ServiceConnect_Complete_Features.md): feature list by role

## 📸 Screenshots

See the [`Front-End/screenshots`](Front-End/screenshots) folder for UI screenshots covering booking, chat, quotes, maps, payments and notifications.

## 📄 License

Educational Use Only. See [LICENSE](LICENSE) for details.

## 👤 Author

**Sathish**
GitHub: [@Sathish292004](https://github.com/Sathish292004)
