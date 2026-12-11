# Future Enhancements

Every item in this document is **PROPOSED / NOT IMPLEMENTED**. These are possible next steps based on current repository behavior, not claims about delivered functionality.

## PROPOSED / NOT IMPLEMENTED: Reconcile delivery-pool data structure

Use one Redis key and one data structure consistently for insertion, enumeration, atomic claiming, and removal. Add a defined recovery path when Redis and PostgreSQL disagree. The current list operations and set-based removal do not align.

## PROPOSED / NOT IMPLEMENTED: Requeue cancelled assignments

After an eligible delivery cancellation, atomically clear the assignment, restore dispatch eligibility, and put the order back into the same pool used by available-order queries and real-time events. The current service changes the order state and clears the delivery-user ID but does not re-add the order to Redis.

## PROPOSED / NOT IMPLEMENTED: Persist an order status history

Record each transition with prior/new state, actor, timestamp, and optional reason. This would make lifecycle review and customer-support investigation more direct than relying on the current status field and selected timestamps.

## PROPOSED / NOT IMPLEMENTED: Add integration tests for business transitions

Cover checkout validation, transactional persistence, store decisions, duplicate assignment attempts, pickup/completion ownership checks, and cancellation/requeue. These tests would codify the behavior documented in the workflow pages.

## PROPOSED / NOT IMPLEMENTED: Use an outbox for notifications

Persist notification intents alongside business changes, then deliver them asynchronously with retry and deduplication. This would reduce the gap between a committed order change and an external SignalR/push delivery.

## PROPOSED / NOT IMPLEMENTED: Align payment flow with checkout

Define whether online payment is in scope, then either connect the existing payment service path to order creation and verified payment callbacks, or keep the API contract explicitly COD-only. Current order creation enforces COD.
