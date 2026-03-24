# Load Testing & Performance Optimization

## Overview
This phase focuses on performance testing and optimization for our real-time chat and analytics microservices. You'll learn to identify bottlenecks, measure system performance, and optimize for high load scenarios.

## Learning Objectives
- Understand different types of load testing (stress, volume, spike)
- Implement load testing with k6 and Artillery
- Profile Node.js and Go applications
- Optimize database queries and connections
- Implement horizontal scaling strategies
- Monitor performance metrics during load tests

## Prerequisites
- Completed phases 01-08
- Services running with monitoring enabled
- Database and Redis properly configured

## Phase Steps

### Step 1: Load Testing Strategy & Tools
**Duration**: 1-2 hours

#### What You'll Learn
- Load testing methodologies
- Tool selection criteria
- Test scenario design

#### Implementation

**Create load testing directory structure:**
```bash
mkdir -p load-tests/{scripts,results,configs}
```

**Install k6 (primary tool):**
```bash
# macOS
brew install k6

# Linux
sudo apt update
sudo apt install k6

# Windows
choco install k6
```

**Install Artillery (WebSocket testing):**
```bash
npm install -g artillery artillery-plugin-metrics-by-endpoint
```

**Create basic k6 script (`load-tests/scripts/chat-api-load.js`):**
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Counter, Rate } from 'k6/metrics';

// Custom metrics
const errorRate = new Rate('error_rate');
const apiCalls = new Counter('api_calls');

export let options = {
  scenarios: {
    // Smoke test
    smoke: {
      executor: 'constant-vus',
      vus: 1,
      duration: '30s',
      tags: { test_type: 'smoke' },
    },
    // Load test
    load: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '2m', target: 10 },
        { duration: '5m', target: 10 },
        { duration: '2m', target: 0 },
      ],
      tags: { test_type: 'load' },
    },
    // Stress test
    stress: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '2m', target: 100 },
        { duration: '5m', target: 100 },
        { duration: '2m', target: 200 },
        { duration: '5m', target: 200 },
        { duration: '10m', target: 0 },
      ],
      tags: { test_type: 'stress' },
    },
  },
  thresholds: {
    http_req_duration: ['p(95)<500', 'p(99)<1000'],
    http_req_failed: ['rate<0.01'],
    error_rate: ['rate<0.05'],
  },
};

const BASE_URL = 'http://localhost:3000';
let authToken = '';

export function setup() {
  // Register a test user
  const registerRes = http.post(`${BASE_URL}/auth/register`, {
    email: 'loadtest@test.com',
    password: 'password123',
    username: 'loadtest'
  });

  check(registerRes, {
    'registration successful': (r) => r.status === 201,
  });

  // Login to get auth token
  const loginRes = http.post(`${BASE_URL}/auth/login`, {
    email: 'loadtest@test.com',
    password: 'password123'
  });

  const loginData = JSON.parse(loginRes.body);
  return { token: loginData.token };
}

export default function(data) {
  const headers = {
    'Authorization': `Bearer ${data.token}`,
    'Content-Type': 'application/json',
  };

  // Test chat room creation
  const createRoomRes = http.post(
    `${BASE_URL}/rooms`,
    JSON.stringify({
      name: `Load Test Room ${Math.random()}`,
      description: 'Load testing room'
    }),
    { headers }
  );

  const success = check(createRoomRes, {
    'room created': (r) => r.status === 201,
    'response time < 500ms': (r) => r.timings.duration < 500,
  });

  errorRate.add(!success);
  apiCalls.add(1);

  if (success) {
    const room = JSON.parse(createRoomRes.body);
    
    // Send multiple messages to the room
    for (let i = 0; i < 5; i++) {
      const messageRes = http.post(
        `${BASE_URL}/rooms/${room.id}/messages`,
        JSON.stringify({
          content: `Load test message ${i} - ${Math.random()}`
        }),
        { headers }
      );

      check(messageRes, {
        'message sent': (r) => r.status === 201,
      });

      sleep(0.1); // 100ms between messages
    }

    // Get room messages
    const messagesRes = http.get(
      `${BASE_URL}/rooms/${room.id}/messages`,
      { headers }
    );

    check(messagesRes, {
      'messages retrieved': (r) => r.status === 200,
    });
  }

  sleep(1);
}

