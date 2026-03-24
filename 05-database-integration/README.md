# 🗄️ Database Integration & Transactions

## 🎯 Learning Objectives
- Implement PostgreSQL with both Node.js and Go
- Understand ACID properties and transactions
- Learn connection pooling and optimization
- Compare ORM vs Query Builder vs Raw SQL
- Handle database migrations and schema management

## 🚀 What We'll Build

Database layers for both services:
- **PostgreSQL Setup** - Production-ready database
- **Connection Management** - Pooling and optimization
- **Schema Design** - Chat and analytics tables
- **Transaction Handling** - ACID compliance
- **Data Access Patterns** - Repository pattern

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Chat Service│    │ Analytics   │    │ PostgreSQL  │
│ (Node.js)   │───►│ Service(Go) │───►│ Database    │
│             │    │             │    │             │
│ • Users     │    │ • Stats     │    │ • Users     │
│ • Rooms     │    │ • Reports   │    │ • Rooms     │
│ • Messages  │    │ • Events    │    │ • Messages  │
└─────────────┘    └─────────────┘    └─────────────┘
```

---

## 🎓 Database Technology Comparison

### **PostgreSQL vs Alternatives**

#### **PostgreSQL (Our Choice)**
**Pros:**
- ✅ **ACID compliance** - Full transaction support
- ✅ **Rich data types** - JSON, arrays, custom types
- ✅ **Advanced features** - Window functions, CTEs, full-text search
- ✅ **Excellent performance** - Query optimization, indexing
- ✅ **Extensible** - Custom functions, triggers
- ✅ **Strong ecosystem** - Great tooling and drivers

**Cons:**
- ❌ **Complex setup** - More configuration than MySQL
- ❌ **Memory usage** - Higher resource requirements
- ❌ **Learning curve** - Advanced features take time

#### **MySQL Alternative**
**When to use:**
- Simpler applications
- Web-focused workloads
- Replication priority
- Lower memory requirements

#### **MongoDB Alternative**
**When to use:**
- Document-centric data
- Rapid prototyping
- Flexible schema needs
- Horizontal scaling priority

---

## 📊 Database Schema Design

### **Chat Service Schema**

**migrations/001_initial_schema.sql**
```sql
-- Enable required extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    display_name VARCHAR(100) NOT NULL,
    avatar_url TEXT,
    role VARCHAR(20) DEFAULT 'user' CHECK (role IN ('user', 'admin', 'moderator')),
    is_active BOOLEAN DEFAULT true,
    last_login_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Rooms table
CREATE TABLE rooms (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    room_type VARCHAR(20) DEFAULT 'public' CHECK (room_type IN ('public', 'private', 'direct')),
    created_by UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    is_active BOOLEAN DEFAULT true,
    max_members INTEGER DEFAULT 100,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Room members (many-to-many)
CREATE TABLE room_members (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    room_id UUID NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role VARCHAR(20) DEFAULT 'member' CHECK (role IN ('member', 'admin', 'moderator')),
    joined_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(room_id, user_id)
);

-- Messages table
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    room_id UUID NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    message_type VARCHAR(20) DEFAULT 'text' CHECK (message_type IN ('text', 'image', 'file', 'system')),
    metadata JSONB DEFAULT '{}',
    reply_to UUID REFERENCES messages(id) ON DELETE SET NULL,
    edited_at TIMESTAMP WITH TIME ZONE,
    deleted_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Full-text search
    content_tsvector TSVECTOR GENERATED ALWAYS AS (to_tsvector('english', content)) STORED
);

-- User sessions for session-based auth
CREATE TABLE user_sessions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    session_token VARCHAR(255) UNIQUE NOT NULL,
    ip_address INET,
    user_agent TEXT,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Analytics tables
CREATE TABLE room_stats (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    room_id UUID NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
    date DATE NOT NULL,
    message_count INTEGER DEFAULT 0,
    active_users INTEGER DEFAULT 0,
    peak_concurrent_users INTEGER DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(room_id, date)
);

