# Simple APIs with File-based Storage

## Overview
This phase implements basic REST APIs using file-based storage (JSON files). This approach helps you understand API design principles without the complexity of database integration. You'll build the foundation that will later be enhanced with authentication, caching, and real-time features.

## Learning Objectives
- Design RESTful API endpoints
- Implement CRUD operations with file storage
- Handle request validation and error responses
- Structure code with controllers and services
- Set up proper HTTP status codes and responses

## Prerequisites
- Completed phases 01-03
- Basic understanding of REST principles
- Node.js and Go development environments set up

## Progressive Implementation Philosophy

We'll build the same APIs multiple times with increasing sophistication:
1. **Phase 4**: File-based storage (current)
2. **Phase 5**: Database integration 
3. **Phase 6**: Add authentication
4. **Phase 8**: Add caching
5. **Phase 9**: Add real-time updates

## Phase Steps

### Step 1: Node.js Service with File Storage
**Duration**: 1-2 hours

#### What You'll Learn
- File-based data persistence
- JSON data manipulation
- Error handling patterns
- Response standardization

#### Implementation

**Navigate to chat service repository:**
```bash
cd chat-service
```

**Create data directory structure:**
```bash
mkdir -p data
mkdir -p src/{controllers,services,middleware,routes}
```

**Initialize file storage (`src/services/fileStorage.js`):**
```javascript
const fs = require('fs').promises;
const path = require('path');

class FileStorage {
  constructor() {
    this.dataDir = path.join(__dirname, '../../data');
    this.files = {
      users: path.join(this.dataDir, 'users.json'),
      rooms: path.join(this.dataDir, 'rooms.json'),
      messages: path.join(this.dataDir, 'messages.json')
    };
    
    this.init();
  }

  async init() {
    // Create data directory if it doesn't exist
    try {
      await fs.access(this.dataDir);
    } catch {
      await fs.mkdir(this.dataDir, { recursive: true });
    }

    // Initialize data files with empty arrays if they don't exist
    for (const [key, filePath] of Object.entries(this.files)) {
      try {
        await fs.access(filePath);
      } catch {
        await this.writeFile(filePath, []);
        console.log(`📁 Created ${key}.json`);
      }
    }

    console.log('✅ File storage initialized');
  }

  async readFile(filePath) {
    try {
      const data = await fs.readFile(filePath, 'utf8');
      return JSON.parse(data);
    } catch (error) {
      console.error(`Error reading ${filePath}:`, error);
      return [];
    }
  }

  async writeFile(filePath, data) {
    try {
      await fs.writeFile(filePath, JSON.stringify(data, null, 2), 'utf8');
    } catch (error) {
      console.error(`Error writing ${filePath}:`, error);
      throw error;
    }
  }

  async getAll(type) {
    return await this.readFile(this.files[type]);
  }

  async save(type, data) {
    await this.writeFile(this.files[type], data);
  }

  generateId() {
    return Date.now().toString() + Math.random().toString(36).substr(2, 9);
  }
}

module.exports = new FileStorage();
```