export function teardown(data) {
  // Cleanup test data
  console.log('Load test completed');
}
```

#### Key Concepts Explained

**Load Testing Types:**
- **Smoke Testing**: Minimal load to verify system works
- **Load Testing**: Expected normal load
- **Stress Testing**: Beyond normal capacity
- **Spike Testing**: Sudden load increases
- **Volume Testing**: Large amounts of data

**Performance Metrics:**
- **Response Time**: Time to complete request
- **Throughput**: Requests per second
- **Error Rate**: Percentage of failed requests
- **Resource Utilization**: CPU, memory, disk usage

### Step 2: WebSocket Load Testing
**Duration**: 1-2 hours

#### What You'll Learn
- Test real-time connections at scale
- Measure WebSocket connection overhead
- Simulate concurrent user behavior

#### Implementation

**Create Artillery WebSocket test (`load-tests/scripts/websocket-load.yml`):**
```yaml
config:
  target: 'ws://localhost:3000'
  phases:
    - duration: 60
      arrivalRate: 10
      name: "Ramp up"
    - duration: 120
      arrivalRate: 50
      name: "Sustained load"
  engines:
    ws:
      pool: 10
  processor: "./websocket-functions.js"

scenarios:
  - name: "Chat simulation"
    weight: 100
    engine: ws
    flow:
      - connect:
          headers:
            Authorization: "Bearer {{ $randomString() }}"
      - think: 1
      - send:
          data:
            type: "join_room"
            roomId: "{{ $randomInt(1, 10) }}"
      - think: 2
      - loop:
          - send:
              data:
                type: "message"
                content: "Load test message {{ $randomString() }}"
                roomId: "{{ roomId }}"
          - think: 3
        count: 10
      - send:
          data:
            type: "leave_room"
            roomId: "{{ roomId }}"
```

**Create WebSocket helper functions (`load-tests/scripts/websocket-functions.js`):**
```javascript
module.exports = {
  generateAuthToken,
  logMessage,
  validateResponse
};

function generateAuthToken(context, events, done) {
  // Generate a mock JWT token for testing
  const payload = {
    userId: Math.floor(Math.random() * 10000),
    email: `user${Math.random()}@test.com`
  };
  
  context.vars.authToken = 'mock-token-' + Math.random();
  return done();
}

function logMessage(context, events, done) {
  console.log('WebSocket message sent:', context.vars.message);
  return done();
}

function validateResponse(context, events, done) {
  // Add custom validation logic
  return done();
}
```

### Step 3: Application Profiling
**Duration**: 2-3 hours

#### What You'll Learn
- Profile Node.js with clinic.js and 0x
- Profile Go applications with pprof
- Identify memory leaks and CPU hotspots
- Optimize critical code paths

#### Implementation

**Install Node.js profiling tools:**
```bash
npm install -g clinic 0x autocannon
cd chat-service
npm install --save-dev clinic
```

**Add profiling scripts to `chat-service/package.json`:**
```json
{
  "scripts": {
    "profile:cpu": "clinic doctor -- node server.js",
    "profile:memory": "clinic heapprofiler -- node server.js", 
    "profile:flame": "0x -- node server.js",
    "bench": "autocannon -c 100 -d 30 http://localhost:3000"
  }
}
```

**Create performance test endpoint (`chat-service/routes/performance.js`):**
```javascript
const express = require('express');
const router = express.Router();

// CPU intensive endpoint for testing
router.get('/cpu-intensive', (req, res) => {
  const start = Date.now();
  let result = 0;
  
  // Simulate CPU-intensive operation
  for (let i = 0; i < 1000000; i++) {
    result += Math.sqrt(i);
  }
  
  res.json({
    result,
    duration: Date.now() - start,
    message: 'CPU intensive operation completed'
  });
});

// Memory allocation test
router.get('/memory-test', (req, res) => {
  const data = [];
  
  // Allocate memory
  for (let i = 0; i < 100000; i++) {
    data.push({
      id: i,
      data: 'x'.repeat(100),
      timestamp: new Date()
    });
  }
  
  res.json({
    allocated: data.length,
    memory: process.memoryUsage(),
    message: 'Memory allocation test completed'
  });
});

