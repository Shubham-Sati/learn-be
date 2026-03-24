# 🧪 API Testing & Quality Assurance

## 🎯 Learning Objectives
- Set up comprehensive testing for both services
- Learn different testing strategies (unit, integration, e2e)
- Implement test automation
- Understand testing best practices
- Compare Node.js vs Go testing approaches

## 🚀 What We'll Build

Complete testing suites for:
- **Unit Tests** - Individual functions and components
- **Integration Tests** - API endpoints and middleware
- **End-to-End Tests** - Complete user workflows
- **Performance Tests** - Load and stress testing
- **Security Tests** - Authentication and authorization

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Unit Tests    │    │ Integration     │    │   E2E Tests     │
│                 │    │    Tests        │    │                 │
│ • Functions     │    │ • API Routes    │    │ • User Flows    │
│ • Classes       │    │ • Middleware    │    │ • Complete      │
│ • Utilities     │    │ • Database      │    │   Scenarios     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

---

## 🎓 Testing Strategy Comparison

### **Testing Pyramid**
```
                 /\
                /  \
               /E2E \      ← Few, slow, expensive
              /______\
             /        \
            /Integration\ ← Some, medium speed
           /____________\
          /              \
         /   Unit Tests   \  ← Many, fast, cheap
        /__________________\
```

### **Test Types Explained**

#### **Unit Tests**
- **Purpose**: Test individual functions in isolation
- **Speed**: Very fast (<1ms per test)
- **Cost**: Low maintenance
- **Coverage**: 70-80% of total tests

#### **Integration Tests**
- **Purpose**: Test component interactions
- **Speed**: Medium (10-100ms per test)
- **Cost**: Medium maintenance
- **Coverage**: 15-25% of total tests

#### **End-to-End Tests**
- **Purpose**: Test complete user workflows
- **Speed**: Slow (seconds per test)
- **Cost**: High maintenance
- **Coverage**: 5-10% of total tests

---

## 🟢 Node.js Testing Implementation

### **Testing Dependencies**
```bash
npm install --save-dev \
  jest \
  supertest \
  @types/jest \
  jest-environment-node \
  nock \
  faker
```

### **Jest Configuration**

**jest.config.js**
```javascript
module.exports = {
  testEnvironment: 'node',
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/app.js', // Exclude main app file
    '!src/config/**',
    '!**/node_modules/**'
  ],
  coverageReporters: [
    'text',
    'html',
    'lcov'
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  },
  testMatch: [
    '**/tests/**/*.test.js',
    '**/tests/**/*.spec.js'
  ],
  setupFilesAfterEnv: [
    '<rootDir>/tests/setup.js'
  ],
  verbose: true,
  testTimeout: 10000
};
```

### **Test Setup**

**tests/setup.js**
```javascript
// Global test setup
const { jest } = require('@jest/globals');

// Mock environment variables
process.env.NODE_ENV = 'test';
process.env.JWT_SECRET = 'test-jwt-secret';
process.env.SESSION_SECRET = 'test-session-secret';

// Mock Redis for testing
jest.mock('redis', () => ({
  createClient: jest.fn(() => ({
    on: jest.fn(),
    get: jest.fn(),
    set: jest.fn(),
    del: jest.fn(),
    quit: jest.fn()
  }))
}));

// Global test helpers
global.createTestUser = () => ({
  id: '1',
  email: 'test@example.com',
  name: 'Test User',
  role: 'user'
});

global.createTestRoom = () => ({
  id: 'room_test',
  name: 'Test Room',
  description: 'Test room description',
  createdBy: '1',
  createdAt: new Date(),
  isActive: true
});

// Increase timeout for async operations
jest.setTimeout(10000);
```

### **Unit Tests**

**tests/unit/models/Room.test.js**
```javascript
const Room = require('../../../src/models/Room');

describe('Room Model', () => {
  describe('constructor', () => {
    test('should create a room with required fields', () => {
      const room = new Room('Test Room', 'Description', 'user123');

      expect(room.id).toBeDefined();
      expect(room.name).toBe('Test Room');
      expect(room.description).toBe('Description');
      expect(room.createdBy).toBe('user123');
      expect(room.createdAt).toBeInstanceOf(Date);
      expect(room.isActive).toBe(true);
    });

    test('should generate unique IDs', () => {
      const room1 = new Room('Room 1', 'Desc', 'user1');
      const room2 = new Room('Room 2', 'Desc', 'user2');

      expect(room1.id).not.toBe(room2.id);
    });
  });

  describe('toJSON', () => {
    test('should return serializable object', () => {
      const room = new Room('Test Room', 'Description', 'user123');
      const json = room.toJSON();

      expect(json).toEqual({
        id: room.id,
        name: 'Test Room',
        description: 'Description',
        createdBy: 'user123',
        createdAt: room.createdAt,
        updatedAt: room.updatedAt,
        memberCount: 0,
        isActive: true
      });
    });
  });
});
```