**Create users service (`src/services/userService.js`):**
```javascript
const fileStorage = require('./fileStorage');

class UserService {
  async getAllUsers() {
    const users = await fileStorage.getAll('users');
    // Return users without password hashes for security
    return users.map(user => ({
      id: user.id,
      email: user.email,
      username: user.username,
      displayName: user.displayName,
      isActive: user.isActive,
      createdAt: user.createdAt
    }));
  }

  async getUserById(id) {
    const users = await fileStorage.getAll('users');
    const user = users.find(u => u.id === id);
    
    if (!user) {
      throw new Error('User not found');
    }

    return {
      id: user.id,
      email: user.email,
      username: user.username,
      displayName: user.displayName,
      isActive: user.isActive,
      createdAt: user.createdAt
    };
  }

  async createUser(userData) {
    const users = await fileStorage.getAll('users');
    
    // Check if user already exists
    const existingUser = users.find(u => 
      u.email === userData.email || u.username === userData.username
    );
    
    if (existingUser) {
      throw new Error('User with this email or username already exists');
    }

    const newUser = {
      id: fileStorage.generateId(),
      email: userData.email,
      username: userData.username,
      displayName: userData.displayName,
      passwordHash: 'placeholder-hash', // Will be properly hashed in auth phase
      isActive: true,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    };

    users.push(newUser);
    await fileStorage.save('users', users);

    // Return user without password hash
    const { passwordHash, ...userResponse } = newUser;
    return userResponse;
  }

  async updateUser(id, updates) {
    const users = await fileStorage.getAll('users');
    const userIndex = users.findIndex(u => u.id === id);
    
    if (userIndex === -1) {
      throw new Error('User not found');
    }

    // Don't allow updating id, email, or createdAt
    const allowedUpdates = ['username', 'displayName', 'isActive'];
    const sanitizedUpdates = {};
    
    for (const key of allowedUpdates) {
      if (updates[key] !== undefined) {
        sanitizedUpdates[key] = updates[key];
      }
    }

    users[userIndex] = {
      ...users[userIndex],
      ...sanitizedUpdates,
      updatedAt: new Date().toISOString()
    };

    await fileStorage.save('users', users);

    const { passwordHash, ...userResponse } = users[userIndex];
    return userResponse;
  }

  async deleteUser(id) {
    const users = await fileStorage.getAll('users');
    const userIndex = users.findIndex(u => u.id === id);
    
    if (userIndex === -1) {
      throw new Error('User not found');
    }

    users.splice(userIndex, 1);
    await fileStorage.save('users', users);
    
    return { message: 'User deleted successfully' };
  }

  async searchUsers(query) {
    const users = await fileStorage.getAll('users');
    const searchTerm = query.toLowerCase();
    
    const filteredUsers = users.filter(user => 
      user.username.toLowerCase().includes(searchTerm) ||
      user.displayName.toLowerCase().includes(searchTerm) ||
      user.email.toLowerCase().includes(searchTerm)
    );

    return filteredUsers.map(user => ({
      id: user.id,
      email: user.email,
      username: user.username,
      displayName: user.displayName,
      isActive: user.isActive,
      createdAt: user.createdAt
    }));
  }
}

module.exports = new UserService();
```