module.exports = router;
```

**Go service profiling setup (`analytics-service/cmd/main.go`):**
```go
package main

import (
    "log"
    "net/http"
    _ "net/http/pprof" // Enable pprof endpoints
    "context"
    "time"
    
    "github.com/gin-gonic/gin"
)

func main() {
    // Enable pprof endpoints in development
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()
    
    r := gin.Default()
    
    // CPU intensive endpoint for testing
    r.GET("/cpu-intensive", func(c *gin.Context) {
        start := time.Now()
        result := 0.0
        
        // Simulate CPU-intensive operation
        for i := 0; i < 1000000; i++ {
            result += math.Sqrt(float64(i))
        }
        
        c.JSON(http.StatusOK, gin.H{
            "result": result,
            "duration": time.Since(start),
            "message": "CPU intensive operation completed",
        })
    })
    
    r.Run(":8080")
}
```

**Create profiling runner script (`load-tests/scripts/profile-runner.sh`):**
```bash
#!/bin/bash

echo "Starting application profiling..."

# Profile Node.js service
echo "Profiling Node.js service..."
cd ../chat-service
npm run profile:cpu &
NODE_PID=$!

sleep 5

# Run load test against Node.js
echo "Running load test against Node.js..."
k6 run ../load-tests/scripts/chat-api-load.js &
K6_PID=$!

sleep 30

# Kill processes
kill $NODE_PID
kill $K6_PID

echo "Node.js profiling complete. Check .clinic/ directory for results."

# Profile Go service
echo "Profiling Go service..."
cd ../analytics-service
go run cmd/main.go &
GO_PID=$!

sleep 5

# Generate Go profiles
echo "Generating Go profiles..."
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/profile?seconds=30 &
PPROF_PID=$!

sleep 35

kill $GO_PID
kill $PPROF_PID

echo "Go profiling complete. Check pprof web interface for results."
```

### Step 4: Database Performance Testing
**Duration**: 2-3 hours

#### What You'll Learn
- Test database under load
- Optimize queries and indexes
- Configure connection pooling
- Implement database monitoring

#### Implementation

**Create database load test (`load-tests/scripts/database-load.js`):**
```javascript
import { Client } from 'k6/experimental/postgres';

export let options = {
  scenarios: {
    db_load: {
      executor: 'ramping-vus',
      startVUs: 0,
      stages: [
        { duration: '1m', target: 20 },
        { duration: '3m', target: 20 },
        { duration: '1m', target: 0 },
      ],
    },
  },
};

const client = new Client('postgresql://username:password@localhost:5432/chatapp');

export function setup() {
  // Create test data
  client.execute(`
    INSERT INTO rooms (name, description) 
    SELECT 
      'Load Test Room ' || generate_series(1, 100),
      'Description for load test room'
  `);
}

export default function() {
  // Test concurrent reads
  const rooms = client.query('SELECT * FROM rooms ORDER BY created_at DESC LIMIT 10');
  
  // Test writes
  const roomId = Math.floor(Math.random() * 100) + 1;
  client.execute(`
    INSERT INTO messages (room_id, user_id, content) 
    VALUES ($1, $2, $3)
  `, [roomId, 1, `Load test message ${Math.random()}`]);
  
  // Test complex queries
  client.query(`
    SELECT r.name, COUNT(m.id) as message_count
    FROM rooms r
    LEFT JOIN messages m ON r.id = m.room_id
    WHERE r.created_at > NOW() - INTERVAL '1 hour'
    GROUP BY r.id, r.name
    ORDER BY message_count DESC
    LIMIT 5
  `);
}

export function teardown() {
  // Cleanup test data
  client.execute('DELETE FROM messages WHERE content LIKE \'Load test message%\'');
  client.execute('DELETE FROM rooms WHERE name LIKE \'Load Test Room%\'');
}
```

**Optimize database configuration (`database/postgresql.conf`):**
```conf
# Connection settings
max_connections = 200
shared_buffers = 256MB
work_mem = 4MB

# Performance settings
effective_cache_size = 1GB
random_page_cost = 1.1
checkpoint_completion_target = 0.9
wal_buffers = 16MB