CREATE TABLE user_activity (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    room_id UUID REFERENCES rooms(id) ON DELETE CASCADE,
    activity_type VARCHAR(50) NOT NULL,
    metadata JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_active ON users(is_active) WHERE is_active = true;

CREATE INDEX idx_rooms_active ON rooms(is_active) WHERE is_active = true;
CREATE INDEX idx_rooms_created_by ON rooms(created_by);
CREATE INDEX idx_rooms_type ON rooms(room_type);

CREATE INDEX idx_room_members_room_id ON room_members(room_id);
CREATE INDEX idx_room_members_user_id ON room_members(user_id);

CREATE INDEX idx_messages_room_id ON messages(room_id);
CREATE INDEX idx_messages_user_id ON messages(user_id);
CREATE INDEX idx_messages_created_at ON messages(created_at DESC);
CREATE INDEX idx_messages_content_search ON messages USING gin(content_tsvector);
CREATE INDEX idx_messages_not_deleted ON messages(room_id, created_at) WHERE deleted_at IS NULL;

CREATE INDEX idx_user_sessions_user_id ON user_sessions(user_id);
CREATE INDEX idx_user_sessions_token ON user_sessions(session_token);
CREATE INDEX idx_user_sessions_expires ON user_sessions(expires_at) WHERE expires_at > NOW();

CREATE INDEX idx_room_stats_room_date ON room_stats(room_id, date);
CREATE INDEX idx_room_stats_date ON room_stats(date);

CREATE INDEX idx_user_activity_user_id ON user_activity(user_id);
CREATE INDEX idx_user_activity_room_id ON user_activity(room_id);
CREATE INDEX idx_user_activity_type_created ON user_activity(activity_type, created_at);

-- Functions for updated_at trigger
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Triggers for updated_at
CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_rooms_updated_at BEFORE UPDATE ON rooms
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Function to clean expired sessions
CREATE OR REPLACE FUNCTION clean_expired_sessions()
RETURNS INTEGER AS $$
DECLARE
    deleted_count INTEGER;
BEGIN
    DELETE FROM user_sessions WHERE expires_at < NOW();
    GET DIAGNOSTICS deleted_count = ROW_COUNT;
    RETURN deleted_count;
END;
$$ LANGUAGE plpgsql;
```

---

## 🟢 Node.js Database Implementation

### **Database Connection Setup**

**Install dependencies:**
```bash
npm install pg knex bcryptjs
npm install --save-dev @types/pg
```

**src/config/database.js**
```javascript
const knex = require('knex');
const { Pool } = require('pg');

class DatabaseManager {
  constructor() {
    this.knex = null;
    this.pool = null;
    this.isConnected = false;
  }

  // Knex query builder setup
  initKnex() {
    const config = {
      client: 'postgresql',
      connection: {
        host: process.env.DB_HOST || 'localhost',
        port: process.env.DB_PORT || 5432,
        user: process.env.DB_USER || 'postgres',
        password: process.env.DB_PASSWORD || 'password',
        database: process.env.DB_NAME || 'chatdb',
        ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: false } : false
      },
      pool: {
        min: 2,
        max: 20,
        acquireTimeoutMillis: 30000,
        createTimeoutMillis: 30000,
        destroyTimeoutMillis: 5000,
        idleTimeoutMillis: 30000,
        reapIntervalMillis: 1000,
        createRetryIntervalMillis: 200,
      },
      migrations: {
        directory: './migrations',
        tableName: 'knex_migrations'
      },
      debug: process.env.NODE_ENV === 'development'
    };

    this.knex = knex(config);
    return this.knex;
  }

  // Raw PostgreSQL connection pool
  initPool() {
    this.pool = new Pool({
      host: process.env.DB_HOST || 'localhost',
      port: process.env.DB_PORT || 5432,
      user: process.env.DB_USER || 'postgres',
      password: process.env.DB_PASSWORD || 'password',
      database: process.env.DB_NAME || 'chatdb',
      min: 5,
      max: 20,
      idleTimeoutMillis: 30000,
      connectionTimeoutMillis: 30000,
      ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: false } : false
    });

    // Handle pool events
    this.pool.on('connect', (client) => {
      console.log('New database client connected');
    });

    this.pool.on('error', (err, client) => {
      console.error('Database client error:', err);
    });

    return this.pool;
  }

  async connect() {
    try {
      this.initKnex();
      this.initPool();

      // Test connection
      await this.knex.raw('SELECT NOW()');
      this.isConnected = true;
      
      console.log('Database connected successfully');
      return true;
    } catch (error) {
      console.error('Database connection failed:', error);
      this.isConnected = false;
      throw error;
    }
  }

  async disconnect() {
    try {
      if (this.knex) {
        await this.knex.destroy();
      }
      if (this.pool) {
        await this.pool.end();
      }
      this.isConnected = false;
      console.log('Database disconnected');
    } catch (error) {
      console.error('Error disconnecting from database:', error);
      throw error;
    }
  }

  // Health check
  async healthCheck() {
    try {
      const result = await this.knex.raw('SELECT NOW() as current_time, version() as version');
      return {
        status: 'healthy',
        timestamp: result.rows[0].current_time,
        version: result.rows[0].version,
        connected: this.isConnected,
        poolSize: this.pool ? this.pool.totalCount : 0,
        idleConnections: this.pool ? this.pool.idleCount : 0
      };
    } catch (error) {
      return {
        status: 'unhealthy',
        error: error.message
      };
    }
  }

  getKnex() {
    if (!this.knex) {
      throw new Error('Database not initialized. Call connect() first.');
    }
    return this.knex;
  }

  getPool() {
    if (!this.pool) {
      throw new Error('Database pool not initialized. Call connect() first.');
    }
    return this.pool;
  }
}

module.exports = new DatabaseManager();
```

### **Repository Pattern Implementation**

**src/repositories/UserRepository.js**
```javascript
const bcrypt = require('bcryptjs');
const DatabaseManager = require('../config/database');

class UserRepository {
  constructor() {
    this.knex = DatabaseManager.getKnex();
  }

