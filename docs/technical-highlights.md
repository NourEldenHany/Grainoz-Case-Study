# Technical Highlights

These six short excerpts are taken from the Grainoz repository. Source paths and line numbers are relative to the repository root. Snippets are limited to the relevant code and omit configuration values and operational data.

## 1. Checkout validation and pricing

**Problem:** Build an order using current store-product prices and stock, rather than relying on client-supplied totals.

**Implementation:** The service loads store products and master-product names, rejects insufficient quantities, builds order-item snapshots, and delegates calculations to `PricingService`.

**Engineering value:** Checkout validation and pricing decisions are made in the backend as part of the order workflow. The current order-creation path accepts Cash on Delivery.

```csharp
if (storeProduct.Quantity < item.Quantity)
    throw new ValidationException($"insufficientQuantityForProduct:{masterProduct.Name}");

validatedItems.Add(new OrderItem
{
    StoreProductId = storeProduct.Id,
    Title = masterProduct.Name,
    Quantity = item.Quantity,
    UnitPrice = storeProduct.DiscountPrice ?? storeProduct.Price,
    UnitWeightKgValue = item.UnitWeightKgValue,
});
```

Source: `Grainoz.Core/Application/Services/OrderService.cs`, lines 64–75.

## 2. Transactional order creation

**Problem:** Coordinate inventory updates, order persistence, and cart clearing within a database transaction.

**Implementation:** The service begins a `UnitOfWork` transaction, performs those operations, saves and commits, then calls the order notification manager. The surrounding exception handler invokes rollback and rethrows.

**Engineering value:** The excerpt shows the transaction lifecycle and the order of persistence and notification operations directly.

```csharp
await _unitOfWork.BeginTransactionAsync();
try
{
    await _inventoryService.UpdateProductQuantitiesAsync(validatedItems);
    var createdOrder = await _orderRepository.CreateAsync(order);

    if (!await _cartRepository.EmptyAsync(cart.Id))
        throw new ValidationException("cartNotEmptied");

    await _unitOfWork.SaveChangesAsync();
    await _unitOfWork.CommitAsync();
    await _orderNotificationManager.NotifyOrderCreatedAsync(order, store);

    return createdOrder;
}
catch
{
    await _unitOfWork.RollbackAsync();
    throw;
}
```

Source: `Grainoz.Core/Application/Services/OrderService.cs`, lines 107–130.

## 3. State-checked store decision

**Problem:** A store decision applies only while an order is awaiting confirmation, and rejection requires a reason.

**Implementation:** The service checks the current status, validates the rejection reason, and maps the action to the corresponding order status.

**Engineering value:** The workflow rules and permitted state transition are explicit in the application service.

```csharp
if (order.Status != OrderStatus.PendingStoreConfirmation)
    throw new ValidationException(
        $"orderMustBeIn{OrderStatus.PendingStoreConfirmation}ToPerformThisAction.CurrentStatus:{order.Status}");

if (action == OrderActions.Reject && string.IsNullOrWhiteSpace(rejectionReason))
    throw new ValidationException("rejectionReasonIsRequired");

order.Status = action switch
{
    OrderActions.Confirm => OrderStatus.StoreConfirmed,
    OrderActions.Reject => OrderStatus.StoreRejected,
    _ => throw new ValidationException("invalidAction")
};
```

Source: `Grainoz.Core/Application/Services/OrderService.cs`, lines 228–242.

## 4. SignalR delivery-pool event

**Problem:** Connected delivery clients need an event when an order is made available for delivery.

**Implementation:** The real-time notification service sends an `OrderAvailable` event to the `deliveryPool` SignalR group.

**Engineering value:** Business operations publish a named server event that connected clients can use to refresh their delivery view.

```csharp
await _hubContext.Clients.Group("deliveryPool")
    .SendAsync("OrderAvailable", data);
```

Source: `Grainoz.Core/Application/Services/OrderRealtimeNotificationService.cs`, lines 213–214.

## 5. Role policies at the API boundary

**Problem:** API operations serve users with different roles.

**Implementation:** Startup defines role-backed policies. Order creation and delivery assignment use their respective policies on controller actions.

**Engineering value:** Policies give selected endpoints a readable, reusable way to express role requirements.

```csharp
options.AddPolicy(Polices.RequireCustomer,
    policy => policy.RequireRole(Roles.Customer.ToString()));
options.AddPolicy(Polices.RequireDeliveryUser,
    policy => policy.RequireRole(Roles.DeliveryUser.ToString()));
```

Source: `Grainoz.Api/Program.cs`, lines 247–250.

## 6. Scheduled offer activation and removal

**Problem:** Offers with future start and end dates need corresponding operations at those times.

**Implementation:** `OfferService` schedules separate Hangfire jobs to apply and remove an offer for selected products.

**Engineering value:** Scheduled business operations can run at their resolved dates without holding an HTTP request open until then.

```csharp
BackgroundJob.Schedule(
    () => _scheduler.ApplyOfferToStoreAsync(offer.Id, store.Id, validProductIds),
    resolvedStart.Value);

BackgroundJob.Schedule(
    () => _scheduler.RemoveOfferFromStoreAsync(offer.Id, store.Id, validProductIds),
    resolvedEnd.Value);
```

Source: `Grainoz.Core/Application/Services/OfferService.cs`, lines 319–325.
