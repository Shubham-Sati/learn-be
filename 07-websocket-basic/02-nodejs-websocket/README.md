# 🔌 Node.js WebSocket Implementation

## 🎯 Learning Objectives
- Implement WebSocket server with Socket.io
- Handle real-time connections and messaging
- Manage connection state and lifecycle
- Understand Socket.io vs native WebSocket
- Build chat room functionality

## 🚀 What We'll Build

Real-time chat features:
- **WebSocket Server** - Socket.io integration
- **Room Management** - Join/leave rooms dynamically
- **Message Broadcasting** - Real-time message delivery
- **User Presence** - Online/offline status
- **Connection Handling** - Graceful disconnection

```
┌─────────────┐    WebSocket    ┌──────────────┐
│   Client    │◄──────────────►│ Chat Server  │
│ (Browser)   │   Real-time     │ (Socket.io)  │
│             │   Messages      │              │
└─────────────┘                 └──────┬───────┘
                                       │
┌─────────────┐                        │
│   Client    │◄───────────────────────┘
│ (Mobile)    │     Broadcasting
└─────────────┘
```

---

## 🤔 Socket.io vs Native WebSocket

### **Socket.io (Our Choice)**

**What is Socket.io:**
```javascript
// Higher-level abstraction over WebSocket
const io = require('socket.io')(server);

io.on('connection', (socket) => {
  console.log('User connected');
  
  socket.on('message', (data) => {
    socket.broadcast.emit('message', data);
  });
});
```

**Pros:**
- ✅ **Fallback transports** (polling if WebSocket fails)
- ✅ **Room management** built-in
- ✅ **Auto-reconnection** on client
- ✅ **Broadcasting** helpers
- ✅ **Namespace** support
- ✅ **Middleware** system

**Cons:**
- ❌ **Larger bundle size** (~60KB vs 2KB)
- ❌ **Custom protocol** (not pure WebSocket)
- ❌ **Learning curve** for concepts

### **Native WebSocket Alternative**

```javascript
// Lower-level WebSocket API
const WebSocket = require('ws');
const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('User connected');
  
  ws.on('message', (data) => {
    wss.clients.forEach(client => {
      if (client !== ws && client.readyState === WebSocket.OPEN) {
        client.send(data);
      }
    });
  });
});
```

**When to use Native WebSocket:**
- Minimal bundle size required
- Simple point-to-point communication
- Custom protocol needed
- Mobile/IoT applications

**When to use Socket.io:**
- Rich chat applications
- Room-based features needed
- Fallback transport required
- Rapid development

---

## 📦 Installation & Setup

### **Dependencies**
```bash
cd chat-service
npm install socket.io cors
npm install --save-dev socket.io-client
```

### **Socket.io Server Setup**

