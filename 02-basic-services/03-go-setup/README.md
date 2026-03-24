# 🔵 Go Analytics Service Setup

## 🎯 Learning Objectives
- Understand Go project initialization and modules
- Learn Gin framework fundamentals  
- Set up Go development environment
- Compare Go vs Node.js architectural patterns

## 🚀 What We're Building
A foundation for the analytics service with:
- Gin HTTP server
- Clean architecture structure
- Go modules management
- Configuration handling

---

## 🤔 Technology Choices

### **Go Web Frameworks Comparison**

#### **Gin (Our Choice)**
**Pros:**
- ✅ High performance (40x faster than Martini)
- ✅ Small memory footprint
- ✅ Express-like API (familiar for Node.js developers)
- ✅ Built-in JSON validation and rendering
- ✅ Excellent middleware support

**Performance benchmark:**
```
Gin:         57,156 req/sec
Echo:        55,323 req/sec  
Gorilla Mux: 14,625 req/sec
Standard:    12,820 req/sec
```

#### **Alternative Frameworks**

**Echo:**
```go
e := echo.New()
e.GET("/", func(c echo.Context) error {
    return c.JSON(200, map[string]string{"hello": "world"})
})
```

**Gorilla Mux:**
```go
r := mux.NewRouter()
r.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    json.NewEncoder(w).Encode(map[string]string{"hello": "world"})
})
```

**Standard Library:**
```go
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{"hello": "world"})
})
```

### **Why Gin for Analytics Service?**
- **Performance**: Analytics needs to process high-volume events
- **JSON handling**: Built-in serialization for API responses
- **Middleware**: Easy to add logging, auth, CORS
- **Learning curve**: Familiar patterns for web developers

---

## 🔧 Implementation Steps

### **Step 1: Initialize Go Module**

```bash
cd analytics-service
go mod init analytics-service
```

**What this creates:**
```go
// go.mod
module analytics-service

go 1.21
```

**Go modules benefits:**
- Dependency versioning
- Reproducible builds  
- No GOPATH requirement
- Semantic versioning

### **Step 2: Install Dependencies**

```bash
# Core framework
go get github.com/gin-gonic/gin

# Configuration
go get github.com/joho/godotenv

# Logging
go get github.com/sirupsen/logrus

# Testing (built-in, but useful additions)
go get github.com/stretchr/testify
```

### **Step 3: Create Main Application**

**cmd/server/main.go**
```go
package main

import (
    "analytics-service/internal/handlers"
    "analytics-service/internal/middleware"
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

    // Create Gin router
    router := gin.New()

    // Global middleware
    router.Use(gin.Logger())
    router.Use(gin.Recovery())
    router.Use(middleware.CORS())

    // Health check route
    router.GET("/health", handlers.HealthCheck)

    // API v1 routes
    v1 := router.Group("/api/v1")
    {
        stats := v1.Group("/stats")
        {
            stats.GET("/rooms/:id", handlers.GetRoomStats)
            stats.GET("/users/:id", handlers.GetUserStats)
        }

        reports := v1.Group("/reports")
        {
            reports.POST("/generate", handlers.GenerateReport)
            reports.GET("/:id", handlers.GetReport)
        }
    }

    // Get port from environment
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

### **Step 4: Create Handlers**

**internal/handlers/health.go**
```go
package handlers

import (
    "net/http"
    "runtime"
    "time"

    "github.com/gin-gonic/gin"
)

// HealthResponse represents the health check response
type HealthResponse struct {
    Status      string    `json:"status"`
    Timestamp   time.Time `json:"timestamp"`
    Version     string    `json:"version"`
    GoVersion   string    `json:"go_version"`
    Goroutines  int       `json:"goroutines"`
    MemoryMB    float64   `json:"memory_mb"`
}

// HealthCheck handles the health check endpoint
func HealthCheck(c *gin.Context) {
    var m runtime.MemStats
    runtime.ReadMemStats(&m)

    response := HealthResponse{
        Status:      "ok",
        Timestamp:   time.Now(),
        Version:     "1.0.0",
        GoVersion:   runtime.Version(),
        Goroutines:  runtime.NumGoroutine(),
        MemoryMB:    float64(m.Alloc) / 1024 / 1024,
    }

    c.JSON(http.StatusOK, response)
}
```

**internal/handlers/stats.go**
```go
package handlers

import (
    "net/http"
    "analytics-service/internal/models"

    "github.com/gin-gonic/gin"
)

// GetRoomStats handles room statistics requests
func GetRoomStats(c *gin.Context) {
    roomID := c.Param("id")

    // TODO: Fetch from database (for now, return mock data)
    stats := models.RoomStats{
        RoomID:       roomID,
        MessageCount: 142,
        UserCount:    8,
        CreatedAt:    "2024-01-01T00:00:00Z",
        LastActivity: "2024-01-01T12:30:00Z",
    }

    c.JSON(http.StatusOK, gin.H{
        "data": stats,
    })
}

