# 🌐 WebSocket Protocol Fundamentals

## 🎯 Learning Objectives
- Understand HTTP vs WebSocket differences
- Learn WebSocket handshake process
- Understand frame structure and message types
- Explore browser WebSocket API
- Compare with alternative real-time approaches

---

## 🔄 HTTP vs WebSocket

### **HTTP Request/Response Model**
```
Client                    Server
  │                         │
  ├── HTTP Request ────────►│
  │   GET /api/messages     │
  │                         │
  │◄──── HTTP Response ─────┤
  │   200 OK + JSON data    │
  │                         │
  ├── HTTP Request ────────►│ (New connection)
  │   POST /api/message     │
  │                         │
  │◄──── HTTP Response ─────┤
  │   201 Created           │
  └─────────────────────────┘
```

**Characteristics:**
- ✅ Stateless, simple
- ✅ Cacheable, RESTful
- ❌ Half-duplex (request → response)
- ❌ High latency for real-time
- ❌ Connection overhead

### **WebSocket Persistent Connection**
```
Client                    Server
  │                         │
  ├── WebSocket Handshake ─►│
  │   (HTTP Upgrade)        │
  │◄──── 101 Switching ─────┤
  │      Protocols          │
  │◄──────────────────────►│ Bi-directional
  │     Real-time data      │ communication
  │◄──────────────────────►│ 
  │     Messages flow       │
  │◄──────────────────────►│
  └─────────────────────────┘
```

**Characteristics:**
- ✅ Full-duplex (both directions)
- ✅ Low latency (~1-5ms)
- ✅ Persistent connection
- ❌ Stateful, complex
- ❌ Not cacheable

---

## 🤝 WebSocket Handshake Process

### **Step 1: Client Initiates Upgrade**
```http
GET /chat HTTP/1.1
Host: localhost:3000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==
Sec-WebSocket-Version: 13
Origin: http://localhost:8080
```

**Key Headers:**
- **Upgrade: websocket** - Request protocol upgrade
- **Connection: Upgrade** - Connection should be upgraded  
- **Sec-WebSocket-Key** - Random base64 string for security
- **Sec-WebSocket-Version** - WebSocket protocol version

### **Step 2: Server Responds with Acceptance**
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=
```

**Key Headers:**
- **101 Status Code** - Switching protocols success
- **Sec-WebSocket-Accept** - SHA-1 hash of key + magic string

### **Step 3: WebSocket Connection Established**
```
TCP connection is now upgraded to WebSocket protocol
Both client and server can send frames at any time
```

---

## 📦 WebSocket Frame Structure

### **Frame Format**
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
|                     Masking-key (if MASK bit set)            |
+-------------------------------+-------------------------------+
|                      Payload Data                            |
|                   (variable length)                          |
+---------------------------------------------------------------+
```

### **Frame Components**

#### **FIN (1 bit)**
- **1**: Final frame in message
- **0**: More frames coming

#### **RSV1, RSV2, RSV3 (3 bits)**
- Reserved for extensions (usually 0)

#### **Opcode (4 bits)**
```
0x0: Continuation frame
0x1: Text frame (UTF-8)
0x2: Binary frame
0x8: Connection close
0x9: Ping frame
0xA: Pong frame
```

#### **MASK (1 bit)**
- **1**: Payload is masked (required for client→server)
- **0**: Payload is not masked

#### **Payload Length (7/16/64 bits)**
```
0-125: Length is this value
126: Next 16 bits are length
127: Next 64 bits are length
```

---

## 💻 Browser WebSocket API

### **Basic Connection**
```javascript
// Create WebSocket connection
const socket = new WebSocket('ws://localhost:3000/chat');

// Connection opened
socket.addEventListener('open', (event) => {
    console.log('Connected to WebSocket server');
    socket.send('Hello Server!');
});

// Message received
socket.addEventListener('message', (event) => {
    console.log('Message from server:', event.data);
});

// Connection closed
socket.addEventListener('close', (event) => {
    console.log('WebSocket connection closed:', event.code, event.reason);
});

// Error occurred
socket.addEventListener('error', (error) => {
    console.error('WebSocket error:', error);
});
```

### **Connection States**
```javascript
const socket = new WebSocket('ws://localhost:3000');

console.log(socket.readyState); // Check current state

// State constants
WebSocket.CONNECTING; // 0 - Connection being established
WebSocket.OPEN;       // 1 - Connection established and communicating  
WebSocket.CLOSING;    // 2 - Connection going through closing handshake
WebSocket.CLOSED;     // 3 - Connection closed or failed to connect

// Wait for connection
if (socket.readyState === WebSocket.OPEN) {
    socket.send('Immediate message');
} else {
    socket.addEventListener('open', () => {
        socket.send('Delayed message');
    });
}
```

### **Sending Different Data Types**
```javascript
// Text message
socket.send('Hello World');

// JSON data
socket.send(JSON.stringify({
    type: 'chat',
    user: 'Alice',
    message: 'Hello everyone!'
}));

// Binary data
const buffer = new ArrayBuffer(4);
const view = new DataView(buffer);
view.setInt32(0, 42);
socket.send(buffer);

// Blob data
const blob = new Blob(['binary data'], { type: 'application/octet-stream' });
socket.send(blob);
```

---

## 🔧 Alternative Real-Time Approaches

### **1. Server-Sent Events (SSE)**

**Client Code:**
```javascript
const eventSource = new EventSource('/events');

eventSource.onmessage = (event) => {
    console.log('Received:', event.data);
};

eventSource.onerror = (error) => {
    console.error('SSE error:', error);
};
```

