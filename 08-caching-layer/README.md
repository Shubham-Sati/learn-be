# ⚡ Caching Layer with Redis

## 🎯 Learning Objectives
- Implement Redis caching in Node.js and Go
- Understand caching patterns (Cache-Aside, Write-Through, Write-Behind)
- Learn cache invalidation strategies
- Optimize performance with intelligent caching
- Handle cache failures and fallbacks

## 🚀 What We'll Build

Comprehensive caching system:
- **Cache-Aside Pattern** - Manual cache management
- **Session Storage** - Redis-based sessions
- **Real-time Data** - WebSocket connection caching
- **Query Caching** - Database query optimization
- **Cache Analytics** - Performance monitoring

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Application │───►│    Redis    │    │ PostgreSQL  │
│             │    │   Cache     │◄──►│  Database   │
│ 1. Check    │    │             │    │             │
│ 2. Miss →   │    │ • Sessions  │    │ • Users     │
│ 3. Query DB │    │ • Messages  │    │ • Messages  │
│ 4. Cache    │    │ • Stats     │    │ • Analytics │
└─────────────┘    └─────────────┘    └─────────────┘
```

---

## 🎓 Caching Patterns Comparison

### **Cache-Aside (Lazy Loading)**

**How it works:**
```
1. Application checks cache
2. Cache miss → Query database
3. Store result in cache
4. Return data to user
```

**Pros:**
- ✅ **Simple to implement**
- ✅ **Cache only what's needed**
- ✅ **Resilient to cache failures**

**Cons:**
- ❌ **Cache miss penalty**
- ❌ **Potential stale data**

### **Write-Through**

**How it works:**
```
1. Application writes to cache
2. Cache synchronously writes to database
3. Return success to application
```

**Pros:**
- ✅ **Always consistent**
- ✅ **Fast reads**

**Cons:**
- ❌ **Slower writes**
- ❌ **Cache everything**

### **Write-Behind (Write-Back)**

**How it works:**
```
1. Application writes to cache
2. Cache asynchronously writes to database
3. Return success immediately
```

**Pros:**
- ✅ **Fast writes**
- ✅ **Batched database operations**

**Cons:**
- ❌ **Risk of data loss**
- ❌ **Complex implementation**

---

## 🔴 Redis Setup & Configuration

### **Redis Installation**

**Docker Compose (Recommended):**
```yaml
# docker-compose.yml
version: '3.8'
services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    environment:
      - REDIS_PASSWORD=yourpassword
    restart: unless-stopped

  redis-commander:
    image: rediscommander/redis-commander:latest
    environment:
      - REDIS_HOSTS=local:redis:6379
    ports:
      - "8081:8081"
    depends_on:
      - redis

volumes:
  redis_data:
```

**Production Redis Configuration:**
```conf
# redis.conf
maxmemory 2gb
maxmemory-policy allkeys-lru
appendonly yes
appendfsync everysec
save 900 1
save 300 10
save 60 10000
tcp-keepalive 300
timeout 300
```

---

## 🟢 Node.js Redis Implementation

### **Redis Connection Manager**

**src/config/redis.js**
```javascript
const redis = require('redis');
const { promisify } = require('util');

class RedisManager {
  constructor() {
    this.client = null;
    this.publisher = null;
    this.subscriber = null;
    this.isConnected = false;
  }

  async connect() {
    try {
      // Main client for caching
      this.client = redis.createClient({
        url: process.env.REDIS_URL || 'redis://localhost:6379',
        password: process.env.REDIS_PASSWORD,
        retry_strategy: (options) => {
          if (options.error && options.error.code === 'ECONNREFUSED') {
            console.error('Redis connection refused');
            return new Error('Redis connection refused');
          }
          if (options.total_retry_time > 1000 * 60 * 60) {
            console.error('Redis retry time exhausted');
            return new Error('Retry time exhausted');
          }
          if (options.attempt > 10) {
            return undefined;
          }
          // Exponential backoff
          return Math.min(options.attempt * 100, 3000);
        }
      });

      // Separate clients for pub/sub
      this.publisher = redis.createClient({
        url: process.env.REDIS_URL || 'redis://localhost:6379',
        password: process.env.REDIS_PASSWORD
      });

      this.subscriber = redis.createClient({
        url: process.env.REDIS_URL || 'redis://localhost:6379',
        password: process.env.REDIS_PASSWORD
      });

      // Connection event handlers
      this.client.on('connect', () => {
        console.log('Redis client connected');
        this.isConnected = true;
      });

      this.client.on('error', (err) => {
        console.error('Redis client error:', err);
        this.isConnected = false;
      });

      this.client.on('ready', () => {
        console.log('Redis client ready');
      });

      this.client.on('end', () => {
        console.log('Redis client disconnected');
        this.isConnected = false;
      });

      await this.client.connect();
      await this.publisher.connect();
      await this.subscriber.connect();

      console.log('All Redis clients connected successfully');
      return true;
    } catch (error) {
      console.error('Redis connection failed:', error);
      throw error;
    }
  }

