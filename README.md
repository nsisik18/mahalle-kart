# Mahalle Kart — Digital Loyalty Card Platform

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.2-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter_3-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart_3-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![React](https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_S3-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

> A full-stack digital loyalty card ecosystem serving ~1,000 active users and 9–10 live businesses. The platform replaces physical stamp cards with a QR-based digital wallet: customers collect stamps across multiple businesses in a single app, while shop owners manage campaigns through a dedicated mobile app and react-based backoffice panel.

---

## Table of Contents

- [Product Overview](#product-overview)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Backend — Spring Boot REST API](#backend--spring-boot-rest-api)
- [Customer Mobile App — Flutter](#customer-mobile-app--flutter)
- [Shop Mobile App — Flutter](#shop-mobile-app--flutter)
- [Backoffice Panel — React](#backoffice-panel--react)
- [Infrastructure & Deployment](#infrastructure--deployment)
- [API Design](#api-design)
- [Security Architecture](#security-architecture)
- [Database Design](#database-design)
- [Key Engineering Decisions](#key-engineering-decisions)
- [Source Code](#source-code)

---

## Product Overview

Mahalle Kart digitises physical loyalty stamp cards for local businesses — coffee shops, hair salons, restaurants, and boutiques. The platform operates as a two-sided marketplace:

**For customers:** A digital wallet that holds all loyalty cards in one place. Customers present a QR code at checkout, collect stamps automatically, and redeem rewards through the app. Cards from multiple businesses are managed in a single interface with full transaction history and push notification support for promotions.

**For businesses:** A dedicated mobile app for scanning customer QR codes, recording stamp transactions, and managing personnel. Businesses subscribe to the platform via in-app purchase (RevenueCat on iOS) or web checkout (Paddle), then configure fully customised loyalty card designs — stamp count, reward conditions, card colours, and branding.

**For platform operators:** A React-based backoffice panel for managing the entire ecosystem — onboarding businesses, moderating applications, broadcasting push notifications, reviewing transaction history, and monitoring platform-wide analytics.

---

## System Architecture

```mermaid
graph TB
    subgraph Clients["Client Applications"]
        CUST["📱 Flutter Customer App<br/>iOS & Android<br/>Digital Wallet + Map Discovery"]
        SHOP["🏪 Flutter Shop App<br/>iOS & Android<br/>QR Scanner + Transaction Mgmt"]
        BO["🖥️ React Backoffice<br/>Platform Operations & Analytics"]
    end

    subgraph API["Spring Boot 3 REST API — Java 17"]
        direction TB

        subgraph Security["Security Layer"]
            JWT["JWT Auth Filter"]
            OTP_P["OTP Auth Provider"]
            DEV_P["Device UID Provider"]
            SHOP_P["Shop Device ID Provider"]
        end

        subgraph Controllers["Controller Layer (38 controllers)"]
            CLIENT_C["Client Controllers<br/>/client/**"]
            SHOP_C["Shop Controllers<br/>/shop/**"]
            BACK_C["Backoffice Controllers<br/>/backoffice/**"]
            COMMON_C["Common + Webhook<br/>Controllers"]
        end

        subgraph CrossCutting["Cross-Cutting Concerns (AOP)"]
            RATE["RateLimiterAspect<br/>Bucket4j — 50 req/30s per IP"]
            WRAP["ResponseWrappingAspect<br/>Unified Response Envelope"]
            LOG["LoggerAspect<br/>Controller Method Logging"]
        end

        subgraph Services["Service Layer (54 services)"]
            AUTH_S["AuthenticationService"]
            QR_S["QRTokenService"]
            CARD_S["ClientCardService"]
            SHOP_S["ShopService"]
            NOTIF_S["AppNotificationService"]
            PAY_S["PaddleSubscriptionService<br/>RevenueCatSubscriptionService"]
        end

        subgraph Data["Data Layer"]
            REPO["JPA Repositories (38)"]
            SPEC["Dynamic JPA Specifications<br/>Filtering Engine"]
            AUDIT["AuditAwareImpl<br/>createdAt / updatedAt"]
        end
    end

    subgraph Infra["External Infrastructure"]
        PG[("PostgreSQL<br/>Railway · 2 environments<br/>+ Hibernate Spatial / PostGIS")]
        S3[("S3-Compatible Storage<br/>Image & Media Files")]
        FCM["Firebase Cloud Messaging<br/>Push Notifications"]
        GMAPS["Google Maps API<br/>Geo-location & Place ID"]
        SMTP["Gmail SMTP<br/>Email (OTP, notifications)"]
        SMS["NetGSM<br/>SMS OTP"]
    end

    subgraph Billing["Subscription Billing"]
        RC["RevenueCat<br/>iOS In-App Purchases"]
        PADDLE["Paddle<br/>Web Checkout"]
    end

    CUST -->|"HTTPS REST"| CLIENT_C
    SHOP -->|"HTTPS REST"| SHOP_C
    BO -->|"HTTPS REST"| BACK_C

    JWT --> CLIENT_C & SHOP_C & BACK_C
    OTP_P & DEV_P & SHOP_P --> JWT

    RATE & WRAP & LOG -.->|"AOP"| Controllers

    Controllers --> Services
    Services --> REPO --> PG
    REPO --> SPEC
    AUDIT -.-> REPO

    AUTH_S --> SMTP & SMS
    NOTIF_S --> FCM
    SHOP_S --> S3 & GMAPS
    PAY_S --> RC & PADDLE
    RC & PADDLE -->|"Webhooks"| COMMON_C
```

---

### Authentication & QR Flow

```mermaid
sequenceDiagram
    participant C as Customer App
    participant API as Spring Boot API
    participant DB as PostgreSQL
    participant S as Shop App

    Note over C,API: Customer QR Code Flow
    C->>API: GET /client/qr/ (Bearer JWT)
    API->>API: Generate short-lived QR JWT (2 min TTL)
    API-->>C: { qrToken }
    C->>C: Display QR code (screen brightness ↑)

    Note over S,API: Shop Scanning Flow
    S->>API: GET /shop/qr/?token={qrToken}
    API->>API: Validate QR JWT (separate secret key)
    API->>DB: Fetch ClientCard for this shop
    API-->>S: { clientCard, stampCount, rewardStatus }

    S->>API: PUT /shop/qr/stamp/{cardId}
    API->>DB: Increment stamps, record TransactionHistory
    API-->>S: { updatedCard }

    Note over C,API: Real-time update via FCM
    API->>C: FCM Push Notification (stamp added)
```

---

### Subscription Billing Flow

```mermaid
flowchart LR
    A[Shop Officer] -->|iOS| RC[RevenueCat In-App Purchase]
    A -->|Web| PD[Paddle Checkout]
    RC -->|Webhook POST /webhook/revenuecatProduction| API[Spring Boot API]
    PD -->|Webhook POST /webhook/paddle| API
    API -->|Upsert| SUB[(ShopPaddleSubscription\nShopRevenueCatSubscription\nShopOverrideSubscription)]
    SUB -->|Checked on every request| GATE{Subscription\nActive?}
    GATE -->|Yes| FEATURE[Full Feature Access]
    GATE -->|No| LOCK[Feature Locked]
```

---

## Repository Structure

| Repository | Language / Framework | Version | Description |
|---|---|---|---|
| `mahalle-kart-backend` | Java 17 / Spring Boot 3.2 | `0.0.1-SNAPSHOT` | Core REST API — all business logic, auth, integrations |
| `mahalle-kart-backoffice` | React 18 / Ant Design 5 | `0.1.0` | Platform operator panel — CRUD, analytics, notifications |
| `mahalle-kart-mobile` | Flutter 3 / Dart 3 | `2.5.0+36` | Customer wallet, QR display, map discovery |
| `mahalle-kart-shop-mobile` | Flutter 3 / Dart 3 | `2.5.0+61` | Shop officer app — QR scanner, transactions, subscriptions |

---

## Backend — Spring Boot REST API

![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI_3-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

### Package Structure

```
com.anemo.mahallekart/
├── annotation/          # Custom validation annotations (@PasswordValidator, @FieldsValueMatch)
├── aspects/             # AOP cross-cutting concerns (4 aspects)
├── config/              # Spring configuration beans (11 files)
├── controller/          # REST controllers (38 files across 4 namespaces)
│   ├── backoffice/      # 11 controllers — admin operations
│   ├── client/          # 7 controllers  — customer app API
│   ├── shop/            # 13 controllers — shop app API
│   └── common/          # 4 controllers  — shared + webhooks
├── converter/           # Entity ↔ DTO converters (30 files)
├── dto/                 # Request / Response DTOs (156 files)
├── entity/              # JPA entities (45 files)
├── exception/           # Domain exceptions + GlobalExceptionHandler (21 files)
├── repository/          # Spring Data JPA repositories (38 files)
├── security/            # JWT filter, custom AuthenticationProviders (6 files)
├── service/             # Business logic (54 services)
├── specification/       # Dynamic JPA Specification filtering
└── util/                # Enums, constants, helpers
```

### Core Stack

| Concern | Technology |
|---|---|
| Framework | Spring Boot 3.2.2 |
| Language | Java 17 |
| Web | Spring MVC + Spring WebFlux (reactive HTTP client) |
| Security | Spring Security 6 + custom AuthenticationProviders |
| Token Auth | JJWT 0.11.5 — dual secret keys (API + QR) |
| ORM | Spring Data JPA + Hibernate (DDL managed by Flyway) |
| Geo-spatial | Hibernate Spatial + JTS Core + PostGIS |
| DB Migration | Flyway 10.15.2 — versioned SQL migrations |
| Caching | Caffeine (Spring Cache abstraction) |
| Rate Limiting | Bucket4j — 50 requests / 30 s per IP (AOP aspect) |
| Validation | Bean Validation + custom annotation validators |
| Mapping | ModelMapper 3.1 + hand-written converters |
| PDF Generation | Thymeleaf → OpenHTMLtoPDF (reports, receipts) |
| API Docs | SpringDoc OpenAPI 2.2 (disabled in production) |
| Build | Maven (multi-stage Docker build with dependency caching) |

### AOP Cross-Cutting Concerns

All four aspects operate transparently across the entire controller layer:

**`ResponseWrappingAspect`** — Every successful controller response is automatically wrapped in a unified envelope `{ "statusCode": 200, "data": {...} }`. Error responses follow the same shape with an `errorType` discriminator. Controllers annotated with `@SkipWrapResponse` bypass this behaviour.

**`RateLimiterAspect`** — Uses Bucket4j to enforce an IP-level request cap. Exceeding the threshold returns HTTP 429 before the request reaches any service logic.

**`LoggerAspect`** — Intercepts all controller method invocations, logging entry, exit, and timing without any per-controller boilerplate.

**`AuditAwareImpl`** — Integrates with Spring Data JPA Auditing to auto-populate `createdAt` / `updatedAt` on all `BaseEntity` subclasses.

### Dynamic Filtering Engine

The backoffice panel supports complex, multi-field filtered and paginated queries across all major entities. The backend implements a generic JPA Specification engine — clients send a `FilterRequest` JSON payload containing `FilterCriteria` groups with `FilterCriterion` predicates and logical `FilterOperator` (AND/OR). The `FilterService` compiles this into a type-safe `Specification<T>` at runtime, supporting joins via `SpecificationJoinList`. This eliminates N-of query methods in repositories while keeping all filter logic server-side.

### Key Services (54 total)

| Service | Responsibility |
|---|---|
| `AuthenticationService` | All auth flows: OTP, temporary device-UID, permanent, Google OAuth, Apple OAuth |
| `JwtService` | JWT generation, validation, token blacklisting (Token entity) |
| `QRTokenService` | Short-lived QR JWT (2-minute TTL, separate HMAC secret, 15 s processing buffer) |
| `ClientCardService` | Stamp recording, reward redemption, multi-card wallet operations |
| `ShopCardService` | Card template configuration: stamp count, prize, colours, card theming |
| `OtpService` | Time-bound OTP generation and validation (email + SMS channels) |
| `PaddleSubscriptionService` | Paddle webhook processing → `ShopPaddleSubscription` upsert |
| `RevenueCatSubscriptionService` | RevenueCat webhook processing → `ShopRevenueCatSubscription` upsert |
| `AppNotificationService` | Firebase Cloud Messaging — topic broadcasts + targeted push |
| `ClientShopDiscoveryService` | Geo-spatial shop search using PostGIS proximity queries |
| `ImageService` | Image validation (ImageBomb protection), resizing, S3 upload |
| `TwoFactorAuthenticationService` | TOTP 2FA for backoffice (Google Authenticator-compatible) |
| `HtmlTemplateService` | Thymeleaf template rendering for emails and PDF generation |
| `FilterService` | Runtime JPA Specification compilation from JSON filter payloads |

### Internationalization

API error messages are fully i18n-ready. `messages_en.properties` and `messages_tr.properties` are resolved via `MessageSource` using the request locale. Locale is set per-request via a custom `LocaleFilter`. Business entities that require translated display values (e.g., `Sector`) use a joined `SectorTranslation` table rather than storing duplicated columns.

---

## Customer Mobile App — Flutter

![Provider](https://img.shields.io/badge/Provider-02569B?style=flat-square&logo=flutter&logoColor=white)
![GetIt](https://img.shields.io/badge/GetIt_DI-02569B?style=flat-square&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Messaging-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Google Maps](https://img.shields.io/badge/Flutter_Map-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

**Version:** `2.5.0+36` | **Platforms:** iOS, Android | **Architecture:** MVVM · Provider + GetIt DI

### Architecture

```mermaid
graph LR
    subgraph UI["View Layer"]
        AUTH["Auth Screens\n(OTP / Google / Apple)"]
        WALLET["Wallet Screen\n(Loyalty Cards)"]
        MAP["Discovery Map\n(Nearby Shops)"]
        HIST["Transaction History"]
        NOTIF["Notifications"]
        OTHER["Other Cards\n(Barcode Wallet)"]
    end

    subgraph VM["ViewModel / Provider Layer"]
        P1["Auth Provider"]
        P2["Card Provider"]
        P3["Discovery Provider"]
        P4["Notification Provider"]
    end

    subgraph Repo["Repository Layer"]
        R1["UserRepository"]
        R2["ShopDiscoveryRepository"]
        R3["OtherCardRepository"]
        R4["ApplicationRepository"]
    end

    subgraph Svc["Service Layer"]
        NS["NetworkService\n(HTTP client + JWT interceptor)"]
        LS["LocalStorageService\n(SharedPreferences)"]
        NFS["NotificationService\n(FCM + local notifications)"]
        SL["SocialLoginService\n(Google + Apple)"]
    end

    UI --> VM --> Repo --> Svc
```

### Key Features & Technical Highlights

**Digital Wallet** — Loyalty cards are rendered dynamically from `ShopCardThemeSettings` received from the API. Card colour, icon, stamp design, and layout are all server-driven, meaning any business update is reflected in the app without a release. Stamped vs. unstamped states are animated using Lottie.

**QR Code Display** — Uses `qr_flutter` to render the customer's unique QR JWT. On card display, the screen brightness is forced to maximum via `screen_brightness` to ensure reliable scanner reads in varied lighting. The QR JWT has a 2-minute TTL enforced server-side.

**Geo-located Shop Discovery** — `flutter_map` renders an OpenStreetMap tile layer with clustered shop markers (`flutter_map_marker_cluster`). Real-time device location is obtained via `geolocator` with `flutter_map_location_marker`. The API returns shops filtered by geo-spatial proximity (PostGIS query on the backend). Tapping a cluster expands it; tapping a pin navigates to the shop detail.

**OTP Authentication Flow** — Phone number entry validates format using a custom `TelephoneNumberFormatter`. SMS OTP is delivered via NetGSM; email OTP via Gmail SMTP. The `pinput` package provides an accessible, animated OTP input field. Temporary accounts (no phone required) authenticate via a device UUID for frictionless onboarding.

**Social Sign-In** — Google Sign-In (`google_sign_in`) and Sign in with Apple (`sign_in_with_apple`) are both supported. ID tokens are forwarded to the backend for server-side verification before issuing a platform JWT.

**Other Cards (Barcode Wallet)** — Beyond platform loyalty cards, customers can store third-party loyalty cards (supermarkets, airlines, etc.) as barcodes. `barcode_widget` renders multiple barcode formats. Both predefined card companies and fully custom entries are supported.

**Localisation** — Full Turkish and English support using Flutter's ARB-based `flutter_localizations`. Language preference is persisted locally and synced to the backend (`setLanguageCode`).

### Dependency Highlights

| Package | Purpose |
|---|---|
| `provider` + `get_it` | State management (ChangeNotifier) + service locator DI |
| `flutter_map` + `geolocator` | Map rendering + device location |
| `firebase_messaging` + `flutter_local_notifications` | Push notification handling (foreground + background) |
| `qr_flutter` + `qr_code_scanner_plus` | QR display and scanning |
| `lottie` | Stamp animation and loading states |
| `cached_network_image` | Image loading with disk/memory cache |
| `video_player` | In-app video content playback |
| `flutter_pdfview` | PDF document viewer (contracts, terms) |
| `google_sign_in` + `sign_in_with_apple` | OAuth social login |
| `screen_brightness` | Boost display for QR code scanning |
| `phosphor_flutter` | Consistent icon system |
| `google_fonts` | Dynamic font loading (Manrope, Urbanist, Poppins) |

---

## Shop Mobile App — Flutter

![RevenueCat](https://img.shields.io/badge/RevenueCat-F50057?style=flat-square&logoColor=white)
![Firebase Analytics](https://img.shields.io/badge/Firebase_Analytics-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Google Places](https://img.shields.io/badge/Google_Places_SDK-4285F4?style=flat-square&logo=googlemaps&logoColor=white)

**Version:** `2.5.0+61` | **Platforms:** iOS, Android | **Architecture:** MVVM · Provider + GetIt DI

### Key Features & Technical Highlights

**QR Scanning** — Uses `mobile_scanner` (camera2/AVFoundation) for high-performance real-time QR code decoding. On a successful scan, the decoded QR JWT is forwarded to the backend, which validates the token, retrieves the matching `ClientCard`, and returns customer loyalty state. Native device orientation handling (`native_device_orientation`) ensures correct scanner framing in all orientations. Haptic feedback (`vibration`) confirms successful scans.

**Stamp & Reward Recording** — After scanning, the officer or personnel presses a single button to record a stamp or redeem a reward. Each transaction is recorded server-side as an immutable `TransactionHistory` entry. Statistics — total stamps issued, top customers, per-personnel breakdowns — are available in-app and updated in real time.

**Role-based Access** — The app supports two user types: `ShopOfficer` (full access — settings, subscription, statistics, personnel management) and `ShopPersonnel` (scan-only, authenticated via a unique device code). Both roles receive their own JWTs with matching Spring Security roles on the backend.

**In-App Subscription Management** — `purchases_flutter` (RevenueCat SDK) handles iOS subscription purchase, restoration, and status management. The purchased subscription is validated server-side via RevenueCat webhook integration, unlocking full platform features.

**Business Onboarding** — New shops complete an in-app registration wizard. Address lookup uses the Google Places SDK (`flutter_google_places_sdk`), providing autocomplete with structured `Place` data (Place ID, coordinates, formatted address) that is stored server-side for geo-spatial queries.

**Image Upload Pipeline** — Profile and card images are selected via `image_picker`, cropped with `image_cropper`, compressed using `flutter_image_compress`, and uploaded to the backend (which stores them in S3). The pipeline caps image size before upload, preventing unnecessarily large payloads.

**Scheduling UI** — Syncfusion date picker (`syncfusion_flutter_datepicker`) provides a polished campaign scheduling interface with range selection support.

**Analytics** — Firebase Analytics (`firebase_analytics`) event tracking is integrated throughout the shop app to measure key officer actions.

### Dependency Highlights

| Package | Purpose |
|---|---|
| `mobile_scanner` | Camera-based QR/barcode scanner |
| `purchases_flutter` | RevenueCat in-app subscription SDK |
| `flutter_google_places_sdk` | Google Places autocomplete for address input |
| `image_picker` + `image_cropper` + `flutter_image_compress` | Full image upload pipeline |
| `firebase_analytics` | Event tracking |
| `syncfusion_flutter_datepicker` | Campaign scheduling date picker |
| `share_plus` | Share shop referral links |
| `vibration` | Haptic feedback on QR scan |

---

## Backoffice Panel — React

![React Router](https://img.shields.io/badge/React_Router_7-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![Ant Design](https://img.shields.io/badge/Ant_Design_5-0170FE?style=flat-square&logo=antdesign&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white)

**Version:** `0.1.0` | **Framework:** React 18 + CRA | **UI Library:** Ant Design 5

### Architecture & Auth Pattern

The backoffice implements a React-based auth pattern with silent token refresh. `axios` instances are split into a public client and a private client — the private client uses an Axios request interceptor to attach the access token, and a response interceptor to detect `401` responses and automatically attempt a token refresh before retrying the original request. `PersistLogin` and `RequireAuth` wrapper components gate all protected routes. A `BroadcastChannel` (`authChannel`) synchronises logout state across browser tabs.

### Features

**Shop Management** — Full CRUD for shops, with tabbed detail views for shop information, billing, card settings, officer details, personnel list, subscription status, and per-shop analytics. Invalid subscriptions are surfaced in a dedicated filtered view.

**Client Management** — Customer search with server-side pagination and column filtering. Individual client profiles show card portfolio, transaction history, and usage statistics.

**Application Processing** — Shop onboarding applications move through a configurable status workflow. Operators can approve, reject, or request changes with status history tracking.

**Push Notification Broadcasting** — Operators compose and send FCM notifications to: all users, all customers, all shop users, or named Firebase topics. Notification history and per-user notification records are reviewable.

**Platform Analytics** — Aggregated statistics across clients, shops, cards, and transactions surface as KPI cards on the home dashboard.

**Other Card Companies** — CRUD for the predefined loyalty card company catalogue (e.g., supermarket chains), including image upload.

### Page Structure

```
pages/
├── Application/          # Shop onboarding application workflow
├── ApplicationStatus/    # Configurable status definitions
├── Client/               # Customer management + statistics
├── Shop/                 # Shop CRUD + detailed tabs
│   └── components/       # BillingInformation, CardInformation,
│                         # OfficerInformation, PersonnelList,
│                         # ShopStatistics, SubscriptionInformation
├── Notification/         # FCM broadcast + user notification history
├── OtherCards/           # Third-party loyalty card company catalogue
├── Transaction/          # Platform-wide transaction review
└── Subscription/         # Subscription overview
```

---

## Infrastructure & Deployment

```mermaid
graph LR
    subgraph Dev["Development"]
        LOCAL["Local (dev profile)\nHibernate SQL trace\nSwagger UI enabled"]
    end

    subgraph UAT["Staging — UAT"]
        EB_UAT["AWS Elastic Beanstalk\n+ Nginx reverse proxy"]
        DB_UAT[("PostgreSQL\nRailway — UAT instance")]
        S3_UAT[("S3-compatible\nStorage — UAT bucket")]
    end

    subgraph Prod["Production"]
        EB_PROD["AWS Elastic Beanstalk\n+ Nginx reverse proxy"]
        DB_PROD[("PostgreSQL\nRailway — Prod instance")]
        S3_PROD[("S3-compatible\nStorage — Prod bucket")]
    end

    LOCAL -->|"push to dev branch"| EB_UAT
    EB_UAT --> DB_UAT & S3_UAT
    EB_UAT -->|"merge dev → main"| EB_PROD
    EB_PROD --> DB_PROD & S3_PROD
```

### Backend Deployment

The backend is containerised with a **two-stage Dockerfile**: the builder stage uses `eclipse-temurin:17` with Maven's `dependency:go-offline` for layer caching, then compiles the fat JAR. The runtime stage uses the slim `eclipse-temurin:17-jre` image only, keeping the final image small. Container memory is capped via `JAVA_OPTS="-XX:+UseContainerSupport -Xmx300m"`. A remote debug port is exposed via `JAVA_DEBUG_OPTS` in non-production environments.

Deployment targets AWS Elastic Beanstalk with a custom Nginx configuration that acts as a reverse proxy, forwarding traffic to the Java process. A `deploy.sh` script handles environment-specific config file swapping (`.ebextensions/env-{uat|prod}.config`) before running `eb deploy`. Environments are completely isolated — separate Elastic Beanstalk applications, PostgreSQL instances, and S3 buckets.

### Environment Profiles

| Profile | API Base | Database | Swagger | S3 Bucket |
|---|---|---|---|---|
| `dev` | `localhost:8080` | Local PostgreSQL | ✅ Enabled | Test bucket |
| `uat` | `api-uat.mahalle.app` | Railway UAT | ✅ Enabled | UAT bucket |
| `prod` | `api.mahalle.app` | Railway Prod | ❌ Disabled | Prod bucket |

Production Actuator exposes only: `env`, `health`, `info`, `metrics`, `loggers`, `prometheus`.

---

## API Design

The API is organised into four URL namespaces, each serving a distinct client:

| Namespace | Client | Auth |
|---|---|---|
| `/client/**` | Customer mobile app | Firebase token → Platform JWT |
| `/shop/**` | Shop mobile app | OTP / Password → Platform JWT |
| `/backoffice/**` | React operator panel | Password + TOTP 2FA → Platform JWT |
| `/common/**`, `/webhook/**` | Public / payment providers | None / HMAC signature |

### Unified Response Envelope

Every API response — success or failure — follows the same JSON shape:

```json
// Success
{ "statusCode": 200, "data": { ... } }

// Validation error
{ "statusCode": 400, "errorType": "PUBLIC", "message": "Phone number already registered." }

// Internal error
{ "statusCode": 500, "errorType": "PRIVATE", "message": "An unexpected error occurred." }
```

The `errorType` field distinguishes between user-facing messages (`PUBLIC`) and internal errors that should not be surfaced (`PRIVATE`), allowing Flutter clients to make display decisions without any per-endpoint handling.

### Custom HTTP Status Codes

Beyond standard HTTP status codes, the API defines application-level codes for mobile token lifecycle management:

| Code | Meaning | Mobile Behaviour |
|---|---|---|
| 440 | Access token expired | Trigger silent refresh token flow |
| 441 | User invalid / deleted | Force logout |
| 442 | Password expired | Redirect to password renewal screen |
| 443 | Token malformed | Re-authenticate |

---

## Security Architecture

### Authentication Providers

Spring Security is configured with four parallel `AuthenticationProvider` implementations, each handling a distinct credential type:

| Provider | Credential | Users |
|---|---|---|
| `DaoAuthenticationProvider` | Email + BCrypt password | Backoffice users, Shop officers |
| `OtpAuthenticationProvider` | Time-bound OTP code | Customers, Shop officers (password reset) |
| `DeviceUIDAuthenticationProvider` | Device UUID | Customers (temporary / anonymous accounts) |
| `ShopDeviceIDAuthenticationProvider` | Static device code | Shop personnel (shared devices) |

All providers are chained behind a single `JwtAuthenticationFilter`, which extracts and validates the Bearer token on every request. An `ExceptionHandlerFilter` sits upstream to catch and format authentication exceptions before they escape the filter chain.

### JWT Configuration

```
Access Token TTL:  86,400,000 ms  (24 hours)
Refresh Token TTL: effectively unlimited (long-lived sessions)
QR Token TTL:       120,000 ms  (2 minutes + 15 s server-side processing buffer)
```

Two independent HMAC secrets are maintained — one for standard API JWTs and a separate one exclusively for QR tokens — so a compromised QR token cannot be used for API authentication.

### 2FA for Backoffice

Backoffice users authenticate in two steps: password verification (returning a partial JWT), followed by a TOTP code from Google Authenticator (`TwoFactorAuthenticationService`). The TOTP secret is issued per-user as a QR code on first login and stored server-side.

### CORS Configuration

Allowed origins are explicitly enumerated:

- `http://localhost:3000` — Local development
- `https://back.mahalle.app` — Production backoffice
- `https://appleid.apple.com` — Apple Sign-In callback
- `capacitor://localhost` — Flutter mobile apps (Capacitor scheme)

---

## Database Design

```mermaid
erDiagram
    User ||--o{ Client : "is a"
    User ||--o{ ShopOfficer : "is a"
    User ||--o{ ShopPersonnel : "is a"
    User ||--o{ BackofficeUser : "is a"

    Shop ||--|| ShopCard : "has one"
    Shop ||--|| ShopCardThemeSettings : "has one"
    Shop ||--|| ShopBillingInfo : "has one"
    Shop ||--o{ ShopOfficer : "operated by"
    Shop ||--o{ ShopPersonnel : "staffed by"
    Shop ||--o| Location : "located at"

    ShopCard ||--o{ ClientCard : "issued as"
    Client ||--o{ ClientCard : "holds"
    ClientCard ||--o{ TransactionHistory : "records"

    Shop ||--o| ShopPaddleSubscription : "billed via"
    Shop ||--o| ShopRevenueCatSubscription : "billed via"
    Shop ||--o| ShopOverrideSubscription : "overridden by"

    Client ||--o{ ClientOtherCard : "stores"
    OtherCardCompany ||--o{ ClientOtherCard : "defines"

    Sector ||--o{ SectorTranslation : "translated by"
    Shop }o--|| Sector : "categorised in"
```

### Schema Management

Database schema is owned by **Flyway** — Hibernate DDL is set to `none`. Thirteen sequential migration scripts (`V1__init_database.sql` through `V13__add_transaction_history_indexes.sql`) manage the full schema lifecycle, from initial table creation to incremental column and index additions. The initial migration (`V1`) sets up the complete normalised schema. Subsequent migrations follow a strict additive pattern (no destructive changes without explicit planning).

### Geo-spatial Data

Shop locations are stored as an `@Embeddable` `Location` object containing a unique `googlePlaceId`, `latitude`, `longitude`, and `formattedAddress`. Hibernate Spatial with the PostGIS dialect enables native geo-spatial queries in JPQL/Criteria, used by `ClientShopDiscoveryService` to return shops within a given radius of the customer's coordinates.

### Subscription Model

Three independent subscription entities handle different billing sources for the same shop, with a priority resolution order: `ShopOverrideSubscription` (admin-granted) → `ShopRevenueCatSubscription` (iOS) → `ShopPaddleSubscription` (web). This design lets operators manually unlock access for exceptional cases without touching billing provider records.

---

## Key Engineering Decisions

**Dual JWT secret keys** — QR tokens use a separate HMAC secret from standard access tokens. This means a stolen QR token (displayed on screen in a shop) cannot be replayed for API authentication. QR tokens also carry a minimal payload — just enough to identify the customer — and are accepted only on the single scanning endpoint.

**AOP response wrapping** — Rather than returning `ResponseEntity` in every controller method, a single `ResponseWrappingAspect` intercepts all controller return values and wraps them uniformly. This enforces API contract consistency and removes boilerplate from 38 controllers. The `@SkipWrapResponse` annotation opts out for endpoints like file downloads.

**Generic filter engine** — A single `FilterService` + `FilterRequest` DTO design replaces what would otherwise be dozens of bespoke query methods. The backoffice can construct arbitrary server-side filter expressions (AND/OR groups, multiple field comparisons, joins) through a single API contract.

**Immutable transaction history** — `TransactionHistory` records are append-only (no update or delete operations). This ensures a verifiable audit trail for every stamp and reward interaction, which is critical for dispute resolution between customers and businesses.

**Multi-provider auth without a third-party IAM** — Rather than delegating to a managed identity service, custom `AuthenticationProvider` implementations handle all four credential types internally. This keeps auth logic visible, testable, and free of per-user IAM costs.

**i18n at the API level** — All user-facing error messages are externalised to `.properties` files rather than hardcoded. The API resolves locale from the request and returns errors in the user's language, which means Flutter clients display localised errors without any client-side translation tables.

**Image bomb protection** — The `ImageService` validates image dimensions and file structure before processing, rejecting maliciously crafted image files (`ImageBombException`) that could cause excessive memory allocation during decoding.

---

## Source Code

Source code for all four repositories is proprietary. Commercial rights are retained by the original employer. This repository documents architecture, technology choices, and feature scope for portfolio purposes only.

---

*Built end-to-end as a solo full-stack project — from PostgreSQL schema design and Spring Boot API development to dual Flutter applications and a React operator panel, deployed on AWS Elastic Beanstalk with Railway-hosted PostgreSQL and S3-compatible media storage.*