**tests/unit/services/RoomService.test.js**
```javascript
const RoomService = require('../../../src/services/RoomService');

describe('RoomService', () => {
  beforeEach(() => {
    // Clear rooms before each test
    RoomService.rooms.clear();
  });

  describe('create', () => {
    test('should create a new room', () => {
      const roomData = {
        name: 'Test Room',
        description: 'Test Description',
        createdBy: 'user123'
      };

      const room = RoomService.create(roomData);

      expect(room.name).toBe('Test Room');
      expect(room.description).toBe('Test Description');
      expect(room.createdBy).toBe('user123');
      expect(RoomService.rooms.size).toBe(1);
    });

    test('should throw error for missing required fields', () => {
      expect(() => {
        RoomService.create({ description: 'Test' });
      }).toThrow('Name and createdBy are required');

      expect(() => {
        RoomService.create({ name: 'Test' });
      }).toThrow('Name and createdBy are required');
    });

    test('should prevent duplicate room names', () => {
      const roomData = {
        name: 'Duplicate Room',
        createdBy: 'user123'
      };

      RoomService.create(roomData);

      expect(() => {
        RoomService.create(roomData);
      }).toThrow('Room with this name already exists');
    });

    test('should handle case-insensitive duplicate names', () => {
      RoomService.create({ name: 'Test Room', createdBy: 'user1' });

      expect(() => {
        RoomService.create({ name: 'test room', createdBy: 'user2' });
      }).toThrow('Room with this name already exists');
    });
  });

  describe('findAll', () => {
    beforeEach(() => {
      // Create test data
      RoomService.create({ name: 'Room 1', createdBy: 'user1' });
      RoomService.create({ name: 'Room 2', createdBy: 'user2' });
      RoomService.create({ name: 'Room 3', createdBy: 'user1' });
    });

    test('should return all rooms by default', () => {
      const result = RoomService.findAll();

      expect(result.data).toHaveLength(3);
      expect(result.pagination.total).toBe(3);
    });

    test('should filter by creator', () => {
      const result = RoomService.findAll({ createdBy: 'user1' });

      expect(result.data).toHaveLength(2);
      expect(result.data.every(room => room.createdBy === 'user1')).toBe(true);
    });

    test('should handle pagination', () => {
      const result = RoomService.findAll({ page: 1, limit: 2 });

      expect(result.data).toHaveLength(2);
      expect(result.pagination.page).toBe(1);
      expect(result.pagination.limit).toBe(2);
      expect(result.pagination.pages).toBe(2);
    });
  });

  describe('findById', () => {
    test('should find existing room', () => {
      const created = RoomService.create({ 
        name: 'Test Room', 
        createdBy: 'user1' 
      });

      const found = RoomService.findById(created.id);
      expect(found).toBe(created);
    });

    test('should throw error for non-existent room', () => {
      expect(() => {
        RoomService.findById('non-existent');
      }).toThrow('Room not found');
    });
  });

  describe('update', () => {
    test('should update room fields', () => {
      const room = RoomService.create({ 
        name: 'Original Name', 
        createdBy: 'user1' 
      });

      const updated = RoomService.update(room.id, {
        name: 'Updated Name',
        description: 'New description'
      });

      expect(updated.name).toBe('Updated Name');
      expect(updated.description).toBe('New description');
      expect(updated.updatedAt).not.toEqual(room.updatedAt);
    });

    test('should prevent duplicate names on update', () => {
      const room1 = RoomService.create({ name: 'Room 1', createdBy: 'user1' });
      const room2 = RoomService.create({ name: 'Room 2', createdBy: 'user2' });

      expect(() => {
        RoomService.update(room2.id, { name: 'Room 1' });
      }).toThrow('Room with this name already exists');
    });
  });
});
```

### **Integration Tests**