  async disconnect() {
    try {
      if (this.client) await this.client.quit();
      if (this.publisher) await this.publisher.quit();
      if (this.subscriber) await this.subscriber.quit();
      
      this.isConnected = false;
      console.log('Redis clients disconnected');
    } catch (error) {
      console.error('Error disconnecting from Redis:', error);
      throw error;
    }
  }

  getClient() {
    if (!this.client || !this.isConnected) {
      throw new Error('Redis not connected');
    }
    return this.client;
  }

  getPublisher() {
    if (!this.publisher) {
      throw new Error('Redis publisher not connected');
    }
    return this.publisher;
  }

  getSubscriber() {
    if (!this.subscriber) {
      throw new Error('Redis subscriber not connected');
    }
    return this.subscriber;
  }

  async healthCheck() {
    try {
      if (!this.client) {
        return { status: 'disconnected', error: 'Client not initialized' };
      }

      const pong = await this.client.ping();
      const info = await this.client.info('memory');
      
      return {
        status: 'healthy',
        ping: pong,
        connected: this.isConnected,
        memory_info: info
      };
    } catch (error) {
      return {
        status: 'unhealthy',
        error: error.message
      };
    }
  }
}

module.exports = new RedisManager();
```

### **Cache Service Implementation**

**src/services/CacheService.js**
```javascript
const RedisManager = require('../config/redis');

class CacheService {
  constructor() {
    this.defaultTTL = 3600; // 1 hour
    this.prefix = 'chat:';
  }

  // Generate cache key with prefix
  getKey(key) {
    return `${this.prefix}${key}`;
  }

  // Set cache with TTL
  async set(key, value, ttl = this.defaultTTL) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      if (typeof value === 'object') {
        value = JSON.stringify(value);
      }

      await client.setEx(cacheKey, ttl, value);
      console.log(`Cache set: ${cacheKey} (TTL: ${ttl}s)`);
      return true;
    } catch (error) {
      console.error('Cache set error:', error);
      return false;
    }
  }

  // Get from cache
  async get(key) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      const value = await client.get(cacheKey);
      if (!value) return null;

      // Try to parse as JSON, return as string if failed
      try {
        return JSON.parse(value);
      } catch {
        return value;
      }
    } catch (error) {
      console.error('Cache get error:', error);
      return null;
    }
  }

  // Delete from cache
  async del(key) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      const result = await client.del(cacheKey);
      console.log(`Cache deleted: ${cacheKey}`);
      return result > 0;
    } catch (error) {
      console.error('Cache delete error:', error);
      return false;
    }
  }

  // Check if key exists
  async exists(key) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      return await client.exists(cacheKey) === 1;
    } catch (error) {
      console.error('Cache exists error:', error);
      return false;
    }
  }

  // Set with hash (for complex objects)
  async hset(key, field, value, ttl = this.defaultTTL) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      if (typeof value === 'object') {
        value = JSON.stringify(value);
      }

      await client.hSet(cacheKey, field, value);
      await client.expire(cacheKey, ttl);
      
      return true;
    } catch (error) {
      console.error('Cache hset error:', error);
      return false;
    }
  }

  // Get from hash
  async hget(key, field) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      const value = await client.hGet(cacheKey, field);
      if (!value) return null;

      try {
        return JSON.parse(value);
      } catch {
        return value;
      }
    } catch (error) {
      console.error('Cache hget error:', error);
      return null;
    }
  }

  // Get all fields from hash
  async hgetall(key) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      const result = await client.hGetAll(cacheKey);
      
      // Parse JSON values
      const parsed = {};
      for (const [field, value] of Object.entries(result)) {
        try {
          parsed[field] = JSON.parse(value);
        } catch {
          parsed[field] = value;
        }
      }
      
      return parsed;
    } catch (error) {
      console.error('Cache hgetall error:', error);
      return {};
    }
  }

  // Increment counter
  async incr(key, ttl = this.defaultTTL) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      const value = await client.incr(cacheKey);
      
      // Set TTL only on first increment
      if (value === 1) {
        await client.expire(cacheKey, ttl);
      }
      
      return value;
    } catch (error) {
      console.error('Cache incr error:', error);
      return 0;
    }
  }

  // Add to set
  async sadd(key, ...members) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      return await client.sAdd(cacheKey, members.map(m => 
        typeof m === 'object' ? JSON.stringify(m) : m
      ));
    } catch (error) {
      console.error('Cache sadd error:', error);
      return 0;
    }
  }

  // Remove from set
  async srem(key, ...members) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      return await client.sRem(cacheKey, members.map(m => 
        typeof m === 'object' ? JSON.stringify(m) : m
      ));
    } catch (error) {
      console.error('Cache srem error:', error);
      return 0;
    }
  }

  // Get all set members
  async smembers(key) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      const members = await client.sMembers(cacheKey);
      
      return members.map(member => {
        try {
          return JSON.parse(member);
        } catch {
          return member;
        }
      });
    } catch (error) {
      console.error('Cache smembers error:', error);
      return [];
    }
  }

  // Check if member exists in set
  async sismember(key, member) {
    try {
      const client = RedisManager.getClient();
      const cacheKey = this.getKey(key);
      
      const memberStr = typeof member === 'object' ? JSON.stringify(member) : member;
      return await client.sIsMember(cacheKey, memberStr);
    } catch (error) {
      console.error('Cache sismember error:', error);
      return false;
    }
  }

  // Clear cache by pattern
  async clearPattern(pattern) {
    try {
      const client = RedisManager.getClient();
      const searchPattern = this.getKey(pattern);
      
      const keys = await client.keys(searchPattern);
      if (keys.length > 0) {
        await client.del(keys);
        console.log(`Cleared ${keys.length} cache keys matching pattern: ${searchPattern}`);
      }
      
      return keys.length;
    } catch (error) {
      console.error('Cache clear pattern error:', error);
      return 0;
    }
  }

  // Get cache statistics
  async getStats() {
    try {
      const client = RedisManager.getClient();
      const info = await client.info();
      
      const stats = {};
      const lines = info.split('\r\n');
      
      for (const line of lines) {
        if (line.includes(':')) {
          const [key, value] = line.split(':');
          stats[key] = value;
        }
      }
      
      return {
        memory_used: stats.used_memory_human,
        memory_peak: stats.used_memory_peak_human,
        connected_clients: parseInt(stats.connected_clients),
        total_commands_processed: parseInt(stats.total_commands_processed),
        keyspace_hits: parseInt(stats.keyspace_hits),
        keyspace_misses: parseInt(stats.keyspace_misses),
        hit_rate: stats.keyspace_hits / (stats.keyspace_hits + stats.keyspace_misses)
      };
    } catch (error) {
      console.error('Cache stats error:', error);
      return {};
    }
  }
}

