# API Fundamentals & Design (Deep Dive)

The theory behind how machines talk to machines.

## 1. The Core Paradigms

| Style | Protocol | Format | Use Case | Pros | Cons |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **REST** | HTTP/1.1 | JSON | Public APIs, CRUD apps. | Simple, Cacheable, Universal. | Over-fetching data. |
| **GraphQL** | HTTP (POST) | JSON | Mobile Apps, Complex Frontends. | Exact data fetching. Single endpoint. | Complex caching, Complexity. |
| **gRPC** | HTTP/2 | Binary (Protobuf) | Microservices, Internal comms. | Extreme speed, Streaming, Type Safety. | Hard to debug (Binary), Browser support needs proxy. |
| **WebSockets** | WS/WSS | Any | Chat, Real-time Feeds. | Full Duplex, Low Latency. | Stateful (Hard to scale LB). |
| **Webhook** | HTTP | JSON | Event Notification ("Payment Received"). | Push (don't poll). | Security (needs signature verification). |

## 2. Idempotency (Critical Concept)
An operation is **Idempotent** if applying it multiple times has the same effect as applying it once.

*   **Scenario**: User clicks "Pay" -> Network timeout -> User clicks "Pay" again.
*   **Result**:
    *   *Non-Idempotent*: User charged twice. (BAD).
    *   *Idempotent*: System sees "Request ID 123" again, ignores it, returns "Success".

| Method | Idempotent? | Safe? (ReadOnly) |
| :--- | :--- | :--- |
| `GET` | Yes | Yes |
| `PUT` | Yes | No |
| `DELETE` | Yes | No |
| `POST` | **NO** | No |

*   **How to fix POST**: Use an **Idempotency Key**.
    1.  Client generates UUID `123`.
    2.  Sends `POST /charge` with Header `Idempotency-Key: 123`.
    3.  Server checks Redis: "Have I seen 123?".
    4.  If yes, return cached response. If no, process and save 123.

## 3. Pagination Patterns

### Offset-Based
*   `GET /items?limit=10&offset=20`
*   **Pros**: Simple (`SQL: OFFSET 20`).
*   **Cons**:
    *   **Performance**: `OFFSET 1000000` is slow (DB scans 1M rows then discards them).
    *   **Drift**: If a new item is inserted while user is paging, they see duplicates.

### Cursor-Based (Recommended)
*   `GET /items?limit=10&cursor=last_item_id`
*   **Pros**: Infinite scale (`WHERE id > last_id`). Consistent.
*   **Cons**: No "Jump to Page 5". Harder to implement.

## 4. Rate Limiting Headers
Be a good citizen. Return these headers.
*   `X-RateLimit-Limit`: 1000
*   `X-RateLimit-Remaining`: 999
*   `X-RateLimit-Reset`: 1600000000 (Unix Timestamp)
*   If exceeded: Return `429 Too Many Requests`.
