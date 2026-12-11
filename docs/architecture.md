# Architecture

## Solution organization

| Project | Main responsibility |
| --- | --- |
| `Grainoz.Api` | HTTP API, application configuration, and SignalR endpoint mapping. |
| `Grainoz.Core` | Business services, domain models, interfaces, and DTOs. |
| `Grainoz.Infrastructure` | EF Core persistence, repositories, migrations, and supporting services. |

## Runtime architecture

```mermaid
flowchart LR
    Client["Customer / Store Owner / Delivery User / Super Admin"]
    API["ASP.NET Core API<br/>Controllers and middleware"]
    Core["Application services<br/>Business rules"]
    Repo["Infrastructure services and repositories"]
    OTP["OTP service"]
    PG[("PostgreSQL<br/>EF Core AppDbContext")]
    Redis[("Redis<br/>Delivery pool data")]
    Hub["SignalR OrderHub"]
    OneSignal["OneSignal API"]
    Hangfire["Hangfire worker"]
    SMS["SMS service"]

    Client -->|HTTP requests| API
    Client <-->|SignalR events| Hub
    API -->|routes business operations| Core
    API -->|maps /orderHub| Hub
    API -->|OTP requests| OTP
    Core -->|repository calls| Repo
    Repo -->|EF Core| PG
    Core -->|delivery pool operations| Redis
    Core -->|publishes order events| Hub
    Core -->|push notification requests| OneSignal
    OTP -->|sends OTP messages| SMS
    Core -->|schedules offer jobs| Hangfire
    Hangfire -->|job storage| PG
    Hangfire -->|runs scheduled offer operations| Repo
```

The diagram summarizes the configured application components and the calls visible in the source. Controllers invoke application services; repositories use the shared EF Core context for relational persistence. Delivery-pool operations use Redis. Order events are published through SignalR, while selected push notifications and OTP messages use OneSignal and the configured SMS integration respectively. Offer operations are scheduled through Hangfire; the scheduled offer service performs the corresponding data operations, and Hangfire job storage uses PostgreSQL.

## Request and persistence path

API requests enter through controllers and invoke application services for business operations. Services call repository interfaces for relational reads and writes. `OrderService.CreateOrderAsync` uses `IUnitOfWork` to begin a database transaction, update inventory, create an order, clear the cart, save changes, and commit. The order notification manager is then called as part of the checkout workflow.

## Authentication and authorization

The API configures JWT bearer authentication with signing-key, issuer, audience, and token-lifetime validation. Role policies are defined for `SuperAdmin`, `StoreOwner`, `DeliveryUser`, and `Customer`, along with two combined-role policies. Controllers and actions apply authentication and role requirements where configured; requirements vary by route, so this overview does not imply that every endpoint has an identical authorization requirement. The SignalR order hub is marked with `[Authorize]`.

## Data stores and integrations

- **PostgreSQL:** The current application database, selected for `AppDbContext` through Npgsql. EF Core migrations and the model snapshot are included in the repository. Hangfire also uses PostgreSQL storage for scheduled jobs.
- **Redis:** Accessed through StackExchange.Redis for delivery-pool order identifier operations.
- **SignalR:** Registered by the API and used by the order notification service to publish real-time events to connected clients.
- **Hangfire:** Registered with a background server and PostgreSQL storage; `OfferService` schedules offer application and removal.
- **OneSignal:** The push notification service sends notification requests to OneSignal for selected recipients and events.
- **SMS:** `OtpService` uses the configured `SmsSender` integration to deliver OTP messages.