module.exports = new CacheService();
```

### **Cached Repository Implementation**

**src/repositories/CachedRoomRepository.js**
```javascript
const RoomRepository = require('./RoomRepository');
const CacheService = require('../services/CacheService');

class CachedRoomRepository extends RoomRepository {
  constructor() {
    super();
    this.cacheTTL = {
      room: 3600,        // 1 hour
      list: 300,         // 5 minutes
      stats: 1800        // 30 minutes
    };
  }

  // Cache-aside pattern for room details
  async findById(id, userId = null) {
    const cacheKey = `room:${id}:${userId || 'anonymous'}`;
    
    // Try cache first
    let room = await CacheService.get(cacheKey);
    if (room) {
      console.log(`Cache hit: ${cacheKey}`);
      return room;
    }

    // Cache miss - fetch from database
    console.log(`Cache miss: ${cacheKey}`);
    room = await super.findById(id, userId);
    
    if (room) {
      // Cache the result
      await CacheService.set(cacheKey, room, this.cacheTTL.room);
    }
    
    return room;
  }

  // Cached room listing with pagination
  async list(options = {}) {
    const cacheKey = `rooms:list:${JSON.stringify(options)}`;
    
    // Try cache first
    let result = await CacheService.get(cacheKey);
    if (result) {
      console.log(`Cache hit: ${cacheKey}`);
      return result;
    }

    // Cache miss - fetch from database
    console.log(`Cache miss: ${cacheKey}`);
    result = await super.list(options);
    
    if (result) {
      // Cache for shorter time (lists change frequently)
      await CacheService.set(cacheKey, result, this.cacheTTL.list);
    }
    
    return result;
  }

  // Create room with cache invalidation
  async create(roomData) {
    const room = await super.create(roomData);
    
    if (room) {
      // Invalidate relevant caches
      await this.invalidateRoomCaches(room.id);
      await CacheService.clearPattern('rooms:list:*');
      
      // Pre-populate cache
      const cacheKey = `room:${room.id}:${room.created_by}`;
      await CacheService.set(cacheKey, room, this.cacheTTL.room);
    }
    
    return room;
  }

  // Update room with cache invalidation
  async update(id, updates) {
    const room = await super.update(id, updates);
    
    if (room) {
      // Invalidate all caches for this room
      await this.invalidateRoomCaches(id);
      await CacheService.clearPattern('rooms:list:*');
    }
    
    return room;
  }