  // Create new user
  async create(userData) {
    const { email, username, password, displayName, role = 'user' } = userData;

    // Hash password
    const passwordHash = await bcrypt.hash(password, 12);

    const [user] = await this.knex('users')
      .insert({
        email,
        username,
        password_hash: passwordHash,
        display_name: displayName,
        role
      })
      .returning(['id', 'email', 'username', 'display_name', 'role', 'created_at']);

    return user;
  }

  // Find user by email
  async findByEmail(email) {
    return await this.knex('users')
      .select(['id', 'email', 'username', 'display_name', 'role', 'password_hash', 'is_active'])
      .where('email', email)
      .first();
  }

  // Find user by ID
  async findById(id) {
    return await this.knex('users')
      .select(['id', 'email', 'username', 'display_name', 'role', 'is_active', 'created_at'])
      .where('id', id)
      .first();
  }

  // Verify password
  async verifyPassword(user, password) {
    return await bcrypt.compare(password, user.password_hash);
  }

  // Update last login
  async updateLastLogin(userId) {
    await this.knex('users')
      .where('id', userId)
      .update({ last_login_at: this.knex.fn.now() });
  }

  // Get user statistics
  async getUserStats(userId) {
    const result = await this.knex('users')
      .leftJoin('messages', 'users.id', 'messages.user_id')
      .leftJoin('room_members', 'users.id', 'room_members.user_id')
      .select([
        'users.id',
        'users.display_name',
        this.knex.raw('COUNT(DISTINCT messages.id) as message_count'),
        this.knex.raw('COUNT(DISTINCT room_members.room_id) as rooms_joined')
      ])
      .where('users.id', userId)
      .groupBy('users.id', 'users.display_name')
      .first();

    return result;
  }

  // List users with pagination
  async list(options = {}) {
    const { page = 1, limit = 20, search, role } = options;
    const offset = (page - 1) * limit;

    let query = this.knex('users')
      .select(['id', 'email', 'username', 'display_name', 'role', 'is_active', 'created_at'])
      .where('is_active', true)
      .orderBy('created_at', 'desc');

    // Add search filter
    if (search) {
      query = query.where(function() {
        this.where('username', 'ilike', `%${search}%`)
            .orWhere('display_name', 'ilike', `%${search}%`)
            .orWhere('email', 'ilike', `%${search}%`);
      });
    }

    // Add role filter
    if (role) {
      query = query.where('role', role);
    }

    // Get total count
    const [{ count }] = await query.clone().count('id').clearSelect().clearOrder();
    
    // Get paginated results
    const users = await query.limit(limit).offset(offset);

    return {
      users,
      pagination: {
        page,
        limit,
        total: parseInt(count),
        pages: Math.ceil(count / limit)
      }
    };
  }
}

module.exports = UserRepository;
```

**src/repositories/RoomRepository.js**
```javascript
const DatabaseManager = require('../config/database');

class RoomRepository {
  constructor() {
    this.knex = DatabaseManager.getKnex();
  }

  // Create room with transaction
  async create(roomData) {
    const { name, description, createdBy, roomType = 'public', maxMembers = 100 } = roomData;

    return await this.knex.transaction(async (trx) => {
      // Create room
      const [room] = await trx('rooms')
        .insert({
          name,
          description,
          room_type: roomType,
          created_by: createdBy,
          max_members: maxMembers
        })
        .returning(['id', 'name', 'description', 'room_type', 'created_by', 'max_members', 'created_at']);

      // Add creator as room admin
      await trx('room_members')
        .insert({
          room_id: room.id,
          user_id: createdBy,
          role: 'admin'
        });

      return room;
    });
  }

  // Find room with member info
  async findById(id, userId = null) {
    let query = this.knex('rooms')
      .select([
        'rooms.*',
        'creator.username as creator_username',
        'creator.display_name as creator_name',
        this.knex.raw('COUNT(room_members.user_id) as member_count')
      ])
      .leftJoin('users as creator', 'rooms.created_by', 'creator.id')
      .leftJoin('room_members', 'rooms.id', 'room_members.room_id')
      .where('rooms.id', id)
      .where('rooms.is_active', true)
      .groupBy('rooms.id', 'creator.username', 'creator.display_name')
      .first();

    const room = await query;

    if (room && userId) {
      // Check if user is member
      const membership = await this.knex('room_members')
        .select(['role', 'joined_at'])
        .where('room_id', id)
        .where('user_id', userId)
        .first();

      room.user_membership = membership;
    }

    return room;
  }