**tests/integration/auth.test.js**
```javascript
const request = require('supertest');
const app = require('../../src/app');
const bcrypt = require('bcryptjs');

describe('Authentication Endpoints', () => {
  describe('POST /api/auth/register', () => {
    test('should register a new user', async () => {
      const userData = {
        name: 'Test User',
        email: 'test@example.com',
        password: 'Password123'
      };

      const response = await request(app)
        .post('/api/auth/register')
        .send(userData)
        .expect(201);

      expect(response.body.success).toBe(true);
      expect(response.body.data.user.email).toBe('test@example.com');
      expect(response.body.data.token).toBeDefined();
    });

    test('should validate required fields', async () => {
      const response = await request(app)
        .post('/api/auth/register')
        .send({
          email: 'test@example.com'
          // Missing name and password
        })
        .expect(422);

      expect(response.body.success).toBe(false);
      expect(response.body.error).toBe('Validation failed');
    });

    test('should enforce password requirements', async () => {
      const response = await request(app)
        .post('/api/auth/register')
        .send({
          name: 'Test User',
          email: 'test@example.com',
          password: 'weak' // Too weak
        })
        .expect(422);

      expect(response.body.success).toBe(false);
    });
  });

  describe('POST /api/auth/jwt/login', () => {
    test('should login with valid credentials', async () => {
      const response = await request(app)
        .post('/api/auth/jwt/login')
        .send({
          email: 'admin@example.com',
          password: 'password'
        })
        .expect(200);

      expect(response.body.success).toBe(true);
      expect(response.body.data.token).toBeDefined();
      expect(response.body.data.user.email).toBe('admin@example.com');
    });

    test('should reject invalid credentials', async () => {
      const response = await request(app)
        .post('/api/auth/jwt/login')
        .send({
          email: 'admin@example.com',
          password: 'wrongpassword'
        })
        .expect(401);

      expect(response.body.success).toBe(false);
      expect(response.body.error).toBe('Invalid credentials');
    });

    test('should reject non-existent user', async () => {
      const response = await request(app)
        .post('/api/auth/jwt/login')
        .send({
          email: 'nonexistent@example.com',
          password: 'password'
        })
        .expect(401);

      expect(response.body.success).toBe(false);
    });
  });

  describe('GET /api/auth/jwt/me', () => {
    let authToken;

    beforeEach(async () => {
      const loginResponse = await request(app)
        .post('/api/auth/jwt/login')
        .send({
          email: 'admin@example.com',
          password: 'password'
        });

      authToken = loginResponse.body.data.token;
    });

    test('should return user info with valid token', async () => {
      const response = await request(app)
        .get('/api/auth/jwt/me')
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200);

      expect(response.body.success).toBe(true);
      expect(response.body.data.email).toBe('admin@example.com');
    });

    test('should reject request without token', async () => {
      const response = await request(app)
        .get('/api/auth/jwt/me')
        .expect(401);

      expect(response.body.success).toBe(false);
    });

    test('should reject invalid token', async () => {
      const response = await request(app)
        .get('/api/auth/jwt/me')
        .set('Authorization', 'Bearer invalid-token')
        .expect(401);

      expect(response.body.success).toBe(false);
    });
  });
});
```

**tests/integration/rooms.test.js**
```javascript
const request = require('supertest');
const app = require('../../src/app');

describe('Room Endpoints', () => {
  let authToken;

  beforeEach(async () => {
    // Get auth token for protected routes
    const loginResponse = await request(app)
      .post('/api/auth/jwt/login')
      .send({
        email: 'admin@example.com',
        password: 'password'
      });

    authToken = loginResponse.body.data.token;
  });

  describe('GET /api/rooms', () => {
    test('should return list of rooms', async () => {
      const response = await request(app)
        .get('/api/rooms')
        .expect(200);

      expect(response.body.success).toBe(true);
      expect(response.body.data).toBeDefined();
      expect(response.body.pagination).toBeDefined();
    });

    test('should handle pagination', async () => {
      const response = await request(app)
        .get('/api/rooms?page=1&limit=5')
        .expect(200);

      expect(response.body.pagination.page).toBe(1);
      expect(response.body.pagination.limit).toBe(5);
    });

    test('should filter by creator', async () => {
      const response = await request(app)
        .get('/api/rooms?createdBy=user123')
        .expect(200);

      expect(response.body.success).toBe(true);
    });
  });

  describe('POST /api/rooms', () => {
    test('should create room with authentication', async () => {
      const roomData = {
        name: 'Test Room',
        description: 'Test room description'
      };

      const response = await request(app)
        .post('/api/rooms')
        .set('Authorization', `Bearer ${authToken}`)
        .send(roomData)
        .expect(201);

      expect(response.body.success).toBe(true);
      expect(response.body.data.name).toBe('Test Room');
    });

    test('should reject request without authentication', async () => {
      const roomData = {
        name: 'Test Room',
        description: 'Test room description'
      };

      const response = await request(app)
        .post('/api/rooms')
        .send(roomData)
        .expect(401);

      expect(response.body.success).toBe(false);
    });

    test('should validate room data', async () => {
      const response = await request(app)
        .post('/api/rooms')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          description: 'Missing name'
        })
        .expect(422);

      expect(response.body.success).toBe(false);
    });
  });

  describe('GET /api/rooms/:id', () => {
    let roomId;

    beforeEach(async () => {
      // Create a test room
      const createResponse = await request(app)
        .post('/api/rooms')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          name: 'Test Room for Get',
          description: 'Test description'
        });

      roomId = createResponse.body.data.id;
    });

    test('should return room details', async () => {
      const response = await request(app)
        .get(`/api/rooms/${roomId}`)
        .expect(200);

      expect(response.body.success).toBe(true);
      expect(response.body.data.id).toBe(roomId);
    });

    test('should return 404 for non-existent room', async () => {
      const response = await request(app)
        .get('/api/rooms/non-existent')
        .expect(404);

      expect(response.body.success).toBe(false);
    });
  });

  describe('PUT /api/rooms/:id', () => {
    let roomId;

    beforeEach(async () => {
      const createResponse = await request(app)
        .post('/api/rooms')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          name: 'Room to Update',
          description: 'Original description'
        });

      roomId = createResponse.body.data.id;
    });

    test('should update room with authentication', async () => {
      const updateData = {
        name: 'Updated Room Name',
        description: 'Updated description'
      };

      const response = await request(app)
        .put(`/api/rooms/${roomId}`)
        .set('Authorization', `Bearer ${authToken}`)
        .send(updateData)
        .expect(200);

      expect(response.body.success).toBe(true);
      expect(response.body.data.name).toBe('Updated Room Name');
    });

    test('should reject update without authentication', async () => {
      const response = await request(app)
        .put(`/api/rooms/${roomId}`)
        .send({ name: 'New Name' })
        .expect(401);

      expect(response.body.success).toBe(false);
    });
  });

  describe('DELETE /api/rooms/:id', () => {
    let roomId;
    let adminToken;

    beforeEach(async () => {
      // Get admin token (only admins can delete)
      const adminLogin = await request(app)
        .post('/api/auth/jwt/login')
        .send({
          email: 'admin@example.com',
          password: 'password'
        });

      adminToken = adminLogin.body.data.token;

      // Create room to delete
      const createResponse = await request(app)
        .post('/api/rooms')
        .set('Authorization', `Bearer ${adminToken}`)
        .send({
          name: 'Room to Delete',
          description: 'Will be deleted'
        });

      roomId = createResponse.body.data.id;
    });

    test('should delete room as admin', async () => {
      const response = await request(app)
        .delete(`/api/rooms/${roomId}`)
        .set('Authorization', `Bearer ${adminToken}`)
        .expect(204);
    });

    test('should reject deletion by regular user', async () => {
      const response = await request(app)
        .delete(`/api/rooms/${roomId}`)
        .set('Authorization', `Bearer ${authToken}`)
        .expect(403);

      expect(response.body.success).toBe(false);
    });
  });
});
```