# Monitoring
log_statement = 'all'
log_duration = on
log_min_duration_statement = 100
```

### Step 5: Performance Optimization
**Duration**: 3-4 hours

#### What You'll Learn
- Optimize Node.js event loop
- Implement Go concurrency patterns
- Cache optimization strategies
- Connection pooling tuning

#### Implementation

**Node.js optimizations (`chat-service/middleware/performance.js`):**
```javascript
const cluster = require('cluster');
const os = require('os');

// Enable clustering for production
if (cluster.isMaster && process.env.NODE_ENV === 'production') {
  const numCPUs = os.cpus().length;
  
  console.log(`Master ${process.pid} is running`);
  
  // Fork workers
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }
  
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died`);
    cluster.fork();
  });
} else {
  // Worker process
  require('../server.js');
}

// Performance monitoring middleware
const performanceMiddleware = (req, res, next) => {
  const start = process.hrtime.bigint();
  
  res.on('finish', () => {
    const duration = Number(process.hrtime.bigint() - start) / 1000000; // Convert to ms
    
    // Log slow requests
    if (duration > 100) {
      console.warn(`Slow request: ${req.method} ${req.path} - ${duration.toFixed(2)}ms`);
    }
    
    // Add performance header
    res.set('X-Response-Time', `${duration.toFixed(2)}ms`);
  });
  
  next();
};

module.exports = { performanceMiddleware };
```

**Go optimizations (`analytics-service/internal/performance/pool.go`):**
```go
package performance

import (
    "context"
    "runtime"
    "sync"
    "time"
)

// Worker pool for CPU-intensive tasks
type WorkerPool struct {
    numWorkers int
    jobs       chan Job
    results    chan Result
    wg         sync.WaitGroup
}

type Job struct {
    ID   int
    Data interface{}
}

type Result struct {
    JobID int
    Data  interface{}
    Error error
}

func NewWorkerPool(numWorkers int) *WorkerPool {
    if numWorkers <= 0 {
        numWorkers = runtime.NumCPU()
    }
    
    return &WorkerPool{
        numWorkers: numWorkers,
        jobs:       make(chan Job, numWorkers*2),
        results:    make(chan Result, numWorkers*2),
    }
}

func (wp *WorkerPool) Start(ctx context.Context) {
    for i := 0; i < wp.numWorkers; i++ {
        wp.wg.Add(1)
        go wp.worker(ctx)
    }
}

func (wp *WorkerPool) worker(ctx context.Context) {
    defer wp.wg.Done()
    
    for {
        select {
        case job, ok := <-wp.jobs:
            if !ok {
                return
            }
            
            // Process job (example: analytics calculation)
            result := wp.processJob(job)
            
            select {
            case wp.results <- result:
            case <-ctx.Done():
                return
            }
            
        case <-ctx.Done():
            return
        }
    }
}

func (wp *WorkerPool) processJob(job Job) Result {
    // Example: Process analytics data
    start := time.Now()
    
    // Simulate processing time
    time.Sleep(10 * time.Millisecond)
    
    return Result{
        JobID: job.ID,
        Data:  map[string]interface{}{
            "processed_at": start,
            "duration":     time.Since(start),
            "result":       "processed",
        },
    }
}

func (wp *WorkerPool) Submit(job Job) {
    wp.jobs <- job
}

func (wp *WorkerPool) GetResult() <-chan Result {
    return wp.results
}

func (wp *WorkerPool) Stop() {
    close(wp.jobs)
    wp.wg.Wait()
    close(wp.results)
}
```