  // Join room with cache updates
  async joinRoom(roomId, userId, role = 'member') {
    const membership = await super.joinRoom(roomId, userId, role);
    
    if (membership) {
      // Invalidate room cache (member count changed)
      await this.invalidateRoomCaches(roomId);
      
      // Update user's room membership cache
      await CacheService.sadd(`user:${userId}:rooms`, roomId);
    }
    
    return membership;
  }

  // Leave room with cache updates
  async leaveRoom(roomId, userId) {
    const result = await super.leaveRoom(roomId, userId);
    
    if (result) {
      // Invalidate room cache (member count changed)
      await this.invalidateRoomCaches(roomId);
      
      // Remove from user's room membership cache
      await CacheService.srem(`user:${userId}:rooms`, roomId);
    }
    
    return result;
  }

  // Helper method to invalidate all caches for a room
  async invalidateRoomCaches(roomId) {
    await CacheService.clearPattern(`room:${roomId}:*`);
    await CacheService.del(`room:${roomId}:stats`);
  }

  // Cache room statistics
  async getRoomStats(roomId) {
    const cacheKey = `room:${roomId}:stats`;
    
    let stats = await CacheService.get(cacheKey);
    if (stats) {
      return stats;
    }

    // Calculate stats from database
    const room = await this.findById(roomId);
    if (!room) return null;

    stats = {
      id: roomId,
      name: room.name,
      memberCount: room.member_count || 0,
      lastActivity: room.updated_at,
      cacheTimestamp: new Date()
    };

    await CacheService.set(cacheKey, stats, this.cacheTTL.stats);
    return stats;
  }

  // Bulk cache warm-up
  async warmCache(roomIds) {
    console.log(`Warming cache for ${roomIds.length} rooms`);
    
    const promises = roomIds.map(async (roomId) => {
      try {
        await this.findById(roomId);
        await this.getRoomStats(roomId);
      } catch (error) {
        console.error(`Failed to warm cache for room ${roomId}:`, error);
      }
    });

    await Promise.allSettled(promises);
    console.log('Cache warm-up completed');
  }
}

module.exports = CachedRoomRepository;
```

### **Session Storage with Redis**

**src/services/SessionService.js**
```javascript
const CacheService = require('./CacheService');

class SessionService {
  constructor() {
    this.sessionTTL = 24 * 60 * 60; // 24 hours
  }

  // Create user session
  async createSession(userId, sessionData = {}) {
    const sessionId = this.generateSessionId();
    const sessionKey = `session:${sessionId}`;

    const session = {
      userId,
      sessionId,
      createdAt: new Date(),
      lastAccessed: new Date(),
      ipAddress: sessionData.ipAddress,
      userAgent: sessionData.userAgent,
      ...sessionData
    };

    // Store session
    await CacheService.set(sessionKey, session, this.sessionTTL);
    
    // Add to user's active sessions
    await CacheService.sadd(`user:${userId}:sessions`, sessionId);

    return sessionId;
  }

  // Get session data
  async getSession(sessionId) {
    const sessionKey = `session:${sessionId}`;
    const session = await CacheService.get(sessionKey);

    if (session) {
      // Update last accessed time
      session.lastAccessed = new Date();
      await CacheService.set(sessionKey, session, this.sessionTTL);
    }

    return session;
  }

  // Update session data
  async updateSession(sessionId, updates) {
    const sessionKey = `session:${sessionId}`;
    const session = await CacheService.get(sessionKey);

    if (session) {
      Object.assign(session, updates);
      session.lastAccessed = new Date();
      await CacheService.set(sessionKey, session, this.sessionTTL);
    }

    return session;
  }

  // Delete session
  async deleteSession(sessionId) {
    const session = await this.getSession(sessionId);
    
    if (session) {
      // Remove from user's active sessions
      await CacheService.srem(`user:${session.userId}:sessions`, sessionId);
      
      // Delete session data
      await CacheService.del(`session:${sessionId}`);
    }

    return true;
  }

  // Get all user sessions
  async getUserSessions(userId) {
    const sessionIds = await CacheService.smembers(`user:${userId}:sessions`);
    
    const sessions = await Promise.all(
      sessionIds.map(async (sessionId) => {
        return await CacheService.get(`session:${sessionId}`);
      })
    );

    return sessions.filter(Boolean); // Remove null sessions
  }

  // Delete all user sessions (logout from all devices)
  async deleteAllUserSessions(userId) {
    const sessionIds = await CacheService.smembers(`user:${userId}:sessions`);
    
    await Promise.all(
      sessionIds.map(async (sessionId) => {
        await CacheService.del(`session:${sessionId}`);
      })
    );

    await CacheService.del(`user:${userId}:sessions`);
    return sessionIds.length;
  }