**Create rooms service (`src/services/roomService.js`):**
```javascript
const fileStorage = require('./fileStorage');

class RoomService {
  async getAllRooms() {
    const rooms = await fileStorage.getAll('rooms');
    
    // Add participant count and recent activity
    const enrichedRooms = await Promise.all(rooms.map(async (room) => {
      const participantCount = await this.getRoomParticipantCount(room.id);
      const lastActivity = await this.getLastActivity(room.id);
      
      return {
        ...room,
        participantCount,
        lastActivity
      };
    }));

    return enrichedRooms.filter(room => room.isActive);
  }

  async getRoomById(id) {
    const rooms = await fileStorage.getAll('rooms');
    const room = rooms.find(r => r.id === id);
    
    if (!room) {
      throw new Error('Room not found');
    }

    const participantCount = await this.getRoomParticipantCount(id);
    const lastActivity = await this.getLastActivity(id);

    return {
      ...room,
      participantCount,
      lastActivity
    };
  }

  async createRoom(roomData) {
    const rooms = await fileStorage.getAll('rooms');
    
    // Check if room with same name exists
    const existingRoom = rooms.find(r => 
      r.name.toLowerCase() === roomData.name.toLowerCase() && r.isActive
    );
    
    if (existingRoom) {
      throw new Error('Room with this name already exists');
    }

    const newRoom = {
      id: fileStorage.generateId(),
      name: roomData.name,
      description: roomData.description || '',
      isPrivate: roomData.isPrivate || false,
      maxParticipants: roomData.maxParticipants || 50,
      createdBy: roomData.createdBy || 'system',
      isActive: true,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    };

    rooms.push(newRoom);
    await fileStorage.save('rooms', rooms);

    return newRoom;
  }

  async updateRoom(id, updates) {
    const rooms = await fileStorage.getAll('rooms');
    const roomIndex = rooms.findIndex(r => r.id === id);
    
    if (roomIndex === -1) {
      throw new Error('Room not found');
    }

    // Don't allow updating id, createdBy, or createdAt
    const allowedUpdates = ['name', 'description', 'isPrivate', 'maxParticipants', 'isActive'];
    const sanitizedUpdates = {};
    
    for (const key of allowedUpdates) {
      if (updates[key] !== undefined) {
        sanitizedUpdates[key] = updates[key];
      }
    }

    rooms[roomIndex] = {
      ...rooms[roomIndex],
      ...sanitizedUpdates,
      updatedAt: new Date().toISOString()
    };

    await fileStorage.save('rooms', rooms);

    return rooms[roomIndex];
  }

  async deleteRoom(id) {
    const rooms = await fileStorage.getAll('rooms');
    const roomIndex = rooms.findIndex(r => r.id === id);
    
    if (roomIndex === -1) {
      throw new Error('Room not found');
    }

    // Soft delete - mark as inactive
    rooms[roomIndex].isActive = false;
    rooms[roomIndex].updatedAt = new Date().toISOString();
    
    await fileStorage.save('rooms', rooms);
    
    return { message: 'Room deleted successfully' };
  }

  async getRoomParticipantCount(roomId) {
    // For now, return a mock count
    // In database phase, this will query room_participants table
    return Math.floor(Math.random() * 20) + 1;
  }

  async getLastActivity(roomId) {
    const messages = await fileStorage.getAll('messages');
    const roomMessages = messages.filter(m => m.roomId === roomId);
    
    if (roomMessages.length === 0) {
      return null;
    }

    // Sort by creation date and get the latest
    roomMessages.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
    return roomMessages[0].createdAt;
  }

  async searchRooms(query) {
    const rooms = await fileStorage.getAll('rooms');
    const searchTerm = query.toLowerCase();
    
    const filteredRooms = rooms.filter(room => 
      room.isActive && (
        room.name.toLowerCase().includes(searchTerm) ||
        room.description.toLowerCase().includes(searchTerm)
      )
    );

    return filteredRooms;
  }
}

module.exports = new RoomService();
```

**Create messages service (`src/services/messageService.js`):**
```javascript
const fileStorage = require('./fileStorage');

class MessageService {
  async getMessagesByRoom(roomId, page = 1, limit = 50) {
    const messages = await fileStorage.getAll('messages');
    const roomMessages = messages.filter(m => m.roomId === roomId);
    
    // Sort by creation date (newest first)
    roomMessages.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));
    
    // Pagination
    const startIndex = (page - 1) * limit;
    const endIndex = startIndex + limit;
    const paginatedMessages = roomMessages.slice(startIndex, endIndex);
    
    return {
      messages: paginatedMessages,
      pagination: {
        page,
        limit,
        total: roomMessages.length,
        totalPages: Math.ceil(roomMessages.length / limit),
        hasNext: endIndex < roomMessages.length,
        hasPrev: page > 1
      }
    };
  }

  async getMessageById(id) {
    const messages = await fileStorage.getAll('messages');
    const message = messages.find(m => m.id === id);
    
    if (!message) {
      throw new Error('Message not found');
    }

    return message;
  }

  async createMessage(messageData) {
    const messages = await fileStorage.getAll('messages');
    
    const newMessage = {
      id: fileStorage.generateId(),
      roomId: messageData.roomId,
      userId: messageData.userId || 'anonymous',
      content: messageData.content,
      messageType: messageData.messageType || 'text',
      replyToId: messageData.replyToId || null,
      createdAt: new Date().toISOString()
    };

    messages.push(newMessage);
    await fileStorage.save('messages', messages);

    return newMessage;
  }

  async updateMessage(id, updates) {
    const messages = await fileStorage.getAll('messages');
    const messageIndex = messages.findIndex(m => m.id === id);
    
    if (messageIndex === -1) {
      throw new Error('Message not found');
    }

    // Only allow updating content
    const allowedUpdates = ['content'];
    const sanitizedUpdates = {};
    
    for (const key of allowedUpdates) {
      if (updates[key] !== undefined) {
        sanitizedUpdates[key] = updates[key];
      }
    }

    messages[messageIndex] = {
      ...messages[messageIndex],
      ...sanitizedUpdates,
      editedAt: new Date().toISOString()
    };

    await fileStorage.save('messages', messages);

    return messages[messageIndex];
  }

  async deleteMessage(id) {
    const messages = await fileStorage.getAll('messages');
    const messageIndex = messages.findIndex(m => m.id === id);
    
    if (messageIndex === -1) {
      throw new Error('Message not found');
    }

    messages.splice(messageIndex, 1);
    await fileStorage.save('messages', messages);
    
    return { message: 'Message deleted successfully' };
  }

  async searchMessages(query, roomId = null) {
    const messages = await fileStorage.getAll('messages');
    const searchTerm = query.toLowerCase();
    
    let filteredMessages = messages.filter(message => 
      message.content.toLowerCase().includes(searchTerm)
    );

    if (roomId) {
      filteredMessages = filteredMessages.filter(m => m.roomId === roomId);
    }

    // Sort by relevance (exact matches first, then partial matches)
    filteredMessages.sort((a, b) => {
      const aExact = a.content.toLowerCase().includes(query.toLowerCase());
      const bExact = b.content.toLowerCase().includes(query.toLowerCase());
      
      if (aExact && !bExact) return -1;
      if (!aExact && bExact) return 1;
      
      return new Date(b.createdAt) - new Date(a.createdAt);
    });

    return filteredMessages;
  }
}

module.exports = new MessageService();
```

