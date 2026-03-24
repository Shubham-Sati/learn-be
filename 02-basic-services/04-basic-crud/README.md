# 🔧 Basic CRUD Operations

## 🎯 Learning Objectives
- Implement REST API patterns in Node.js and Go
- Understand HTTP methods and status codes
- Compare in-memory vs database storage patterns
- Learn request validation and error handling
- Build foundation for authentication

## 🚀 What We'll Build

CRUD endpoints for both services:

### **Chat Service (Node.js)**
```
POST   /api/rooms           - Create chat room
GET    /api/rooms           - List all rooms  
GET    /api/rooms/:id       - Get specific room
PUT    /api/rooms/:id       - Update room
DELETE /api/rooms/:id       - Delete room

POST   /api/rooms/:id/messages  - Send message
GET    /api/rooms/:id/messages  - Get messages
```

### **Analytics Service (Go)**
```
GET    /api/stats/rooms/:id     - Room statistics
GET    /api/stats/users/:id     - User statistics
POST   /api/reports/generate    - Generate report
GET    /api/reports/:id         - Get report status
```

---

## 🎓 REST API Design Principles

### **HTTP Methods Semantics**

| Method | Purpose | Idempotent | Safe | Example |
|--------|---------|------------|------|---------|
| **GET** | Retrieve | ✅ | ✅ | Get room list |
| **POST** | Create | ❌ | ❌ | Create room |
| **PUT** | Update/Replace | ✅ | ❌ | Update room |
| **PATCH** | Partial Update | ❌ | ❌ | Update room name |
| **DELETE** | Remove | ✅ | ❌ | Delete room |

### **Status Code Guidelines**
```
2xx Success:
200 OK          - Successful GET, PUT, PATCH
201 Created     - Successful POST
202 Accepted    - Async operation started
204 No Content  - Successful DELETE

4xx Client Error:
400 Bad Request   - Invalid request format
401 Unauthorized  - Missing/invalid auth
403 Forbidden     - Valid auth, no permission
404 Not Found     - Resource doesn't exist
422 Unprocessable - Valid format, invalid data
429 Too Many      - Rate limit exceeded

5xx Server Error:
500 Internal Error - Server bug
502 Bad Gateway   - Upstream error
503 Service Unavailable - Maintenance
```

### **URL Design Patterns**
```
✅ Good:
/api/v1/rooms
/api/v1/rooms/123
/api/v1/rooms/123/messages
/api/v1/users/456/stats

❌ Avoid:
/api/getRooms
/api/room?action=delete
/api/v1/room-messages
/api/V1/ROOMS
```

---

## 🟢 Node.js Chat Service Implementation

### **Data Models (In-Memory for Now)**

**src/models/Room.js**
```javascript
class Room {
  constructor(name, description, createdBy) {
    this.id = this.generateId();
    this.name = name;
    this.description = description;
    this.createdBy = createdBy;
    this.createdAt = new Date();
    this.updatedAt = new Date();
    this.memberCount = 0;
    this.isActive = true;
  }

  generateId() {
    return 'room_' + Math.random().toString(36).substr(2, 9);
  }

  toJSON() {
    return {
      id: this.id,
      name: this.name,
      description: this.description,
      createdBy: this.createdBy,
      createdAt: this.createdAt,
      updatedAt: this.updatedAt,
      memberCount: this.memberCount,
      isActive: this.isActive
    };
  }
}

module.exports = Room;
```

**src/models/Message.js**
```javascript
class Message {
  constructor(roomId, userId, content, type = 'text') {
    this.id = this.generateId();
    this.roomId = roomId;
    this.userId = userId;
    this.content = content;
    this.type = type; // text, image, file
    this.createdAt = new Date();
    this.editedAt = null;
    this.isDeleted = false;
  }

  generateId() {
    return 'msg_' + Math.random().toString(36).substr(2, 9);
  }

  toJSON() {
    return {
      id: this.id,
      roomId: this.roomId,
      userId: this.userId,
      content: this.content,
      type: this.type,
      createdAt: this.createdAt,
      editedAt: this.editedAt,
      isDeleted: this.isDeleted
    };
  }
}

module.exports = Message;
```

### **In-Memory Storage**

