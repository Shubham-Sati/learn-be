# Repository Structure Guide

## Overview

This learning project uses **separate repositories** for each microservice, following industry best practices for microservices architecture. This guide explains how to set up, manage, and work with multiple repositories effectively.

## Repository Architecture

```
Workspace/
├── learn-backend-docs/           # This documentation repository
├── chat-service/                # Node.js chat service repository
├── analytics-service/           # Go analytics service repository  
├── db-migration/               # Database schema repository
└── infrastructure/             # Deployment scripts (optional)
```

## Individual Repository Setup

### 1. Chat Service Repository

**Purpose**: Real-time chat functionality with Node.js and Express

**Repository**: `chat-service`

**Setup Commands**:
```bash
mkdir chat-service && cd chat-service
git init
echo "# Chat Service" > README.md

# Create directory structure
mkdir -p src/{controllers,services,routes,middleware,models}
mkdir -p tests docs

# Initialize Node.js project
npm init -y
npm install express cors morgan dotenv helmet bcryptjs jsonwebtoken

# Create environment file
cp .env.example .env

# First commit
git add .
git commit -m "Initial chat service setup"
```

**Key Files**:
- `src/server.js` - Main application entry point
- `src/routes/` - API route definitions
- `src/controllers/` - Request handlers
- `src/services/` - Business logic
- `src/middleware/` - Custom middleware
- `package.json` - Dependencies and scripts
- `Dockerfile` - Container configuration

### 2. Analytics Service Repository

**Purpose**: Data processing and analytics with Go

**Repository**: `analytics-service`

**Setup Commands**:
```bash
mkdir analytics-service && cd analytics-service
git init
echo "# Analytics Service" > README.md

# Create directory structure
mkdir -p cmd/server
mkdir -p internal/{handlers,services,models,middleware}
mkdir -p tests docs

# Initialize Go module
go mod init analytics-service
go get github.com/gin-gonic/gin
go get github.com/joho/godotenv

# Create environment file
cp .env.example .env

# First commit
git add .
git commit -m "Initial analytics service setup"
```

**Key Files**:
- `cmd/server/main.go` - Application entry point
- `internal/handlers/` - HTTP request handlers
- `internal/services/` - Business logic
- `internal/models/` - Data structures
- `go.mod` - Go dependencies
- `Dockerfile` - Container configuration

### 3. Database Migration Repository

**Purpose**: Database schema, migrations, and seed data

**Repository**: `db-migration`

**Setup Commands**:
```bash
mkdir db-migration && cd db-migration
git init
echo "# Database Migrations" > README.md

# Create directory structure
mkdir -p migrations seeds scripts docs

# Create initial files
echo "#!/bin/bash" > scripts/migrate.sh
echo "#!/bin/bash" > scripts/rollback.sh
chmod +x scripts/*.sh

# First commit
git add .
git commit -m "Initial database migration setup"
```

**Key Files**:
- `migrations/` - SQL migration files
- `seeds/` - Sample data for development/testing
- `scripts/` - Database management scripts
- `docs/schema-design.md` - Database documentation

## Development Workflow

### Option 1: Manual Terminal Management (Recommended for Learning)

**Advantages**:
- Simple and straightforward
- Easy to debug each service individually
- Clear separation of concerns

**Workflow**:
```bash
# Terminal 1: Chat Service
cd chat-service
npm run dev

# Terminal 2: Analytics Service  
cd analytics-service
go run cmd/server/main.go

# Terminal 3: Database Operations
cd db-migration
./scripts/migrate.sh
```

### Option 2: IDE Workspace

Most modern IDEs support multi-repository workspaces:

**VS Code**: Create a workspace file
```json
{
    "folders": [
        {"path": "./chat-service"},
        {"path": "./analytics-service"},
        {"path": "./db-migration"},
        {"path": "./learn-backend-docs"}
    ]
}
```

**IntelliJ/GoLand**: Open multiple projects in the same window

### Option 3: Development Scripts

Create helper scripts in each repository:

**chat-service/scripts/dev.sh**:
```bash
#!/bin/bash
echo "🚀 Starting Chat Service..."
npm install
npm run dev
```

**analytics-service/scripts/dev.sh**:
```bash
#!/bin/bash
echo "🚀 Starting Analytics Service..."
go mod tidy
go run cmd/server/main.go
```

### Option 4: Docker Compose (Advanced)

Create a separate repository for orchestration:

**infrastructure/docker-compose.yml**:
```yaml
version: '3.8'
services:
  chat-service:
    build: ../chat-service
    ports: ["3000:3000"]
  
  analytics-service:
    build: ../analytics-service
    ports: ["8080:8080"]
  
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: chatapp
    ports: ["5432:5432"]
```