### **Rate Limiting Tests**

**tests/integration/rateLimiting.test.js**
```javascript
const request = require('supertest');
const app = require('../../src/app');

describe('Rate Limiting', () => {
  describe('Auth endpoint rate limiting', () => {
    test('should allow normal login attempts', async () => {
      const loginData = {
        email: 'admin@example.com',
        password: 'wrongpassword'
      };

      // First few attempts should go through
      for (let i = 0; i < 3; i++) {
        await request(app)
          .post('/api/auth/jwt/login')
          .send(loginData)
          .expect(401); // Wrong password, but not rate limited
      }
    });

    test('should rate limit excessive login attempts', async () => {
      const loginData = {
        email: 'admin@example.com',
        password: 'wrongpassword'
      };

      // Exhaust the rate limit (5 attempts in 15 minutes)
      for (let i = 0; i < 5; i++) {
        await request(app)
          .post('/api/auth/jwt/login')
          .send(loginData)
          .expect(401);
      }

      // 6th attempt should be rate limited
      const response = await request(app)
        .post('/api/auth/jwt/login')
        .send(loginData)
        .expect(429);

      expect(response.body.error).toContain('Too many');
    }, 10000);
  });

  describe('API rate limiting', () => {
    test('should include rate limit headers', async () => {
      const response = await request(app)
        .get('/api/rooms')
        .expect(200);

      expect(response.headers['x-ratelimit-limit']).toBeDefined();
      expect(response.headers['x-ratelimit-remaining']).toBeDefined();
    });
  });
});
```

### **Package.json Test Scripts**

**Update package.json:**
```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:unit": "jest tests/unit",
    "test:integration": "jest tests/integration",
    "test:e2e": "jest tests/e2e",
    "test:ci": "jest --ci --coverage --watchAll=false"
  }
}
```

---

## 🔵 Go Testing Implementation

### **Testing Structure**

```
analytics-service/
├── internal/
│   ├── handlers/
│   │   ├── stats.go
│   │   └── stats_test.go
│   ├── services/
│   │   ├── stats_service.go
│   │   └── stats_service_test.go
│   └── middleware/
│       ├── auth.go
│       └── auth_test.go
└── tests/
    ├── integration/
    └── testdata/
```

### **Unit Tests**

