# gRPC Guide (Deep Dive)

gRPC (Google Remote Procedure Call) is a high-performance framework. It uses **HTTP/2** for transport and **Protocol Buffers** (Protobuf) for serialization.

## 1. Protocol Buffers (The Contract)
Instead of JSON, you define a strict schema in a `.proto` file.
*   **Binary**: Faster to serialize/parse than JSON. Smaller payload.
*   **Backward Compatibility**: Fields are numbered. You can add new fields without breaking old clients (they just ignore numbers they don't know).

### Example `.proto`
```protobuf
service PaymentService {
  rpc ProcessPayment (PaymentRequest) returns (PaymentResponse);
  rpc StreamTransactions (User) returns (stream Transaction);
}

message PaymentRequest {
  string user_id = 1;
  int32 amount = 2;
}
```

## 2. Streaming Patterns
gRPC's superpower. Thanks to HTTP/2, you can keep the connection open.

| Type | Description | Use Case |
| :--- | :--- | :--- |
| **Unary** | Classic Request/Response. | Simple API calls. |
| **Server Streaming** | Client sends 1 request, Server sends N responses. | Live Stock Ticker, Video Stream, Large List Download. |
| **Client Streaming** | Client sends N messages, Server waits and sends 1 response. | IoT Sensor Uploading logs, File Upload. |
| **Bidirectional** | Both send N messages anytime. | Real-time Chat, Multiplayer Game state. |

## 3. Interceptors (Middleware)
How to handle Auth, Logging, and Tracing in gRPC.
*   Like Python Decorators or Express.js Middleware.
*   **Client Interceptor**: Runs before request leaves client (e.g., attach Auth Token).
*   **Server Interceptor**: Runs before handler (e.g., Validate Token, Start Timer).

## 4. Error Handling
gRPC has its own status codes, distinct from HTTP.

| Code | HTTP Equivalent | Meaning |
| :--- | :--- | :--- |
| **OK (0)** | 200 | Success. |
| **INVALID_ARGUMENT (3)** | 400 | Bad Input. |
| **NOT_FOUND (5)** | 404 | Resource missing. |
| **ALREADY_EXISTS (6)** | 409 | Conflict. |
| **UNAUTHENTICATED (16)** | 401 | No Token. |
| **RESOURCE_EXHAUSTED (8)** | 429 | Rate Limit / Quota. |
| **UNAVAILABLE (14)** | 503 | Server down / Maintenance. |

## 5. Metadata
The "Headers" of gRPC.
*   Sent as Key-Value pairs.
*   Used for Authentication (`Authorization: Bearer ...`) and Tracing IDs.

## 6. Python Example

```python
import grpc
import payment_pb2
import payment_pb2_grpc

# Client Code
def run():
    with grpc.insecure_channel('localhost:50051') as channel:
        stub = payment_pb2_grpc.PaymentServiceStub(channel)
        
        # Async Generator for Streaming
        responses = stub.StreamTransactions(payment_pb2.User(id="123"))
        for txn in responses:
            print(f"Received: {txn.amount}")
```