**src/services/RoomService.js**
```javascript
const Room = require('../models/Room');

class RoomService {
  constructor() {
    this.rooms = new Map();
  }

  create(roomData) {
    const { name, description, createdBy } = roomData;
    
    // Validate required fields
    if (!name || !createdBy) {
      throw new Error('Name and createdBy are required');
    }

    // Check for duplicate names
    const existingRoom = Array.from(this.rooms.values())
      .find(room => room.name.toLowerCase() === name.toLowerCase());
    
    if (existingRoom) {
      throw new Error('Room with this name already exists');
    }

    const room = new Room(name, description, createdBy);
    this.rooms.set(room.id, room);
    
    return room;
  }

  findAll(filters = {}) {
    let rooms = Array.from(this.rooms.values());

    // Filter by active status
    if (filters.active !== undefined) {
      rooms = rooms.filter(room => room.isActive === filters.active);
    }

    // Filter by creator
    if (filters.createdBy) {
      rooms = rooms.filter(room => room.createdBy === filters.createdBy);
    }

    // Sort by creation date (newest first)
    rooms.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt));

    // Pagination
    const page = parseInt(filters.page) || 1;
    const limit = parseInt(filters.limit) || 10;
    const offset = (page - 1) * limit;

    return {
      data: rooms.slice(offset, offset + limit),
      pagination: {
        page,
        limit,
        total: rooms.length,
        pages: Math.ceil(rooms.length / limit)
      }
    };
  }

  findById(id) {
    const room = this.rooms.get(id);
    if (!room) {
      throw new Error('Room not found');
    }
    return room;
  }

  update(id, updates) {
    const room = this.findById(id);
    
    // Validate updates
    if (updates.name && updates.name !== room.name) {
      const existingRoom = Array.from(this.rooms.values())
        .find(r => r.name.toLowerCase() === updates.name.toLowerCase() && r.id !== id);
      
      if (existingRoom) {
        throw new Error('Room with this name already exists');
      }
    }

    // Apply updates
    Object.assign(room, updates, { updatedAt: new Date() });
    return room;
  }

  delete(id) {
    const room = this.findById(id);
    this.rooms.delete(id);
    return room;
  }

  getStats() {
    const rooms = Array.from(this.rooms.values());
    return {
      total: rooms.length,
      active: rooms.filter(r => r.isActive).length,
      inactive: rooms.filter(r => !r.isActive).length
    };
  }
}

module.exports = new RoomService();
```

### **Controllers**

**src/controllers/roomController.js**
```javascript
const RoomService = require('../services/RoomService');

class RoomController {
  // POST /api/rooms
  async create(req, res, next) {
    try {
      const { name, description } = req.body;
      
      // TODO: Get user from JWT token (for now, use header)
      const createdBy = req.headers['x-user-id'] || 'anonymous';

      const room = RoomService.create({
        name,
        description,
        createdBy
      });

      res.status(201).json({
        success: true,
        data: room.toJSON()
      });
    } catch (error) {
      next(error);
    }
  }

  // GET /api/rooms
  async list(req, res, next) {
    try {
      const filters = {
        active: req.query.active,
        createdBy: req.query.createdBy,
        page: req.query.page,
        limit: req.query.limit
      };

      const result = RoomService.findAll(filters);

      res.json({
        success: true,
        ...result
      });
    } catch (error) {
      next(error);
    }
  }

  // GET /api/rooms/:id
  async getById(req, res, next) {
    try {
      const room = RoomService.findById(req.params.id);
      
      res.json({
        success: true,
        data: room.toJSON()
      });
    } catch (error) {
      next(error);
    }
  }

  // PUT /api/rooms/:id
  async update(req, res, next) {
    try {
      const { name, description, isActive } = req.body;
      
      const room = RoomService.update(req.params.id, {
        name,
        description,
        isActive
      });

      res.json({
        success: true,
        data: room.toJSON()
      });
    } catch (error) {
      next(error);
    }
  }

  // DELETE /api/rooms/:id
  async delete(req, res, next) {
    try {
      const room = RoomService.delete(req.params.id);
      
      res.status(204).send(); // No content
    } catch (error) {
      next(error);
    }
  }

  // GET /api/rooms/stats
  async getStats(req, res, next) {
    try {
      const stats = RoomService.getStats();
      
      res.json({
        success: true,
        data: stats
      });
    } catch (error) {
      next(error);
    }
  }
}

module.exports = new RoomController();
```

### **Routes**