**Connection pool optimization (`chat-service/database/pool.js`):**
```javascript
const { Pool } = require('pg');

// Optimized connection pool configuration
const pool = new Pool({
  host: process.env.DB_HOST || 'localhost',
  port: process.env.DB_PORT || 5432,
  database: process.env.DB_NAME || 'chatapp',
  user: process.env.DB_USER || 'postgres',
  password: process.env.DB_PASSWORD || '',
  
  // Pool configuration
  min: 5,                    // Minimum connections
  max: 20,                   // Maximum connections
  idleTimeoutMillis: 30000,  // Close idle connections after 30s
  connectionTimeoutMillis: 5000, // Timeout acquiring connection
  
  // Query configuration
  query_timeout: 5000,       // Query timeout
  statement_timeout: 10000,  // Statement timeout
  
  // Performance settings
  application_name: 'chat-service',
  keepAlive: true,
  keepAliveInitialDelayMillis: 10000,
});

// Pool monitoring
pool.on('connect', (client) => {
  console.log('New database connection established');
});

pool.on('error', (err, client) => {
  console.error('Database connection error:', err);
});

// Health check function
async function checkPoolHealth() {
  const client = await pool.connect();
  try {
    const result = await client.query('SELECT NOW()');
    console.log('Database pool health check passed:', result.rows[0]);
  } catch (err) {
    console.error('Database pool health check failed:', err);
  } finally {
    client.release();
  }
}

// Run health check every 5 minutes
setInterval(checkPoolHealth, 5 * 60 * 1000);

module.exports = pool;
```

### Step 6: Load Testing Automation
**Duration**: 2-3 hours

#### What You'll Learn
- Automate load testing pipelines
- Generate performance reports
- Set up performance alerts
- Integrate with CI/CD

#### Implementation

**Create load testing automation script (`load-tests/scripts/automated-testing.sh`):**
```bash
#!/bin/bash

set -e

echo "Starting automated load testing pipeline..."

# Configuration
RESULTS_DIR="load-tests/results/$(date +%Y%m%d_%H%M%S)"
REPORT_FILE="$RESULTS_DIR/performance-report.json"
THRESHOLD_FILE="load-tests/configs/thresholds.json"

mkdir -p "$RESULTS_DIR"

# Function to run test and check thresholds
run_test() {
    local test_name=$1
    local test_script=$2
    local test_results="$RESULTS_DIR/${test_name}-results.json"
    
    echo "Running $test_name..."
    
    # Run k6 test
    k6 run \
        --out json="$test_results" \
        --summary-export="$RESULTS_DIR/${test_name}-summary.json" \
        "$test_script"
    
    # Check if test passed
    if [ $? -eq 0 ]; then
        echo "✅ $test_name passed"
        echo "$test_name,PASS,$(date)" >> "$RESULTS_DIR/test-status.csv"
    else
        echo "❌ $test_name failed"
        echo "$test_name,FAIL,$(date)" >> "$RESULTS_DIR/test-status.csv"
        return 1
    fi
}

# Start services for testing
echo "Starting services..."
docker-compose up -d

# Wait for services to be ready
sleep 30

# Run load tests
run_test "smoke" "load-tests/scripts/smoke-test.js"
run_test "load" "load-tests/scripts/chat-api-load.js" 
run_test "stress" "load-tests/scripts/stress-test.js"
run_test "websocket" "load-tests/scripts/websocket-load.yml"

# Generate comprehensive report
node load-tests/scripts/generate-report.js "$RESULTS_DIR"

# Check against SLA thresholds
node load-tests/scripts/check-thresholds.js "$RESULTS_DIR" "$THRESHOLD_FILE"

# Clean up
docker-compose down

echo "Load testing completed. Results in: $RESULTS_DIR"
```

**Create report generator (`load-tests/scripts/generate-report.js`):**
```javascript
const fs = require('fs');
const path = require('path');

function generateReport(resultsDir) {
    const summaryFiles = fs.readdirSync(resultsDir)
        .filter(file => file.endsWith('-summary.json'));
    
    const report = {
        timestamp: new Date().toISOString(),
        environment: process.env.NODE_ENV || 'test',
        tests: []
    };
    
    summaryFiles.forEach(file => {
        const filePath = path.join(resultsDir, file);
        const summary = JSON.parse(fs.readFileSync(filePath, 'utf8'));
        
        const testName = file.replace('-summary.json', '');
        
        report.tests.push({
            name: testName,
            metrics: {
                http_req_duration: {
                    avg: summary.metrics.http_req_duration.avg,
                    p95: summary.metrics.http_req_duration['p(95)'],
                    p99: summary.metrics.http_req_duration['p(99)'],
                },
                http_req_failed: summary.metrics.http_req_failed.rate,
                http_reqs: summary.metrics.http_reqs.count,
                vus_max: summary.metrics.vus_max.max,
            },
            thresholds: summary.thresholds || {},
            passed: !summary.thresholds || Object.values(summary.thresholds).every(t => t.ok)
        });
    });
    
    // Calculate overall status
    report.overall_status = report.tests.every(test => test.passed) ? 'PASS' : 'FAIL';
    
    // Write report
    const reportPath = path.join(resultsDir, 'performance-report.json');
    fs.writeFileSync(reportPath, JSON.stringify(report, null, 2));
    
    // Generate HTML report
    generateHTMLReport(report, resultsDir);
    
    console.log(`Performance report generated: ${reportPath}`);
    
    return report;
}

function generateHTMLReport(report, resultsDir) {
    const html = `