**Server Response Format:**
```
data: {"type": "message", "content": "Hello"}

data: {"type": "notification"}
data: {"content": "New user joined"}

event: user-joined
data: {"userId": "123", "name": "Alice"}

retry: 3000
```

**SSE vs WebSocket:**
| Feature | SSE | WebSocket |
|---------|-----|-----------|
| **Direction** | Server→Client only | Bi-directional |
| **Protocol** | HTTP | WebSocket |
| **Reconnection** | Automatic | Manual |
| **Complexity** | Simple | Complex |
| **Data Format** | Text only | Text + Binary |

### **2. Long Polling**

```javascript
async function longPoll() {
    try {
        const response = await fetch('/poll?timeout=30000', {
            method: 'GET',
            headers: { 'Accept': 'application/json' }
        });
        
        if (response.ok) {
            const data = await response.json();
            handleData(data);
        }
    } catch (error) {
        console.error('Poll error:', error);
        await new Promise(resolve => setTimeout(resolve, 5000)); // Wait before retry
    } finally {
        longPoll(); // Start next poll
    }
}

longPoll(); // Start polling
```

**Long Polling Flow:**
```
1. Client sends HTTP request with long timeout
2. Server holds request open until data available
3. Server responds with data (or timeout)
4. Client processes response and immediately polls again
```

### **3. Short Polling**
```javascript
setInterval(async () => {
    try {
        const response = await fetch('/api/messages/latest');
        const messages = await response.json();
        
        if (messages.length > 0) {
            handleNewMessages(messages);
        }
    } catch (error) {
        console.error('Polling error:', error);
    }
}, 2000); // Poll every 2 seconds
```

---

## 📊 Performance Comparison

### **Latency Comparison**
| Technology | Typical Latency | Best Case | Worst Case |
|------------|----------------|-----------|------------|
| **WebSocket** | 1-5ms | <1ms | 50ms |
| **SSE** | 10-50ms | 5ms | 200ms |
| **Long Polling** | 50-200ms | 10ms | 30s |
| **Short Polling** | 1-10s | 500ms | Never |

### **Resource Usage**
```javascript
// WebSocket: 1 persistent connection
const socket = new WebSocket('ws://localhost:3000');

// Short Polling: N HTTP connections per minute
setInterval(() => fetch('/api'), 1000); // 60 requests/minute

// Long Polling: 1 connection, frequent reconnects
async function poll() {
    await fetch('/poll?timeout=30000'); // ~2 requests/minute
    poll();
}
```

### **Network Overhead**
- **WebSocket**: ~2 bytes per frame + payload
- **HTTP**: ~800 bytes headers + payload per request
- **SSE**: ~400 bytes headers + payload

---

## 🔍 Security Considerations

### **Origin Validation**
```javascript
// Server should validate Origin header
const allowedOrigins = ['http://localhost:3000', 'https://yourdomain.com'];

if (!allowedOrigins.includes(request.headers.origin)) {
    // Reject WebSocket upgrade
    response.writeHead(403);
    response.end();
}
```

### **Authentication**
```javascript
// Pass auth token in WebSocket URL (not ideal)
const socket = new WebSocket(`ws://localhost:3000?token=${authToken}`);

// Or use subprotocol for auth
const socket = new WebSocket('ws://localhost:3000', ['auth', authToken]);

// Better: Send auth after connection
socket.addEventListener('open', () => {
    socket.send(JSON.stringify({
        type: 'auth',
        token: authToken
    }));
});
```

### **Rate Limiting**
```javascript
// Track message frequency per connection
const connectionLimits = new Map();

socket.on('message', (data) => {
    const now = Date.now();
    const limits = connectionLimits.get(socket.id) || { count: 0, window: now };
    
    if (now - limits.window > 60000) { // Reset every minute
        limits.count = 0;
        limits.window = now;
    }
    
    limits.count++;
    
    if (limits.count > 100) { // Max 100 messages per minute
        socket.close(1008, 'Rate limit exceeded');
        return;
    }
    
    connectionLimits.set(socket.id, limits);
    handleMessage(data);
});
```

---

## 🎯 When to Choose WebSocket

### **Perfect for:**
- ✅ **Chat applications** - Instant messaging
- ✅ **Real-time gaming** - Low latency updates
- ✅ **Live trading** - Stock/crypto price feeds  
- ✅ **Collaborative editing** - Google Docs style
- ✅ **Live monitoring** - System dashboards

### **Avoid for:**
- ❌ **File uploads** - Use HTTP with progress tracking
- ❌ **REST APIs** - HTTP is better for CRUD operations
- ❌ **SEO content** - Search engines can't index WebSocket data
- ❌ **Simple notifications** - SSE is simpler

---

## ✅ Implementation Checklist

- [ ] Understand HTTP vs WebSocket differences
- [ ] Know WebSocket handshake process
- [ ] Recognize frame structure components
- [ ] Explore browser WebSocket API
- [ ] Compare alternative approaches (SSE, polling)
- [ ] Understand security considerations
- [ ] Know when to use WebSocket vs alternatives

---

## 🚀 Next Steps

Navigate to `02-nodejs-websocket/` to implement WebSocket server with Socket.io.

---

## 🎓 Key Takeaways

1. **WebSocket is HTTP upgrade** - Starts as HTTP, becomes persistent TCP
2. **Full-duplex communication** - Both sides can send anytime
3. **Frame-based protocol** - Messages split into frames with metadata
4. **Browser API is simple** - But connection management is complex
5. **Not always the answer** - Consider simpler alternatives first