**src/routes/roomRoutes.js**
```javascript
const express = require('express');
const roomController = require('../controllers/roomController');
const { validateRoom, validateRoomUpdate } = require('../middleware/validation');

const router = express.Router();

// Room CRUD operations
router.post('/', validateRoom, roomController.create);
router.get('/', roomController.list);
router.get('/stats', roomController.getStats);
router.get('/:id', roomController.getById);
router.put('/:id', validateRoomUpdate, roomController.update);
router.delete('/:id', roomController.delete);

module.exports = router;
```

**Update src/app.js:**
```javascript
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');
const roomRoutes = require('./routes/roomRoutes');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(helmet());
app.use(cors());
app.use(morgan('combined'));
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// Routes
app.get('/', (req, res) => {
  res.json({ 
    service: 'chat-service',
    version: '1.0.0',
    timestamp: new Date().toISOString()
  });
});

app.get('/health', (req, res) => {
  res.json({ status: 'ok', uptime: process.uptime() });
});

// API routes
app.use('/api/rooms', roomRoutes);

// Error handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  
  if (err.message === 'Room not found') {
    return res.status(404).json({ 
      success: false, 
      error: 'Room not found' 
    });
  }

  if (err.message.includes('already exists')) {
    return res.status(422).json({ 
      success: false, 
      error: err.message 
    });
  }

  res.status(500).json({ 
    success: false, 
    error: 'Something went wrong!' 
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
  console.log(`Chat service running on port ${PORT}`);
});

module.exports = app;
```

---

## 🔵 Go Analytics Service Implementation

### **Data Models**

**internal/models/stats.go**
```go
package models

import "time"

// RoomStats represents room analytics data
type RoomStats struct {
    RoomID       string    `json:"room_id"`
    Name         string    `json:"name"`
    MessageCount int64     `json:"message_count"`
    UserCount    int32     `json:"user_count"`
    CreatedAt    time.Time `json:"created_at"`
    LastActivity time.Time `json:"last_activity"`
    IsActive     bool      `json:"is_active"`
}

// UserStats represents user analytics data
type UserStats struct {
    UserID       string    `json:"user_id"`
    MessagesSent int64     `json:"messages_sent"`
    RoomsJoined  int32     `json:"rooms_joined"`
    LastActive   time.Time `json:"last_active"`
    JoinedAt     time.Time `json:"joined_at"`
}

// Report represents analytics report
type Report struct {
    ID          string                 `json:"id"`
    Type        string                 `json:"type"`
    Status      string                 `json:"status"`
    CreatedAt   time.Time             `json:"created_at"`
    CompletedAt *time.Time            `json:"completed_at,omitempty"`
    Data        map[string]interface{} `json:"data,omitempty"`
    Error       string                `json:"error,omitempty"`
}

// ReportRequest represents report generation request
type ReportRequest struct {
    Type      string            `json:"type" binding:"required"`
    StartDate string            `json:"start_date" binding:"required"`
    EndDate   string            `json:"end_date" binding:"required"`
    Filters   map[string]string `json:"filters,omitempty"`
}
```

### **Services**