### Step 2: Controllers Layer
**Duration**: 1 hour

#### Implementation

**Create base controller (`src/controllers/baseController.js`):**
```javascript
class BaseController {
  // Standardized success response
  success(res, data, message = 'Success', statusCode = 200) {
    return res.status(statusCode).json({
      success: true,
      message,
      data
    });
  }

  // Standardized error response
  error(res, message = 'Internal server error', statusCode = 500, details = null) {
    const response = {
      success: false,
      error: message
    };

    if (details && process.env.NODE_ENV === 'development') {
      response.details = details;
    }

    return res.status(statusCode).json(response);
  }

  // Handle async errors
  asyncHandler(fn) {
    return (req, res, next) => {
      Promise.resolve(fn(req, res, next)).catch(next);
    };
  }

  // Extract pagination parameters
  getPaginationParams(req) {
    const page = parseInt(req.query.page) || 1;
    const limit = parseInt(req.query.limit) || 50;
    
    return { page, limit };
  }

  // Validate required fields
  validateRequired(body, requiredFields) {
    const missing = requiredFields.filter(field => !body[field]);
    
    if (missing.length > 0) {
      throw new Error(`Missing required fields: ${missing.join(', ')}`);
    }
  }
}

module.exports = BaseController;
```

**Create rooms controller (`src/controllers/roomController.js`):**
```javascript
const BaseController = require('./baseController');
const roomService = require('../services/roomService');

class RoomController extends BaseController {
  // GET /api/rooms
  list = this.asyncHandler(async (req, res) => {
    const { search } = req.query;
    
    let rooms;
    if (search) {
      rooms = await roomService.searchRooms(search);
    } else {
      rooms = await roomService.getAllRooms();
    }

    this.success(res, rooms, 'Rooms retrieved successfully');
  });

  // GET /api/rooms/:id
  getById = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    
    try {
      const room = await roomService.getRoomById(id);
      this.success(res, room, 'Room retrieved successfully');
    } catch (error) {
      if (error.message === 'Room not found') {
        return this.error(res, 'Room not found', 404);
      }
      throw error;
    }
  });

  // POST /api/rooms
  create = this.asyncHandler(async (req, res) => {
    this.validateRequired(req.body, ['name']);
    
    try {
      const room = await roomService.createRoom(req.body);
      this.success(res, room, 'Room created successfully', 201);
    } catch (error) {
      if (error.message.includes('already exists')) {
        return this.error(res, error.message, 422);
      }
      throw error;
    }
  });

  // PUT /api/rooms/:id
  update = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    
    try {
      const room = await roomService.updateRoom(id, req.body);
      this.success(res, room, 'Room updated successfully');
    } catch (error) {
      if (error.message === 'Room not found') {
        return this.error(res, 'Room not found', 404);
      }
      throw error;
    }
  });

  // DELETE /api/rooms/:id
  delete = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    
    try {
      const result = await roomService.deleteRoom(id);
      this.success(res, null, result.message);
    } catch (error) {
      if (error.message === 'Room not found') {
        return this.error(res, 'Room not found', 404);
      }
      throw error;
    }
  });

  // GET /api/rooms/stats
  getStats = this.asyncHandler(async (req, res) => {
    const rooms = await roomService.getAllRooms();
    
    const stats = {
      totalRooms: rooms.length,
      totalParticipants: rooms.reduce((sum, room) => sum + room.participantCount, 0),
      averageParticipants: rooms.length > 0 
        ? Math.round(rooms.reduce((sum, room) => sum + room.participantCount, 0) / rooms.length)
        : 0,
      mostPopularRoom: rooms.length > 0
        ? rooms.reduce((max, room) => room.participantCount > max.participantCount ? room : max)
        : null
    };

    this.success(res, stats, 'Room statistics retrieved successfully');
  });
}

module.exports = new RoomController();
```

