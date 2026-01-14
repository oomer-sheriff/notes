# WebSockets Guide

WebSockets provide a persistent, full-duplex communication channel over a single TCP connection.

## Core Concepts

### 1. Full-Duplex
*   **REST (HTTP)**: Half-duplex. Client requests, Server answers. Then connection closes.
*   **WebSocket**: Two-way street. Client can talk to Server, and Server can talk to Client, **at any time**.

### 2. The Handshake
The connection starts as a standard HTTP request.
1.  Client sends HTTP GET with `Upgrade: websocket` header.
2.  Server accepts and switches protocols (101 Switching Protocols).
3.  The TCP connection stays open (persistent).

## How it Works

**Client (JavaScript):**
```javascript
const socket = new WebSocket('ws://localhost:8000/ws');

// Listen for messages
socket.onmessage = function(event) {
    console.log('Server says:', event.data);
};

// Send message
socket.send('Hello Server!');
```

**Server (Python/FastAPI):**
```python
from fastapi import FastAPI, WebSocket

app = FastAPI()

@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    while True:
        data = await websocket.receive_text()
        await websocket.send_text(f"Message received: {data}")
```

## When to use WebSockets?
1.  **Real-Time Functionality**: Chat apps, Online multiplayer games.
2.  **Live Updates**: Sports scores, Stock market tickers, Collaborative editing (Google Docs style).
3.  **Server-Push**: When the server needs to notify the client about an event (e.g., "Your Uber has arrived") without the client polling every second.

## Alternatives
*   **Long-Polling**: Client asks "Any new data?", Server waits 30s before answering. (Old school, resource heavy).
*   **Server-Sent Events (SSE)**: One-way only (Server -> Client). Good for news feeds, but client can't reply on the same channel.
