# Diagnose Duplicate Orders

## 1. Problem Analysis

Duplicate orders and messages for missing orders point to possible problems with request idempotency and consistency between the database and message broker.

### Likely Failure Modes

Problem - Likely Cause 

| Duplicate orders | The React client retries a POST request after a timeout, and the API creates another order without checking for an idempotency key. |
| Message for a non-existent order | The event is published before the database transaction commits, or the transaction later rolls back. |
| Missing messages | The database transaction commits, but publishing the message fails. |
| Duplicate messages | The broker redelivers an event, or the publisher crashes after publishing but before marking the event as complete. |
| SQL deadlocks | Concurrent transactions acquire locks in different orders, hold locks too long, or run inefficient queries. |

## 2. Proposed Solution

Address these issues across the application’s client, API, database, and messaging layers.

### A. React Client

- Generate a unique `Idempotency-Key` for each new order submission.
- Reuse the same key when retrying that request.
- Use bounded retries with exponential backoff and jitter.
- Disable the submit button while the request is being processed.

### B. .NET API

- Accept the `Idempotency-Key` in an HTTP header.
- Store the key, request hash, order ID, and response status in the database.
- When a key is received again, return the previously created order instead of creating another one.
- Return HTTP 409 Conflict if the same key is used with a different payload.
- Enforce uniqueness in the database so concurrent requests are handled safely.

### C. Database

- Use a SQL transaction to insert the order, idempotency record, and outbox event.
- Commit these records together to maintain consistency.
- Add appropriate unique constraints and indexes.
- Keep transactions short and access tables in a consistent order.
- Handle SQL deadlock error 1205 with bounded retries and exponential backoff. Each retry should use a new transaction.

### D. Messaging: Transactional Outbox Pattern

Database persistence and message publishing are separate operations in the current implementation, creating a dual-write problem.

Use the Transactional Outbox Pattern:

1. Insert the order and `OrderCreated` event into their respective tables within the same database transaction.
2. Commit the transaction.
3. Have a background worker (`BackgroundService`) read pending outbox records.
4. Publish the events to the message broker.
5. Mark successfully published records as complete.
6. Retry failed publishing operations with backoff.

**Consumer-side protection:**

Use the Inbox Pattern with a unique `EventId` to prevent duplicate message processing. Record the event ID and apply the business changes within the same consumer database transaction.

The Outbox Pattern provides reliable at-least-once delivery, not exactly-once delivery.

## 3. Observability

Use OpenTelemetry for distributed tracing, metrics, and structured logging.

| Signal | Monitoring |
|---|---|
| API | Request count, error rate, p95/p99 latency |
| Idempotency | Duplicate request count and conflict count |
| Database | Deadlock count, transaction failures, query latency |
| Outbox | Pending message count and age of the oldest message |
| Messaging | Publishing failures, retries, consumer failures |
| Consumer | Duplicate event detection and processing latency |

Include `CorrelationId`, `OrderId`, `EventId`, and retry attempt information in structured logs. Do not log sensitive customer data or raw idempotency keys.

Configure alerts for rising deadlock counts, a growing outbox backlog, publishing failures, and elevated API error rates.

## 4. Safe Rollout Strategy

Introduce the changes incrementally to reduce production risk:

1. **Observability:** Establish baseline metrics and structured logging.
2. **Idempotency:** Add API support and database uniqueness constraints.
3. **Outbox:** Deploy the outbox table and background publisher.
4. **Consumer protection:** Add inbox-based deduplication.
5. **Resilience:** Add deadlock handling and bounded retries.
6. **Gradual rollout:** Use feature flags to enable the new flow for a small percentage of traffic.
7. **Validation:** Test concurrency, timeouts, broker failures, and deadlocks before increasing traffic.

Maintain backward compatibility with existing clients and prepare a rollback strategy. Database changes should use backward-compatible migrations.

## 5. Conclusion

Three patterns address the main issues:

- **Idempotency:** Prevents duplicate order creation when clients retry requests.
- **Transactional Outbox:** Keeps database changes and event creation atomic, preventing lost or premature messages.
- **Inbox Pattern:** Prevents consumers from processing duplicate events.

Together with database transaction optimization, bounded retries, and OpenTelemetry monitoring, these patterns improve order consistency, messaging reliability, and production resilience.