**Create messages controller (`src/controllers/messageController.js`):**
```javascript
const BaseController = require('./baseController');
const messageService = require('../services/messageService');

class MessageController extends BaseController {
  // GET /api/rooms/:roomId/messages
  listByRoom = this.asyncHandler(async (req, res) => {
    const { roomId } = req.params;
    const { page, limit } = this.getPaginationParams(req);
    
    const result = await messageService.getMessagesByRoom(roomId, page, limit);
    
    this.success(res, result, 'Messages retrieved successfully');
  });

  // GET /api/messages/:id
  getById = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    
    try {
      const message = await messageService.getMessageById(id);
      this.success(res, message, 'Message retrieved successfully');
    } catch (error) {
      if (error.message === 'Message not found') {
        return this.error(res, 'Message not found', 404);
      }
      throw error;
    }
  });

  // POST /api/rooms/:roomId/messages
  create = this.asyncHandler(async (req, res) => {
    const { roomId } = req.params;
    this.validateRequired(req.body, ['content']);
    
    const messageData = {
      ...req.body,
      roomId
    };
    
    const message = await messageService.createMessage(messageData);
    this.success(res, message, 'Message sent successfully', 201);
  });

  // PUT /api/messages/:id
  update = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    this.validateRequired(req.body, ['content']);
    
    try {
      const message = await messageService.updateMessage(id, req.body);
      this.success(res, message, 'Message updated successfully');
    } catch (error) {
      if (error.message === 'Message not found') {
        return this.error(res, 'Message not found', 404);
      }
      throw error;
    }
  });

  // DELETE /api/messages/:id
  delete = this.asyncHandler(async (req, res) => {
    const { id } = req.params;
    
    try {
      const result = await messageService.deleteMessage(id);
      this.success(res, null, result.message);
    } catch (error) {
      if (error.message === 'Message not found') {
        return this.error(res, 'Message not found', 404);
      }
      throw error;
    }
  });

  // GET /api/messages/search
  search = this.asyncHandler(async (req, res) => {
    const { q: query, roomId } = req.query;
    
    if (!query) {
      return this.error(res, 'Search query is required', 400);
    }
    
    const messages = await messageService.searchMessages(query, roomId);
    this.success(res, messages, 'Search results retrieved successfully');
  });
}

module.exports = new MessageController();
```

### Step 3: Routes Setup
**Duration**: 30 minutes

#### Implementation

**Create room routes (`src/routes/roomRoutes.js`):**
```javascript
const express = require('express');
const roomController = require('../controllers/roomController');

const router = express.Router();

// Room CRUD operations
router.get('/', roomController.list);
router.get('/stats', roomController.getStats);
router.get('/:id', roomController.getById);
router.post('/', roomController.create);
router.put('/:id', roomController.update);
router.delete('/:id', roomController.delete);

module.exports = router;
```