**src/socket/socketServer.js**
```javascript
const { Server } = require('socket.io');
const jwt = require('jsonwebtoken');
const RoomService = require('../services/RoomService');

class SocketServer {
  constructor(httpServer) {
    this.io = new Server(httpServer, {
      cors: {
        origin: process.env.CORS_ORIGIN || "http://localhost:3000",
        credentials: true
      },
      transports: ['websocket', 'polling']
    });

    // Connection tracking
    this.connectedUsers = new Map();
    this.roomMembers = new Map(); // roomId -> Set of socketIds
    
    this.setupMiddleware();
    this.setupEventHandlers();
  }

  setupMiddleware() {
    // Authentication middleware for socket connections
    this.io.use((socket, next) => {
      try {
        const token = socket.handshake.auth.token;
        
        if (!token) {
          return next(new Error('Authentication required'));
        }

        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        socket.userId = decoded.id;
        socket.userEmail = decoded.email;
        socket.userName = decoded.name;
        
        next();
      } catch (error) {
        next(new Error('Invalid token'));
      }
    });

    // Optional: Rate limiting middleware
    this.io.use((socket, next) => {
      // Track message rate per socket
      socket.messageCount = 0;
      socket.messageWindow = Date.now();
      
      next();
    });
  }

  setupEventHandlers() {
    this.io.on('connection', (socket) => {
      console.log(`User connected: ${socket.userName} (${socket.id})`);
      
      // Store user connection
      this.connectedUsers.set(socket.userId, {
        socketId: socket.id,
        name: socket.userName,
        email: socket.userEmail,
        joinedAt: new Date(),
        currentRoom: null
      });

      this.handleJoinRoom(socket);
      this.handleLeaveRoom(socket);
      this.handleSendMessage(socket);
      this.handleTyping(socket);
      this.handleGetOnlineUsers(socket);
      this.handleDisconnection(socket);
    });
  }

  handleJoinRoom(socket) {
    socket.on('join_room', async (data) => {
      try {
        const { roomId } = data;
        
        // Validate room exists
        const room = RoomService.findById(roomId);
        if (!room) {
          socket.emit('error', { message: 'Room not found' });
          return;
        }

        // Leave previous room if any
        const user = this.connectedUsers.get(socket.userId);
        if (user.currentRoom) {
          await this.leaveRoom(socket, user.currentRoom);
        }

        // Join new room
        socket.join(roomId);
        user.currentRoom = roomId;

        // Track room membership
        if (!this.roomMembers.has(roomId)) {
          this.roomMembers.set(roomId, new Set());
        }
        this.roomMembers.get(roomId).add(socket.id);

        // Notify room members
        socket.to(roomId).emit('user_joined', {
          userId: socket.userId,
          userName: socket.userName,
          timestamp: new Date()
        });

        // Send room info to user
        socket.emit('room_joined', {
          roomId: roomId,
          roomName: room.name,
          memberCount: this.roomMembers.get(roomId).size,
          timestamp: new Date()
        });

        // Send online users in room
        const onlineUsers = this.getOnlineUsersInRoom(roomId);
        socket.emit('online_users', onlineUsers);

        console.log(`${socket.userName} joined room: ${room.name}`);
      } catch (error) {
        console.error('Join room error:', error);
        socket.emit('error', { message: 'Failed to join room' });
      }
    });
  }

  handleLeaveRoom(socket) {
    socket.on('leave_room', async (data) => {
      try {
        const { roomId } = data;
        await this.leaveRoom(socket, roomId);
      } catch (error) {
        console.error('Leave room error:', error);
        socket.emit('error', { message: 'Failed to leave room' });
      }
    });
  }

  async leaveRoom(socket, roomId) {
    if (!roomId) return;

    // Leave socket.io room
    socket.leave(roomId);

    // Update user state
    const user = this.connectedUsers.get(socket.userId);
    if (user) {
      user.currentRoom = null;
    }

    // Remove from room tracking
    if (this.roomMembers.has(roomId)) {
      this.roomMembers.get(roomId).delete(socket.id);
      
      // Clean up empty room
      if (this.roomMembers.get(roomId).size === 0) {
        this.roomMembers.delete(roomId);
      }
    }

    // Notify room members
    socket.to(roomId).emit('user_left', {
      userId: socket.userId,
      userName: socket.userName,
      timestamp: new Date()
    });

    socket.emit('room_left', { roomId });
    console.log(`${socket.userName} left room: ${roomId}`);
  }

  handleSendMessage(socket) {
    socket.on('send_message', async (data) => {
      try {
        // Rate limiting check
        if (!this.checkMessageRate(socket)) {
          socket.emit('error', { message: 'Message rate limit exceeded' });
          return;
        }

        const { roomId, content, type = 'text' } = data;
        
        // Validation
        if (!roomId || !content) {
          socket.emit('error', { message: 'Room ID and content are required' });
          return;
        }

        if (content.length > 1000) {
          socket.emit('error', { message: 'Message too long (max 1000 characters)' });
          return;
        }

        // Verify user is in room
        const user = this.connectedUsers.get(socket.userId);
        if (user.currentRoom !== roomId) {
          socket.emit('error', { message: 'You must join the room first' });
          return;
        }

        // Create message object
        const message = {
          id: this.generateMessageId(),
          roomId: roomId,
          userId: socket.userId,
          userName: socket.userName,
          content: content,
          type: type,
          timestamp: new Date()
        };

        // TODO: Save message to database
        // await MessageService.create(message);

        // Broadcast to room (including sender)
        this.io.to(roomId).emit('new_message', message);

        console.log(`Message in ${roomId} from ${socket.userName}: ${content}`);
      } catch (error) {
        console.error('Send message error:', error);
        socket.emit('error', { message: 'Failed to send message' });
      }
    });
  }

  handleTyping(socket) {
    socket.on('typing_start', (data) => {
      const { roomId } = data;
      const user = this.connectedUsers.get(socket.userId);
      
      if (user && user.currentRoom === roomId) {
        socket.to(roomId).emit('user_typing', {
          userId: socket.userId,
          userName: socket.userName
        });
      }
    });

    socket.on('typing_stop', (data) => {
      const { roomId } = data;
      const user = this.connectedUsers.get(socket.userId);
      
      if (user && user.currentRoom === roomId) {
        socket.to(roomId).emit('user_stopped_typing', {
          userId: socket.userId,
          userName: socket.userName
        });
      }
    });
  }

  handleGetOnlineUsers(socket) {
    socket.on('get_online_users', (data) => {
      const { roomId } = data;
      const onlineUsers = this.getOnlineUsersInRoom(roomId);
      socket.emit('online_users', onlineUsers);
    });
  }

  handleDisconnection(socket) {
    socket.on('disconnect', async (reason) => {
      console.log(`User disconnected: ${socket.userName} (${reason})`);

      const user = this.connectedUsers.get(socket.userId);
      if (user && user.currentRoom) {
        // Leave current room
        await this.leaveRoom(socket, user.currentRoom);
      }

      // Remove from connected users
      this.connectedUsers.delete(socket.userId);
      
      // Notify all rooms about user going offline
      socket.broadcast.emit('user_offline', {
        userId: socket.userId,
        userName: socket.userName,
        timestamp: new Date()
      });
    });
  }

  // Helper methods
  checkMessageRate(socket) {
    const now = Date.now();
    const windowMs = 60 * 1000; // 1 minute
    const maxMessages = 30; // 30 messages per minute

    // Reset window if needed
    if (now - socket.messageWindow > windowMs) {
      socket.messageCount = 0;
      socket.messageWindow = now;
    }

    socket.messageCount++;
    return socket.messageCount <= maxMessages;
  }

  generateMessageId() {
    return 'msg_' + Date.now() + '_' + Math.random().toString(36).substr(2, 9);
  }

  getOnlineUsersInRoom(roomId) {
    if (!this.roomMembers.has(roomId)) {
      return [];
    }

    const socketIds = this.roomMembers.get(roomId);
    const onlineUsers = [];

    for (const [userId, user] of this.connectedUsers.entries()) {
      if (socketIds.has(user.socketId)) {
        onlineUsers.push({
          userId: userId,
          userName: user.name,
          joinedAt: user.joinedAt
        });
      }
    }

    return onlineUsers;
  }

  // Administrative methods
  getServerStats() {
    return {
      connectedUsers: this.connectedUsers.size,
      activeRooms: this.roomMembers.size,
      totalConnections: this.io.sockets.sockets.size,
      uptime: process.uptime()
    };
  }

  broadcastToAll(event, data) {
    this.io.emit(event, data);
  }

  broadcastToRoom(roomId, event, data) {
    this.io.to(roomId).emit(event, data);
  }

  disconnectUser(userId) {
    const user = this.connectedUsers.get(userId);
    if (user) {
      const socket = this.io.sockets.sockets.get(user.socketId);
      if (socket) {
        socket.disconnect(true);
      }
    }
  }
}

module.exports = SocketServer;
```