// GetUserStats handles user statistics requests  
func GetUserStats(c *gin.Context) {
    userID := c.Param("id")

    // TODO: Fetch from database (for now, return mock data)
    stats := models.UserStats{
        UserID:       userID,
        MessagesSent: 45,
        RoomsJoined:  3,
        LastActive:   "2024-01-01T12:30:00Z",
    }

    c.JSON(http.StatusOK, gin.H{
        "data": stats,
    })
}
```

**internal/handlers/reports.go**
```go
package handlers

import (
    "net/http"
    "analytics-service/internal/models"

    "github.com/gin-gonic/gin"
)

// GenerateReport handles report generation requests
func GenerateReport(c *gin.Context) {
    var request models.ReportRequest
    
    if err := c.ShouldBindJSON(&request); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{
            "error": "Invalid request format",
        })
        return
    }

    // TODO: Generate actual report (for now, return mock)
    report := models.Report{
        ID:        "report_123",
        Type:      request.Type,
        Status:    "processing",
        CreatedAt: "2024-01-01T12:00:00Z",
    }

    c.JSON(http.StatusAccepted, gin.H{
        "data": report,
    })
}

// GetReport handles report retrieval requests
func GetReport(c *gin.Context) {
    reportID := c.Param("id")

    // TODO: Fetch from database (for now, return mock data)
    report := models.Report{
        ID:        reportID,
        Type:      "weekly",
        Status:    "completed",
        CreatedAt: "2024-01-01T12:00:00Z",
        Data: map[string]interface{}{
            "total_messages": 1250,
            "active_users":   45,
            "popular_rooms":  []string{"general", "tech", "random"},
        },
    }

    c.JSON(http.StatusOK, gin.H{
        "data": report,
    })
}
```

### **Step 5: Define Data Models**

**internal/models/stats.go**
```go
package models

// RoomStats represents room statistics
type RoomStats struct {
    RoomID       string `json:"room_id"`
    MessageCount int    `json:"message_count"`
    UserCount    int    `json:"user_count"`
    CreatedAt    string `json:"created_at"`
    LastActivity string `json:"last_activity"`
}

// UserStats represents user statistics
type UserStats struct {
    UserID       string `json:"user_id"`
    MessagesSent int    `json:"messages_sent"`
    RoomsJoined  int    `json:"rooms_joined"`
    LastActive   string `json:"last_active"`
}
```

**internal/models/reports.go**
```go
package models

// ReportRequest represents a report generation request
type ReportRequest struct {
    Type      string            `json:"type" binding:"required"`      // weekly, monthly, etc.
    StartDate string            `json:"start_date" binding:"required"`
    EndDate   string            `json:"end_date" binding:"required"`
    Filters   map[string]string `json:"filters,omitempty"`
}

// Report represents a generated report
type Report struct {
    ID        string                 `json:"id"`
    Type      string                 `json:"type"`
    Status    string                 `json:"status"` // processing, completed, failed
    CreatedAt string                 `json:"created_at"`
    Data      map[string]interface{} `json:"data,omitempty"`
}
```

### **Step 6: Create Middleware**

**internal/middleware/cors.go**
```go
package middleware

import (
    "github.com/gin-gonic/gin"
)

// CORS middleware for handling cross-origin requests
func CORS() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Header("Access-Control-Allow-Origin", "*")
        c.Header("Access-Control-Allow-Credentials", "true")
        c.Header("Access-Control-Allow-Headers", "Content-Type, Content-Length, Accept-Encoding, X-CSRF-Token, Authorization, accept, origin, Cache-Control, X-Requested-With")
        c.Header("Access-Control-Allow-Methods", "POST, OPTIONS, GET, PUT, DELETE")

        if c.Request.Method == "OPTIONS" {
            c.AbortWithStatus(204)
            return
        }

        c.Next()
    }
}
```

### **Step 7: Environment Configuration**

**.env.example**
```bash
# Server Configuration
PORT=8080
GIN_MODE=debug

# Database (for later)
DATABASE_URL=postgresql://user:password@localhost:5432/analyticsdb

# Redis (for later)
REDIS_URL=redis://localhost:6379

# Kafka (for later)
KAFKA_BROKERS=localhost:9092

# Logging
LOG_LEVEL=info
```

---

## 🔍 Go vs Node.js Comparison

### **Project Structure**
| Aspect | Node.js | Go |
|--------|---------|-----|
| **Entry Point** | src/app.js | cmd/server/main.go |
| **Packages** | node_modules/ | go.mod dependencies |
| **Private Code** | src/ | internal/ |
| **Public Code** | lib/ | pkg/ |

### **Dependency Management**
```javascript
// Node.js - package.json
{
  "dependencies": {
    "express": "^4.18.0"
  }
}
```

```go
// Go - go.mod
module analytics-service
go 1.21
require github.com/gin-gonic/gin v1.9.1
```

### **HTTP Server Setup**
```javascript
// Node.js - Express
const app = express();
app.get('/', (req, res) => {
  res.json({ message: 'Hello' });
});
app.listen(3000);
```

```go
// Go - Gin  
router := gin.Default()
router.GET("/", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "Hello"})
})
router.Run(":8080")
```

---

## 🎓 Go Language Deep Dive

### **Goroutines vs Event Loop**
```go
// Go - Concurrent execution
func handleRequest(c *gin.Context) {
    go processInBackground() // Runs in parallel
    c.JSON(200, gin.H{"status": "processing"})
}