**Create message routes (`src/routes/messageRoutes.js`):**
```javascript
const express = require('express');
const messageController = require('../controllers/messageController');

const router = express.Router();

// Message operations
router.get('/search', messageController.search);
router.get('/:id', messageController.getById);
router.put('/:id', messageController.update);
router.delete('/:id', messageController.delete);

module.exports = router;
```

**Create room message routes (`src/routes/roomMessageRoutes.js`):**
```javascript
const express = require('express');
const messageController = require('../controllers/messageController');

const router = express.Router({ mergeParams: true });

// Routes for /api/rooms/:roomId/messages
router.get('/', messageController.listByRoom);
router.post('/', messageController.create);

module.exports = router;
```

### Step 4: Main Application Setup
**Duration**: 30 minutes

#### Implementation

**Create main app (`src/app.js`):**
```javascript
const express = require('express');
const cors = require('cors');
const morgan = require('morgan');
const helmet = require('helmet');

const roomRoutes = require('./routes/roomRoutes');
const messageRoutes = require('./routes/messageRoutes');
const roomMessageRoutes = require('./routes/roomMessageRoutes');

require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(helmet());
app.use(cors());
app.use(morgan('combined'));
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Health check
app.get('/health', (req, res) => {
  res.json({ 
    status: 'ok', 
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    version: process.env.npm_package_version || '1.0.0'
  });
});

// API routes
app.use('/api/rooms', roomRoutes);
app.use('/api/messages', messageRoutes);
app.use('/api/rooms/:roomId/messages', roomMessageRoutes);

// Error handling middleware
app.use((err, req, res, next) => {
  console.error('Error:', err);
  
  // Validation errors
  if (err.message.includes('Missing required fields')) {
    return res.status(400).json({
      success: false,
      error: err.message
    });
  }
  
  // Generic server error
  res.status(500).json({
    success: false,
    error: 'Internal server error',
    ...(process.env.NODE_ENV === 'development' && { details: err.message })
  });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({
    success: false,
    error: 'Route not found'
  });
});

app.listen(PORT, () => {
  console.log(`🚀 Chat service running on port ${PORT}`);
  console.log(`📁 Using file-based storage`);
  console.log(`🔗 Health check: http://localhost:${PORT}/health`);
});

module.exports = app;
```

**Create package.json for chat service:**
```json
{
  "name": "chat-service",
  "version": "1.0.0",
  "description": "Chat service with file-based storage",
  "main": "src/app.js",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "echo \"No tests yet\" && exit 0"
  },
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "helmet": "^7.0.0",
    "morgan": "^1.10.0",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### Step 5: Go Analytics Service (Basic)
**Duration**: 1-2 hours

#### Implementation

**Navigate to analytics service repository:**
```bash
cd analytics-service  # or cd ../analytics-service if coming from chat-service
```

**Create basic Go service structure:**
```bash
mkdir -p {cmd,internal/{handlers,services,models},data}
go mod init analytics-service
```

**Create file storage for Go (`internal/services/fileStorage.go`):**
```go
package services

import (
    "encoding/json"
    "fmt"
    "io/ioutil"
    "math/rand"
    "os"
    "path/filepath"
    "strconv"
    "time"
)

type FileStorage struct {
    DataDir string
}

func NewFileStorage() *FileStorage {
    dataDir := "data"
    
    // Create data directory if it doesn't exist
    if err := os.MkdirAll(dataDir, 0755); err != nil {
        fmt.Printf("Error creating data directory: %v\n", err)
    }
    
    return &FileStorage{
        DataDir: dataDir,
    }
}

func (fs *FileStorage) ReadFile(filename string, dest interface{}) error {
    filePath := filepath.Join(fs.DataDir, filename)
    
    // If file doesn't exist, initialize with empty slice
    if _, err := os.Stat(filePath); os.IsNotExist(err) {
        return fs.WriteFile(filename, []interface{}{})
    }
    
    data, err := ioutil.ReadFile(filePath)
    if err != nil {
        return fmt.Errorf("error reading file %s: %v", filename, err)
    }
    
    return json.Unmarshal(data, dest)
}

func (fs *FileStorage) WriteFile(filename string, data interface{}) error {
    filePath := filepath.Join(fs.DataDir, filename)
    
    jsonData, err := json.MarshalIndent(data, "", "  ")
    if err != nil {
        return fmt.Errorf("error marshaling data: %v", err)
    }
    
    return ioutil.WriteFile(filePath, jsonData, 0644)
}

func (fs *FileStorage) GenerateID() string {
    return strconv.FormatInt(time.Now().UnixNano(), 10) + strconv.Itoa(rand.Intn(1000))
}
```

