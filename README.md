# 🏥 AerithPharmacy — Technical & Architectural System Documentation

> **Version:** 1.0.0  
> **Status:** Production / Active Development  
> **Frontend URL (Production):** [https://farmaciaaerith.netlify.app](https://farmaciaaerith.netlify.app)  
> **Environment:** FastAPI (Python 3.12+) + Django ORM + Angular (v22+) + PostgreSQL / SQLite  

---

## 📑 Table of Contents
1. [Project Overview & Purpose](#1-project-overview--purpose)
2. [Functional Scope & Business Modules](#2-functional-scope--business-modules)
3. [Tech Stack](#3-tech-stack)
4. [Layered Software Architecture](#4-layered-software-architecture)
   - [4.1 Backend Architecture (FastAPI + Django ORM)](#41-backend-architecture-fastapi--django-orm)
   - [4.2 Frontend Architecture (Angular v22+)](#42-frontend-architecture-angular-v22)
5. [Authentication, Single Session, Polling & Cookie Strategy](#5-authentication-single-session-polling--cookie-strategy)
   - [5.1 Single Active Session Mechanism](#51-single-active-session-mechanism)
   - [5.2 Frontend Session Polling / Heartbeat (every 30s)](#52-frontend-session-polling--heartbeat-every-30s)
   - [5.3 Technical Cookie Configuration & Cross-Site Security](#53-technical-cookie-configuration--cross-site-security)
6. [Transaction Handling & Critical Business Rules](#6-transaction-handling--critical-business-rules)
7. [Auditing & Traceability](#7-auditing--traceability)
8. [Infrastructure & Deployment](#8-infrastructure--deployment)
9. [Screenshots](#9-screenshots)

---

## 1. Project Overview & Purpose

**AerithPharmacy** is an enterprise-grade comprehensive platform designed for the operational, commercial, and administrative management of modern pharmacies. Its main objective is to solve critical challenges in the pharmaceutical industry:

- **Strict inventory and expiration date control** through intelligent **FEFO** (*First Expired, First Out*) dispatching.
- **Ultra-fast Point of Sale (POS)**, intuitive and optimized for counter transactions with multiple payment methods, clients, and dynamic discounts.
- **Single active session and banking-grade security**, preventing simultaneous logins with the same credentials and monitoring in real time via *heartbeat polling*.
- **Invoicing and legal traceability**, guaranteeing consecutive numeric sequences, tax reports, and record immutability.
- **Purchase and supplier management**, monitoring cost fluctuations and stock replenishment.
- **Continuous real-time auditing**, logging every relevant action with user, IP, and change metadata.

```mermaid
flowchart LR
    subgraph Inbound ["1. Supply"]
        PROV["Suppliers"] -->|"Invoices & Prices"| PURCH["Purchases Module"]
        PURCH -->|"Batch Entry"| INV["Central Inventory\n(FEFO Control)"]
    end

    subgraph POS_Group ["2. Point of Sale (POS)"]
        USER["Cashier / User\n(Single Session RBAC)"] -->|"Starts Shift"| POS["POS Terminal"]
        CLI["Client Directory\n(History & Credit)"] -->|"Identification"| POS
        PROM["Promotions Engine\n(2x1, % Discount)"] -->|"Calculates Discounts"| POS
        INV <-->|"Stock Query & Reservation"| POS
    end

    subgraph Outbound ["3. Invoicing"]
        POS -->|"Sale Checkout"| FACT["Fiscal Invoicing\n(Sequence & VAT)"]
        FACT -->|"Delivers Receipt / Invoice"| CLI
    end

    subgraph Traceability ["4. Continuous Auditing"]
        AUD["Audit Logs\n(JSON Snapshot, IP, User)"]
        INV -.-> AUD
        POS -.-> AUD
        FACT -.-> AUD
        USER -.-> AUD
    end
```

---

## 2. Functional Scope & Business Modules

The system is composed of decoupled yet interconnected domain modules:

| Module | Description & Key Capabilities |
| :--- | :--- |
| **`users` & `auth`** | User management, secure JWT authentication in HttpOnly Cookies, **single active session**, failed attempt control, temporary lockout, and granular RBAC with Roles and Permissions. |
| **`products`** | Master medication catalog, categories, active ingredients, mandatory prescription indicator, fractionable medications (pill vs. box), and batches (`Batch`) with manufacturing and expiration dates. |
| **`sales` (POS)** | Fast counter billing module. Reactive in-memory cart with Angular Signals, real-time promotion application, tax breakdown (VAT), change calculation, and support for cash, cards, and transfers. |
| **`invoicing`** | Formal invoice issuance (`Invoice` and `InvoiceDetail`). Invoice statuses (Issued, Paid, Cancelled), sequential numbering, and cancellation with audited inventory reversal. |
| **`promotions`** | Discount and promotion engine: direct percentage, fixed amounts, combos/2x1, with validity dates and usage limits. |
| **`purchases` & `suppliers`** | Supplier registration, product catalog per supplier, purchase orders and invoices (`PurchaseInvoice`), new batch entry to warehouse, and historical price traceability (`PurchasePriceHistory`). |
| **`clients`** | Client directory with national ID / Tax ID, contact information, purchase history, and balance/credit management. |
| **`audit`** | Automated auditing system via Django signals capturing entity creation, updates, and deletions with a JSON snapshot of changes. |
| **`analytics`** | Real-time metrics dashboards: daily/monthly sales, low-stock products, near-expiration medication alerts, and profitability reports. |

---

## 3. Tech Stack

### 3.1 Backend
* **Language:** Python 3.12+
* **Web / API Framework:** **FastAPI** (Async ASGI performance, native OpenAPI/Swagger validation).
* **ORM & Persistence Layer:** **Django 6.0 ORM** (Mature relational models, consistent migrations, ACID transactions).
* **Data Validation & Schemas:** **Pydantic v2** (Strictly typed input and output DTO schemas).
* **Security & Tokens:** `PyJWT` (Stateless JWT authentication) and `passlib[bcrypt]` (Secure password hashing).
* **Protection & Throttling:** `SlowAPI` (Preventive Rate Limiting against brute-force attacks).
* **Database:** PostgreSQL in production (via Render) / SQLite for testing and local development.
* **ASGI Server:** Uvicorn.

### 3.2 Frontend
* **Framework:** **Angular v22+** (100% *Standalone Components* architecture).
* **State Management & Reactivity:** **Angular Signals** (`signal`, `computed`, `effect`) combined with **RxJS** for async flows and polling.
* **Styling System:** **Tailwind CSS 3.4** + custom CSS utilities for POS and high-density data interfaces.
* **Client Validation:** **Zod 4.4** for runtime type-safe validation of DTOs and forms.
* **UI & Visual Components:** **SweetAlert2** for interactive alerts and **Three.js** for 3D visual experiences and animations.
* **Bundler & Build:** Angular CLI with `@angular/build` (Vite/Esbuild).

---

## 4. Layered Software Architecture

Both the backend and frontend of **AerithPharmacy** strictly follow **Separation of Concerns (SoC)** and **Clean Architecture**.

```mermaid
graph TB
    subgraph Frontend ["Frontend (Angular v22)"]
        UI["UI Components & Pages (Signals)"]
        SVC_FE["Frontend Services & State (Signal Stores / Facades)"]
        REPO_FE["Frontend Repositories (HttpClient with withCredentials)"]
        DTO_FE["Zod Schemas & TypeScript Models"]
        UI --> SVC_FE
        SVC_FE --> REPO_FE
        REPO_FE --> DTO_FE
    end

    subgraph Backend ["Backend (FastAPI + Django ORM)"]
        MW["Middlewares (CORS, JWT Cookie, Context, RateLimit)"]
        ROUTES["FastAPI Routes & Controllers (APIRouter)"]
        SVC_BE["Service Layer (Pure Business Logic)"]
        REPO_BE["Repository Layer (QuerySets & CRUD)"]
        SCHEMAS_BE["Pydantic v2 Schemas (Input/Output DTOs)"]
        MODELS_BE["Django ORM Models (PostgreSQL / SQLite)"]
        
        MW --> ROUTES
        ROUTES --> SCHEMAS_BE
        ROUTES --> SVC_BE
        SVC_BE --> REPO_BE
        REPO_BE --> MODELS_BE
    end

    REPO_FE <==>|"HTTP REST with access_token Cookie"| MW
```

---

### 4.1 Backend Architecture (FastAPI + Django ORM)

1. **Entry & Middleware Layer (`farmacia_core/middlewares/`):** `CORSMiddleware`, `RequestContextMiddleware`, `JwtCookieMiddleware`, `CloseDbConnectionMiddleware`, `ErrorHandler`.
2. **Controllers / Routes Layer (`<module>/routes/`):** RESTful endpoints delegating to services.
3. **Service Layer (`<module>/services/`):** Pure business logic, FEFO stock validation, discounts, and `with transaction.atomic():` ACID blocks.
4. **Repository Layer (`<module>/repositories/`):** Optimized `select_related()` and `prefetch_related()` queries.
5. **Schemas / DTOs Layer (`<module>/schemas/`):** Pydantic `BaseModel` classes (`CreateDTO`, `UpdateDTO`, `ResponseDTO`, `FilterDTO`).
6. **Models & Data Layer (`<module>/models/`):** Django `models.Model` classes with relational constraints.

---

### 4.2 Frontend Architecture (Angular v22+)

1. **Views & Components (`src/app/pages/`, `src/app/ui/`):** Reactive interfaces powered by **Signals**.
2. **State Services & Facades (`src/app/services/`):** `AuthService`, `BillingService`, `CartService`, `LanguageService`.
3. **Repository & Infrastructure Layer (`src/app/repositories/`, `src/app/infrastructure/`):** `HttpClient` with `{ withCredentials: true }`.
4. **Validations & DTOs (`src/app/zod/`, `src/app/core/dtos/`):** Zod runtime validation.
5. **Route Guards (`src/app/guards/auth.guard.ts`):** Protect private routes by auth state and roles.

---

## 5. Authentication, Single Session, Polling & Cookie Strategy

```mermaid
sequenceDiagram
    autonumber
    actor User1 as User (Browser A)
    actor User2 as Same User (Browser B)
    participant Frontend as Angular Frontend (Netlify)
    participant Backend as FastAPI Backend (Render)
    participant DB as PostgreSQL

    User1->>Frontend: Login (email/pass)
    Frontend->>Backend: POST /api/auth/login
    Backend->>DB: Generates new UUID -> session_token = 'ABC-123'
    Backend-->>Frontend: Set-Cookie: access_token (payload session_token='ABC-123')
    Note over User1,Frontend: Browser A works with session 'ABC-123'

    User2->>Backend: Login from Browser B (same credentials)
    Backend->>DB: Overwrites in DB -> session_token = 'XYZ-999'
    Backend-->>User2: Set-Cookie: access_token ('XYZ-999')
    Note over User2,DB: Valid session is now 'XYZ-999'

    Note over Frontend,Backend: Heartbeat Polling every 30 seconds (or API call)
    Frontend->>Backend: GET /api/auth/me (Cookie 'ABC-123')
    Backend->>DB: Reads fresh session_token ('XYZ-999')
    Backend-->>Frontend: HTTP 401 Unauthorized (Reason: 'concurrent')
    Frontend->>User1: Shows SweetAlert2 Modal: "Session opened on another device"
    Frontend->>User1: Automatic logout and redirect to Login
```

### 5.1 Single Active Session Mechanism
Each successful login generates a UUID v4 `session_token` stored in `User.session_token` and embedded in the JWT. `JwtCookieMiddleware` performs a fresh DB read (`user.refresh_from_db(fields=['session_token'])`) on every request and rejects mismatched tokens with `HTTP 401 Unauthorized`.

### 5.2 Frontend Session Polling / Heartbeat (every 30s)
`DashboardLayout` polls `/api/auth/me` every 30 seconds using RxJS (`interval(30000)` + `switchMap`). On `401`, `errorInterceptor` triggers `authService.onSessionExpired$`, displaying a SweetAlert2 modal and redirecting to login.

### 5.3 Technical Cookie Configuration & Cross-Site Security
| Attribute | Production | Local Dev | Security Purpose |
| :--- | :--- | :--- | :--- |
| **Name** | `access_token` | `access_token` | Standardized JWT session cookie name. |
| **`HttpOnly`** | `True` | `True` | Inaccessible from JS (`document.cookie`), preventing XSS theft. |
| **`Secure`** | `True` | `False` | Sent over HTTPS only. |
| **`SameSite`** | `None` | `Lax` | Required for Cross-Site Netlify ↔ Render communication. |
| **`Path`** | `/` | `/` | Valid for all `/api/*` endpoints. |

---

## 6. Transaction Handling & Critical Business Rules
- **Smart Inventory Control (FEFO):** Dispatches from the batch with the nearest `expiry_date`, supports fractionable medications, and prevents negative stock.
- **Sales & Invoicing Integrity:** Wrapped in `with transaction.atomic():`. Issued invoices are immutable; cancellations transition to `CANCELLED`, restore stock via `ADJUSTMENT_IN` / `RETURN`, and log an audit event.

---

## 7. Auditing & Traceability
Django signals (`post_save`, `post_delete`) automatically log `CREATE`, `UPDATE`, and `DELETE` events on `Medication`, `Category`, `Batch`, `User`, `Client`, `Supplier`, `Promotion`, `Invoice`, `PurchaseInvoice`, and `StockMovement` with JSON before/after snapshots, user, IP, and timestamp.

---

## 8. Infrastructure & Deployment
- **Frontend (Netlify):** Continuous deployment at `https://farmaciaaerith.netlify.app` with SPA `_redirects`.
- **Backend (Render):** ASGI Web Service running `uvicorn main:app --host 0.0.0.0 --port $PORT` connected to PostgreSQL.

---

## 9. Screenshots

### Desktop (`pc_bp`)
#### Home
![Home Desktop](./assets/home_pc_bp.png)

#### Login
![Login Desktop](./assets/login_pc_bp.png)

#### Billing & POS
![Billing Desktop](./assets/billing_pc_bp.png)

#### Medications
![Medications Desktop](./assets/medications_pc_bp.png)

### Tablet (`tab_bp`)
#### Users
![Users Tablet](./assets/users_tab_bp.png)

#### Roles & Permissions
![Roles & Permissions Tablet](./assets/roles&permissions_tab_bp.png)

#### Purchases
![Purchases Tablet](./assets/purchase_tab_bp.png)

### Mobile (`mob_bp`)
#### Catalog
![Catalog Mobile](./assets/catalog_mob_bp.png)

#### Categories
![Categories Mobile](./assets/categories_mob_bp.png)

#### Analytics
![Analytics Mobile](./assets/Analytics_mob_bp.png)

#### Settings
![Settings Mobile](./assets/settings_mob_bp.png)

---

*Technical documentation generated for the **AerithPharmacy** ecosystem.*