  // Clean up expired sessions
  async cleanupExpiredSessions() {
    // This would typically be handled by Redis TTL
    // But we can implement additional cleanup logic here
    console.log('Session cleanup completed');
  }

  // Generate secure session ID
  generateSessionId() {
    const crypto = require('crypto');
    return crypto.randomBytes(32).toString('hex');
  }

  // Get session statistics
  async getSessionStats() {
    try {
      const info = await CacheService.getStats();
      
      // Count active sessions (this is approximate)
      const sessionKeys = await CacheService.getClient().keys('chat:session:*');
      
      return {
        activeSessions: sessionKeys.length,
        cacheHitRate: info.hit_rate || 0,
        memoryUsed: info.memory_used
      };
    } catch (error) {
      console.error('Session stats error:', error);
      return {};
    }
  }
}

module.exports = new SessionService();
```

---

## 🔵 Go Redis Implementation

### **Redis Client Setup**

**internal/cache/redis_client.go**
```go
package cache

import (
    "context"
    "encoding/json"
    "fmt"
    "time"

    "github.com/go-redis/redis/v8"
)

type RedisClient struct {
    client *redis.Client
    ctx    context.Context
}

type Config struct {
    Addr     string
    Password string
    DB       int
    PoolSize int
}

func NewRedisClient(config *Config) *RedisClient {
    rdb := redis.NewClient(&redis.Options{
        Addr:         config.Addr,
        Password:     config.Password,
        DB:           config.DB,
        PoolSize:     config.PoolSize,
        DialTimeout:  5 * time.Second,
        ReadTimeout:  3 * time.Second,
        WriteTimeout: 3 * time.Second,
        PoolTimeout:  4 * time.Second,
        IdleTimeout:  5 * time.Minute,
    })

    return &RedisClient{
        client: rdb,
        ctx:    context.Background(),
    }
}

func (r *RedisClient) Connect() error {
    _, err := r.client.Ping(r.ctx).Result()
    if err != nil {
        return fmt.Errorf("failed to connect to Redis: %w", err)
    }
    
    fmt.Println("Redis connected successfully")
    return nil
}

func (r *RedisClient) Close() error {
    return r.client.Close()
}

// Set stores a value with TTL
func (r *RedisClient) Set(key string, value interface{}, expiration time.Duration) error {
    var data []byte
    var err error

    switch v := value.(type) {
    case string:
        data = []byte(v)
    case []byte:
        data = v
    default:
        data, err = json.Marshal(value)
        if err != nil {
            return fmt.Errorf("failed to marshal value: %w", err)
        }
    }

    return r.client.Set(r.ctx, key, data, expiration).Err()
}

// Get retrieves a value from cache
func (r *RedisClient) Get(key string) (string, error) {
    val, err := r.client.Get(r.ctx, key).Result()
    if err == redis.Nil {
        return "", nil // Key doesn't exist
    }
    return val, err
}

// GetStruct retrieves and unmarshals a struct
func (r *RedisClient) GetStruct(key string, dest interface{}) error {
    val, err := r.Get(key)
    if err != nil {
        return err
    }
    if val == "" {
        return nil // Key doesn't exist
    }

    return json.Unmarshal([]byte(val), dest)
}

// Delete removes a key
func (r *RedisClient) Delete(key string) error {
    return r.client.Del(r.ctx, key).Err()
}

// Exists checks if key exists
func (r *RedisClient) Exists(key string) (bool, error) {
    result, err := r.client.Exists(r.ctx, key).Result()
    return result > 0, err
}

// Increment increments a counter
func (r *RedisClient) Increment(key string) (int64, error) {
    return r.client.Incr(r.ctx, key).Result()
}

// SetExpiration sets TTL for existing key
func (r *RedisClient) SetExpiration(key string, expiration time.Duration) error {
    return r.client.Expire(r.ctx, key, expiration).Err()
}

// Hash operations
func (r *RedisClient) HSet(key, field string, value interface{}) error {
    return r.client.HSet(r.ctx, key, field, value).Err()
}

func (r *RedisClient) HGet(key, field string) (string, error) {
    return r.client.HGet(r.ctx, key, field).Result()
}

func (r *RedisClient) HGetAll(key string) (map[string]string, error) {
    return r.client.HGetAll(r.ctx, key).Result()
}

// Set operations
func (r *RedisClient) SAdd(key string, members ...interface{}) error {
    return r.client.SAdd(r.ctx, key, members...).Err()
}

func (r *RedisClient) SMembers(key string) ([]string, error) {
    return r.client.SMembers(r.ctx, key).Result()
}

func (r *RedisClient) SRem(key string, members ...interface{}) error {
    return r.client.SRem(r.ctx, key, members...).Err()
}