func processInBackground() {
    // This runs concurrently with the main thread
    time.Sleep(5 * time.Second)
    fmt.Println("Background task completed")
}
```

```javascript
// Node.js - Async execution
app.get('/', async (req, res) => {
  processInBackground(); // Non-blocking
  res.json({ status: 'processing' });
});

async function processInBackground() {
  await setTimeout(5000); // Doesn't block event loop
  console.log('Background task completed');
}
```

### **Memory Management**
```go
// Go - Garbage collected, but more predictable
var m runtime.MemStats
runtime.ReadMemStats(&m)
fmt.Printf("Memory: %d KB", m.Alloc/1024)
```

### **Error Handling**
```go
// Go - Explicit error handling
func riskyOperation() error {
    if someCondition {
        return errors.New("something went wrong")
    }
    return nil
}

if err := riskyOperation(); err != nil {
    log.Printf("Error: %v", err)
    return
}
```

```javascript
// Node.js - Try-catch or promises
try {
  await riskyOperation();
} catch (error) {
  console.error('Error:', error);
}
```

---

## 🧪 Testing Setup

**internal/handlers/health_test.go**
```go
package handlers

import (
    "net/http"
    "net/http/httptest"
    "testing"

    "github.com/gin-gonic/gin"
    "github.com/stretchr/testify/assert"
)

func TestHealthCheck(t *testing.T) {
    // Setup
    gin.SetMode(gin.TestMode)
    router := gin.New()
    router.GET("/health", HealthCheck)

    // Create request
    req, _ := http.NewRequest("GET", "/health", nil)
    resp := httptest.NewRecorder()

    // Execute
    router.ServeHTTP(resp, req)

    // Assert
    assert.Equal(t, 200, resp.Code)
    assert.Contains(t, resp.Body.String(), "ok")
}
```

**Run tests:**
```bash
go test ./...              # All tests
go test -v ./internal/...  # Verbose internal tests
go test -cover ./...       # With coverage
```

---

## 🚀 Running the Service

### **Development Mode**
```bash
# Install air for hot reloading (optional)
go install github.com/cosmtrek/air@latest

# Run with air
air

# Or run directly
go run cmd/server/main.go
```

### **Build and Run**
```bash
# Build binary
go build -o bin/analytics cmd/server/main.go

# Run binary
./bin/analytics
```

### **Production Build**
```bash
# Build for production (smaller binary)
CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o bin/analytics cmd/server/main.go
```

---

## 📊 Performance Insights

### **Gin Performance Features**
```go
// JSON rendering optimization
c.JSON(200, gin.H{"key": "value"}) // Faster than json.Marshal

// Binding optimization  
var request MyStruct
c.ShouldBindJSON(&request) // Faster than manual parsing

// Memory pooling
// Gin automatically reuses context objects
```

### **Memory Monitoring**
```go
// Add to main.go for learning
go func() {
    for {
        var m runtime.MemStats
        runtime.ReadMemStats(&m)
        log.Printf("Memory: Alloc=%dKB, Sys=%dKB, NumGC=%d",
            m.Alloc/1024, m.Sys/1024, m.NumGC)
        time.Sleep(30 * time.Second)
    }
}()
```

---

## ✅ Verification Checklist

- [ ] Go service starts successfully on port 8080
- [ ] GET /health returns system information
- [ ] GET /api/v1/stats/rooms/123 returns mock data
- [ ] POST /api/v1/reports/generate accepts JSON
- [ ] Tests pass with `go test ./...`
- [ ] Air hot-reloading works (if installed)
- [ ] Binary builds successfully

---

## 🔧 Troubleshooting

### **Common Go Issues**

**Module issues:**
```bash
go mod tidy    # Clean up dependencies
go mod verify  # Verify dependencies
```

**Port conflicts:**
```bash
lsof -ti:8080 | xargs kill -9  # Kill process on port 8080
```

**Build issues:**
```bash
go clean -cache  # Clear build cache
go env           # Check Go environment
```

---

## 🚀 Next Steps

Navigate to `04-basic-crud/` to implement CRUD operations in both services.

---

## 🎯 Key Takeaways

1. **Go modules** provide dependency management without a node_modules equivalent
2. **Gin framework** offers Express-like simplicity with Go's performance
3. **Explicit error handling** makes Go code more predictable
4. **Goroutines** enable true parallelism vs Node.js event loop
5. **Static compilation** produces self-contained binaries