## Repository Management Best Practices

### 1. Version Control Strategy

**Independent Versioning**:
```bash
# Each repository has its own version tags
chat-service: v1.0.0, v1.1.0, v2.0.0
analytics-service: v1.0.0, v1.2.0, v1.3.0
db-migration: v1.0.0, v1.1.0, v1.1.1
```

**Commit Message Convention**:
```
feat: add user authentication endpoint
fix: resolve connection pooling issue
docs: update API documentation
```

### 2. Documentation Strategy

**Repository-Specific Documentation**:
- Each repo has its own comprehensive README
- API documentation in each service
- Deployment instructions per service

**Centralized Architecture Documentation**:
- Keep architectural decisions in this learning repo
- Cross-service interaction diagrams
- Overall system documentation

### 3. Dependency Management

**Node.js (Chat Service)**:
```bash
# Lock exact versions for production
npm shrinkwrap
```

**Go (Analytics Service)**:
```bash
# Vendor dependencies for reproducible builds
go mod vendor
```

### 4. Environment Configuration

**Separate Configuration per Environment**:
```
.env.development
.env.staging  
.env.production
```

**Shared Configuration Management**:
- Use environment variables for service discovery
- Configuration service for shared settings
- Secrets management (HashiCorp Vault, AWS Secrets Manager)

## Integration Testing Across Repositories

### 1. API Contract Testing

**Create a separate testing repository**:
```bash
mkdir integration-tests && cd integration-tests
git init
```

**Test Structure**:
```
integration-tests/
├── tests/
│   ├── chat-service/
│   ├── analytics-service/
│   └── end-to-end/
├── scripts/
│   ├── setup-test-env.sh
│   └── run-tests.sh
└── docker-compose.test.yml
```

### 2. Service Communication Testing

**Test service interactions**:
- Chat service → Analytics service communication
- Database integration tests
- Event flow testing (when Kafka is added)

## CI/CD Strategy for Multiple Repositories

### Option 1: Independent Pipelines

Each repository has its own CI/CD pipeline:

**chat-service/.github/workflows/ci.yml**:
```yaml
name: Chat Service CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
      - run: npm test
```

### Option 2: Orchestrated Deployment

Create a deployment repository that coordinates releases:

**deployment/scripts/deploy-all.sh**:
```bash
#!/bin/bash
# Deploy all services in correct order
./deploy-db.sh
./deploy-analytics.sh  
./deploy-chat.sh
```

## Common Challenges and Solutions

### 1. **Challenge**: Keeping documentation in sync
**Solution**: 
- Use automated documentation generation
- Regular documentation review process
- Architecture decision records (ADRs)

### 2. **Challenge**: Cross-service changes
**Solution**:
- API versioning strategy
- Backward compatibility requirements
- Feature flags for gradual rollouts

### 3. **Challenge**: Local development complexity
**Solution**:
- Docker Compose for local environment
- Service mocking for isolated development
- Clear setup documentation

### 4. **Challenge**: Debugging distributed issues
**Solution**:
- Centralized logging (ELK stack)
- Distributed tracing (Jaeger)
- Service mesh for observability

## Migration from Monorepo (If Needed)

If you started with a monorepo and want to split:

```bash
# Extract chat service
git subtree push --prefix=chat-service origin chat-service

# Extract analytics service  
git subtree push --prefix=analytics-service origin analytics-service

# Maintain history while splitting
git filter-branch --subdirectory-filter chat-service -- --all
```

## Recommended Tools

### Repository Management:
- **Git submodules**: Track specific versions across repos
- **Git subtrees**: Merge repositories while maintaining history
- **Lerna**: Manage multiple JavaScript repositories
- **Go workspaces**: Manage multiple Go modules

### Development:
- **Docker**: Consistent development environments
- **Tilt**: Kubernetes development environment
- **Skaffold**: Continuous development for Kubernetes

### Monitoring:
- **GitHub Actions**: CI/CD pipelines
- **Dependabot**: Automated dependency updates
- **CodeClimate**: Code quality across repositories

## Next Steps

1. **Choose Your Approach**: Start with manual terminal management for learning
2. **Set Up Repositories**: Create the three main repositories
3. **Establish Workflow**: Develop your preferred development workflow
4. **Document Decisions**: Keep track of architectural decisions
5. **Iterate**: Improve the workflow as you learn and grow

Remember: The goal is to learn backend concepts effectively. Choose the repository management approach that best supports your learning journey!