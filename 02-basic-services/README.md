# Basic HTTP Services Setup

## Overview
This phase focuses on setting up basic HTTP servers in Node.js and Go without any complex features. You'll create simple REST endpoints and understand the fundamental differences between the two languages for web development.

## Learning Objectives
- Set up basic HTTP servers in Node.js and Go
- Understand project structure patterns
- Implement simple CRUD operations with in-memory data
- Learn basic middleware concepts
- Compare language-specific patterns

## Prerequisites
- Node.js installed (v18+)
- Go installed (v1.21+)
- Basic understanding of HTTP and REST

## Phase Steps

### Step 1: Repository Setup
**Duration**: 45 minutes

#### What You'll Learn
- Separate repository organization patterns
- Language-specific project structures
- Independent service development

#### Implementation

**Create separate repositories:**

**1. Chat Service Repository (`chat-service`):**
```bash
# Create and initialize chat service repository
mkdir chat-service && cd chat-service
git init
echo "# Chat Service" > README.md

# Create directory structure
mkdir -p src/{routes,controllers,services,middleware,models}
mkdir -p tests docs

# Create initial files
touch src/server.js
touch .env.example
touch .gitignore
```

**2. Analytics Service Repository (`analytics-service`):**
```bash
# Create and initialize analytics service repository  
cd ..
mkdir analytics-service && cd analytics-service
git init
echo "# Analytics Service" > README.md

# Create directory structure
mkdir -p cmd/server
mkdir -p internal/{handlers,services,models,middleware}
mkdir -p tests docs

# Create initial files
touch cmd/server/main.go
touch .env.example
touch .gitignore
```

**3. Database Migration Repository (`db-migration`):**
```bash
# Create and initialize database repository
cd ..
mkdir db-migration && cd db-migration
git init
echo "# Database Migrations" > README.md

# Create directory structure
mkdir -p migrations seeds scripts docs

# Create initial files
touch scripts/migrate.sh
touch scripts/rollback.sh
touch .gitignore
```

**Individual Repository Structures:**

**Chat Service Repository:**
```
chat-service/                  # Node.js Chat Service
├── src/
│   ├── controllers/          # Request handlers
│   ├── services/             # Business logic  
│   ├── routes/              # Route definitions
│   ├── middleware/          # Custom middleware
│   └── models/              # Data models
├── tests/
├── docs/                    # Service documentation
├── package.json
├── Dockerfile
├── .env.example
├── .gitignore
└── README.md
```

**Analytics Service Repository:**
```
analytics-service/             # Go Analytics Service
├── cmd/
│   └── server/              # Application entry point
├── internal/
│   ├── handlers/            # HTTP handlers
│   ├── services/            # Business logic
│   ├── models/              # Data structures
│   └── middleware/          # Go middleware
├── tests/
├── docs/                    # Service documentation
├── go.mod
├── Dockerfile
├── .env.example
├── .gitignore
└── README.md
```

**Database Migration Repository:**
```
db-migration/                  # Database Schema & Migrations
├── migrations/
│   ├── 001_initial_schema.sql
│   ├── 002_add_users.sql
│   └── 003_add_indexes.sql
├── seeds/
│   ├── development.sql
│   └── production.sql
├── scripts/
│   ├── migrate.sh
│   └── rollback.sh
├── docs/
│   └── schema-design.md
├── .gitignore
└── README.md
```

### Step 2: Node.js Chat Service Setup
**Duration**: 45 minutes

#### Implementation

**Navigate to chat service repository:**
```bash
cd chat-service
```

**Initialize Node.js project (`package.json`):**
```json
{
  "name": "chat-service",
  "version": "1.0.0",
  "description": "Chat service for learning backend concepts",
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js",
    "test": "echo \"No tests yet\" && exit 0"
  },
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "morgan": "^1.10.0",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

**Create basic server (`src/server.js`):**
```javascript
const express = require('express');
const cors = require('cors');
const morgan = require('morgan');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// In-memory data storage (will be replaced with files, then database)
let rooms = [
  {
    id: '1',
    name: 'General',
    description: 'General discussion room',
    createdAt: new Date().toISOString()
  },
  {
    id: '2', 
    name: 'Tech Talk',
    description: 'Discuss technology and programming',
    createdAt: new Date().toISOString()
  }
];

let messages = [
  {
    id: '1',
    roomId: '1',
    content: 'Welcome to the general room!',
    author: 'System',
    createdAt: new Date().toISOString()
  }
];