**internal/services/stats_service_test.go**
```go
package services

import (
    "analytics-service/internal/models"
    "testing"
    "time"
)

func TestStatsService_GetRoomStats(t *testing.T) {
    service := NewStatsService()
    
    // Test existing room
    stats, err := service.GetRoomStats("room_general")
    if err != nil {
        t.Errorf("Expected no error, got %v", err)
    }
    
    if stats.RoomID != "room_general" {
        t.Errorf("Expected room_general, got %s", stats.RoomID)
    }
    
    // Test non-existent room
    _, err = service.GetRoomStats("non_existent")
    if err == nil {
        t.Error("Expected error for non-existent room")
    }
}

func TestStatsService_GetUserStats(t *testing.T) {
    service := NewStatsService()
    
    // Test existing user
    stats, err := service.GetUserStats("user_1")
    if err != nil {
        t.Errorf("Expected no error, got %v", err)
    }
    
    if stats.UserID != "user_1" {
        t.Errorf("Expected user_1, got %s", stats.UserID)
    }
    
    if stats.MessagesSent < 0 {
        t.Errorf("Expected non-negative messages, got %d", stats.MessagesSent)
    }
    
    // Test non-existent user
    _, err = service.GetUserStats("non_existent")
    if err == nil {
        t.Error("Expected error for non-existent user")
    }
}

func TestStatsService_UpdateRoomStats(t *testing.T) {
    service := NewStatsService()
    
    // Update existing room
    service.UpdateRoomStats("room_general", 500, 25)
    
    stats, err := service.GetRoomStats("room_general")
    if err != nil {
        t.Errorf("Expected no error, got %v", err)
    }
    
    if stats.MessageCount != 500 {
        t.Errorf("Expected 500 messages, got %d", stats.MessageCount)
    }
    
    if stats.UserCount != 25 {
        t.Errorf("Expected 25 users, got %d", stats.UserCount)
    }
    
    // Check that LastActivity was updated recently
    timeDiff := time.Since(stats.LastActivity)
    if timeDiff > time.Second {
        t.Errorf("LastActivity not updated recently: %v", timeDiff)
    }
}

func TestStatsService_GetTopActiveRooms(t *testing.T) {
    service := NewStatsService()
    
    // Test with limit
    topRooms := service.GetTopActiveRooms(3)
    
    if len(topRooms) > 3 {
        t.Errorf("Expected at most 3 rooms, got %d", len(topRooms))
    }
    
    // Verify sorting (descending by message count)
    for i := 1; i < len(topRooms); i++ {
        if topRooms[i-1].MessageCount < topRooms[i].MessageCount {
            t.Error("Rooms not sorted by message count (descending)")
        }
    }
    
    // Test with high limit
    allRooms := service.GetTopActiveRooms(100)
    if len(allRooms) == 0 {
        t.Error("Expected some rooms")
    }
}

// Benchmark tests
func BenchmarkStatsService_GetRoomStats(b *testing.B) {
    service := NewStatsService()
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _, _ = service.GetRoomStats("room_general")
    }
}

func BenchmarkStatsService_GetTopActiveRooms(b *testing.B) {
    service := NewStatsService()
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        _ = service.GetTopActiveRooms(10)
    }
}
```

### **Integration Tests**