// Pipeline for bulk operations
func (r *RedisClient) Pipeline() redis.Pipeliner {
    return r.client.Pipeline()
}

// Get cache statistics
func (r *RedisClient) GetStats() (map[string]string, error) {
    info, err := r.client.Info(r.ctx, "stats").Result()
    if err != nil {
        return nil, err
    }

    stats := make(map[string]string)
    // Parse info string (simplified)
    // In production, you'd parse all the Redis INFO output
    
    poolStats := r.client.PoolStats()
    stats["pool_hits"] = fmt.Sprintf("%d", poolStats.Hits)
    stats["pool_misses"] = fmt.Sprintf("%d", poolStats.Misses)
    stats["pool_size"] = fmt.Sprintf("%d", poolStats.TotalConns)
    stats["idle_conns"] = fmt.Sprintf("%d", poolStats.IdleConns)

    return stats, nil
}

// Health check
func (r *RedisClient) HealthCheck() map[string]interface{} {
    start := time.Now()
    _, err := r.client.Ping(r.ctx).Result()
    latency := time.Since(start)

    if err != nil {
        return map[string]interface{}{
            "status": "unhealthy",
            "error":  err.Error(),
        }
    }

    stats := r.client.PoolStats()
    
    return map[string]interface{}{
        "status":         "healthy",
        "latency_ms":     latency.Milliseconds(),
        "pool_hits":      stats.Hits,
        "pool_misses":    stats.Misses,
        "total_conns":    stats.TotalConns,
        "idle_conns":     stats.IdleConns,
        "stale_conns":    stats.StaleConns,
    }
}
```

### **Cached Stats Service**

**internal/services/cached_stats_service.go**
```go
package services

import (
    "analytics-service/internal/cache"
    "analytics-service/internal/models"
    "analytics-service/internal/repository"
    "encoding/json"
    "fmt"
    "log"
    "time"
)

type CachedStatsService struct {
    statsRepo   *repository.StatsRepository
    redisClient *cache.RedisClient
    cacheTTL    map[string]time.Duration
}

func NewCachedStatsService(statsRepo *repository.StatsRepository, redisClient *cache.RedisClient) *CachedStatsService {
    return &CachedStatsService{
        statsRepo:   statsRepo,
        redisClient: redisClient,
        cacheTTL: map[string]time.Duration{
            "room_stats":    30 * time.Minute,
            "user_stats":    15 * time.Minute,
            "top_rooms":     5 * time.Minute,
            "overview":      2 * time.Minute,
            "trends":        1 * time.Hour,
        },
    }
}

// GetRoomStats with caching
func (s *CachedStatsService) GetRoomStats(roomID string) (*models.RoomStats, error) {
    cacheKey := fmt.Sprintf("stats:room:%s", roomID)
    
    // Try cache first
    var stats models.RoomStats
    err := s.redisClient.GetStruct(cacheKey, &stats)
    if err == nil && stats.RoomID != "" {
        log.Printf("Cache hit: %s", cacheKey)
        return &stats, nil
    }

    // Cache miss - fetch from database
    log.Printf("Cache miss: %s", cacheKey)
    roomStats, err := s.statsRepo.GetRoomStats(roomID)
    if err != nil {
        return nil, err
    }

    // Cache the result
    if err := s.redisClient.Set(cacheKey, roomStats, s.cacheTTL["room_stats"]); err != nil {
        log.Printf("Failed to cache room stats: %v", err)
    }

    return roomStats, nil
}

// GetUserStats with caching
func (s *CachedStatsService) GetUserStats(userID string) (*models.UserStats, error) {
    cacheKey := fmt.Sprintf("stats:user:%s", userID)
    
    // Try cache first
    var stats models.UserStats
    err := s.redisClient.GetStruct(cacheKey, &stats)
    if err == nil && stats.UserID != "" {
        log.Printf("Cache hit: %s", cacheKey)
        return &stats, nil
    }

    // Cache miss - fetch from database
    log.Printf("Cache miss: %s", cacheKey)
    userStats, err := s.statsRepo.GetUserStats(userID)
    if err != nil {
        return nil, err
    }

    // Cache the result
    if err := s.redisClient.Set(cacheKey, userStats, s.cacheTTL["user_stats"]); err != nil {
        log.Printf("Failed to cache user stats: %v", err)
    }

    return userStats, nil
}