  // List rooms with filters
  async list(options = {}) {
    const { page = 1, limit = 20, search, roomType, userId } = options;
    const offset = (page - 1) * limit;

    let query = this.knex('rooms')
      .select([
        'rooms.id',
        'rooms.name',
        'rooms.description',
        'rooms.room_type',
        'rooms.created_at',
        'creator.display_name as creator_name',
        this.knex.raw('COUNT(room_members.user_id) as member_count')
      ])
      .leftJoin('users as creator', 'rooms.created_by', 'creator.id')
      .leftJoin('room_members', 'rooms.id', 'room_members.room_id')
      .where('rooms.is_active', true)
      .groupBy('rooms.id', 'creator.display_name')
      .orderBy('rooms.created_at', 'desc');

    // Add search filter
    if (search) {
      query = query.where(function() {
        this.where('rooms.name', 'ilike', `%${search}%`)
            .orWhere('rooms.description', 'ilike', `%${search}%`);
      });
    }

    // Add room type filter
    if (roomType) {
      query = query.where('rooms.room_type', roomType);
    }

    // Filter by user membership
    if (userId) {
      query = query.whereExists(function() {
        this.select(1)
            .from('room_members')
            .where('room_members.room_id', this.knex.raw('rooms.id'))
            .where('room_members.user_id', userId);
      });
    }

    // Get total count
    const [{ count }] = await query.clone().count('rooms.id').clearSelect().clearOrder().clearGroup();
    
    // Get paginated results
    const rooms = await query.limit(limit).offset(offset);

    return {
      rooms,
      pagination: {
        page,
        limit,
        total: parseInt(count),
        pages: Math.ceil(count / limit)
      }
    };
  }

  // Join room
  async joinRoom(roomId, userId, role = 'member') {
    return await this.knex.transaction(async (trx) => {
      // Check if room exists and has space
      const room = await trx('rooms')
        .select(['id', 'max_members'])
        .where('id', roomId)
        .where('is_active', true)
        .first();

      if (!room) {
        throw new Error('Room not found');
      }

      // Check current member count
      const [{ count }] = await trx('room_members')
        .count('user_id')
        .where('room_id', roomId);

      if (parseInt(count) >= room.max_members) {
        throw new Error('Room is full');
      }

      // Check if already member
      const existingMembership = await trx('room_members')
        .select('id')
        .where('room_id', roomId)
        .where('user_id', userId)
        .first();

      if (existingMembership) {
        throw new Error('Already a member of this room');
      }

      // Add membership
      const [membership] = await trx('room_members')
        .insert({
          room_id: roomId,
          user_id: userId,
          role
        })
        .returning(['id', 'role', 'joined_at']);

      return membership;
    });
  }

  // Leave room
  async leaveRoom(roomId, userId) {
    const deletedRows = await this.knex('room_members')
      .where('room_id', roomId)
      .where('user_id', userId)
      .del();

    return deletedRows > 0;
  }
}

module.exports = RoomRepository;
```

**src/repositories/MessageRepository.js**
```javascript
const DatabaseManager = require('../config/database');

class MessageRepository {
  constructor() {
    this.knex = DatabaseManager.getKnex();
  }

  // Create message with transaction
  async create(messageData) {
    const { roomId, userId, content, messageType = 'text', metadata = {}, replyTo } = messageData;

    return await this.knex.transaction(async (trx) => {
      // Verify user is room member
      const membership = await trx('room_members')
        .select('id')
        .where('room_id', roomId)
        .where('user_id', userId)
        .first();

      if (!membership) {
        throw new Error('User is not a member of this room');
      }

      // Create message
      const [message] = await trx('messages')
        .insert({
          room_id: roomId,
          user_id: userId,
          content,
          message_type: messageType,
          metadata: JSON.stringify(metadata),
          reply_to: replyTo
        })
        .returning(['id', 'content', 'message_type', 'created_at']);

      // Update room activity
      await trx('rooms')
        .where('id', roomId)
        .update({ updated_at: trx.fn.now() });

      return message;
    });
  }

  // Get messages with pagination
  async getMessages(roomId, options = {}) {
    const { page = 1, limit = 50, before, after, search } = options;
    const offset = (page - 1) * limit;

    let query = this.knex('messages')
      .select([
        'messages.id',
        'messages.content',
        'messages.message_type',
        'messages.metadata',
        'messages.reply_to',
        'messages.created_at',
        'messages.edited_at',
        'users.username',
        'users.display_name',
        'reply_user.display_name as reply_to_user'
      ])
      .leftJoin('users', 'messages.user_id', 'users.id')
      .leftJoin('messages as reply_msg', 'messages.reply_to', 'reply_msg.id')
      .leftJoin('users as reply_user', 'reply_msg.user_id', 'reply_user.id')
      .where('messages.room_id', roomId)
      .whereNull('messages.deleted_at')
      .orderBy('messages.created_at', 'desc');

    // Time-based pagination
    if (before) {
      query = query.where('messages.created_at', '<', before);
    }
    
    if (after) {
      query = query.where('messages.created_at', '>', after);
    }

    // Search messages
    if (search) {
      query = query.where('messages.content_tsvector', '@@', this.knex.raw('plainto_tsquery(?)', [search]));
    }

    const messages = await query.limit(limit).offset(offset);

    // Get total count
    let countQuery = this.knex('messages')
      .count('id')
      .where('room_id', roomId)
      .whereNull('deleted_at');

    if (search) {
      countQuery = countQuery.where('content_tsvector', '@@', this.knex.raw('plainto_tsquery(?)', [search]));
    }

    const [{ count }] = await countQuery;

    return {
      messages: messages.reverse(), // Reverse to show oldest first
      pagination: {
        page,
        limit,
        total: parseInt(count),
        pages: Math.ceil(count / limit)
      }
    };
  }

