# Technical Decisions

This document describes choices visible in source and their technical properties. It does not infer the original author’s motivation.

## PostgreSQL with EF Core

`Program.cs` configures `AppDbContext` with `UseNpgsql`. The Infrastructure project contains entity configurations, repositories, and migrations generated for Npgsql. EF Core provides LINQ-based data access and maps the relational domain model; PostgreSQL is the verified application database provider in this checkout.

## Redis for the delivery-pool data path

`DeliveryPoolService` uses StackExchange.Redis list operations for insertion, next-item retrieval, and available-order enumeration. Redis supports low-latency shared data structures, while the order records remain loaded through the order repository. Current removal code uses set commands and another key name, so the Redis pool integration should be described as partially implemented rather than as a reliable complete queue.

## SignalR for connected clients

The API registers SignalR and maps `OrderHub`. Notification services publish named events to customer, admin, store-owner, delivery-user, and delivery-pool groups. This supports server-initiated updates to connected clients. The source does not configure a SignalR Redis backplane; Redis should not be presented as one.

## Hangfire for delayed offer operations

The API registers Hangfire with PostgreSQL storage and a background server. `OfferService` schedules offer application and removal at resolved dates. The code demonstrates delayed work; it does not establish operational throughput or reliability metrics.

## JWT and role policies

JWT bearer validation is configured in API startup. Role policies are derived from the central role enum and applied to selected controller actions. This makes the API role model explicit. Do not describe every route as protected by a policy: route attributes vary, including an available-orders endpoint with no visible authorization attribute.

## OneSignal and payment provider boundaries

`PushNotificationService` calls the OneSignal notification API using application configuration and a stored user player ID. Order notification orchestration invokes that service for selected lifecycle events. Paymob service code and payment-method orchestration are present, but `OrderService.CreateOrderAsync` rejects any checkout payment method other than cash on delivery. Do not claim online payments are available in the active order path.

## Database technology timeline

The current `.csproj` files, startup configuration, EF migrations, and model snapshot consistently identify PostgreSQL/Npgsql. An older root-level `ORDER_SYSTEM_README.md` describes MongoDB and code paths absent from the current solution. Repository evidence does not establish that MongoDB was historically used in a prior version, so this case study excludes a timeline claim. No SQL Server provider or `UseSqlServer` configuration was found in the current projects.