### **Integration with Express App**

**Update src/app.js:**
```javascript
const express = require('express');
const { createServer } = require('http');
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');
const corsMiddleware = require('./middleware/cors');
const rateLimiter = require('./middleware/rateLimiter');
const sessionMiddleware = require('./middleware/session');
const roomRoutes = require('./routes/roomRoutes');
const authRoutes = require('./routes/authRoutes');
const SocketServer = require('./socket/socketServer');
require('dotenv').config();

const app = express();
const httpServer = createServer(app);
const PORT = process.env.PORT || 3000;

// Trust proxy for Socket.io
app.set('trust proxy', 1);

// Security middleware (modified for Socket.io)
app.use(helmet({
  crossOriginEmbedderPolicy: false, // Required for Socket.io
  contentSecurityPolicy: {
    directives: {
      ...helmet.contentSecurityPolicy.getDefaultDirectives(),
      "connect-src": ["'self'", "ws:", "wss:"] // Allow WebSocket connections
    }
  }
}));

// CORS middleware
app.use(process.env.NODE_ENV === 'production' 
  ? corsMiddleware.production() 
  : corsMiddleware.basic()
);

// Rate limiting
app.use(rateLimiter.basic());

// Request logging
app.use(morgan('combined'));

// Body parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Session middleware
app.use(sessionMiddleware.getSessionConfig());

// Initialize Socket.io server
const socketServer = new SocketServer(httpServer);

// Make socket server available to routes
app.set('socketServer', socketServer);

// Health check (including Socket.io stats)
app.get('/health', (req, res) => {
  const socketStats = socketServer.getServerStats();
  
  res.json({ 
    status: 'ok', 
    uptime: process.uptime(),
    timestamp: new Date().toISOString(),
    websocket: socketStats
  });
});

// Socket.io admin endpoint (protected)
app.get('/admin/socket-stats', (req, res) => {
  const socketStats = socketServer.getServerStats();
  res.json(socketStats);
});

// API routes
app.use('/api/auth', authRoutes);
app.use('/api/rooms', roomRoutes);

// Serve static files for testing (optional)
app.use('/test', express.static('public'));

// Error handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  
  if (err.message === 'Room not found') {
    return res.status(404).json({ success: false, error: 'Room not found' });
  }

  if (err.message.includes('CORS')) {
    return res.status(403).json({ success: false, error: 'CORS policy violation' });
  }

  res.status(500).json({ success: false, error: 'Something went wrong!' });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({ success: false, error: 'Route not found' });
});

// Start server
httpServer.listen(PORT, () => {
  console.log(`Chat service running on port ${PORT}`);
  console.log(`WebSocket server ready`);
});

// Graceful shutdown
process.on('SIGTERM', () => {
  console.log('SIGTERM received, shutting down gracefully');
  httpServer.close(() => {
    console.log('Server closed');
    process.exit(0);
  });
});

module.exports = app;
```