// GetTopActiveRooms with caching
func (s *CachedStatsService) GetTopActiveRooms(limit int) ([]*models.RoomStats, error) {
    cacheKey := fmt.Sprintf("stats:top_rooms:%d", limit)
    
    // Try cache first
    cached, err := s.redisClient.Get(cacheKey)
    if err == nil && cached != "" {
        log.Printf("Cache hit: %s", cacheKey)
        
        var rooms []*models.RoomStats
        if err := json.Unmarshal([]byte(cached), &rooms); err == nil {
            return rooms, nil
        }
    }

    // Cache miss - fetch from database
    log.Printf("Cache miss: %s", cacheKey)
    rooms, err := s.statsRepo.GetTopActiveRooms(limit)
    if err != nil {
        return nil, err
    }

    // Cache the result
    if err := s.redisClient.Set(cacheKey, rooms, s.cacheTTL["top_rooms"]); err != nil {
        log.Printf("Failed to cache top rooms: %v", err)
    }

    return rooms, nil
}

// UpdateRoomStats with cache invalidation
func (s *CachedStatsService) UpdateRoomStats(roomID string, messageCount int64, userCount int32) error {
    // Update in repository
    s.statsRepo.UpdateRoomStats(roomID, messageCount, userCount)
    
    // Invalidate related caches
    cacheKeys := []string{
        fmt.Sprintf("stats:room:%s", roomID),
        "stats:top_rooms:5",
        "stats:top_rooms:10",
        "stats:overview",
    }

    for _, key := range cacheKeys {
        if err := s.redisClient.Delete(key); err != nil {
            log.Printf("Failed to invalidate cache key %s: %v", key, err)
        }
    }

    return nil
}

// GetOverallStats with caching
func (s *CachedStatsService) GetOverallStats() (map[string]interface{}, error) {
    cacheKey := "stats:overview"
    
    // Try cache first
    cached, err := s.redisClient.Get(cacheKey)
    if err == nil && cached != "" {
        log.Printf("Cache hit: %s", cacheKey)
        
        var stats map[string]interface{}
        if err := json.Unmarshal([]byte(cached), &stats); err == nil {
            return stats, nil
        }
    }

    // Cache miss - calculate from database
    log.Printf("Cache miss: %s", cacheKey)
    
    // Get top rooms for calculation
    allRooms, err := s.statsRepo.GetTopActiveRooms(1000) // Get many rooms
    if err != nil {
        return nil, err
    }

    totalRooms := len(allRooms)
    totalMessages := int64(0)
    totalUsers := int32(0)
    activeRooms := 0

    for _, room := range allRooms {
        if room.IsActive {
            activeRooms++
        }
        totalMessages += room.MessageCount
        totalUsers += room.UserCount
    }

    stats := map[string]interface{}{
        "total_rooms":    totalRooms,
        "active_rooms":   activeRooms,
        "total_messages": totalMessages,
        "total_users":    totalUsers,
        "generated_at":   time.Now(),
    }

    // Cache the result
    if err := s.redisClient.Set(cacheKey, stats, s.cacheTTL["overview"]); err != nil {
        log.Printf("Failed to cache overview stats: %v", err)
    }

    return stats, nil
}

// Cache warming for frequently accessed data
func (s *CachedStatsService) WarmCache() error {
    log.Println("Starting cache warm-up...")

    // Warm up top rooms
    topRooms, err := s.GetTopActiveRooms(10)
    if err != nil {
        return fmt.Errorf("failed to warm top rooms cache: %w", err)
    }

    // Warm up individual room stats
    for _, room := range topRooms {
        if _, err := s.GetRoomStats(room.RoomID); err != nil {
            log.Printf("Failed to warm cache for room %s: %v", room.RoomID, err)
        }
    }

    // Warm up overview
    if _, err := s.GetOverallStats(); err != nil {
        log.Printf("Failed to warm overview cache: %v", err)
    }

    log.Println("Cache warm-up completed")
    return nil
}

// Cache statistics
func (s *CachedStatsService) GetCacheStats() map[string]interface{} {
    redisStats, err := s.redisClient.GetStats()
    if err != nil {
        return map[string]interface{}{
            "error": err.Error(),
        }
    }

    healthCheck := s.redisClient.HealthCheck()
    
    return map[string]interface{}{
        "redis_stats":   redisStats,
        "health_check":  healthCheck,
        "cache_ttl":     s.cacheTTL,
    }
}
```

---

## 🧪 Cache Testing & Performance

### **Cache Performance Testing**

**tests/cache/performance.test.js**
```javascript
const CacheService = require('../../src/services/CacheService');
const CachedRoomRepository = require('../../src/repositories/CachedRoomRepository');

