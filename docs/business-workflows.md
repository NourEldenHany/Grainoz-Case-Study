# Business Workflows

## Order lifecycle

```mermaid
stateDiagram-v2
    [*] --> PendingStoreConfirmation: customer checkout
    PendingStoreConfirmation --> StoreConfirmed: store confirms
    PendingStoreConfirmation --> StoreRejected: store rejects
    StoreConfirmed --> AssignedToDelivery: assignment succeeds after pool removal
    AssignedToDelivery --> OnTheWay: assigned agent picks up
    OnTheWay --> Delivered: assigned agent completes delivery
    AssignedToDelivery --> ReadyForDispatch: agent cancels before pickup
```

This diagram reflects states and transitions found in the order and delivery services; the Redis pool membership does not consistently follow the state transitions, as explained below. An order reset to `ReadyForDispatch` by cancellation cannot be assigned through the current assignment method, which requires `StoreConfirmed`. The `OrderStatus` enum also contains `Created`, `PendingPayment`, `Paid`, `Cancelled`, and `Returned`; their presence does not establish that every state is part of the active checkout path.

## Customer checkout

`OrdersController` requires the Customer policy for order creation. The service requires a non-empty cart with a store and accepts only cash on delivery. It loads each store product and its master product, checks available quantity, snapshots item title and price, and calculates subtotal, fees, and total. It then starts a database transaction, updates inventory, creates the order in `PendingStoreConfirmation`, clears the cart, saves and commits. Notifications are requested after commit.

## Store confirmation

`ProcessStoreOrderActionAsync` accepts only an order in `PendingStoreConfirmation` and maps `confirm` to `StoreConfirmed` or `reject` to `StoreRejected`. On confirmation it calls `AddOrderToPoolAsync`; it then persists the order and invokes the notification manager. The order API action is marked with the Store Owner policy and retrieves the owner identity from claims.

## Delivery pool and assignment

The Redis pool service uses a list named `delivery_pool`: adding pushes an order ID to the right, reading the next ID pops from the left, and listing reads the list before loading orders from the repository. Store confirmation triggers the add operation. SignalR also sends an `OrderAvailable` event to the `deliveryPool` hub group.

Assignment checks that an order is `StoreConfirmed`, attempts to remove it from the pool, and only then records the delivery user, changes status to `AssignedToDelivery`, persists, and notifies. The removal method currently uses set commands (`SISMEMBER`/`SREM`) against a different key (`deliveryPool`) than the list key (`delivery_pool`). Therefore, the source does not support claiming that pool removal and assignment acceptance work end to end as written; the intended flow is present but this transition is incomplete in the current implementation.

## Pickup, completion, and cancellation

Pickup requires the order to belong to the supplied delivery user and be `AssignedToDelivery`; it changes status to `OnTheWay` and records `PickedUpAt`. Completion requires the same delivery-user match and `OnTheWay`, then marks the order `Delivered` and records `DeliveredAt`.

Cancellation is accepted only before pickup and only for the currently assigned delivery user. It clears `DeliveryUserId` and sets status to `ReadyForDispatch`, then sends notification calls. It does not call `AddOrderToPoolAsync`, so the source implements a reset-to-ready state but not a complete return-to-Redis-pool behavior. Since assignment checks for `StoreConfirmed`, the reset state also cannot be picked up again through that method as currently written. The delivery controller’s assignment action is delivery-role protected; inspect action attributes before describing other controller routes as restricted.

## Other verified workflows

- Offers can be scheduled for future application and removal with Hangfire jobs.
- OTP flows use an SMS sender and persisted OTP service.
- Customer-facing order lifecycle notifications use SignalR and OneSignal paths. Some recipient sends are commented out; see [technical highlights](technical-highlights.md) for the checked paths.