  // Edit message
  async edit(messageId, userId, newContent) {
    const [updatedMessage] = await this.knex('messages')
      .where('id', messageId)
      .where('user_id', userId)
      .whereNull('deleted_at')
      .update({
        content: newContent,
        edited_at: this.knex.fn.now()
      })
      .returning(['id', 'content', 'edited_at']);

    return updatedMessage;
  }

  // Delete message (soft delete)
  async delete(messageId, userId) {
    const [deletedMessage] = await this.knex('messages')
      .where('id', messageId)
      .where('user_id', userId)
      .whereNull('deleted_at')
      .update({ deleted_at: this.knex.fn.now() })
      .returning(['id', 'deleted_at']);

    return deletedMessage;
  }

  // Message statistics
  async getMessageStats(roomId, timeframe = '24h') {
    let timeFilter;
    
    switch (timeframe) {
      case '1h':
        timeFilter = this.knex.raw("created_at >= NOW() - INTERVAL '1 hour'");
        break;
      case '24h':
        timeFilter = this.knex.raw("created_at >= NOW() - INTERVAL '24 hours'");
        break;
      case '7d':
        timeFilter = this.knex.raw("created_at >= NOW() - INTERVAL '7 days'");
        break;
      default:
        timeFilter = this.knex.raw("created_at >= NOW() - INTERVAL '24 hours'");
    }

    const stats = await this.knex('messages')
      .select([
        this.knex.raw('COUNT(*) as total_messages'),
        this.knex.raw('COUNT(DISTINCT user_id) as active_users'),
        this.knex.raw("COUNT(*) FILTER (WHERE message_type = 'text') as text_messages"),
        this.knex.raw("COUNT(*) FILTER (WHERE message_type = 'image') as image_messages"),
        this.knex.raw('AVG(LENGTH(content))::integer as avg_message_length')
      ])
      .where('room_id', roomId)
      .whereNull('deleted_at')
      .where(timeFilter)
      .first();

    return stats;
  }
}

module.exports = MessageRepository;
```

---

## 🔵 Go Database Implementation

### **Database Setup**

**Install dependencies:**
```bash
cd analytics-service
go get github.com/lib/pq
go get github.com/jmoiron/sqlx
go get github.com/golang-migrate/migrate/v4
go get github.com/golang-migrate/migrate/v4/database/postgres
go get github.com/golang-migrate/migrate/v4/source/file
```

**internal/database/connection.go**
```go
package database

import (
    "database/sql"
    "fmt"
    "log"
    "time"

    "github.com/jmoiron/sqlx"
    _ "github.com/lib/pq"
)

// Config holds database configuration
type Config struct {
    Host         string
    Port         int
    User         string
    Password     string
    DBName       string
    SSLMode      string
    MaxOpenConns int
    MaxIdleConns int
    MaxLifetime  time.Duration
}

// Database manager
type Database struct {
    DB     *sqlx.DB
    config *Config
}

// NewDatabase creates a new database instance
func NewDatabase(config *Config) *Database {
    return &Database{
        config: config,
    }
}

// Connect establishes database connection
func (d *Database) Connect() error {
    dsn := fmt.Sprintf("host=%s port=%d user=%s password=%s dbname=%s sslmode=%s",
        d.config.Host,
        d.config.Port,
        d.config.User,
        d.config.Password,
        d.config.DBName,
        d.config.SSLMode,
    )

    db, err := sqlx.Connect("postgres", dsn)
    if err != nil {
        return fmt.Errorf("failed to connect to database: %w", err)
    }

    // Configure connection pool
    db.SetMaxOpenConns(d.config.MaxOpenConns)
    db.SetMaxIdleConns(d.config.MaxIdleConns)
    db.SetConnMaxLifetime(d.config.MaxLifetime)

    // Test connection
    if err := db.Ping(); err != nil {
        return fmt.Errorf("failed to ping database: %w", err)
    }

    d.DB = db
    log.Println("Database connected successfully")
    return nil
}

// Close closes database connection
func (d *Database) Close() error {
    if d.DB != nil {
        return d.DB.Close()
    }
    return nil
}

// HealthCheck performs database health check
func (d *Database) HealthCheck() map[string]interface{} {
    if d.DB == nil {
        return map[string]interface{}{
            "status": "unhealthy",
            "error":  "database not connected",
        }
    }

    stats := d.DB.Stats()
    
    // Test query
    var currentTime time.Time
    err := d.DB.QueryRow("SELECT NOW()").Scan(&currentTime)
    if err != nil {
        return map[string]interface{}{
            "status": "unhealthy",
            "error":  err.Error(),
        }
    }

    return map[string]interface{}{
        "status":           "healthy",
        "current_time":     currentTime,
        "max_open_conns":   stats.MaxOpenConnections,
        "open_connections": stats.OpenConnections,
        "in_use":          stats.InUse,
        "idle":            stats.Idle,
    }
}

