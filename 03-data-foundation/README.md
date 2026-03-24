# Data Foundation & Schema Design

## Overview
This phase focuses on designing the database schema and setting up the data foundation for our chat application. You'll learn database design principles, PostgreSQL setup, and create the schema that will support our application's growth.

## Learning Objectives
- Design normalized database schemas
- Understand PostgreSQL data types and constraints
- Set up database migrations and seeding
- Learn indexing strategies for performance
- Implement proper foreign key relationships

## Prerequisites
- Basic SQL knowledge
- PostgreSQL installed locally
- Understanding of relational databases

## Phase Steps

### Step 1: Database Schema Design
**Duration**: 1-2 hours

#### What You'll Learn
- Entity-relationship modeling
- Normalization principles
- Database constraint design
- Index planning

#### Implementation

**Create database setup script (`database/setup.sql`):**
```sql
-- Drop database if exists (for fresh setup)
DROP DATABASE IF EXISTS chatapp;
DROP USER IF EXISTS chatuser;

-- Create user and database
CREATE USER chatuser WITH PASSWORD 'chatpass';
CREATE DATABASE chatapp OWNER chatuser;

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE chatapp TO chatuser;

-- Connect to database
\c chatapp;

-- Set timezone
SET timezone = 'UTC';
```

**Create main schema (`database/schema.sql`):**
```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    display_name VARCHAR(100) NOT NULL,
    avatar_url VARCHAR(500),
    is_active BOOLEAN DEFAULT true,
    is_verified BOOLEAN DEFAULT false,
    last_seen_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Rooms table
CREATE TABLE rooms (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    is_private BOOLEAN DEFAULT false,
    max_participants INTEGER DEFAULT 50,
    created_by UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Room participants (many-to-many relationship)
CREATE TABLE room_participants (
    room_id UUID NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    joined_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    role VARCHAR(20) DEFAULT 'member', -- admin, moderator, member
    is_muted BOOLEAN DEFAULT false,
    last_read_at TIMESTAMP WITH TIME ZONE,
    PRIMARY KEY (room_id, user_id)
);

-- Messages table
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    room_id UUID NOT NULL REFERENCES rooms(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    content TEXT NOT NULL,
    message_type VARCHAR(20) DEFAULT 'text', -- text, image, file, system
    edited_at TIMESTAMP WITH TIME ZONE,
    reply_to_id UUID REFERENCES messages(id),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Message reactions
CREATE TABLE message_reactions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    message_id UUID NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    reaction_type VARCHAR(20) NOT NULL, -- like, love, laugh, etc.
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(message_id, user_id, reaction_type)
);

-- User sessions (for session-based auth)
CREATE TABLE user_sessions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    session_token VARCHAR(255) UNIQUE NOT NULL,
    ip_address INET,
    user_agent TEXT,
    is_active BOOLEAN DEFAULT true,
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Analytics events (for tracking)
CREATE TABLE analytics_events (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    event_type VARCHAR(50) NOT NULL, -- user_login, message_sent, room_joined, etc.
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    room_id UUID REFERENCES rooms(id) ON DELETE SET NULL,
    properties JSONB, -- flexible properties for different event types
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Create indexes for performance
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_active ON users(is_active) WHERE is_active = true;

CREATE INDEX idx_rooms_active ON rooms(is_active) WHERE is_active = true;
CREATE INDEX idx_rooms_created_by ON rooms(created_by);

CREATE INDEX idx_room_participants_user ON room_participants(user_id);
CREATE INDEX idx_room_participants_room ON room_participants(room_id);

CREATE INDEX idx_messages_room_created ON messages(room_id, created_at DESC);
CREATE INDEX idx_messages_user ON messages(user_id);
CREATE INDEX idx_messages_reply_to ON messages(reply_to_id);

CREATE INDEX idx_message_reactions_message ON message_reactions(message_id);
CREATE INDEX idx_message_reactions_user ON message_reactions(user_id);

CREATE INDEX idx_user_sessions_token ON user_sessions(session_token);
CREATE INDEX idx_user_sessions_user_active ON user_sessions(user_id, is_active) WHERE is_active = true;

CREATE INDEX idx_analytics_events_type_created ON analytics_events(event_type, created_at DESC);
CREATE INDEX idx_analytics_events_user_created ON analytics_events(user_id, created_at DESC);
CREATE INDEX idx_analytics_events_room_created ON analytics_events(room_id, created_at DESC);

-- Add updated_at trigger for rooms and users
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_rooms_updated_at BEFORE UPDATE ON rooms
FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

**Create sample data (`database/seed.sql`):**
```sql
-- Insert test users
INSERT INTO users (id, email, username, display_name, password_hash, is_verified) VALUES
('a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'admin@example.com', 'admin', 'System Admin', '$2a$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', true),
('b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'alice@example.com', 'alice', 'Alice Johnson', '$2a$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', true),
('c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'bob@example.com', 'bob', 'Bob Smith', '$2a$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', true),
('d0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14', 'charlie@example.com', 'charlie', 'Charlie Brown', '$2a$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', false);

-- Insert test rooms
INSERT INTO rooms (id, name, description, created_by, is_private) VALUES
('10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'General', 'General discussion for everyone', 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', false),
('20eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'Tech Talk', 'Discussions about technology and programming', 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', false),
('30eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'Random', 'Random conversations and fun topics', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', false),
('40eebc99-9c0b-4ef8-bb6d-6bb9bd380a14', 'Private Group', 'Private discussion group', 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', true);

-- Add users to rooms
INSERT INTO room_participants (room_id, user_id, role) VALUES
-- General room (everyone)
('10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'admin'),
('10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'member'),
('10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'member'),
('10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'd0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14', 'member'),

-- Tech Talk
('20eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'admin'),
('20eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'moderator'),
('20eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'member'),

-- Random
('30eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'admin'),
('30eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'member'),
('30eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'd0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14', 'member'),

-- Private Group (admin and alice only)
('40eebc99-9c0b-4ef8-bb6d-6bb9bd380a14', 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'admin'),
('40eebc99-9c0b-4ef8-bb6d-6bb9bd380a14', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'member');

-- Insert sample messages
INSERT INTO messages (id, room_id, user_id, content, message_type) VALUES
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', '10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'Welcome to the general chat room!', 'system'),
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', '10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'Hello everyone! 👋', 'text'),
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', '10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'Hi Alice! How are you?', 'text'),
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a14', '20eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', 'Welcome to Tech Talk! Share your programming questions here.', 'system'),
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a15', '20eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'What do you think about the new Node.js features?', 'text'),
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a16', '20eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'The performance improvements in v20 are amazing!', 'text');

-- Insert some reactions
INSERT INTO message_reactions (message_id, user_id, reaction_type) VALUES
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'like'),
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'd0eebc99-9c0b-4ef8-bb6d-6bb9bd380a14', 'wave'),
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a15', 'c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', 'like'),
('50eebc99-9c0b-4ef8-bb6d-6bb9bd380a16', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', 'like');

-- Insert analytics events
INSERT INTO analytics_events (event_type, user_id, room_id, properties) VALUES
('user_login', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', NULL, '{"login_method": "password", "device": "desktop"}'),
('user_login', 'c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', NULL, '{"login_method": "password", "device": "mobile"}'),
('room_joined', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', '10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', '{"join_method": "direct"}'),
('message_sent', 'b0eebc99-9c0b-4ef8-bb6d-6bb9bd380a12', '10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', '{"message_length": 17, "has_emoji": true}'),
('message_sent', 'c0eebc99-9c0b-4ef8-bb6d-6bb9bd380a13', '10eebc99-9c0b-4ef8-bb6d-6bb9bd380a11', '{"message_length": 19, "has_emoji": false}');
```

### Step 2: Database Connection Setup
**Duration**: 30 minutes

#### Implementation

**Create database configuration (`database/config.js`):**
```javascript
const { Pool } = require('pg');

class DatabaseConfig {
  constructor() {
    this.config = {
      host: process.env.DB_HOST || 'localhost',
      port: process.env.DB_PORT || 5432,
      database: process.env.DB_NAME || 'chatapp',
      user: process.env.DB_USER || 'chatuser',
      password: process.env.DB_PASSWORD || 'chatpass',
      
      // Connection pool settings
      min: parseInt(process.env.DB_POOL_MIN) || 5,
      max: parseInt(process.env.DB_POOL_MAX) || 20,
      idleTimeoutMillis: parseInt(process.env.DB_IDLE_TIMEOUT) || 30000,
      connectionTimeoutMillis: parseInt(process.env.DB_CONNECT_TIMEOUT) || 5000,
      
      // SSL settings for production
      ssl: process.env.NODE_ENV === 'production' ? { rejectUnauthorized: false } : false
    };

    this.pool = null;
  }

  async connect() {
    if (this.pool) {
      return this.pool;
    }

    try {
      this.pool = new Pool(this.config);
      
      // Test connection
      const client = await this.pool.connect();
      await client.query('SELECT NOW()');
      client.release();
      
      console.log('✅ Database connected successfully');
      
      // Handle pool errors
      this.pool.on('error', (err) => {
        console.error('❌ Database pool error:', err);
      });
      
      return this.pool;
    } catch (error) {
      console.error('❌ Database connection failed:', error);
      throw error;
    }
  }

  async disconnect() {
    if (this.pool) {
      await this.pool.end();
      this.pool = null;
      console.log('✅ Database disconnected');
    }
  }

  getPool() {
    if (!this.pool) {
      throw new Error('Database not connected. Call connect() first.');
    }
    return this.pool;
  }
}

module.exports = new DatabaseConfig();
```

**Create database migrations (`database/migrations/001_initial_schema.sql`):**
```sql
-- This file contains the initial schema
-- In a real application, you'd have separate migration files for each change

-- Load the schema
\i schema.sql

-- Load seed data for development
\i seed.sql
```

### Step 3: Environment Configuration
**Duration**: 15 minutes

#### Implementation

**Create environment file template (`.env.example`):**
```env
# Database Configuration
DB_HOST=localhos
DB_PORT=5432
DB_NAME=chatapp
DB_USER=chatuser
DB_PASSWORD=chatpass
DB_POOL_MIN=5
DB_POOL_MAX=20
DB_IDLE_TIMEOUT=30000
DB_CONNECT_TIMEOUT=5000

# Application Configuration
NODE_ENV=development
PORT=3000
JWT_SECRET=your-super-secret-jwt-key
SESSION_SECRET=your-session-secret

# Redis Configuration (for later)
REDIS_URL=redis://localhost:6379

# Kafka Configuration (for later)
KAFKA_BROKERS=localhost:9092
```

### Step 4: Database Utilities
**Duration**: 30 minutes

#### Implementation

**Create database utilities (`database/utils.js`):**
```javascript
const fs = require('fs').promises;
const path = require('path');
const dbConfig = require('./config');

class DatabaseUtils {
  async runSQLFile(filename) {
    try {
      const pool = dbConfig.getPool();
      const sqlPath = path.join(__dirname, filename);
      const sql = await fs.readFile(sqlPath, 'utf8');
      
      // Split by semicolon and filter empty statements
      const statements = sql.split(';').filter(stmt => stmt.trim());
      
      for (const statement of statements) {
        if (statement.trim()) {
          await pool.query(statement);
        }
      }
      
      console.log(`✅ Successfully executed ${filename}`);
    } catch (error) {
      console.error(`❌ Error executing ${filename}:`, error);
      throw error;
    }
  }

  async setupDatabase() {
    console.log('🔄 Setting up database...');
    
    await dbConfig.connect();
    await this.runSQLFile('schema.sql');
    await this.runSQLFile('seed.sql');
    
    console.log('✅ Database setup complete!');
  }

  async resetDatabase() {
    console.log('🔄 Resetting database...');
    
    const pool = dbConfig.getPool();
    
    // Drop all tables in reverse dependency order
    const dropTables = [
      'analytics_events',
      'user_sessions', 
      'message_reactions',
      'messages',
      'room_participants',
      'rooms',
      'users'
    ];
    
    for (const table of dropTables) {
      try {
        await pool.query(`DROP TABLE IF EXISTS ${table} CASCADE`);
        console.log(`✅ Dropped table: ${table}`);
      } catch (error) {
        console.warn(`⚠️  Warning dropping ${table}:`, error.message);
      }
    }
    
    await this.setupDatabase();
    console.log('✅ Database reset complete!');
  }

  async checkConnection() {
    try {
      const pool = dbConfig.getPool();
      const result = await pool.query('SELECT version(), NOW() as current_time');
      console.log('✅ Database connection test:', result.rows[0]);
      return true;
    } catch (error) {
      console.error('❌ Database connection test failed:', error);
      return false;
    }
  }

  async getTableInfo() {
    try {
      const pool = dbConfig.getPool();
      const result = await pool.query(`
        SELECT 
          schemaname,
          tablename,
          tableowner
        FROM pg_catalog.pg_tables 
        WHERE schemaname != 'pg_catalog' 
        AND schemaname != 'information_schema'
        ORDER BY tablename;
      `);
      
      console.log('📊 Database tables:');
      console.table(result.rows);
      return result.rows;
    } catch (error) {
      console.error('❌ Error getting table info:', error);
      throw error;
    }
  }
}

module.exports = new DatabaseUtils();
```

**Create database CLI script (`database/cli.js`):**
```javascript
#!/usr/bin/env node

const dbUtils = require('./utils');
const dbConfig = require('./config');

async function main() {
  const command = process.argv[2];
  
  if (!command) {
    console.log(`
Database CLI Usage:
  node database/cli.js setup     - Set up database with schema and seed data
  node database/cli.js reset     - Reset database (drop all tables and recreate)
  node database/cli.js check     - Check database connection
  node database/cli.js tables    - List all tables
  node database/cli.js test      - Run test queries
    `);
    process.exit(0);
  }

  try {
    await dbConfig.connect();

    switch (command) {
      case 'setup':
        await dbUtils.setupDatabase();
        break;
        
      case 'reset':
        await dbUtils.resetDatabase();
        break;
        
      case 'check':
        await dbUtils.checkConnection();
        break;
        
      case 'tables':
        await dbUtils.getTableInfo();
        break;
        
      case 'test':
        await runTestQueries();
        break;
        
      default:
        console.error(`❌ Unknown command: ${command}`);
        process.exit(1);
    }
  } catch (error) {
    console.error('❌ CLI Error:', error);
    process.exit(1);
  } finally {
    await dbConfig.disconnect();
  }
}

async function runTestQueries() {
  console.log('🔍 Running test queries...');
  
  const pool = dbConfig.getPool();
  
  // Test user count
  const userCount = await pool.query('SELECT COUNT(*) FROM users');
  console.log(`👥 Total users: ${userCount.rows[0].count}`);
  
  // Test room count  
  const roomCount = await pool.query('SELECT COUNT(*) FROM rooms');
  console.log(`🏠 Total rooms: ${roomCount.rows[0].count}`);
  
  // Test message count
  const messageCount = await pool.query('SELECT COUNT(*) FROM messages');
  console.log(`💬 Total messages: ${messageCount.rows[0].count}`);
  
  // Test complex query
  const roomStats = await pool.query(`
    SELECT 
      r.name,
      COUNT(DISTINCT rp.user_id) as participants,
      COUNT(m.id) as messages
    FROM rooms r
    LEFT JOIN room_participants rp ON r.id = rp.room_id
    LEFT JOIN messages m ON r.id = m.room_id
    GROUP BY r.id, r.name
    ORDER BY messages DESC
  `);
  
  console.log('\n📊 Room Statistics:');
  console.table(roomStats.rows);
}

// Handle process termination
process.on('SIGINT', async () => {
  console.log('\n🔄 Shutting down...');
  await dbConfig.disconnect();
  process.exit(0);
});

if (require.main === module) {
  main();
}

module.exports = { main, runTestQueries };
```

### Step 5: Package.json Scripts
**Duration**: 10 minutes

#### Implementation

**Add to `package.json` scripts:**
```json
{
  "scripts": {
    "db:setup": "node database/cli.js setup",
    "db:reset": "node database/cli.js reset", 
    "db:check": "node database/cli.js check",
    "db:tables": "node database/cli.js tables",
    "db:test": "node database/cli.js test"
  }
}
```

## Testing Your Setup

**1. Set up environment:**
```bash
cp .env.example .env
# Edit .env with your database credentials
```

**2. Install PostgreSQL and create database:**
```bash
# On macOS
brew install postgresql
brew services start postgresql

# Create database
npm run db:setup
```

**3. Test the setup:**
```bash
npm run db:check
npm run db:tables
npm run db:test
```

## Key Concepts Explained

### **Database Schema Design Principles**

**1. Normalization:**
- Users, rooms, and messages are in separate tables
- Many-to-many relationships use junction tables
- Foreign keys ensure referential integrity

**2. UUIDs vs Auto-increment:**
- UUIDs provide better distributed system support
- No collision between different services
- Better for microservices architecture

**3. Indexing Strategy:**
- Index on frequently queried columns
- Composite indexes for multi-column queries
- Consider query patterns when designing indexes

**4. JSONB for Flexibility:**
- Analytics events use JSONB for flexible properties
- Allows different event types without schema changes
- Still searchable and indexable

### **PostgreSQL Features Used**

**1. Extensions:**
- uuid-ossp for UUID generation
- Future: pg_trgm for full-text search

**2. Data Types:**
- TIMESTAMP WITH TIME ZONE for proper timezone handling
- INET for IP address storage
- JSONB for semi-structured data

**3. Constraints:**
- UNIQUE constraints for business rules
- CHECK constraints for data validation
- Foreign keys for referential integrity

## Next Steps

After completing this phase, you'll have:

✅ Complete database schema design  
✅ PostgreSQL setup and configuration  
✅ Database utilities and CLI tools  
✅ Sample data for testing  
✅ Connection pooling configuration  

**Continue to**: [04-simple-apis](../04-simple-apis/) - Build basic file-based APIs before connecting to the database

## Common Issues & Solutions

**Issue**: Connection refused to PostgreSQL
**Solution**: Ensure PostgreSQL is running and credentials are correct

**Issue**: Permission denied creating database  
**Solution**: Make sure your user has CREATE DATABASE privileges

**Issue**: Schema already exists errors
**Solution**: Use `npm run db:reset` to start fresh

**Issue**: UUID extension not found
**Solution**: Install postgresql-contrib package