**Create analytics models (`internal/models/analytics.go`):**
```go
package models

import "time"

type UserActivity struct {
    ID        string    `json:"id"`
    UserID    string    `json:"userId"`
    Action    string    `json:"action"` // login, logout, message_sent, room_joined
    RoomID    string    `json:"roomId,omitempty"`
    Details   map[string]interface{} `json:"details,omitempty"`
    Timestamp time.Time `json:"timestamp"`
}

type RoomStats struct {
    ID              string    `json:"id"`
    RoomID          string    `json:"roomId"`
    RoomName        string    `json:"roomName"`
    MessageCount    int       `json:"messageCount"`
    ParticipantCount int      `json:"participantCount"`
    LastActivity    time.Time `json:"lastActivity"`
    CreatedAt       time.Time `json:"createdAt"`
}

type UserStats struct {
    ID           string    `json:"id"`
    UserID       string    `json:"userId"`
    Username     string    `json:"username"`
    MessageCount int       `json:"messageCount"`
    RoomsJoined  int       `json:"roomsJoined"`
    LastSeen     time.Time `json:"lastSeen"`
    CreatedAt    time.Time `json:"createdAt"`
}

type OverallStats struct {
    TotalUsers     int       `json:"totalUsers"`
    TotalRooms     int       `json:"totalRooms"`
    TotalMessages  int       `json:"totalMessages"`
    ActiveUsers    int       `json:"activeUsers"`
    LastUpdated    time.Time `json:"lastUpdated"`
}
```

**Create analytics service (`internal/services/analyticsService.go`):**
```go
package services

import (
    "analytics-service/internal/models"
    "fmt"
    "time"
)

type AnalyticsService struct {
    storage *FileStorage
}

func NewAnalyticsService() *AnalyticsService {
    return &AnalyticsService{
        storage: NewFileStorage(),
    }
}

func (as *AnalyticsService) TrackUserActivity(activity models.UserActivity) error {
    activity.ID = as.storage.GenerateID()
    activity.Timestamp = time.Now()
    
    var activities []models.UserActivity
    err := as.storage.ReadFile("user_activities.json", &activities)
    if err != nil {
        activities = []models.UserActivity{}
    }
    
    activities = append(activities, activity)
    
    return as.storage.WriteFile("user_activities.json", activities)
}

func (as *AnalyticsService) GetOverallStats() (*models.OverallStats, error) {
    // This is a simplified version - in the database phase, this will use real queries
    stats := &models.OverallStats{
        TotalUsers:    150,  // Mock data
        TotalRooms:    25,
        TotalMessages: 1250,
        ActiveUsers:   45,
        LastUpdated:   time.Now(),
    }
    
    return stats, nil
}

func (as *AnalyticsService) GetRoomStats(roomID string) (*models.RoomStats, error) {
    // Mock room statistics
    stats := &models.RoomStats{
        ID:               as.storage.GenerateID(),
        RoomID:           roomID,
        RoomName:         "Sample Room",
        MessageCount:     125,
        ParticipantCount: 15,
        LastActivity:     time.Now().Add(-10 * time.Minute),
        CreatedAt:        time.Now(),
    }
    
    return stats, nil
}

func (as *AnalyticsService) GetUserStats(userID string) (*models.UserStats, error) {
    // Mock user statistics  
    stats := &models.UserStats{
        ID:           as.storage.GenerateID(),
        UserID:       userID,
        Username:     "sample_user",
        MessageCount: 45,
        RoomsJoined:  8,
        LastSeen:     time.Now().Add(-5 * time.Minute),
        CreatedAt:    time.Now(),
    }
    
    return stats, nil
}

func (as *AnalyticsService) GetTopRooms(limit int) ([]models.RoomStats, error) {
    // Mock top rooms data
    rooms := []models.RoomStats{
        {
            ID:               "1",
            RoomID:           "room1",
            RoomName:         "General",
            MessageCount:     450,
            ParticipantCount: 25,
            LastActivity:     time.Now().Add(-2 * time.Minute),
            CreatedAt:        time.Now().Add(-24 * time.Hour),
        },
        {
            ID:               "2",
            RoomID:           "room2", 
            RoomName:         "Tech Talk",
            MessageCount:     320,
            ParticipantCount: 18,
            LastActivity:     time.Now().Add(-15 * time.Minute),
            CreatedAt:        time.Now().Add(-12 * time.Hour),
        },
    }
    
    if limit > 0 && limit < len(rooms) {
        rooms = rooms[:limit]
    }
    
    return rooms, nil
}

func (as *AnalyticsService) GenerateReport() (map[string]interface{}, error) {
    overallStats, err := as.GetOverallStats()
    if err != nil {
        return nil, fmt.Errorf("error getting overall stats: %v", err)
    }
    
    topRooms, err := as.GetTopRooms(5)
    if err != nil {
        return nil, fmt.Errorf("error getting top rooms: %v", err)
    }
    
    report := map[string]interface{}{
        "overall":   overallStats,
        "topRooms":  topRooms,
        "generated": time.Now(),
    }
    
    return report, nil
}
```