// Middleware
app.use(cors());
app.use(morgan('combined'));
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Health check endpoint
app.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    timestamp: new Date().toISOString(),
    uptime: Math.floor(process.uptime()),
    service: 'chat-service'
  });
});

// Room endpoints
app.get('/api/rooms', (req, res) => {
  res.json({
    success: true,
    data: rooms,
    count: rooms.length
  });
});

app.get('/api/rooms/:id', (req, res) => {
  const room = rooms.find(r => r.id === req.params.id);
  
  if (!room) {
    return res.status(404).json({
      success: false,
      error: 'Room not found'
    });
  }
  
  res.json({
    success: true,
    data: room
  });
});

app.post('/api/rooms', (req, res) => {
  const { name, description } = req.body;
  
  if (!name) {
    return res.status(400).json({
      success: false,
      error: 'Room name is required'
    });
  }
  
  const newRoom = {
    id: String(Date.now()),
    name,
    description: description || '',
    createdAt: new Date().toISOString()
  };
  
  rooms.push(newRoom);
  
  res.status(201).json({
    success: true,
    data: newRoom,
    message: 'Room created successfully'
  });
});

// Message endpoints
app.get('/api/rooms/:roomId/messages', (req, res) => {
  const roomMessages = messages.filter(m => m.roomId === req.params.roomId);
  
  res.json({
    success: true,
    data: roomMessages,
    count: roomMessages.length
  });
});

app.post('/api/rooms/:roomId/messages', (req, res) => {
  const { content, author } = req.body;
  const { roomId } = req.params;
  
  if (!content) {
    return res.status(400).json({
      success: false,
      error: 'Message content is required'
    });
  }
  
  // Check if room exists
  const room = rooms.find(r => r.id === roomId);
  if (!room) {
    return res.status(404).json({
      success: false,
      error: 'Room not found'
    });
  }
  
  const newMessage = {
    id: String(Date.now()),
    roomId,
    content,
    author: author || 'Anonymous',
    createdAt: new Date().toISOString()
  };
  
  messages.push(newMessage);
  
  res.status(201).json({
    success: true,
    data: newMessage,
    message: 'Message sent successfully'
  });
});