**tests/integration/api_test.go**
```go
package integration

import (
    "analytics-service/internal/handlers"
    "analytics-service/internal/middleware"
    "analytics-service/internal/services"
    "encoding/json"
    "net/http"
    "net/http/httptest"
    "os"
    "testing"

    "github.com/gin-gonic/gin"
    "github.com/stretchr/testify/assert"
)

func setupTestRouter() *gin.Engine {
    gin.SetMode(gin.TestMode)
    
    // Initialize services
    statsService := services.NewStatsService()
    
    // Initialize handlers
    statsHandler := handlers.NewStatsHandler(statsService)
    
    router := gin.New()
    
    // Add middleware
    router.Use(middleware.CORS())
    
    // Routes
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
    
    return router
}

func TestStatsAPI(t *testing.T) {
    router := setupTestRouter()
    
    t.Run("GET /stats/overview", func(t *testing.T) {
        req := httptest.NewRequest("GET", "/api/v1/stats/overview", nil)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusOK, resp.Code)
        
        var response map[string]interface{}
        err := json.Unmarshal(resp.Body.Bytes(), &response)
        assert.NoError(t, err)
        
        assert.True(t, response["success"].(bool))
        assert.NotNil(t, response["data"])
        
        data := response["data"].(map[string]interface{})
        assert.Contains(t, data, "total_rooms")
        assert.Contains(t, data, "active_rooms")
        assert.Contains(t, data, "total_messages")
    })
    
    t.Run("GET /stats/rooms/top", func(t *testing.T) {
        req := httptest.NewRequest("GET", "/api/v1/stats/rooms/top?limit=5", nil)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusOK, resp.Code)
        
        var response map[string]interface{}
        err := json.Unmarshal(resp.Body.Bytes(), &response)
        assert.NoError(t, err)
        
        assert.True(t, response["success"].(bool))
        
        data := response["data"].([]interface{})
        assert.LessOrEqual(t, len(data), 5)
        
        // Verify data structure
        if len(data) > 0 {
            room := data[0].(map[string]interface{})
            assert.Contains(t, room, "room_id")
            assert.Contains(t, room, "message_count")
            assert.Contains(t, room, "user_count")
        }
    })
    
    t.Run("GET /stats/rooms/:id - existing room", func(t *testing.T) {
        req := httptest.NewRequest("GET", "/api/v1/stats/rooms/room_general", nil)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusOK, resp.Code)
        
        var response map[string]interface{}
        err := json.Unmarshal(resp.Body.Bytes(), &response)
        assert.NoError(t, err)
        
        assert.True(t, response["success"].(bool))
        
        data := response["data"].(map[string]interface{})
        assert.Equal(t, "room_general", data["room_id"])
    })
    
    t.Run("GET /stats/rooms/:id - non-existent room", func(t *testing.T) {
        req := httptest.NewRequest("GET", "/api/v1/stats/rooms/non_existent", nil)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusNotFound, resp.Code)
        
        var response map[string]interface{}
        err := json.Unmarshal(resp.Body.Bytes(), &response)
        assert.NoError(t, err)
        
        assert.False(t, response["success"].(bool))
        assert.Equal(t, "Room not found", response["error"])
    })
    
    t.Run("GET /stats/users/:id - existing user", func(t *testing.T) {
        req := httptest.NewRequest("GET", "/api/v1/stats/users/user_1", nil)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusOK, resp.Code)
        
        var response map[string]interface{}
        err := json.Unmarshal(resp.Body.Bytes(), &response)
        assert.NoError(t, err)
        
        assert.True(t, response["success"].(bool))
        
        data := response["data"].(map[string]interface{})
        assert.Equal(t, "user_1", data["user_id"])
        assert.GreaterOrEqual(t, data["messages_sent"], float64(0))
    })
    
    t.Run("GET /stats/users/:id - non-existent user", func(t *testing.T) {
        req := httptest.NewRequest("GET", "/api/v1/stats/users/non_existent", nil)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusNotFound, resp.Code)
    })
}

func TestCORSMiddleware(t *testing.T) {
    router := setupTestRouter()
    
    req := httptest.NewRequest("OPTIONS", "/api/v1/stats/overview", nil)
    req.Header.Set("Origin", "http://localhost:3000")
    resp := httptest.NewRecorder()
    
    router.ServeHTTP(resp, req)
    
    assert.Equal(t, http.StatusOK, resp.Code)
    assert.Equal(t, "*", resp.Header().Get("Access-Control-Allow-Origin"))
    assert.Contains(t, resp.Header().Get("Access-Control-Allow-Methods"), "GET")
}

func TestInvalidRoutes(t *testing.T) {
    router := setupTestRouter()
    
    testCases := []struct {
        method string
        path   string
        expectedCode int
    }{
        {"GET", "/api/v1/invalid", http.StatusNotFound},
        {"POST", "/api/v1/stats/overview", http.StatusMethodNotAllowed},
        {"PUT", "/api/v1/stats/rooms/test", http.StatusMethodNotAllowed},
    }
    
    for _, tc := range testCases {
        t.Run(tc.method+" "+tc.path, func(t *testing.T) {
            req := httptest.NewRequest(tc.method, tc.path, nil)
            resp := httptest.NewRecorder()
            
            router.ServeHTTP(resp, req)
            
            assert.Equal(t, tc.expectedCode, resp.Code)
        })
    }
}
```

### **Authentication Tests**

