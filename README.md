# Grainoz | Backend Engineering Case Study

Grainoz is a commerce and delivery platform built around a multi-actor order lifecycle. Its backend coordinates customer checkout, store decisions, delivery operations, catalog data, and customer-facing updates through APIs and real-time communication.

This case study highlights my backend engineering work and the system’s verified capabilities. It focuses on design and business workflows rather than publishing the application source.

## The engineering challenge

An order connects several parts of the business: a customer’s cart, store-specific products and stock, pricing, store confirmation, and delivery assignment through pickup and completion. The backend must represent each step, persist the resulting changes, and keep the relevant participants informed as work progresses.

Grainoz supports four role groups: customers, store owners, delivery users, and administrators. The code represents the administrative role as `SuperAdmin`.

## My responsibilities

As a Backend Software Engineer, I contributed to the backend development of Grainoz, implementing and connecting application capabilities across the order and delivery lifecycle. My work covered API behavior, business rules, database operations, authentication and role-based access, integrations, background scheduling, and real-time order communication.

I worked on workflows that coordinate customer checkout with store operations and delivery handling. This included server-side product and quantity validation, price calculation, inventory and cart updates, store confirmation decisions, delivery status changes, and notifications associated with order events. I also contributed to supporting backend areas such as catalog and offer management, OTP flows, and operational APIs.

The repository provides technical evidence for the capabilities described here. Detailed workflows and implementation references are available in the linked documentation.

## Business capabilities

- **Customer checkout:** Build orders from store-specific carts, validate products and quantities, calculate totals on the server, update inventory, persist the order, and clear the cart.
- **Store operations:** Let store owners review orders awaiting action and confirm or reject them.
- **Delivery workflow:** Represent assignment, pickup, delivery completion, and pre-pickup cancellation through explicit order states and service operations.
- **Commerce management:** Provide APIs for stores, products, catalog data, offers, customer addresses, cities, and zones.
- **Order communication:** Publish real-time order events through SignalR and send selected push notifications through OneSignal.
- **Scheduled offers:** Schedule offer application and removal using Hangfire background jobs.
- **Identity and access:** Issue and validate JWT bearer tokens and apply role-based authorization policies to selected operations.

## Technology and engineering value

| Technology | Role in the backend | Engineering value |
| --- | --- | --- |
| C# and ASP.NET Core | HTTP API, controller endpoints, middleware, and application composition | Provides a structured platform for implementing and exposing business workflows. |
| Entity Framework Core and PostgreSQL | Relational persistence for orders, users, stores, products, and related records | Connects domain operations to relational data and supports transaction-based database work. PostgreSQL is the current application database configured in the repository. |
| Redis | Delivery-pool data operations | Provides a shared in-memory data structure for delivery-pool order identifiers. |
| SignalR | Real-time order events | Lets connected clients receive server-initiated updates as order operations occur. |
| Hangfire with PostgreSQL storage | Delayed offer activation and removal | Runs scheduled business operations outside the request that created the schedule. |
| JWT bearer authentication and role policies | Request identity and selected role-based access rules | Gives API operations a consistent way to identify callers and express role requirements. |
| OneSignal | Push notification delivery | Connects backend order events to mobile push notifications for selected recipients. |
| Local filesystem storage | Media file storage | Supports serving and storing application media through the configured local storage service. |

Checkout currently implements **Cash on Delivery (COD)**. Although Paymob-related service code exists in the repository, online payment is not the payment method implemented by the active order-creation workflow.

## Architecture at a glance

The solution is organized into three projects:

- **Grainoz.Api** exposes HTTP endpoints and configures the application’s services and integrations.
- **Grainoz.Core** contains application services, domain models, interfaces, and data-transfer objects.
- **Grainoz.Infrastructure** implements EF Core persistence, repositories, migrations, and supporting infrastructure services.

API requests enter through controllers, invoke application services for business operations, and use repositories for relational data access. Services also connect selected workflows to Redis, SignalR, OneSignal, and Hangfire.

See [architecture](docs/architecture.md) for the component diagram and implementation detail.

## Selected engineering highlights

- Coordinating checkout validation, pricing, inventory changes, order persistence, and cart clearing.
- Modeling store decisions and delivery progress as explicit state transitions.
- Combining relational persistence with Redis-backed delivery-pool operations.
- Sending order events to connected clients through SignalR and selected push notifications through OneSignal.
- Scheduling offer changes through Hangfire.
- Applying JWT identity and role policies at API boundaries.

See [technical highlights](docs/technical-highlights.md) for short, traceable source excerpts, and [business workflows](docs/business-workflows.md) for the order lifecycle.

## Detailed documentation

- [Architecture](docs/architecture.md)
- [Business workflows](docs/business-workflows.md)
- [Technical highlights](docs/technical-highlights.md)
- [Technical decisions](docs/technical-decisions.md)
- [Future enhancements](docs/future-enhancements.md)

## Future enhancements

The following items are **proposed and not implemented**. They describe potential next steps, not current product features:

- Improve consistency and recovery across delivery-pool operations.
- Add a durable history of order status transitions.
- Add integration tests for checkout and order-state workflows.
- Use an outbox and retry process for external notifications.
- Define and align any future online payment flow with checkout.

See [future enhancements](docs/future-enhancements.md) for details.

## Publication considerations

Before publishing this case study, confirm that the employer or client approves use of the Grainoz name, business workflow descriptions, technology details, and any source excerpts. No credentials, connection strings, tokens, or customer data are included.
