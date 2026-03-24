# 📁 Project Structure Setup

## 🎯 Learning Objective
Understand how to organize a multi-service project for scalability and maintainability.

## 🏗️ Folder Structure Patterns

### **Monorepo vs Multi-repo**

#### **Monorepo (Our Choice)**
```
learn-be/
├── chat-service/          # Node.js service
├── analytics-service/     # Go service  
├── shared/               # Common configs/docs
├── docker-compose.yml    # Infrastructure
└── README.md
```

**Pros:**
- ✅ Unified tooling and CI/CD
- ✅ Shared dependencies management
- ✅ Easier local development
- ✅ Consistent coding standards

**Cons:**
- ❌ Larger repository size
- ❌ Deployment complexity
- ❌ Team ownership boundaries

#### **Multi-repo Alternative**
```
chat-service/             # Separate repo
analytics-service/        # Separate repo
infrastructure/           # Separate repo
```

**When to use Multi-repo:**
- Large teams (>50 developers)
- Different release cycles
- Strict service ownership
- Independent scaling needs

---

## 📂 Detailed Structure

### **Chat Service (Node.js)**
```
chat-service/
├── src/
│   ├── controllers/      # Route handlers
│   ├── middleware/       # Express middleware
│   ├── models/          # Data models
│   ├── routes/          # Route definitions
│   ├── services/        # Business logic
│   ├── utils/           # Helper functions
│   └── app.js           # Express app setup
├── tests/
│   ├── unit/
│   └── integration/
├── package.json
├── .env.example
├── .gitignore
└── README.md
```

#### **Why This Structure?**
- **Controllers**: Thin layer, handle HTTP specifics
- **Services**: Business logic, testable
- **Models**: Data structures and validation
- **Middleware**: Cross-cutting concerns
- **Separation**: Easy to test and maintain

### **Analytics Service (Go)**
```
analytics-service/
├── cmd/
│   └── server/
│       └── main.go      # Application entry point
├── internal/
│   ├── handlers/        # HTTP handlers
│   ├── middleware/      # Gin middleware
│   ├── models/         # Data structures
│   ├── services/       # Business logic
│   └── repository/     # Data access
├── pkg/                # Public packages
├── tests/
├── go.mod
├── go.sum
├── .env.example
└── README.md
```

#### **Go-Specific Conventions**
- **cmd/**: Application entry points
- **internal/**: Private application code
- **pkg/**: Public library code
- **No src/**: Go doesn't use src folder

---

## 🔧 Implementation Steps

### **Step 1: Create Root Structure**
```bash
mkdir chat-service analytics-service shared
```

### **Step 2: Node.js Service Structure**
```bash
cd chat-service
mkdir -p src/{controllers,middleware,models,routes,services,utils} tests/{unit,integration}
touch src/app.js package.json .env.example .gitignore README.md
```

### **Step 3: Go Service Structure**
```bash
cd ../analytics-service
mkdir -p cmd/server internal/{handlers,middleware,models,services,repository} pkg tests
touch cmd/server/main.go go.mod .env.example README.md
```

### **Step 4: Shared Resources**
```bash
cd ../shared
mkdir -p configs docs scripts
touch docker-compose.yml .env.example
```

---

## 🎓 Architecture Patterns

### **Layered Architecture**
```
┌─────────────────┐
│   Controllers   │  ← HTTP Layer
├─────────────────┤
│    Services     │  ← Business Logic
├─────────────────┤
│   Repository    │  ← Data Access
├─────────────────┤
│    Database     │  ← Persistence
└─────────────────┘
```

**Benefits:**
- Clear separation of concerns
- Easy to test each layer
- Swappable components
- Familiar pattern

**Alternatives:**
- **Hexagonal Architecture**: Domain at center
- **Clean Architecture**: Dependency inversion
- **Microkernel**: Plugin-based
- **Event-Driven**: Async communication

### **Dependency Direction**
```
Controllers → Services → Repository → Database
     ↑           ↑           ↑
   HTTP      Business     Data
  Layer       Logic      Access
```

**Rule**: Dependencies flow inward, never outward

---

## 📋 Configuration Strategy

### **Environment-Based Config**
```
.env.development     # Local development
.env.test           # Testing environment  
.env.staging        # Staging environment
.env.production     # Production environment
.env.example        # Template (committed)
```

### **Config Hierarchy**
1. **Environment variables** (highest priority)
2. **Environment files** (.env.production)
3. **Default values** (in code)

### **Sensitive Data**
- ✅ Use environment variables
- ✅ Add to .env.example (without values)
- ❌ Never commit real secrets
- ❌ Don't hardcode in source

---

## 🔍 Language-Specific Considerations

### **Node.js Package Management**
```json
{
  "name": "chat-service",
  "version": "1.0.0",
  "scripts": {
    "start": "node src/app.js",
    "dev": "nodemon src/app.js",
    "test": "jest"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

### **Go Module Management**
```go
module analytics-service

go 1.21

require (
    github.com/gin-gonic/gin v1.9.1
)
```

---

## ✅ Implementation Checklist

- [ ] Create root project structure
- [ ] Set up Node.js service folders
- [ ] Set up Go service folders
- [ ] Create shared resources directory
- [ ] Add .gitignore files
- [ ] Create README templates
- [ ] Set up environment file templates

---

## 🚀 Next Steps

Navigate to `02-nodejs-setup/` to initialize the Chat Service with Express.

---

## 🎯 Key Takeaways

1. **Structure affects maintainability** more than performance
2. **Consistency** across services reduces cognitive load
3. **Separation of concerns** enables better testing
4. **Environment configuration** is crucial for deployment
5. **Language conventions** should be respected