**internal/middleware/auth_test.go**
```go
package middleware

import (
    "net/http"
    "net/http/httptest"
    "testing"
    "time"

    "github.com/gin-gonic/gin"
    "github.com/golang-jwt/jwt/v4"
    "github.com/stretchr/testify/assert"
)

func TestAuthMiddleware(t *testing.T) {
    gin.SetMode(gin.TestMode)
    
    authMiddleware := NewAuthMiddleware("test-secret")
    
    // Helper function to create test token
    createTestToken := func(claims JWTClaims) string {
        token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
        tokenString, _ := token.SignedString([]byte("test-secret"))
        return tokenString
    }
    
    t.Run("Valid token", func(t *testing.T) {
        claims := JWTClaims{
            ID:    "user123",
            Email: "test@example.com",
            Name:  "Test User",
            Role:  "user",
            RegisteredClaims: jwt.RegisteredClaims{
                ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
            },
        }
        
        token := createTestToken(claims)
        
        router := gin.New()
        router.Use(authMiddleware.RequireAuth())
        router.GET("/protected", func(c *gin.Context) {
            user, _ := c.Get("user")
            userClaims := user.(*JWTClaims)
            c.JSON(200, gin.H{"user_id": userClaims.ID})
        })
        
        req := httptest.NewRequest("GET", "/protected", nil)
        req.Header.Set("Authorization", "Bearer "+token)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusOK, resp.Code)
    })
    
    t.Run("Missing authorization header", func(t *testing.T) {
        router := gin.New()
        router.Use(authMiddleware.RequireAuth())
        router.GET("/protected", func(c *gin.Context) {
            c.JSON(200, gin.H{"message": "success"})
        })
        
        req := httptest.NewRequest("GET", "/protected", nil)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusUnauthorized, resp.Code)
    })
    
    t.Run("Invalid token format", func(t *testing.T) {
        router := gin.New()
        router.Use(authMiddleware.RequireAuth())
        router.GET("/protected", func(c *gin.Context) {
            c.JSON(200, gin.H{"message": "success"})
        })
        
        req := httptest.NewRequest("GET", "/protected", nil)
        req.Header.Set("Authorization", "InvalidFormat")
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusUnauthorized, resp.Code)
    })
    
    t.Run("Expired token", func(t *testing.T) {
        claims := JWTClaims{
            ID:    "user123",
            Email: "test@example.com",
            Name:  "Test User",
            Role:  "user",
            RegisteredClaims: jwt.RegisteredClaims{
                ExpiresAt: jwt.NewNumericDate(time.Now().Add(-time.Hour)), // Expired
            },
        }
        
        token := createTestToken(claims)
        
        router := gin.New()
        router.Use(authMiddleware.RequireAuth())
        router.GET("/protected", func(c *gin.Context) {
            c.JSON(200, gin.H{"message": "success"})
        })
        
        req := httptest.NewRequest("GET", "/protected", nil)
        req.Header.Set("Authorization", "Bearer "+token)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusUnauthorized, resp.Code)
    })
    
    t.Run("Role authorization - sufficient role", func(t *testing.T) {
        claims := JWTClaims{
            ID:   "admin123",
            Role: "admin",
            RegisteredClaims: jwt.RegisteredClaims{
                ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
            },
        }
        
        token := createTestToken(claims)
        
        router := gin.New()
        router.Use(authMiddleware.RequireAuth())
        router.Use(authMiddleware.RequireRole([]string{"admin", "moderator"}))
        router.GET("/admin", func(c *gin.Context) {
            c.JSON(200, gin.H{"message": "admin access"})
        })
        
        req := httptest.NewRequest("GET", "/admin", nil)
        req.Header.Set("Authorization", "Bearer "+token)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusOK, resp.Code)
    })
    
    t.Run("Role authorization - insufficient role", func(t *testing.T) {
        claims := JWTClaims{
            ID:   "user123",
            Role: "user",
            RegisteredClaims: jwt.RegisteredClaims{
                ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
            },
        }
        
        token := createTestToken(claims)
        
        router := gin.New()
        router.Use(authMiddleware.RequireAuth())
        router.Use(authMiddleware.RequireRole([]string{"admin"}))
        router.GET("/admin", func(c *gin.Context) {
            c.JSON(200, gin.H{"message": "admin access"})
        })
        
        req := httptest.NewRequest("GET", "/admin", nil)
        req.Header.Set("Authorization", "Bearer "+token)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusForbidden, resp.Code)
    })
    
    t.Run("Optional authentication - with token", func(t *testing.T) {
        claims := JWTClaims{
            ID:   "user123",
            Role: "user",
            RegisteredClaims: jwt.RegisteredClaims{
                ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
            },
        }
        
        token := createTestToken(claims)
        
        router := gin.New()
        router.Use(authMiddleware.OptionalAuth())
        router.GET("/public", func(c *gin.Context) {
            user, exists := c.Get("user")
            if exists {
                userClaims := user.(*JWTClaims)
                c.JSON(200, gin.H{"user_id": userClaims.ID})
            } else {
                c.JSON(200, gin.H{"user_id": nil})
            }
        })
        
        req := httptest.NewRequest("GET", "/public", nil)
        req.Header.Set("Authorization", "Bearer "+token)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusOK, resp.Code)
    })
    
    t.Run("Optional authentication - without token", func(t *testing.T) {
        router := gin.New()
        router.Use(authMiddleware.OptionalAuth())
        router.GET("/public", func(c *gin.Context) {
            _, exists := c.Get("user")
            c.JSON(200, gin.H{"has_user": exists})
        })
        
        req := httptest.NewRequest("GET", "/public", nil)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
        
        assert.Equal(t, http.StatusOK, resp.Code)
    })
}

// Benchmark tests
func BenchmarkAuthMiddleware_ValidToken(b *testing.B) {
    gin.SetMode(gin.TestMode)
    
    authMiddleware := NewAuthMiddleware("test-secret")
    
    claims := JWTClaims{
        ID:   "user123",
        Role: "user",
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(time.Hour)),
        },
    }
    
    token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
    tokenString, _ := token.SignedString([]byte("test-secret"))
    
    router := gin.New()
    router.Use(authMiddleware.RequireAuth())
    router.GET("/test", func(c *gin.Context) {
        c.Status(200)
    })
    
    b.ResetTimer()
    
    for i := 0; i < b.N; i++ {
        req := httptest.NewRequest("GET", "/test", nil)
        req.Header.Set("Authorization", "Bearer "+tokenString)
        resp := httptest.NewRecorder()
        
        router.ServeHTTP(resp, req)
    }
}
```

### **Test Configuration**

**Create go.mod test dependencies:**
```bash
go get -t github.com/stretchr/testify/assert
go get -t github.com/stretchr/testify/mock
```

### **Test Running Commands**

```bash
# Run all tests
go test ./...

# Run tests with coverage
go test -cover ./...

# Run tests with detailed coverage
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out

# Run specific package tests
go test ./internal/services/

# Run benchmarks
go test -bench=. ./...

# Run tests with race detection
go test -race ./...

# Verbose output
go test -v ./...
```