<!DOCTYPE html>
<html>
<head>
    <title>Performance Test Report</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .header { background: #f5f5f5; padding: 20px; border-radius: 5px; }
        .test { margin: 20px 0; padding: 15px; border: 1px solid #ddd; border-radius: 5px; }
        .pass { border-left: 5px solid #4CAF50; }
        .fail { border-left: 5px solid #f44336; }
        .metrics { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin: 10px 0; }
        .metric { background: #f9f9f9; padding: 10px; border-radius: 3px; }
    </style>
</head>
<body>
    <div class="header">
        <h1>Performance Test Report</h1>
        <p><strong>Status:</strong> ${report.overall_status}</p>
        <p><strong>Generated:</strong> ${report.timestamp}</p>
        <p><strong>Environment:</strong> ${report.environment}</p>
    </div>
    
    ${report.tests.map(test => `
        <div class="test ${test.passed ? 'pass' : 'fail'}">
            <h3>${test.name.toUpperCase()} - ${test.passed ? 'PASS' : 'FAIL'}</h3>
            <div class="metrics">
                <div class="metric">
                    <strong>Avg Response Time:</strong><br>
                    ${Math.round(test.metrics.http_req_duration.avg)}ms
                </div>
                <div class="metric">
                    <strong>95th Percentile:</strong><br>
                    ${Math.round(test.metrics.http_req_duration.p95)}ms
                </div>
                <div class="metric">
                    <strong>Error Rate:</strong><br>
                    ${(test.metrics.http_req_failed * 100).toFixed(2)}%
                </div>
                <div class="metric">
                    <strong>Total Requests:</strong><br>
                    ${test.metrics.http_reqs}
                </div>
                <div class="metric">
                    <strong>Peak VUs:</strong><br>
                    ${test.metrics.vus_max}
                </div>
            </div>
        </div>
    `).join('')}
</body>
</html>`;
    
    fs.writeFileSync(path.join(resultsDir, 'report.html'), html);
}

if (require.main === module) {
    const resultsDir = process.argv[2];
    if (!resultsDir) {
        console.error('Usage: node generate-report.js <results-directory>');
        process.exit(1);
    }
    
    generateReport(resultsDir);
}

module.exports = { generateReport };
```

## Next Steps

After completing this phase, you'll have:

✅ Comprehensive load testing setup with k6 and Artillery  
✅ Application profiling for both Node.js and Go services  
✅ Database performance optimization strategies  
✅ Automated testing pipelines with reporting  
✅ Performance monitoring and alerting  

**Continue to**: [10-deployment](../10-deployment/) - Production deployment and infrastructure as code

## Common Issues & Solutions

**Issue**: Load tests failing due to rate limiting
**Solution**: Configure test user exemptions or increase rate limits for testing

**Issue**: Database connection pool exhaustion
**Solution**: Optimize pool settings and implement connection retry logic

**Issue**: Memory leaks under load
**Solution**: Use heap profiling to identify and fix memory allocation issues

**Issue**: WebSocket connection drops
**Solution**: Implement reconnection logic and optimize keep-alive settings

## Performance SLA Guidelines

- **API Response Time**: P95 < 500ms, P99 < 1s
- **WebSocket Message Latency**: < 100ms
- **Database Query Time**: P95 < 200ms
- **Error Rate**: < 1% under normal load
- **Availability**: 99.9% uptime target
- **Throughput**: Handle 1000 concurrent users minimum