// BeginTx starts a new transaction
func (d *Database) BeginTx() (*sqlx.Tx, error) {
    return d.DB.Beginx()
}

// GetDB returns the database instance
func (d *Database) GetDB() *sqlx.DB {
    return d.DB
}
```

### **Repository Implementation in Go**

**internal/repository/stats_repository.go**
```go
package repository

import (
    "analytics-service/internal/models"
    "database/sql"
    "fmt"
    "time"

    "github.com/jmoiron/sqlx"
    "github.com/lib/pq"
)

type StatsRepository struct {
    db *sqlx.DB
}

func NewStatsRepository(db *sqlx.DB) *StatsRepository {
    return &StatsRepository{db: db}
}

// GetRoomStats retrieves room statistics
func (r *StatsRepository) GetRoomStats(roomID string) (*models.RoomStats, error) {
    query := `
        SELECT 
            r.id as room_id,
            r.name,
            COALESCE(COUNT(DISTINCT m.id), 0) as message_count,
            COALESCE(COUNT(DISTINCT rm.user_id), 0) as user_count,
            r.created_at,
            COALESCE(MAX(m.created_at), r.created_at) as last_activity,
            r.is_active
        FROM rooms r
        LEFT JOIN messages m ON r.id = m.room_id AND m.deleted_at IS NULL
        LEFT JOIN room_members rm ON r.id = rm.room_id
        WHERE r.id = $1 AND r.is_active = true
        GROUP BY r.id, r.name, r.created_at, r.is_active
    `

    var stats models.RoomStats
    err := r.db.QueryRowx(query, roomID).StructScan(&stats)
    if err != nil {
        if err == sql.ErrNoRows {
            return nil, fmt.Errorf("room not found")
        }
        return nil, fmt.Errorf("failed to get room stats: %w", err)
    }

    return &stats, nil
}

// GetUserStats retrieves user statistics
func (r *StatsRepository) GetUserStats(userID string) (*models.UserStats, error) {
    query := `
        SELECT 
            u.id as user_id,
            COALESCE(COUNT(DISTINCT m.id), 0) as messages_sent,
            COALESCE(COUNT(DISTINCT rm.room_id), 0) as rooms_joined,
            COALESCE(MAX(m.created_at), u.created_at) as last_active,
            u.created_at as joined_at
        FROM users u
        LEFT JOIN messages m ON u.id = m.user_id AND m.deleted_at IS NULL
        LEFT JOIN room_members rm ON u.id = rm.user_id
        WHERE u.id = $1 AND u.is_active = true
        GROUP BY u.id, u.created_at
    `

    var stats models.UserStats
    err := r.db.QueryRowx(query, userID).StructScan(&stats)
    if err != nil {
        if err == sql.ErrNoRows {
            return nil, fmt.Errorf("user not found")
        }
        return nil, fmt.Errorf("failed to get user stats: %w", err)
    }

    return &stats, nil
}

// GetTopActiveRooms gets most active rooms
func (r *StatsRepository) GetTopActiveRooms(limit int) ([]*models.RoomStats, error) {
    query := `
        SELECT 
            r.id as room_id,
            r.name,
            COUNT(DISTINCT m.id) as message_count,
            COUNT(DISTINCT rm.user_id) as user_count,
            r.created_at,
            MAX(m.created_at) as last_activity,
            r.is_active
        FROM rooms r
        LEFT JOIN messages m ON r.id = m.room_id 
            AND m.deleted_at IS NULL 
            AND m.created_at >= NOW() - INTERVAL '7 days'
        LEFT JOIN room_members rm ON r.id = rm.room_id
        WHERE r.is_active = true
        GROUP BY r.id, r.name, r.created_at, r.is_active
        ORDER BY message_count DESC, user_count DESC
        LIMIT $1
    `

    rows, err := r.db.Queryx(query, limit)
    if err != nil {
        return nil, fmt.Errorf("failed to get top active rooms: %w", err)
    }
    defer rows.Close()

    var rooms []*models.RoomStats
    for rows.Next() {
        var room models.RoomStats
        if err := rows.StructScan(&room); err != nil {
            return nil, fmt.Errorf("failed to scan room stats: %w", err)
        }
        rooms = append(rooms, &room)
    }

    return rooms, nil
}

// CreateDailyStats creates daily statistics entry
func (r *StatsRepository) CreateDailyStats(roomID string, date time.Time) error {
    tx, err := r.db.Beginx()
    if err != nil {
        return fmt.Errorf("failed to begin transaction: %w", err)
    }
    defer tx.Rollback()

    // Get message count for the day
    var messageCount int
    err = tx.QueryRow(`
        SELECT COUNT(*) FROM messages 
        WHERE room_id = $1 
            AND DATE(created_at) = $2 
            AND deleted_at IS NULL
    `, roomID, date).Scan(&messageCount)
    if err != nil {
        return fmt.Errorf("failed to get message count: %w", err)
    }

    // Get unique user count for the day
    var activeUsers int
    err = tx.QueryRow(`
        SELECT COUNT(DISTINCT user_id) FROM messages 
        WHERE room_id = $1 
            AND DATE(created_at) = $2 
            AND deleted_at IS NULL
    `, roomID, date).Scan(&activeUsers)
    if err != nil {
        return fmt.Errorf("failed to get active users count: %w", err)
    }

    // Insert or update daily stats
    _, err = tx.Exec(`
        INSERT INTO room_stats (room_id, date, message_count, active_users)
        VALUES ($1, $2, $3, $4)
        ON CONFLICT (room_id, date)
        DO UPDATE SET 
            message_count = EXCLUDED.message_count,
            active_users = EXCLUDED.active_users
    `, roomID, date, messageCount, activeUsers)
    if err != nil {
        return fmt.Errorf("failed to insert daily stats: %w", err)
    }

    return tx.Commit()
}