---

## 🔄 Test Automation & CI/CD

### **GitHub Actions Workflow**

**.github/workflows/test.yml**
```yaml
name: Test Suite

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test-nodejs:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        node-version: [18, 20]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Use Node.js ${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: ${{ matrix.node-version }}
        cache: 'npm'
        cache-dependency-path: chat-service/package-lock.json
    
    - name: Install dependencies
      working-directory: ./chat-service
      run: npm ci
    
    - name: Run linting
      working-directory: ./chat-service
      run: npm run lint
    
    - name: Run tests
      working-directory: ./chat-service
      run: npm run test:ci
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        file: ./chat-service/coverage/lcov.info
        flags: nodejs
        name: nodejs-${{ matrix.node-version }}

  test-go:
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        go-version: [1.19, 1.21]
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Go
      uses: actions/setup-go@v3
      with:
        go-version: ${{ matrix.go-version }}
    
    - name: Cache Go modules
      uses: actions/cache@v3
      with:
        path: ~/go/pkg/mod
        key: ${{ runner.os }}-go-${{ hashFiles('**/go.sum') }}
        restore-keys: |
          ${{ runner.os }}-go-
    
    - name: Install dependencies
      working-directory: ./analytics-service
      run: go mod download
    
    - name: Run vet
      working-directory: ./analytics-service
      run: go vet ./...
    
    - name: Run tests
      working-directory: ./analytics-service
      run: go test -race -coverprofile=coverage.out ./...
    
    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v3
      with:
        file: ./analytics-service/coverage.out
        flags: go
        name: go-${{ matrix.go-version }}

  integration-tests:
    runs-on: ubuntu-latest
    needs: [test-nodejs, test-go]
    
    services:
      redis:
        image: redis:alpine
        ports:
          - 6379:6379
      
      postgres:
        image: postgres:14
        env:
          POSTGRES_PASSWORD: testpass
          POSTGRES_USER: testuser
          POSTGRES_DB: testdb
        ports:
          - 5432:5432
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: 18
        cache: 'npm'
        cache-dependency-path: chat-service/package-lock.json
    
    - name: Set up Go
      uses: actions/setup-go@v3
      with:
        go-version: 1.21
    
    - name: Install Node.js dependencies
      working-directory: ./chat-service
      run: npm ci
    
    - name: Install Go dependencies
      working-directory: ./analytics-service
      run: go mod download
    
    - name: Run integration tests
      env:
        REDIS_URL: redis://localhost:6379
        DATABASE_URL: postgres://testuser:testpass@localhost:5432/testdb
      run: |
        cd chat-service && npm run test:integration &
        cd analytics-service && go test ./tests/integration/... &
        wait
```

### **Pre-commit Hooks**

**.pre-commit-config.yaml**
```yaml
repos:
  - repo: local
    hooks:
      - id: nodejs-test
        name: Node.js Tests
        entry: bash -c 'cd chat-service && npm test'
        language: system
        pass_filenames: false
        
      - id: go-test
        name: Go Tests
        entry: bash -c 'cd analytics-service && go test ./...'
        language: system
        pass_filenames: false
        
      - id: nodejs-lint
        name: Node.js Linting
        entry: bash -c 'cd chat-service && npm run lint'
        language: system
        pass_filenames: false
        
      - id: go-fmt
        name: Go Formatting
        entry: bash -c 'cd analytics-service && go fmt ./...'
        language: system
        pass_filenames: false
```

---

## 📊 Test Coverage Analysis

### **Node.js Coverage Report**
```bash
# Generate detailed coverage report
npm run test:coverage

# Open HTML coverage report
open coverage/lcov-report/index.html
```

### **Go Coverage Report**
```bash
# Generate coverage report
go test -coverprofile=coverage.out ./...

# View coverage by function
go tool cover -func=coverage.out

# Generate HTML coverage report
go tool cover -html=coverage.out -o coverage.html
```

### **Coverage Targets**
```
Unit Tests:     > 90% coverage
Integration:    > 80% coverage  
Critical paths: 100% coverage
```

---

## ✅ Implementation Checklist

- [ ] Unit tests for all services and utilities
- [ ] Integration tests for all API endpoints
- [ ] Authentication and authorization tests
- [ ] Rate limiting tests
- [ ] Input validation tests
- [ ] Error handling tests
- [ ] Performance benchmarks
- [ ] Coverage reports generated
- [ ] CI/CD pipeline configured
- [ ] Pre-commit hooks working

---

## 🚀 Next Steps

Navigate to `../03-websocket-realtime/02-nodejs-websocket/` to implement WebSocket functionality.

---

## 🎯 Key Takeaways

1. **Test pyramid principle** - More unit tests, fewer E2E tests
2. **Test early and often** - Catch bugs before they reach production
3. **Coverage matters** - But quality over quantity
4. **Automation is crucial** - CI/CD prevents regression
5. **Both languages excel** - Node.js with Jest, Go with built-in testing