// Error handling middleware
app.use((err, req, res, next) => {
  console.error('Error:', err);
  res.status(500).json({
    success: false,
    error: 'Internal server error'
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
  console.log(`🔗 Health check: http://localhost:${PORT}/health`);
  console.log(`📡 API base URL: http://localhost:${PORT}/api`);
});

module.exports = app;
```

**Create environment file (`.env.example`):**
```env
# Server Configuration
NODE_ENV=development
PORT=3000

# Logging
LOG_LEVEL=info
```

### Step 3: Go Analytics Service Setup
**Duration**: 45 minutes

#### Implementation

**Navigate to analytics service repository:**
```bash
cd ../analytics-service  # If coming from chat-service directory
# OR
cd analytics-service     # If starting fresh
```

**Initialize Go module (`go.mod`):**
```bash
go mod init analytics-service
go get github.com/gin-gonic/gin
go get github.com/joho/godotenv
```

**Create basic models (`internal/models/stats.go`):**
```go
package models

import "time"

type RoomStat struct {
    ID           string    `json:"id"`
    Name         string    `json:"name"`
    MessageCount int       `json:"messageCount"`
    UserCount    int       `json:"userCount"`
    LastActivity time.Time `json:"lastActivity"`
}

type UserStat struct {
    ID           string    `json:"id"`
    Name         string    `json:"name"`
    MessageCount int       `json:"messageCount"`
    RoomCount    int       `json:"roomCount"`
    LastSeen     time.Time `json:"lastSeen"`
}

type OverallStats struct {
    TotalUsers    int       `json:"totalUsers"`
    TotalRooms    int       `json:"totalRooms"`
    TotalMessages int       `json:"totalMessages"`
    ActiveUsers   int       `json:"activeUsers"`
    LastUpdated   time.Time `json:"lastUpdated"`
}

type APIResponse struct {
    Success bool        `json:"success"`
    Data    interface{} `json:"data,omitempty"`
    Error   string      `json:"error,omitempty"`
    Count   int         `json:"count,omitempty"`
}
```

**Create stats service (`internal/services/statsService.go`):**
```go
package services

import (
    "analytics-service/internal/models"
    "time"
    "math/rand"
)

type StatsService struct {
    // In-memory data - will be replaced with database later
    roomStats []models.RoomStat
    userStats []models.UserStat
}

func NewStatsService() *StatsService {
    // Initialize with sample data
    roomStats := []models.RoomStat{
        {
            ID:           "1",
            Name:         "General",
            MessageCount: 145,
            UserCount:    23,
            LastActivity: time.Now().Add(-5 * time.Minute),
        },
        {
            ID:           "2",
            Name:         "Tech Talk",
            MessageCount: 89,
            UserCount:    12,
            LastActivity: time.Now().Add(-15 * time.Minute),
        },
    }

    userStats := []models.UserStat{
        {
            ID:           "1",
            Name:         "Alice",
            MessageCount: 45,
            RoomCount:    3,
            LastSeen:     time.Now().Add(-2 * time.Minute),
        },
        {
            ID:           "2",
            Name:         "Bob",
            MessageCount: 32,
            RoomCount:    2,
            LastSeen:     time.Now().Add(-10 * time.Minute),
        },
    }

    return &StatsService{
        roomStats: roomStats,
        userStats: userStats,
    }
}

func (s *StatsService) GetOverallStats() models.OverallStats {
    totalMessages := 0
    for _, room := range s.roomStats {
        totalMessages += room.MessageCount
    }

    activeUsers := 0
    for _, user := range s.userStats {
        // Consider users active if seen in last 30 minutes
        if time.Since(user.LastSeen) < 30*time.Minute {
            activeUsers++
        }
    }

    return models.OverallStats{
        TotalUsers:    len(s.userStats),
        TotalRooms:    len(s.roomStats),
        TotalMessages: totalMessages,
        ActiveUsers:   activeUsers,
        LastUpdated:   time.Now(),
    }
}

func (s *StatsService) GetRoomStats() []models.RoomStat {
    // Add some randomness to make it feel dynamic
    for i := range s.roomStats {
        s.roomStats[i].MessageCount += rand.Intn(3)
        s.roomStats[i].UserCount += rand.Intn(2) - 1
        if s.roomStats[i].UserCount < 0 {
            s.roomStats[i].UserCount = 0
        }
    }
    
    return s.roomStats
}

func (s *StatsService) GetUserStats() []models.UserStat {
    return s.userStats
}

func (s *StatsService) GetRoomStatByID(id string) *models.RoomStat {
    for _, room := range s.roomStats {
        if room.ID == id {
            return &room
        }
    }
    return nil
}

func (s *StatsService) GetUserStatByID(id string) *models.UserStat {
    for _, user := range s.userStats {
        if user.ID == id {
            return &user
        }
    }
    return nil
}
```

**Create HTTP handlers (`internal/handlers/statsHandler.go`):**
```go
package handlers

import (
    "analytics-service/internal/models"
    "analytics-service/internal/services"
    "net/http"
    "strconv"

    "github.com/gin-gonic/gin"
)

type StatsHandler struct {
    service *services.StatsService
}

func NewStatsHandler(service *services.StatsService) *StatsHandler {
    return &StatsHandler{
        service: service,
    }
}

func (h *StatsHandler) GetOverallStats(c *gin.Context) {
    stats := h.service.GetOverallStats()
    
    c.JSON(http.StatusOK, models.APIResponse{
        Success: true,
        Data:    stats,
    })
}

func (h *StatsHandler) GetRoomStats(c *gin.Context) {
    stats := h.service.GetRoomStats()
    
    c.JSON(http.StatusOK, models.APIResponse{
        Success: true,
        Data:    stats,
        Count:   len(stats),
    })
}

func (h *StatsHandler) GetRoomStatByID(c *gin.Context) {
    id := c.Param("id")
    stat := h.service.GetRoomStatByID(id)
    
    if stat == nil {
        c.JSON(http.StatusNotFound, models.APIResponse{
            Success: false,
            Error:   "Room statistics not found",
        })
        return
    }
    
    c.JSON(http.StatusOK, models.APIResponse{
        Success: true,
        Data:    stat,
    })
}

func (h *StatsHandler) GetUserStats(c *gin.Context) {
    stats := h.service.GetUserStats()
    
    c.JSON(http.StatusOK, models.APIResponse{
        Success: true,
        Data:    stats,
        Count:   len(stats),
    })
}

func (h *StatsHandler) GetUserStatByID(c *gin.Context) {
    id := c.Param("id")
    stat := h.service.GetUserStatByID(id)
    
    if stat == nil {
        c.JSON(http.StatusNotFound, models.APIResponse{
            Success: false,
            Error:   "User statistics not found",
        })
        return
    }
    
    c.JSON(http.StatusOK, models.APIResponse{
        Success: true,
        Data:    stat,
    })
}
```

**Create health handler (`internal/handlers/healthHandler.go`):**
```go
package handlers

import (
    "analytics-service/internal/models"
    "net/http"
    "time"

    "github.com/gin-gonic/gin"
)

type HealthHandler struct{}

func NewHealthHandler() *HealthHandler {
    return &HealthHandler{}
}

func (h *HealthHandler) HealthCheck(c *gin.Context) {
    health := map[string]interface{}{
        "status":    "ok",
        "timestamp": time.Now(),
        "service":   "analytics-service",
        "uptime":    time.Since(startTime).Seconds(),
    }
    
    c.JSON(http.StatusOK, models.APIResponse{
        Success: true,
        Data:    health,
    })
}

var startTime = time.Now()
```

**Create main server (`cmd/server/main.go`):**
```go
package main

import (
    "analytics-service/internal/handlers"
    "analytics-service/internal/services"
    "log"
    "os"

    "github.com/gin-gonic/gin"
    "github.com/joho/godotenv"
)

func main() {
    // Load environment variables
    if err := godotenv.Load(); err != nil {
        log.Println("No .env file found, using default values")
    }

    // Set Gin mode
    if os.Getenv("GIN_MODE") == "release" {
        gin.SetMode(gin.ReleaseMode)
    }

    // Initialize services
    statsService := services.NewStatsService()

    // Initialize handlers
    statsHandler := handlers.NewStatsHandler(statsService)
    healthHandler := handlers.NewHealthHandler()

    // Create Gin router
    router := gin.Default()

    // Middleware
    router.Use(gin.Logger())
    router.Use(gin.Recovery())

    // CORS middleware
    router.Use(func(c *gin.Context) {
        c.Header("Access-Control-Allow-Origin", "*")
        c.Header("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS")
        c.Header("Access-Control-Allow-Headers", "Origin, Content-Type, Content-Length, Accept-Encoding, X-CSRF-Token, Authorization")
        
        if c.Request.Method == "OPTIONS" {
            c.AbortWithStatus(204)
            return
        }
        
        c.Next()
    })

    // Health check
    router.GET("/health", healthHandler.HealthCheck)

    // API routes
    api := router.Group("/api")
    {
        // Statistics endpoints
        stats := api.Group("/stats")
        {
            stats.GET("/overall", statsHandler.GetOverallStats)
            stats.GET("/rooms", statsHandler.GetRoomStats)
            stats.GET("/rooms/:id", statsHandler.GetRoomStatByID)
            stats.GET("/users", statsHandler.GetUserStats)
            stats.GET("/users/:id", statsHandler.GetUserStatByID)
        }
    }

    // Get port
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    log.Printf("🚀 Analytics service starting on port %s", port)
    log.Printf("🔗 Health check: http://localhost:%s/health", port)
    log.Printf("📊 Stats API: http://localhost:%s/api/stats", port)
    
    if err := router.Run(":" + port); err != nil {
        log.Fatal("Failed to start server:", err)
    }
}
```

**Create environment file (`.env.example`):**
```env
# Server Configuration
GIN_MODE=debug
PORT=8080

# Logging
LOG_LEVEL=info
```

### Step 4: Testing Both Services
**Duration**: 30 minutes

#### Implementation

**Start both services:**

**Terminal 1 (Chat Service):**
```bash
cd chat-service
npm install
npm run dev
```

**Terminal 2 (Analytics Service):**
```bash
cd analytics-service
go run cmd/server/main.go
```

**Note:** Each service runs in its own repository directory. You'll need separate terminal windows to run both services simultaneously.

**Test Chat Service:**
```bash
# Health check
curl http://localhost:3000/health

# Get rooms
curl http://localhost:3000/api/rooms

# Create a room
curl -X POST http://localhost:3000/api/rooms \
  -H "Content-Type: application/json" \
  -d '{"name": "Test Room", "description": "A test room"}'

# Send a message
curl -X POST http://localhost:3000/api/rooms/1/messages \
  -H "Content-Type: application/json" \
  -d '{"content": "Hello World!", "author": "TestUser"}'

# Get messages
curl http://localhost:3000/api/rooms/1/messages
```

**Test Analytics Service:**
```bash
# Health check
curl http://localhost:8080/health

# Overall statistics
curl http://localhost:8080/api/stats/overall

# Room statistics
curl http://localhost:8080/api/stats/rooms

# User statistics  
curl http://localhost:8080/api/stats/users
```

### Step 5: Development Workflow
**Duration**: 15 minutes

#### Implementation

Since we're using separate repositories, you have a few options for development:

**Option 1: Manual Terminal Management**
- Open separate terminals for each service
- Navigate to each repository and start the service
- Most straightforward for learning

**Option 2: Create Development Scripts in Each Repo**

**Chat Service start script (`chat-service/scripts/dev.sh`):**
```bash
#!/bin/bash
echo "🚀 Starting Chat Service..."
npm install
npm run dev
```

**Analytics Service start script (`analytics-service/scripts/dev.sh`):**
```bash
#!/bin/bash
echo "🚀 Starting Analytics Service..."
go mod tidy
go run cmd/server/main.go
```

**Option 3: Docker Compose (Advanced)**
Create a `docker-compose.yml` in a separate orchestration repository to run all services together.

**Create API testing script (can be in any repository or separate testing repo):**
```bash
#!/bin/bash

echo "🧪 Testing API endpoints..."

# Test Chat Service
echo "📱 Testing Chat Service..."
echo "Health Check:"
curl -s http://localhost:3000/health | jq .

echo -e "\nRooms:"
curl -s http://localhost:3000/api/rooms | jq .

# Test Analytics Service
echo -e "\n📊 Testing Analytics Service..."
echo "Health Check:"
curl -s http://localhost:8080/health | jq .

echo -e "\nOverall Stats:"
curl -s http://localhost:8080/api/stats/overall | jq .

echo -e "\n✅ API tests complete!"
```

### Repository Management Tips

**1. Version Control:**
- Initialize each repository with `git init`
- Create meaningful commit messages for each service
- Tag releases independently for each service

**2. Development Workflow:**
- Clone all repositories into a common workspace directory
- Use IDE workspace features to work with multiple repos
- Consider using git submodules if you need to track versions together

**3. Documentation:**
- Each repository should have its own comprehensive README
- Keep architecture documentation synchronized across repos
- Use this learning documentation as the central guide

## Key Learning Points

### **Language Comparison**

| Aspect | Node.js | Go |
|--------|---------|-----|
| **Server Setup** | Express framework | Gin framework |
| **JSON Handling** | Built-in | Struct tags |
| **Routing** | Flexible middleware chain | Clean handler functions |
| **Error Handling** | Callback-based | Explicit error returns |
| **Development Speed** | Fast (interpreted) | Fast (compiled) |

### **HTTP Server Patterns**

**Node.js Express Pattern:**
```javascript
app.get('/api/endpoint', (req, res) => {
  // Handle request
  res.json({ success: true, data: result });
});
```

**Go Gin Pattern:**
```go
router.GET("/api/endpoint", func(c *gin.Context) {
    // Handle request
    c.JSON(200, gin.H{"success": true, "data": result})
})
```

### **Separate Repository Benefits**
- **Independent Development** - Work on services without affecting others
- **Technology Freedom** - Use different languages and frameworks per service
- **Deployment Independence** - Deploy services separately
- **Team Ownership** - Clear responsibility boundaries
- **Scaling** - Scale development teams around services

### **In-Memory Storage Benefits**
- **Simple to understand** - No external dependencies
- **Fast development** - No setup required  
- **Easy debugging** - Data visible in code
- **Temporary solution** - Will be replaced in next phases

## Next Steps

After completing this phase, you'll have:

✅ Working HTTP servers in both Node.js and Go  
✅ Basic REST API endpoints  
✅ Proper error handling and response formatting  
✅ Development environment with hot reloading  
✅ Testing scripts for API validation  

**Continue to**: [03-data-foundation](../03-data-foundation/) - Design the database schema

## Common Issues & Solutions

**Issue**: Port already in use
**Solution**: Kill existing processes or change ports in .env files

**Issue**: CORS errors in browser
**Solution**: CORS middleware is already configured in both services

**Issue**: JSON parsing errors
**Solution**: Ensure Content-Type: application/json header is set

**Issue**: Go module issues
**Solution**: Run `go mod tidy` to clean up dependencies

## Progressive Enhancement Preview

This basic implementation will be enhanced in future phases:
- **Phase 4**: Add file-based persistence
- **Phase 5**: Migrate to PostgreSQL database
- **Phase 6**: Add authentication and protected routes
- **Phase 7**: Add real-time WebSocket features
- **Phase 8**: Add Redis caching
- **Phase 9**: Connect services with Kafka events