# 🟢 Node.js Chat Service Setup

## 🎯 Learning Objectives
- Understand Node.js project initialization
- Learn Express.js fundamentals
- Set up development environment
- Compare JavaScript vs TypeScript choices

## 🚀 What We're Building
A foundation for the chat service with:
- Express.js HTTP server
- Basic routing structure
- Development tooling
- Environment configuration

---

## 🤔 Technology Choices

### **JavaScript vs TypeScript**

#### **JavaScript (Our Choice for Learning)**
**Pros:**
- ✅ Faster development iteration
- ✅ No compilation step
- ✅ Smaller learning curve
- ✅ Focus on Node.js internals

**Cons:**
- ❌ Runtime type errors
- ❌ Less IDE support
- ❌ Harder refactoring

#### **TypeScript Alternative**
**When to use:**
- Large codebases (>10k lines)
- Multiple developers
- Complex data structures
- Production applications

**Example comparison:**
```javascript
// JavaScript
function createRoom(name, userId) {
  return { id: generateId(), name, userId, createdAt: new Date() };
}

// TypeScript  
interface Room {
  id: string;
  name: string;
  userId: string;
  createdAt: Date;
}

function createRoom(name: string, userId: string): Room {
  return { id: generateId(), name, userId, createdAt: new Date() };
}
```

### **Package Manager: npm vs yarn vs pnpm**

#### **npm (Our Choice)**
**Pros:**
- ✅ Comes with Node.js
- ✅ Most compatible
- ✅ Improved performance (v7+)

**Alternatives:**
- **Yarn**: Faster, better workspace support
- **pnpm**: Disk space efficient, strict dependencies

---

## 🔧 Implementation Steps

### **Step 1: Initialize Project**

```bash
cd chat-service
npm init -y
```

**What happens:**
- Creates `package.json` with defaults
- Sets up npm metadata
- Prepares for dependency installation

### **Step 2: Install Dependencies**

```bash
# Production dependencies
npm install express cors helmet morgan dotenv

# Development dependencies  
npm install --save-dev nodemon jest supertest
```

**Dependency explanation:**
- **express**: Web framework
- **cors**: Cross-origin requests
- **helmet**: Security headers
- **morgan**: HTTP logging
- **dotenv**: Environment variables
- **nodemon**: Auto-restart on changes
- **jest**: Testing framework
- **supertest**: HTTP testing

### **Step 3: Create Basic Server**

**src/app.js**
```javascript
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const morgan = require('morgan');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 3000;

// Middleware
app.use(helmet()); // Security headers
app.use(cors());   // Enable CORS
app.use(morgan('combined')); // Request logging
app.use(express.json({ limit: '10mb' })); // Parse JSON bodies
app.use(express.urlencoded({ extended: true })); // Parse URL-encoded bodies

// Basic route
app.get('/', (req, res) => {
  res.json({ 
    service: 'chat-service',
    version: '1.0.0',
    timestamp: new Date().toISOString()
  });
});

// Health check
app.get('/health', (req, res) => {
  res.json({ status: 'ok', uptime: process.uptime() });
});

// Error handling middleware
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong!' });
});

// 404 handler
app.use('*', (req, res) => {
  res.status(404).json({ error: 'Route not found' });
});

// Start server
app.listen(PORT, () => {
  console.log(`Chat service running on port ${PORT}`);
});

module.exports = app;
```

### **Step 4: Package.json Scripts**

```json
{
  "name": "chat-service",
  "version": "1.0.0",
  "description": "Real-time chat service built with Node.js",
  "main": "src/app.js",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "jest",
    "test:watch": "jest --watch"
  },
  "keywords": ["chat", "websocket", "express"],
  "author": "Your Name",
  "license": "MIT"
}
```

### **Step 5: Environment Configuration**

**.env.example**
```bash
# Server Configuration
PORT=3000
NODE_ENV=development

# Database (for later)
DATABASE_URL=postgresql://user:password@localhost:5432/chatdb

# Redis (for later)  
REDIS_URL=redis://localhost:6379

# Kafka (for later)
KAFKA_BROKERS=localhost:9092

# JWT (for later)
JWT_SECRET=your-super-secret-key
```

**.gitignore**
```
node_modules/
.env
.env.local
.env.development.local
.env.test.local
.env.production.local
npm-debug.log*
yarn-debug.log*
yarn-error.log*
.DS_Store
coverage/
dist/
```

---

## 🔍 Express.js Deep Dive

### **Application vs Router**
```javascript
const app = express();        // Main application
const router = express.Router(); // Modular routing

// App-level middleware (affects all routes)
app.use(express.json());

// Router-level middleware (affects router routes only)
router.use('/rooms', authMiddleware);
```