---

## 🌐 Client-Side Implementation

### **Basic HTML Test Client**

**public/index.html**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Chat Test Client</title>
    <script src="/socket.io/socket.io.js"></script>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        #messages { height: 300px; overflow-y: auto; border: 1px solid #ccc; padding: 10px; margin: 10px 0; }
        .message { margin: 5px 0; padding: 5px; background: #f0f0f0; border-radius: 3px; }
        .my-message { background: #d4edda; }
        .system-message { background: #fff3cd; font-style: italic; }
        .typing { color: #6c757d; font-style: italic; }
        input, button { margin: 5px; padding: 8px; }
        #userList { float: right; width: 200px; border: 1px solid #ccc; padding: 10px; }
    </style>
</head>
<body>
    <h1>WebSocket Chat Test</h1>
    
    <div id="userList">
        <h3>Online Users</h3>
        <ul id="onlineUsers"></ul>
    </div>
    
    <div>
        <input type="text" id="token" placeholder="JWT Token" style="width: 300px;">
        <button onclick="connect()">Connect</button>
        <button onclick="disconnect()">Disconnect</button>
    </div>
    
    <div>
        <input type="text" id="roomId" placeholder="Room ID" value="room_general">
        <button onclick="joinRoom()">Join Room</button>
        <button onclick="leaveRoom()">Leave Room</button>
    </div>
    
    <div id="messages"></div>
    
    <div>
        <input type="text" id="messageInput" placeholder="Type a message..." style="width: 300px;">
        <button onclick="sendMessage()">Send</button>
    </div>
    
    <div id="typing"></div>
    
    <script>
        let socket = null;
        let currentRoom = null;
        let typingTimer = null;
        
        function connect() {
            const token = document.getElementById('token').value;
            if (!token) {
                alert('Please enter JWT token');
                return;
            }
            
            socket = io({
                auth: {
                    token: token
                }
            });
            
            socket.on('connect', () => {
                addMessage('Connected to server', 'system-message');
            });
            
            socket.on('disconnect', (reason) => {
                addMessage(`Disconnected: ${reason}`, 'system-message');
            });
            
            socket.on('error', (error) => {
                addMessage(`Error: ${error.message}`, 'system-message');
            });
            
            socket.on('room_joined', (data) => {
                currentRoom = data.roomId;
                addMessage(`Joined room: ${data.roomName} (${data.memberCount} members)`, 'system-message');
            });
            
            socket.on('room_left', (data) => {
                addMessage(`Left room: ${data.roomId}`, 'system-message');
                currentRoom = null;
            });
            
            socket.on('user_joined', (data) => {
                addMessage(`${data.userName} joined the room`, 'system-message');
                requestOnlineUsers();
            });
            
            socket.on('user_left', (data) => {
                addMessage(`${data.userName} left the room`, 'system-message');
                requestOnlineUsers();
            });
            
            socket.on('new_message', (message) => {
                const isMyMessage = message.userId === getCurrentUserId();
                addMessage(
                    `${message.userName}: ${message.content}`,
                    isMyMessage ? 'my-message' : 'message'
                );
            });
            
            socket.on('user_typing', (data) => {
                showTyping(`${data.userName} is typing...`);
            });
            
            socket.on('user_stopped_typing', (data) => {
                hideTyping();
            });
            
            socket.on('online_users', (users) => {
                updateOnlineUsers(users);
            });
        }
        
        function disconnect() {
            if (socket) {
                socket.disconnect();
                socket = null;
                currentRoom = null;
                addMessage('Disconnected from server', 'system-message');
            }
        }
        
        function joinRoom() {
            if (!socket) {
                alert('Please connect first');
                return;
            }
            
            const roomId = document.getElementById('roomId').value;
            if (!roomId) {
                alert('Please enter room ID');
                return;
            }
            
            socket.emit('join_room', { roomId });
        }
        
        function leaveRoom() {
            if (!socket || !currentRoom) {
                alert('Not in any room');
                return;
            }
            
            socket.emit('leave_room', { roomId: currentRoom });
        }
        
        function sendMessage() {
            if (!socket || !currentRoom) {
                alert('Please join a room first');
                return;
            }
            
            const input = document.getElementById('messageInput');
            const content = input.value.trim();
            
            if (!content) return;
            
            socket.emit('send_message', {
                roomId: currentRoom,
                content: content
            });
            
            input.value = '';
        }
        
        function addMessage(text, className = 'message') {
            const messages = document.getElementById('messages');
            const div = document.createElement('div');
            div.className = className;
            div.textContent = `[${new Date().toLocaleTimeString()}] ${text}`;
            messages.appendChild(div);
            messages.scrollTop = messages.scrollHeight;
        }
        
        function showTyping(text) {
            document.getElementById('typing').textContent = text;
        }
        
        function hideTyping() {
            document.getElementById('typing').textContent = '';
        }
        
        function requestOnlineUsers() {
            if (socket && currentRoom) {
                socket.emit('get_online_users', { roomId: currentRoom });
            }
        }
        
        function updateOnlineUsers(users) {
            const list = document.getElementById('onlineUsers');
            list.innerHTML = '';
            
            users.forEach(user => {
                const li = document.createElement('li');
                li.textContent = user.userName;
                list.appendChild(li);
            });
        }
        
        function getCurrentUserId() {
            // Decode JWT to get user ID (simplified)
            const token = document.getElementById('token').value;
            if (!token) return null;
            
            try {
                const payload = JSON.parse(atob(token.split('.')[1]));
                return payload.id;
            } catch (e) {
                return null;
            }
        }
        
        // Typing indicators
        let typingTimeout;
        document.getElementById('messageInput').addEventListener('input', () => {
            if (socket && currentRoom) {
                socket.emit('typing_start', { roomId: currentRoom });
                
                clearTimeout(typingTimeout);
                typingTimeout = setTimeout(() => {
                    socket.emit('typing_stop', { roomId: currentRoom });
                }, 1000);
            }
        });
        
        // Enter key to send message
        document.getElementById('messageInput').addEventListener('keypress', (e) => {
            if (e.key === 'Enter') {
                sendMessage();
            }
        });
    </script>
</body>
</html>
```

### **React Client Example**

**client-example/src/useSocket.js**
```javascript
import { useEffect, useState, useRef } from 'react';
import io from 'socket.io-client';

export function useSocket(token) {
  const [socket, setSocket] = useState(null);
  const [connected, setConnected] = useState(false);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    if (!token) return;
    
    const newSocket = io(process.env.REACT_APP_SOCKET_URL || 'http://localhost:3000', {
      auth: { token }
    });
    
    newSocket.on('connect', () => {
      setConnected(true);
      setError(null);
    });
    
    newSocket.on('disconnect', () => {
      setConnected(false);
    });
    
    newSocket.on('connect_error', (err) => {
      setError(err.message);
    });
    
    setSocket(newSocket);
    
    return () => {
      newSocket.close();
    };
  }, [token]);
  
  return { socket, connected, error };
}

export function useRoom(socket, roomId) {
  const [messages, setMessages] = useState([]);
  const [onlineUsers, setOnlineUsers] = useState([]);
  const [typing, setTyping] = useState([]);
  
  useEffect(() => {
    if (!socket || !roomId) return;
    
    // Join room
    socket.emit('join_room', { roomId });
    
    // Listen for messages
    const handleNewMessage = (message) => {
      setMessages(prev => [...prev, message]);
    };
    
    const handleUserJoined = (data) => {
      setMessages(prev => [...prev, {
        id: `system_${Date.now()}`,
        type: 'system',
        content: `${data.userName} joined the room`,
        timestamp: data.timestamp
      }]);
    };
    
    const handleOnlineUsers = (users) => {
      setOnlineUsers(users);
    };
    
    socket.on('new_message', handleNewMessage);
    socket.on('user_joined', handleUserJoined);
    socket.on('online_users', handleOnlineUsers);
    
    return () => {
      socket.off('new_message', handleNewMessage);
      socket.off('user_joined', handleUserJoined);
      socket.off('online_users', handleOnlineUsers);
      socket.emit('leave_room', { roomId });
    };
  }, [socket, roomId]);
  
  const sendMessage = (content) => {
    if (socket && roomId && content.trim()) {
      socket.emit('send_message', {
        roomId,
        content: content.trim()
      });
    }
  };
  
  return {
    messages,
    onlineUsers,
    typing,
    sendMessage
  };
}
```

---

## 🧪 Testing WebSocket Implementation

### **Socket.io Test Suite**

**tests/socket/socket.test.js**
```javascript
const Client = require('socket.io-client');
const jwt = require('jsonwebtoken');
const { createServer } = require('http');
const SocketServer = require('../../src/socket/socketServer');

describe('WebSocket Server', () => {
  let httpServer;
  let socketServer;
  let clientSocket;
  let serverSocket;

  beforeAll((done) => {
    httpServer = createServer();
    socketServer = new SocketServer(httpServer);
    httpServer.listen(() => {
      const port = httpServer.address().port;
      
      // Create test token
      const token = jwt.sign(
        { id: 'test_user', email: 'test@example.com', name: 'Test User' },
        process.env.JWT_SECRET || 'test-secret'
      );

      clientSocket = Client(`http://localhost:${port}`, {
        auth: { token }
      });

      socketServer.io.on('connection', (socket) => {
        serverSocket = socket;
      });

      clientSocket.on('connect', done);
    });
  });

  afterAll(() => {
    socketServer.io.close();
    httpServer.close();
  });

  test('should connect with valid token', (done) => {
    expect(clientSocket.connected).toBe(true);
    done();
  });

  test('should join room successfully', (done) => {
    clientSocket.emit('join_room', { roomId: 'test_room' });
    
    clientSocket.on('room_joined', (data) => {
      expect(data.roomId).toBe('test_room');
      done();
    });
  });

  test('should send and receive messages', (done) => {
    const testMessage = 'Hello, World!';
    
    clientSocket.emit('send_message', {
      roomId: 'test_room',
      content: testMessage
    });
    
    clientSocket.on('new_message', (message) => {
      expect(message.content).toBe(testMessage);
      expect(message.userName).toBe('Test User');
      done();
    });
  });

  test('should handle typing indicators', (done) => {
    clientSocket.emit('typing_start', { roomId: 'test_room' });
    
    // Note: In a real test, you'd need a second client to receive this
    setTimeout(done, 100);
  });

  test('should leave room successfully', (done) => {
    clientSocket.emit('leave_room', { roomId: 'test_room' });
    
    clientSocket.on('room_left', (data) => {
      expect(data.roomId).toBe('test_room');
      done();
    });
  });
});
```

### **Load Testing with Artillery**

**artillery-websocket.yml**
```yaml
config:
  target: 'http://localhost:3000'
  phases:
    - duration: 30
      arrivalCount: 10
      name: "Warm up"
    - duration: 60
      arrivalCount: 50
      name: "Load test"
  socketio:
    auth:
      token: "{{ $randomString() }}"

scenarios:
  - name: "WebSocket chat simulation"
    weight: 100
    engine: socketio
    flow:
      - emit:
          channel: "join_room"
          data:
            roomId: "load_test_room"
      - think: 2
      - loop:
          - emit:
              channel: "send_message"
              data:
                roomId: "load_test_room"
                content: "Test message {{ $randomString() }}"
          - think: 5
        count: 10
      - emit:
          channel: "leave_room"
          data:
            roomId: "load_test_room"
```

**Run load test:**
```bash
npm install -g artillery
artillery run artillery-websocket.yml
```

---

## 📊 Performance Monitoring

### **WebSocket Metrics**

**src/socket/metrics.js**
```javascript
class SocketMetrics {
  constructor() {
    this.metrics = {
      connections: 0,
      messages: 0,
      rooms: 0,
      errors: 0,
      startTime: Date.now()
    };
    
    this.history = [];
    this.updateInterval = setInterval(() => {
      this.recordSnapshot();
    }, 60000); // Every minute
  }

  incrementConnections() {
    this.metrics.connections++;
  }

  decrementConnections() {
    this.metrics.connections = Math.max(0, this.metrics.connections - 1);
  }

  incrementMessages() {
    this.metrics.messages++;
  }

  incrementErrors() {
    this.metrics.errors++;
  }

  recordSnapshot() {
    const snapshot = {
      ...this.metrics,
      timestamp: Date.now(),
      uptime: Date.now() - this.metrics.startTime
    };
    
    this.history.push(snapshot);
    
    // Keep only last 24 hours of data
    const dayAgo = Date.now() - (24 * 60 * 60 * 1000);
    this.history = this.history.filter(s => s.timestamp > dayAgo);
  }

  getStats() {
    return {
      current: this.metrics,
      history: this.history.slice(-60) // Last hour
    };
  }

  destroy() {
    if (this.updateInterval) {
      clearInterval(this.updateInterval);
    }
  }
}

module.exports = SocketMetrics;
```

### **Memory Usage Monitoring**

```javascript
// Add to socketServer.js constructor
setInterval(() => {
  const used = process.memoryUsage();
  console.log('WebSocket Memory Usage:', {
    connections: this.connectedUsers.size,
    rooms: this.roomMembers.size,
    rss: Math.round(used.rss / 1024 / 1024) + ' MB',
    heapUsed: Math.round(used.heapUsed / 1024 / 1024) + ' MB',
    external: Math.round(used.external / 1024 / 1024) + ' MB'
  });
}, 30000); // Every 30 seconds
```

---

## 🔧 Production Optimizations

### **Connection Management**

```javascript
// Limit concurrent connections per IP
const connectionLimits = new Map();

this.io.use((socket, next) => {
  const ip = socket.request.connection.remoteAddress;
  const count = connectionLimits.get(ip) || 0;
  
  if (count >= 10) { // Max 10 connections per IP
    return next(new Error('Too many connections from this IP'));
  }
  
  connectionLimits.set(ip, count + 1);
  
  socket.on('disconnect', () => {
    const currentCount = connectionLimits.get(ip) || 0;
    if (currentCount <= 1) {
      connectionLimits.delete(ip);
    } else {
      connectionLimits.set(ip, currentCount - 1);
    }
  });
  
  next();
});
```

### **Message Validation**

```javascript
// Enhanced message validation
function validateMessage(data) {
  const { content, type = 'text' } = data;
  
  // Length validation
  if (!content || content.length > 1000) {
    throw new Error('Message content invalid');
  }
  
  // Type validation
  if (!['text', 'image', 'file'].includes(type)) {
    throw new Error('Invalid message type');
  }
  
  // Content sanitization
  if (type === 'text') {
    // Remove scripts and dangerous HTML
    const sanitized = content.replace(/<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi, '');
    return { ...data, content: sanitized };
  }
  
  return data;
}
```

---

## ✅ Implementation Checklist

- [ ] Socket.io server integrated with Express
- [ ] JWT authentication for WebSocket connections
- [ ] Room join/leave functionality working
- [ ] Message sending and broadcasting working
- [ ] Typing indicators implemented
- [ ] User presence tracking working
- [ ] Rate limiting for messages
- [ ] Error handling comprehensive
- [ ] Test client functioning
- [ ] Load testing performed

---

## 🚀 Next Steps

Navigate to `03-go-concurrency/` to learn Go concurrency patterns.

---

## 🎯 Key Takeaways

1. **Socket.io abstracts complexity** - Fallbacks, rooms, namespaces built-in
2. **Authentication is crucial** - Validate tokens on connection
3. **Rate limiting prevents abuse** - Both connection and message limits
4. **Memory management matters** - Track connections and clean up properly
5. **Testing real-time is complex** - Need specialized tools and strategies