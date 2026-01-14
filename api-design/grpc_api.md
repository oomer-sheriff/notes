# gRPC Guide (gRPC Remote Procedure Call)

gRPC is a high-performance open-source RPC framework developed by Google. It uses **HTTP/2** for transport and **Protocol Buffers (Protobuf)** as the interface description language.

## Core Concepts

### 1. Protocol Buffers (Protobuf)
Instead of JSON (text), gRPC sends data as **binary**.
*   You define your data structure in a `.proto` file.
*   This is strictly typed and compiled into code (Python, Go, Java, etc.).
*   **Advantage**: Much smaller payload size and faster serialization/deserialization than JSON.

### 2. HTTP/2
gRPC takes advantage of HTTP/2 features:
*   **Multiplexing**: Send multiple requests over a single TCP connection concurrently.
*   **Header Compression**: Saves bandwidth.
*   **Streaming**: Native support for streaming data (Server->Client, Client->Server, or Bi-directional).

## How it Works

1.  **Define the Service (`.proto`)**:
    ```protobuf
    syntax = "proto3";

    service Greeter {
      rpc SayHello (HelloRequest) returns (HelloReply) {}
    }

    message HelloRequest {
      string name = 1;
    }

    message HelloReply {
      string message = 1;
    }
    ```

2.  **Generate Code**:
    Run the `protoc` compiler to generate client and server code in your language of choice.

3.  **Call functions**:
    The client calls `client.SayHello()` like it's a local function, but it executes on the server.

## API Styles in gRPC

1.  **Unary**: Standard Request -> Response (Like REST).
2.  **Server Streaming**: Request -> Stream of Responses (e.g., getting a long list or status updates).
3.  **Client Streaming**: Stream of Requests -> One Response (e.g., uploading a large file).
4.  **Bi-directional Streaming**: Stream <-> Stream (e.g., live chat).

## When to use gRPC?
1.  **Microservices**: Connection between internal services (East-West traffic). Low latency is critical here.
2.  **Polyglot Environments**: If Service A is Python and Service B is Go, gRPC generates the strict interface code for both, preventing "schema drift".
3.  **Low Latency**: Gaming, real-time communication, or IoT where byte-size matters.

## Cons (Why NOT to use it)
*   **Browser Support**: Browsers don't natively speak gRPC. You need a proxy like `gRPC-Web`.
*   **Human Readability**: You can't just `curl` or inspect the traffic easily because it's binary. You need special tools (like `grpcurl`).