describe('Cache Performance Tests', () => {
  beforeAll(async () => {
    // Connect to test Redis instance
    await RedisManager.connect();
  });

  afterAll(async () => {
    await RedisManager.disconnect();
  });

  test('cache vs database performance', async () => {
    const roomRepo = new CachedRoomRepository();
    const roomId = 'test-room-id';

    // First call (cache miss) - should hit database
    const start1 = Date.now();
    await roomRepo.findById(roomId);
    const dbTime = Date.now() - start1;

    // Second call (cache hit) - should be much faster
    const start2 = Date.now();
    await roomRepo.findById(roomId);
    const cacheTime = Date.now() - start2;

    console.log(`DB time: ${dbTime}ms, Cache time: ${cacheTime}ms`);
    expect(cacheTime).toBeLessThan(dbTime);
  });

  test('cache warm-up performance', async () => {
    const roomRepo = new CachedRoomRepository();
    const roomIds = Array.from({length: 100}, (_, i) => `room-${i}`);

    const start = Date.now();
    await roomRepo.warmCache(roomIds);
    const warmUpTime = Date.now() - start;

    console.log(`Cache warm-up time for 100 rooms: ${warmUpTime}ms`);
    expect(warmUpTime).toBeLessThan(10000); // Should complete in 10 seconds
  });
});
```

### **Load Testing Redis**

**scripts/redis-load-test.js**
```javascript
const redis = require('redis');
const { performance } = require('perf_hooks');

async function loadTestRedis() {
  const client = redis.createClient();
  await client.connect();

  const operations = 10000;
  const concurrency = 100;

  console.log(`Running ${operations} operations with ${concurrency} concurrent clients...`);

  // SET operations
  const setStart = performance.now();
  const setPromises = [];
  
  for (let i = 0; i < operations; i++) {
    setPromises.push(
      client.set(`test:key:${i}`, JSON.stringify({
        id: i,
        data: `test data for key ${i}`,
        timestamp: Date.now()
      }), { EX: 3600 })
    );

    if (setPromises.length >= concurrency) {
      await Promise.all(setPromises);
      setPromises.length = 0;
    }
  }

  if (setPromises.length > 0) {
    await Promise.all(setPromises);
  }

  const setEnd = performance.now();
  console.log(`SET: ${operations} operations in ${(setEnd - setStart).toFixed(2)}ms`);
  console.log(`SET: ${(operations / (setEnd - setStart) * 1000).toFixed(0)} ops/sec`);

  // GET operations
  const getStart = performance.now();
  const getPromises = [];

  for (let i = 0; i < operations; i++) {
    getPromises.push(client.get(`test:key:${i}`));

    if (getPromises.length >= concurrency) {
      await Promise.all(getPromises);
      getPromises.length = 0;
    }
  }

  if (getPromises.length > 0) {
    await Promise.all(getPromises);
  }

  const getEnd = performance.now();
  console.log(`GET: ${operations} operations in ${(getEnd - getStart).toFixed(2)}ms`);
  console.log(`GET: ${(operations / (getEnd - getStart) * 1000).toFixed(0)} ops/sec`);

  // Cleanup
  await client.flushDb();
  await client.quit();
}

loadTestRedis().catch(console.error);
```

---

## 📊 Cache Analytics & Monitoring

### **Cache Metrics Collection**

**src/middleware/cacheMetrics.js**
```javascript
const CacheService = require('../services/CacheService');

class CacheMetrics {
  constructor() {
    this.metrics = {
      hits: 0,
      misses: 0,
      sets: 0,
      deletes: 0,
      errors: 0
    };
  }

  recordHit() {
    this.metrics.hits++;
  }

  recordMiss() {
    this.metrics.misses++;
  }

  recordSet() {
    this.metrics.sets++;
  }

  recordDelete() {
    this.metrics.deletes++;
  }

  recordError() {
    this.metrics.errors++;
  }

  getMetrics() {
    const total = this.metrics.hits + this.metrics.misses;
    const hitRate = total > 0 ? (this.metrics.hits / total) * 100 : 0;

    return {
      ...this.metrics,
      hit_rate: hitRate.toFixed(2) + '%',
      total_requests: total
    };
  }

  reset() {
    this.metrics = {
      hits: 0,
      misses: 0,
      sets: 0,
      deletes: 0,
      errors: 0
    };
  }
}

module.exports = new CacheMetrics();
```

---

## ✅ Implementation Checklist

- [ ] Redis server configured and running
- [ ] Node.js Redis client connected
- [ ] Go Redis client connected
- [ ] Cache-aside pattern implemented
- [ ] Cache invalidation strategies working
- [ ] Session storage with Redis
- [ ] WebSocket connection caching
- [ ] Performance testing completed
- [ ] Cache monitoring active
- [ ] Fallback mechanisms tested

---

## 🚀 Next Steps

Navigate to `06-messaging-system/` to implement Kafka for event-driven architecture.

---

## 🎯 Key Takeaways

1. **Cache-aside is most flexible** - Manual control over what gets cached
2. **TTL prevents stale data** - Set appropriate expiration times
3. **Cache invalidation is crucial** - Keep data consistent
4. **Monitor cache performance** - Hit rates, memory usage, latency
5. **Plan for cache failures** - Always have database fallback