**internal/services/stats_service.go**
```go
package services

import (
    "analytics-service/internal/models"
    "fmt"
    "math/rand"
    "time"
)

type StatsService struct {
    // In-memory storage for learning
    roomStats map[string]*models.RoomStats
    userStats map[string]*models.UserStats
}

func NewStatsService() *StatsService {
    service := &StatsService{
        roomStats: make(map[string]*models.RoomStats),
        userStats: make(map[string]*models.UserStats),
    }
    
    // Seed with mock data for testing
    service.seedMockData()
    return service
}

func (s *StatsService) seedMockData() {
    // Mock room stats
    rooms := []string{"general", "tech", "random", "help"}
    for _, roomName := range rooms {
        roomID := fmt.Sprintf("room_%s", roomName)
        s.roomStats[roomID] = &models.RoomStats{
            RoomID:       roomID,
            Name:         roomName,
            MessageCount: int64(rand.Intn(1000) + 50),
            UserCount:    int32(rand.Intn(50) + 5),
            CreatedAt:    time.Now().AddDate(0, 0, -rand.Intn(30)),
            LastActivity: time.Now().Add(-time.Duration(rand.Intn(3600)) * time.Second),
            IsActive:     rand.Float32() > 0.2, // 80% active
        }
    }

    // Mock user stats
    for i := 1; i <= 20; i++ {
        userID := fmt.Sprintf("user_%d", i)
        s.userStats[userID] = &models.UserStats{
            UserID:       userID,
            MessagesSent: int64(rand.Intn(500) + 10),
            RoomsJoined:  int32(rand.Intn(5) + 1),
            LastActive:   time.Now().Add(-time.Duration(rand.Intn(86400)) * time.Second),
            JoinedAt:     time.Now().AddDate(0, 0, -rand.Intn(60)),
        }
    }
}

func (s *StatsService) GetRoomStats(roomID string) (*models.RoomStats, error) {
    stats, exists := s.roomStats[roomID]
    if !exists {
        return nil, fmt.Errorf("room not found")
    }
    return stats, nil
}

func (s *StatsService) GetUserStats(userID string) (*models.UserStats, error) {
    stats, exists := s.userStats[userID]
    if !exists {
        return nil, fmt.Errorf("user not found")
    }
    return stats, nil
}

func (s *StatsService) GetAllRoomStats() []*models.RoomStats {
    stats := make([]*models.RoomStats, 0, len(s.roomStats))
    for _, stat := range s.roomStats {
        stats = append(stats, stat)
    }
    return stats
}

func (s *StatsService) GetTopActiveRooms(limit int) []*models.RoomStats {
    allStats := s.GetAllRoomStats()
    
    // Sort by message count (simple bubble sort for demo)
    for i := 0; i < len(allStats)-1; i++ {
        for j := 0; j < len(allStats)-i-1; j++ {
            if allStats[j].MessageCount < allStats[j+1].MessageCount {
                allStats[j], allStats[j+1] = allStats[j+1], allStats[j]
            }
        }
    }
    
    if limit > len(allStats) {
        limit = len(allStats)
    }
    
    return allStats[:limit]
}

// UpdateRoomStats simulates receiving real-time updates
func (s *StatsService) UpdateRoomStats(roomID string, messageCount int64, userCount int32) {
    if stats, exists := s.roomStats[roomID]; exists {
        stats.MessageCount = messageCount
        stats.UserCount = userCount
        stats.LastActivity = time.Now()
    }
}
```

### **Handlers**

**internal/handlers/stats.go**
```go
package handlers

import (
    "analytics-service/internal/services"
    "net/http"
    "strconv"

    "github.com/gin-gonic/gin"
)

type StatsHandler struct {
    statsService *services.StatsService
}

func NewStatsHandler(statsService *services.StatsService) *StatsHandler {
    return &StatsHandler{
        statsService: statsService,
    }
}

// GetRoomStats handles GET /api/stats/rooms/:id
func (h *StatsHandler) GetRoomStats(c *gin.Context) {
    roomID := c.Param("id")

    stats, err := h.statsService.GetRoomStats(roomID)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{
            "success": false,
            "error":   "Room not found",
        })
        return
    }

    c.JSON(http.StatusOK, gin.H{
        "success": true,
        "data":    stats,
    })
}

// GetUserStats handles GET /api/stats/users/:id
func (h *StatsHandler) GetUserStats(c *gin.Context) {
    userID := c.Param("id")

    stats, err := h.statsService.GetUserStats(userID)
    if err != nil {
        c.JSON(http.StatusNotFound, gin.H{
            "success": false,
            "error":   "User not found",
        })
        return
    }

    c.JSON(http.StatusOK, gin.H{
        "success": true,
        "data":    stats,
    })
}

// GetTopRooms handles GET /api/stats/rooms/top
func (h *StatsHandler) GetTopRooms(c *gin.Context) {
    limitStr := c.DefaultQuery("limit", "10")
    limit, err := strconv.Atoi(limitStr)
    if err != nil || limit <= 0 {
        limit = 10
    }

    if limit > 100 {
        limit = 100 // Max limit
    }

    stats := h.statsService.GetTopActiveRooms(limit)

    c.JSON(http.StatusOK, gin.H{
        "success": true,
        "data":    stats,
        "count":   len(stats),
    })
}

// GetOverallStats handles GET /api/stats/overview
func (h *StatsHandler) GetOverallStats(c *gin.Context) {
    allRooms := h.statsService.GetAllRoomStats()
    
    totalRooms := len(allRooms)
    activeRooms := 0
    totalMessages := int64(0)
    totalUsers := int32(0)

    for _, room := range allRooms {
        if room.IsActive {
            activeRooms++
        }
        totalMessages += room.MessageCount
        totalUsers += room.UserCount
    }

    overview := gin.H{
        "total_rooms":    totalRooms,
        "active_rooms":   activeRooms,
        "total_messages": totalMessages,
        "total_users":    totalUsers,
        "timestamp":      gin.H{"generated_at": "now"},
    }

    c.JSON(http.StatusOK, gin.H{
        "success": true,
        "data":    overview,
    })
}
```