### **Middleware Execution Order**
```javascript
app.use(helmet());           // 1. Security headers
app.use(cors());            // 2. CORS handling
app.use(morgan('combined')); // 3. Request logging
app.use(express.json());    // 4. Body parsing
app.use('/api', routes);    // 5. Route handlers
app.use(errorHandler);      // 6. Error handling
app.use(notFoundHandler);   // 7. 404 handler
```

**Key principle**: Middleware executes in order of definition

### **Request/Response Cycle**
```
Client Request
      ↓
1. Security Middleware (helmet)
      ↓
2. CORS Middleware
      ↓  
3. Logging Middleware (morgan)
      ↓
4. Body Parser (express.json)
      ↓
5. Route Handler
      ↓
6. Response to Client
```

---

## 🎓 Node.js Runtime Insights

### **Event Loop Basics**
```javascript
console.log('1. Synchronous');

setTimeout(() => {
  console.log('3. Timer callback'); 
}, 0);

setImmediate(() => {
  console.log('4. Immediate callback');
});

process.nextTick(() => {
  console.log('2. Next tick');
});

console.log('1. Synchronous end');

// Output: 1, 1, 2, 3, 4
```

**Event Loop Phases:**
1. **Timer phase**: setTimeout, setInterval
2. **Poll phase**: Fetch new I/O events
3. **Check phase**: setImmediate callbacks
4. **Close callbacks**: socket.on('close')

### **Memory Usage Monitoring**
```javascript
// Add to your app.js for learning
setInterval(() => {
  const used = process.memoryUsage();
  console.log('Memory usage:', {
    rss: Math.round(used.rss / 1024 / 1024) + ' MB',      // Total
    heapUsed: Math.round(used.heapUsed / 1024 / 1024) + ' MB', // V8
    external: Math.round(used.external / 1024 / 1024) + ' MB'  // C++
  });
}, 10000); // Every 10 seconds
```

---

## 🧪 Testing Setup

**tests/app.test.js**
```javascript
const request = require('supertest');
const app = require('../src/app');

describe('Chat Service', () => {
  test('GET / should return service info', async () => {
    const response = await request(app)
      .get('/')
      .expect(200);
    
    expect(response.body.service).toBe('chat-service');
    expect(response.body.version).toBe('1.0.0');
  });

  test('GET /health should return status', async () => {
    const response = await request(app)
      .get('/health')
      .expect(200);
    
    expect(response.body.status).toBe('ok');
    expect(response.body.uptime).toBeGreaterThan(0);
  });

  test('GET /nonexistent should return 404', async () => {
    const response = await request(app)
      .get('/nonexistent')
      .expect(404);
    
    expect(response.body.error).toBe('Route not found');
  });
});
```

---

## 🚀 Running the Service

### **Development Mode**
```bash
npm run dev
# Server starts with auto-reload
# Visit: http://localhost:3000
```

### **Production Mode**
```bash
npm start
# Server starts normally
# No auto-reload
```

### **Testing**
```bash
npm test
# Runs all tests once

npm run test:watch  
# Runs tests in watch mode
```

---

## 📊 Performance Considerations

### **Express.js Optimizations**
```javascript
// Enable trust proxy for production
app.set('trust proxy', 1);

// Disable x-powered-by header
app.disable('x-powered-by');

// Set JSON spaces (0 for production)
app.set('json spaces', process.env.NODE_ENV === 'production' ? 0 : 2);
```

### **Memory Monitoring**
```bash
# Check Node.js memory usage
node --max-old-space-size=4096 src/app.js

# Enable V8 profiling
node --prof src/app.js
```

---

## ✅ Verification Checklist

- [ ] Node.js service starts successfully
- [ ] GET / returns service information
- [ ] GET /health returns status
- [ ] 404 handling works for unknown routes
- [ ] Environment variables load correctly
- [ ] Tests pass with npm test
- [ ] Nodemon restarts on file changes

---

## 🔧 Troubleshooting

### **Common Issues**

**Port already in use:**
```bash
lsof -ti:3000 | xargs kill -9  # Kill process on port 3000
```

**Module not found:**
```bash
rm -rf node_modules package-lock.json
npm install
```

**Permission errors:**
```bash
sudo chown -R $(whoami) ~/.npm  # Fix npm permissions
```

---

## 🚀 Next Steps

Navigate to `03-go-setup/` to create the Analytics Service in Go.

---

## 🎯 Key Takeaways

1. **Express.js** provides minimal structure - you choose architecture
2. **Middleware order matters** for request processing
3. **Environment configuration** separates concerns
4. **Testing setup early** prevents technical debt
5. **Development tools** (nodemon) boost productivity