## Testing Your Implementation

### 1. Start Chat Service
```bash
cd chat-service
npm install
npm run dev
```

### 2. Test Room APIs

**Create a room:**
```bash
curl -X POST http://localhost:3000/api/rooms \
  -H "Content-Type: application/json" \
  -d '{
    "name": "General Chat",
    "description": "A place for general discussion",
    "isPrivate": false,
    "maxParticipants": 50
  }'
```

**Get all rooms:**
```bash
curl http://localhost:3000/api/rooms
```

**Get room statistics:**
```bash
curl http://localhost:3000/api/rooms/stats
```

### 3. Test Message APIs

**Send a message:**
```bash
curl -X POST http://localhost:3000/api/rooms/ROOM_ID/messages \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Hello, world!",
    "userId": "user123"
  }'
```

**Get messages:**
```bash
curl "http://localhost:3000/api/rooms/ROOM_ID/messages?page=1&limit=10"
```

## Key Learning Points

### **Progressive Enhancement Pattern**
This implementation demonstrates the foundation that will be enhanced in later phases:
- **Phase 5**: Replace file storage with PostgreSQL
- **Phase 6**: Add authentication to protect routes
- **Phase 8**: Add Redis caching for performance
- **Phase 9**: Add real-time WebSocket updates

### **File-based Storage Benefits**
- **Simple to understand** - No database complexity
- **Easy to debug** - View JSON files directly
- **No external dependencies** - Just filesystem
- **Version controllable** - Can commit data for testing

### **API Design Principles**
- **RESTful conventions** - Standard HTTP methods and status codes
- **Consistent response format** - All responses follow same structure
- **Proper error handling** - Meaningful error messages
- **Pagination support** - For handling large datasets

## Next Steps

After completing this phase, you'll have:

✅ Working REST APIs with file-based storage  
✅ Proper error handling and validation  
✅ Pagination and search functionality  
✅ Standardized response formats  
✅ Clean separation of concerns (controllers/services)  

**Continue to**: [05-database-integration](../05-database-integration/) - Migrate from files to PostgreSQL

## Common Issues & Solutions

**Issue**: File permissions errors
**Solution**: Check that the data directory is writable

**Issue**: JSON parsing errors  
**Solution**: Ensure JSON files are valid or delete them to reset

**Issue**: Port conflicts
**Solution**: Change PORT in .env file or kill existing processes

**Issue**: CORS errors from frontend
**Solution**: Verify CORS middleware is properly configured