### **Routes Setup**

**Update cmd/server/main.go:**
```go
package main

import (
    "analytics-service/internal/handlers"
    "analytics-service/internal/middleware"
    "analytics-service/internal/services"
    "log"
    "os"

    "github.com/gin-gonic/gin"
    "github.com/joho/godotenv"
)

func main() {
    // Load environment variables
    if err := godotenv.Load(); err != nil {
        log.Println("No .env file found")
    }

    // Set Gin mode
    if os.Getenv("GIN_MODE") == "production" {
        gin.SetMode(gin.ReleaseMode)
    }

    // Initialize services
    statsService := services.NewStatsService()

    // Initialize handlers
    statsHandler := handlers.NewStatsHandler(statsService)
    healthHandler := handlers.NewHealthHandler()

    // Create Gin router
    router := gin.New()

    // Global middleware
    router.Use(gin.Logger())
    router.Use(gin.Recovery())
    router.Use(middleware.CORS())

    // Health check
    router.GET("/health", healthHandler.HealthCheck)

    // API v1 routes
    v1 := router.Group("/api/v1")
    {
        stats := v1.Group("/stats")
        {
            stats.GET("/overview", statsHandler.GetOverallStats)
            stats.GET("/rooms/top", statsHandler.GetTopRooms)
            stats.GET("/rooms/:id", statsHandler.GetRoomStats)
            stats.GET("/users/:id", statsHandler.GetUserStats)
        }
    }

    // Get port
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    log.Printf("Analytics service starting on port %s", port)
    if err := router.Run(":" + port); err != nil {
        log.Fatal("Failed to start server:", err)
    }
}
```

---

## 🧪 Testing Your APIs

### **Node.js Chat Service Tests**

**Test Room Creation:**
```bash
curl -X POST http://localhost:3000/api/rooms \
  -H "Content-Type: application/json" \
  -H "x-user-id: user123" \
  -d '{"name": "General Chat", "description": "Main discussion room"}'
```

**Test Room Listing:**
```bash
curl http://localhost:3000/api/rooms
curl "http://localhost:3000/api/rooms?page=1&limit=5"
```

### **Go Analytics Service Tests**

**Test Room Stats:**
```bash
curl http://localhost:8080/api/v1/stats/rooms/room_general
```

**Test Overview:**
```bash
curl http://localhost:8080/api/v1/stats/overview
```

**Test Top Rooms:**
```bash
curl "http://localhost:8080/api/v1/stats/rooms/top?limit=5"
```

---

## 📊 Performance Considerations

### **Node.js Optimization**
```javascript
// Use async/await consistently
async function findAllRooms(filters) {
  // Simulate database query
  return new Promise(resolve => {
    setTimeout(() => resolve(rooms), 10);
  });
}

// Memory usage monitoring
setInterval(() => {
  const used = process.memoryUsage();
  console.log(`Memory: ${Math.round(used.heapUsed / 1024 / 1024)} MB`);
}, 30000);
```

### **Go Optimization**
```go
// Use pointers for large structs
func (s *StatsService) GetRoomStats(roomID string) (*models.RoomStats, error) {
    // Returns pointer, not copy
    return s.roomStats[roomID], nil
}

// Memory profiling
import _ "net/http/pprof"
go func() {
    log.Println(http.ListenAndServe("localhost:6060", nil))
}()
```

---

## ✅ Implementation Checklist

- [ ] Node.js room CRUD endpoints working
- [ ] Go analytics endpoints working  
- [ ] Error handling implemented
- [ ] Input validation working
- [ ] In-memory storage functioning
- [ ] API documentation tested
- [ ] Both services running simultaneously

---

## 🚀 Next Steps

Navigate to `05-middleware/` to add authentication, CORS, and rate limiting.

---

## 🎯 Key Takeaways

1. **REST principles** provide predictable API structure
2. **In-memory storage** is perfect for prototyping
3. **Error handling** should be consistent across services
4. **Input validation** prevents data corruption
5. **Performance monitoring** should start early