// GetActivityTrends gets activity trends for a time period
func (r *StatsRepository) GetActivityTrends(roomID string, days int) ([]models.ActivityTrend, error) {
    query := `
        SELECT 
            DATE(created_at) as date,
            COUNT(*) as message_count,
            COUNT(DISTINCT user_id) as active_users,
            EXTRACT(hour FROM created_at) as hour
        FROM messages 
        WHERE room_id = $1 
            AND created_at >= NOW() - INTERVAL '%d days'
            AND deleted_at IS NULL
        GROUP BY DATE(created_at), EXTRACT(hour FROM created_at)
        ORDER BY date, hour
    `

    rows, err := r.db.Queryx(fmt.Sprintf(query, days), roomID)
    if err != nil {
        return nil, fmt.Errorf("failed to get activity trends: %w", err)
    }
    defer rows.Close()

    var trends []models.ActivityTrend
    for rows.Next() {
        var trend models.ActivityTrend
        if err := rows.StructScan(&trend); err != nil {
            return nil, fmt.Errorf("failed to scan activity trend: %w", err)
        }
        trends = append(trends, trend)
    }

    return trends, nil
}

// BulkInsertUserActivity inserts user activities in batch
func (r *StatsRepository) BulkInsertUserActivity(activities []models.UserActivity) error {
    if len(activities) == 0 {
        return nil
    }

    tx, err := r.db.Beginx()
    if err != nil {
        return fmt.Errorf("failed to begin transaction: %w", err)
    }
    defer tx.Rollback()

    stmt, err := tx.Prepare(pq.CopyIn("user_activity", 
        "user_id", "room_id", "activity_type", "metadata"))
    if err != nil {
        return fmt.Errorf("failed to prepare copy statement: %w", err)
    }

    for _, activity := range activities {
        _, err = stmt.Exec(
            activity.UserID,
            activity.RoomID,
            activity.ActivityType,
            activity.Metadata,
        )
        if err != nil {
            return fmt.Errorf("failed to exec copy: %w", err)
        }
    }

    _, err = stmt.Exec()
    if err != nil {
        return fmt.Errorf("failed to exec final copy: %w", err)
    }

    err = stmt.Close()
    if err != nil {
        return fmt.Errorf("failed to close copy statement: %w", err)
    }

    return tx.Commit()
}

// GetDatabaseStats returns database performance statistics
func (r *StatsRepository) GetDatabaseStats() (map[string]interface{}, error) {
    stats := make(map[string]interface{})

    // Table sizes
    var tableStats []struct {
        TableName string `db:"table_name"`
        RowCount  int64  `db:"row_count"`
        SizeMB    int64  `db:"size_mb"`
    }

    err := r.db.Select(&tableStats, `
        SELECT 
            schemaname||'.'||tablename as table_name,
            n_tup_ins - n_tup_del as row_count,
            pg_total_relation_size(schemaname||'.'||tablename) / 1024 / 1024 as size_mb
        FROM pg_stat_user_tables 
        ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
    `)
    if err != nil {
        return nil, fmt.Errorf("failed to get table stats: %w", err)
    }

    stats["tables"] = tableStats

    // Connection stats
    var connStats struct {
        TotalConnections int `db:"total_connections"`
        ActiveConnections int `db:"active_connections"`
        IdleConnections  int `db:"idle_connections"`
    }

    err = r.db.QueryRowx(`
        SELECT 
            COUNT(*) as total_connections,
            COUNT(*) FILTER (WHERE state = 'active') as active_connections,
            COUNT(*) FILTER (WHERE state = 'idle') as idle_connections
        FROM pg_stat_activity 
        WHERE datname = current_database()
    `).StructScan(&connStats)
    if err != nil {
        return nil, fmt.Errorf("failed to get connection stats: %w", err)
    }

    stats["connections"] = connStats
    return stats, nil
}
```

---

## 🧪 Database Testing

### **Node.js Database Tests**

**tests/database/repositories.test.js**
```javascript
const UserRepository = require('../../src/repositories/UserRepository');
const RoomRepository = require('../../src/repositories/RoomRepository');
const DatabaseManager = require('../../src/config/database');

describe('Database Repositories', () => {
  let userRepo, roomRepo;

  beforeAll(async () => {
    await DatabaseManager.connect();
    userRepo = new UserRepository();
    roomRepo = new RoomRepository();

    // Clean up test data
    await DatabaseManager.getKnex().raw('TRUNCATE users, rooms, room_members, messages CASCADE');
  });

  afterAll(async () => {
    await DatabaseManager.disconnect();
  });

  describe('UserRepository', () => {
    test('should create user', async () => {
      const userData = {
        email: 'test@example.com',
        username: 'testuser',
        password: 'password123',
        displayName: 'Test User'
      };

      const user = await userRepo.create(userData);

      expect(user.email).toBe(userData.email);
      expect(user.username).toBe(userData.username);
      expect(user.id).toBeDefined();
    });

    test('should find user by email', async () => {
      const user = await userRepo.findByEmail('test@example.com');
      
      expect(user).toBeTruthy();
      expect(user.email).toBe('test@example.com');
    });

    test('should verify password', async () => {
      const user = await userRepo.findByEmail('test@example.com');
      const isValid = await userRepo.verifyPassword(user, 'password123');
      
      expect(isValid).toBe(true);
    });
  });

  describe('RoomRepository', () => {
    let userId;

    beforeEach(async () => {
      const user = await userRepo.findByEmail('test@example.com');
      userId = user.id;
    });

    test('should create room with creator membership', async () => {
      const roomData = {
        name: 'Test Room',
        description: 'A test room',
        createdBy: userId
      };

      const room = await roomRepo.create(roomData);

      expect(room.name).toBe(roomData.name);
      expect(room.created_by).toBe(userId);

      // Check creator is admin member
      const membership = await DatabaseManager.getKnex()('room_members')
        .select('role')
        .where('room_id', room.id)
        .where('user_id', userId)
        .first();

      expect(membership.role).toBe('admin');
    });

    test('should join room', async () => {
      const room = await roomRepo.list({ limit: 1 });
      const roomId = room.rooms[0].id;

      // Create another user
      const newUser = await userRepo.create({
        email: 'user2@example.com',
        username: 'user2',
        password: 'password123',
        displayName: 'User 2'
      });

      const membership = await roomRepo.joinRoom(roomId, newUser.id);

      expect(membership.role).toBe('member');
    });
  });
});
```

### **Go Database Tests**

**internal/repository/stats_repository_test.go**
```go
package repository

import (
    "analytics-service/internal/database"
    "analytics-service/internal/models"
    "testing"
    "time"

    _ "github.com/lib/pq"
)

func setupTestDB(t *testing.T) *StatsRepository {
    config := &database.Config{
        Host:         "localhost",
        Port:         5432,
        User:         "postgres",
        Password:     "password",
        DBName:       "chatdb_test",
        SSLMode:      "disable",
        MaxOpenConns: 5,
        MaxIdleConns: 2,
        MaxLifetime:  time.Hour,
    }

    db := database.NewDatabase(config)
    if err := db.Connect(); err != nil {
        t.Fatalf("Failed to connect to test database: %v", err)
    }

    return NewStatsRepository(db.GetDB())
}

func TestStatsRepository_GetRoomStats(t *testing.T) {
    repo := setupTestDB(t)

    // Test with non-existent room
    _, err := repo.GetRoomStats("non-existent-room")
    if err == nil {
        t.Error("Expected error for non-existent room")
    }

    // Note: In a real test, you'd seed test data first
    // and then test with known room IDs
}

func TestStatsRepository_GetTopActiveRooms(t *testing.T) {
    repo := setupTestDB(t)

    rooms, err := repo.GetTopActiveRooms(10)
    if err != nil {
        t.Errorf("Failed to get top active rooms: %v", err)
    }

    if len(rooms) > 10 {
        t.Errorf("Expected at most 10 rooms, got %d", len(rooms))
    }

    // Verify sorting (should be sorted by activity)
    for i := 1; i < len(rooms); i++ {
        if rooms[i-1].MessageCount < rooms[i].MessageCount {
            t.Error("Rooms not properly sorted by activity")
        }
    }
}

func BenchmarkStatsRepository_GetRoomStats(b *testing.B) {
    repo := setupTestDB(b)

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        // Use a known room ID for benchmarking
        _, _ = repo.GetRoomStats("room_general")
    }
}
```

---

## ✅ Implementation Checklist

- [ ] PostgreSQL database schema created
- [ ] Node.js database connection working
- [ ] Go database connection working
- [ ] Repository pattern implemented
- [ ] Transaction handling working
- [ ] Connection pooling configured
- [ ] Database migrations set up
- [ ] Indexes optimized for queries
- [ ] Database tests passing
- [ ] Performance monitoring active

---

## 🚀 Next Steps

Navigate to `05-caching-layer/` to add Redis caching for performance optimization.

---

## 🎯 Key Takeaways

1. **PostgreSQL excels at complex queries** - Rich features and performance
2. **Connection pooling is essential** - Manage database resources efficiently  
3. **Repository pattern separates concerns** - Clean architecture
4. **Transactions ensure data consistency** - ACID properties matter
5. **Indexes dramatically improve performance** - Design for your query patterns