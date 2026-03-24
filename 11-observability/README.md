# 📊 Observability: Logging, Metrics & Monitoring

## 🎯 Learning Objectives

- Implement structured logging in Node.js and Go
- Set up Prometheus metrics collection
- Create Grafana dashboards for visualization
- Understand distributed tracing with Jaeger
- Build alerting and incident response

## 🚀 What We'll Build

Comprehensive observability stack:

- **Structured Logging** - JSON logs with correlation IDs
- **Metrics Collection** - Prometheus + custom metrics
- **Visualization** - Grafana dashboards
- **Distributed Tracing** - Request tracing across services
- **Alerting** - PrometheusAlerts + Slack notifications

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Services  │───►│ Prometheus  │───►│   Grafana   │
│ (Logs +     │    │   (Metrics) │    │(Dashboards) │
│  Metrics)   │    └─────────────┘    └─────────────┘
└─────────────┘           │                   │
       │                  ▼                   ▼
       ▼            ┌─────────────┐    ┌────────────────┐
┌─────────────┐     │   AlertMgr  │    │    Slack       │
│   Jaeger    │     │ (Alerting)  │    │ (Notifications)│
│ (Tracing)   │     └─────────────┘    └────────────────┘
└─────────────┘
```

---

## 🎓 Observability Pillars

### **Three Pillars of Observability**

#### **1. Logging**

**Purpose**: Record what happened
**Examples**:

- User login attempts
- API requests/responses
- Error messages
- Business events

**Best Practices**:

- Structured logging (JSON)
- Correlation IDs
- Consistent log levels
- No sensitive data

#### **2. Metrics**

**Purpose**: Measure system behavior
**Examples**:

- Request count/latency
- Error rates
- Resource usage
- Business KPIs

**Types**:

- **Counters**: Ever-increasing values
- **Gauges**: Current state values
- **Histograms**: Distribution of values
- **Summaries**: Quantiles over time

#### **3. Tracing**

**Purpose**: Track request flow
**Examples**:

- API call chains
- Database queries
- External service calls
- Performance bottlenecks

**Benefits**:

- End-to-end visibility
- Performance analysis
- Dependency mapping
- Error correlation

---

## 🟢 Node.js Observability Implementation

### **Structured Logging Setup**

**src/utils/logger.js**

```javascript
const winston = require("winston");
const { v4: uuidv4 } = require("uuid");

class Logger {
  constructor() {
    this.logger = winston.createLogger({
      level: process.env.LOG_LEVEL || "info",
      format: winston.format.combine(
        winston.format.timestamp(),
        winston.format.errors({ stack: true }),
        winston.format.json(),
      ),
      defaultMeta: {
        service: "chat-service",
        version: process.env.VERSION || "1.0.0",
        environment: process.env.NODE_ENV || "development",
      },
      transports: [
        new winston.transports.File({
          filename: "logs/error.log",
          level: "error",
          maxsize: 10485760, // 10MB
          maxFiles: 5,
        }),
        new winston.transports.File({
          filename: "logs/combined.log",
          maxsize: 10485760, // 10MB
          maxFiles: 5,
        }),
      ],
    });

    // Console logging for development
    if (process.env.NODE_ENV !== "production") {
      this.logger.add(
        new winston.transports.Console({
          format: winston.format.combine(
            winston.format.colorize(),
            winston.format.simple(),
          ),
        }),
      );
    }
  }

  // Create child logger with context
  createChild(context = {}) {
    return this.logger.child(context);
  }

  // Generate correlation ID
  generateCorrelationId() {
    return uuidv4();
  }

  // Log with correlation ID
  info(message, meta = {}, correlationId = null) {
    this.logger.info(message, {
      ...meta,
      correlationId: correlationId || this.generateCorrelationId(),
    });
  }

  error(message, error = null, meta = {}, correlationId = null) {
    this.logger.error(message, {
      ...meta,
      error: error?.stack || error,
      correlationId: correlationId || this.generateCorrelationId(),
    });
  }

  warn(message, meta = {}, correlationId = null) {
    this.logger.warn(message, {
      ...meta,
      correlationId: correlationId || this.generateCorrelationId(),
    });
  }

  debug(message, meta = {}, correlationId = null) {
    this.logger.debug(message, {
      ...meta,
      correlationId: correlationId || this.generateCorrelationId(),
    });
  }

  // Business event logging
  logBusinessEvent(eventType, data, correlationId = null) {
    this.logger.info("Business event", {
      eventType,
      eventData: data,
      correlationId: correlationId || this.generateCorrelationId(),
      timestamp: Date.now(),
    });
  }

  // Performance logging
  logPerformance(operation, duration, meta = {}, correlationId = null) {
    this.logger.info("Performance metric", {
      operation,
      duration,
      ...meta,
      correlationId: correlationId || this.generateCorrelationId(),
    });
  }
}

module.exports = new Logger();
```

### **Request Logging Middleware**

**src/middleware/requestLogger.js**

```javascript
const logger = require("../utils/logger");
const { v4: uuidv4 } = require("uuid");

function requestLogger(req, res, next) {
  const correlationId = req.headers["x-correlation-id"] || uuidv4();
  const startTime = Date.now();

  // Add correlation ID to request
  req.correlationId = correlationId;
  res.set("X-Correlation-ID", correlationId);

  // Create request-scoped logger
  req.logger = logger.createChild({ correlationId });

  // Log request start
  req.logger.info("Request started", {
    method: req.method,
    url: req.url,
    userAgent: req.headers["user-agent"],
    ip: req.ip,
    userId: req.user?.id,
  });

  // Override res.json to log response
  const originalJson = res.json;
  res.json = function (data) {
    const duration = Date.now() - startTime;

    req.logger.info("Request completed", {
      method: req.method,
      url: req.url,
      statusCode: res.statusCode,
      duration,
      responseSize: JSON.stringify(data).length,
    });

    return originalJson.call(this, data);
  };

  // Handle errors
  res.on("finish", () => {
    if (res.statusCode >= 400) {
      const duration = Date.now() - startTime;

      req.logger.error("Request failed", null, {
        method: req.method,
        url: req.url,
        statusCode: res.statusCode,
        duration,
      });
    }
  });

  next();
}

module.exports = requestLogger;
```

### **Prometheus Metrics**

**src/utils/metrics.js**

```javascript
const promClient = require("prom-client");

class Metrics {
  constructor() {
    // Create a Registry to register the metrics
    this.register = new promClient.Registry();

    // Add a default label which is added to all metrics
    this.register.setDefaultLabels({
      app: "chat-service",
      version: process.env.VERSION || "1.0.0",
    });

    // Enable the collection of default metrics
    promClient.collectDefaultMetrics({ register: this.register });

    this.initializeMetrics();
  }

  initializeMetrics() {
    // HTTP request metrics
    this.httpRequestDuration = new promClient.Histogram({
      name: "http_request_duration_seconds",
      help: "Duration of HTTP requests in seconds",
      labelNames: ["method", "route", "status_code"],
      buckets: [0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1, 5, 10],
    });

    this.httpRequestTotal = new promClient.Counter({
      name: "http_requests_total",
      help: "Total number of HTTP requests",
      labelNames: ["method", "route", "status_code"],
    });

    // WebSocket metrics
    this.wsConnectionsTotal = new promClient.Gauge({
      name: "websocket_connections_current",
      help: "Current number of WebSocket connections",
    });

    this.wsMessagesTotal = new promClient.Counter({
      name: "websocket_messages_total",
      help: "Total number of WebSocket messages",
      labelNames: ["type", "room_id"],
    });

    // Database metrics
    this.dbQueryDuration = new promClient.Histogram({
      name: "database_query_duration_seconds",
      help: "Duration of database queries in seconds",
      labelNames: ["operation", "table"],
      buckets: [0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1],
    });

    this.dbConnectionsActive = new promClient.Gauge({
      name: "database_connections_active",
      help: "Number of active database connections",
    });

    // Business metrics
    this.usersRegistered = new promClient.Counter({
      name: "users_registered_total",
      help: "Total number of users registered",
    });

    this.roomsCreated = new promClient.Counter({
      name: "rooms_created_total",
      help: "Total number of rooms created",
    });

    this.messagesTotal = new promClient.Counter({
      name: "messages_total",
      help: "Total number of messages sent",
      labelNames: ["room_id", "message_type"],
    });

    // Cache metrics
    this.cacheHits = new promClient.Counter({
      name: "cache_hits_total",
      help: "Total number of cache hits",
      labelNames: ["cache_type"],
    });

    this.cacheMisses = new promClient.Counter({
      name: "cache_misses_total",
      help: "Total number of cache misses",
      labelNames: ["cache_type"],
    });

    // Register all metrics
    this.register.registerMetric(this.httpRequestDuration);
    this.register.registerMetric(this.httpRequestTotal);
    this.register.registerMetric(this.wsConnectionsTotal);
    this.register.registerMetric(this.wsMessagesTotal);
    this.register.registerMetric(this.dbQueryDuration);
    this.register.registerMetric(this.dbConnectionsActive);
    this.register.registerMetric(this.usersRegistered);
    this.register.registerMetric(this.roomsCreated);
    this.register.registerMetric(this.messagesTotal);
    this.register.registerMetric(this.cacheHits);
    this.register.registerMetric(this.cacheMisses);
  }

  // HTTP request metrics
  recordHttpRequest(method, route, statusCode, duration) {
    this.httpRequestDuration
      .labels(method, route, statusCode)
      .observe(duration / 1000); // Convert to seconds

    this.httpRequestTotal.labels(method, route, statusCode).inc();
  }

  // WebSocket metrics
  incrementWsConnections() {
    this.wsConnectionsTotal.inc();
  }

  decrementWsConnections() {
    this.wsConnectionsTotal.dec();
  }

  recordWsMessage(type, roomId) {
    this.wsMessagesTotal.labels(type, roomId).inc();
  }

  // Database metrics
  recordDbQuery(operation, table, duration) {
    this.dbQueryDuration.labels(operation, table).observe(duration / 1000);
  }

  updateDbConnections(count) {
    this.dbConnectionsActive.set(count);
  }

  // Business metrics
  recordUserRegistration() {
    this.usersRegistered.inc();
  }

  recordRoomCreation() {
    this.roomsCreated.inc();
  }

  recordMessage(roomId, messageType) {
    this.messagesTotal.labels(roomId, messageType).inc();
  }

  // Cache metrics
  recordCacheHit(cacheType) {
    this.cacheHits.labels(cacheType).inc();
  }

  recordCacheMiss(cacheType) {
    this.cacheMisses.labels(cacheType).inc();
  }

  // Get metrics endpoint
  async getMetrics() {
    return await this.register.metrics();
  }

  // Get registry for testing
  getRegister() {
    return this.register;
  }
}

module.exports = new Metrics();
```

### **Metrics Middleware**

**src/middleware/metricsMiddleware.js**

```javascript
const metrics = require("../utils/metrics");

function metricsMiddleware(req, res, next) {
  const startTime = Date.now();

  // Record request start
  res.on("finish", () => {
    const duration = Date.now() - startTime;
    const route = req.route ? req.route.path : req.path;

    metrics.recordHttpRequest(
      req.method,
      route,
      res.statusCode.toString(),
      duration,
    );
  });

  next();
}

module.exports = metricsMiddleware;
```

### **Distributed Tracing Setup**

**src/utils/tracing.js**

```javascript
const { NodeSDK } = require("@opentelemetry/sdk-node");
const {
  getNodeAutoInstrumentations,
} = require("@opentelemetry/auto-instrumentations-node");
const { JaegerExporter } = require("@opentelemetry/exporter-jaeger");
const { Resource } = require("@opentelemetry/resources");
const {
  SemanticResourceAttributes,
} = require("@opentelemetry/semantic-conventions");

class TracingSetup {
  constructor() {
    this.sdk = null;
  }

  initialize() {
    const jaegerExporter = new JaegerExporter({
      endpoint:
        process.env.JAEGER_ENDPOINT || "http://localhost:14268/api/traces",
    });

    this.sdk = new NodeSDK({
      resource: new Resource({
        [SemanticResourceAttributes.SERVICE_NAME]: "chat-service",
        [SemanticResourceAttributes.SERVICE_VERSION]:
          process.env.VERSION || "1.0.0",
        [SemanticResourceAttributes.SERVICE_NAMESPACE]: "chat-app",
      }),
      traceExporter: jaegerExporter,
      instrumentations: [
        getNodeAutoInstrumentations({
          "@opentelemetry/instrumentation-fs": {
            enabled: false, // Disable file system instrumentation
          },
        }),
      ],
    });

    this.sdk.start();
    console.log("Tracing initialized");

    // Graceful shutdown
    process.on("SIGTERM", () => {
      this.sdk
        .shutdown()
        .then(() => console.log("Tracing terminated"))
        .catch((error) => console.log("Error terminating tracing", error))
        .finally(() => process.exit(0));
    });
  }

  getSDK() {
    return this.sdk;
  }
}

module.exports = new TracingSetup();
```

---

## 🔵 Go Observability Implementation

### **Structured Logging**

**internal/logging/logger.go**

```go
package logging

import (
    "context"
    "encoding/json"
    "fmt"
    "os"
    "runtime"
    "time"

    "github.com/google/uuid"
    "github.com/sirupsen/logrus"
)

type Logger struct {
    logger *logrus.Logger
}

type LogEntry struct {
    Level         string                 `json:"level"`
    Timestamp     time.Time              `json:"timestamp"`
    Message       string                 `json:"message"`
    Service       string                 `json:"service"`
    Version       string                 `json:"version"`
    Environment   string                 `json:"environment"`
    CorrelationID string                 `json:"correlation_id,omitempty"`
    UserID        string                 `json:"user_id,omitempty"`
    RequestID     string                 `json:"request_id,omitempty"`
    Fields        map[string]interface{} `json:"fields,omitempty"`
    Caller        string                 `json:"caller,omitempty"`
    Error         string                 `json:"error,omitempty"`
}

func NewLogger() *Logger {
    log := logrus.New()

    // Set JSON formatter
    log.SetFormatter(&logrus.JSONFormatter{
        TimestampFormat: time.RFC3339,
        FieldMap: logrus.FieldMap{
            logrus.FieldKeyTime:  "timestamp",
            logrus.FieldKeyLevel: "level",
            logrus.FieldKeyMsg:   "message",
        },
    })

    // Set log level
    level, err := logrus.ParseLevel(os.Getenv("LOG_LEVEL"))
    if err != nil {
        level = logrus.InfoLevel
    }
    log.SetLevel(level)

    // Set output
    log.SetOutput(os.Stdout)

    return &Logger{logger: log}
}

// WithCorrelationID adds correlation ID to log context
func (l *Logger) WithCorrelationID(correlationID string) *logrus.Entry {
    return l.logger.WithFields(logrus.Fields{
        "correlation_id": correlationID,
        "service":       "analytics-service",
        "version":       os.Getenv("VERSION"),
        "environment":   os.Getenv("ENVIRONMENT"),
    })
}

// WithUserID adds user ID to log context
func (l *Logger) WithUserID(userID string) *logrus.Entry {
    return l.logger.WithField("user_id", userID)
}

// WithRequestID adds request ID to log context
func (l *Logger) WithRequestID(requestID string) *logrus.Entry {
    return l.logger.WithField("request_id", requestID)
}

// WithFields adds custom fields to log context
func (l *Logger) WithFields(fields map[string]interface{}) *logrus.Entry {
    return l.logger.WithFields(fields)
}

// GetCaller returns the caller function info
func (l *Logger) getCaller() string {
    _, file, line, ok := runtime.Caller(2)
    if !ok {
        return "unknown"
    }
    return fmt.Sprintf("%s:%d", file, line)
}

// Info logs info message
func (l *Logger) Info(message string) {
    l.logger.WithField("caller", l.getCaller()).Info(message)
}

// InfoWithFields logs info message with fields
func (l *Logger) InfoWithFields(message string, fields map[string]interface{}) {
    l.logger.WithFields(fields).WithField("caller", l.getCaller()).Info(message)
}

// Error logs error message
func (l *Logger) Error(message string, err error) {
    entry := l.logger.WithField("caller", l.getCaller())
    if err != nil {
        entry = entry.WithField("error", err.Error())
    }
    entry.Error(message)
}

// ErrorWithFields logs error message with fields
func (l *Logger) ErrorWithFields(message string, err error, fields map[string]interface{}) {
    entry := l.logger.WithFields(fields).WithField("caller", l.getCaller())
    if err != nil {
        entry = entry.WithField("error", err.Error())
    }
    entry.Error(message)
}

// Warn logs warning message
func (l *Logger) Warn(message string) {
    l.logger.WithField("caller", l.getCaller()).Warn(message)
}

// Debug logs debug message
func (l *Logger) Debug(message string) {
    l.logger.WithField("caller", l.getCaller()).Debug(message)
}

// LogBusinessEvent logs business events
func (l *Logger) LogBusinessEvent(eventType string, data map[string]interface{}) {
    l.logger.WithFields(logrus.Fields{
        "event_type": eventType,
        "event_data": data,
        "caller":     l.getCaller(),
    }).Info("Business event")
}

// LogPerformance logs performance metrics
func (l *Logger) LogPerformance(operation string, duration time.Duration, metadata map[string]interface{}) {
    fields := logrus.Fields{
        "operation":     operation,
        "duration_ms":   duration.Milliseconds(),
        "caller":        l.getCaller(),
    }

    for k, v := range metadata {
        fields[k] = v
    }

    l.logger.WithFields(fields).Info("Performance metric")
}

// GenerateCorrelationID generates a new correlation ID
func GenerateCorrelationID() string {
    return uuid.New().String()
}

// FromContext extracts correlation ID from context
func FromContext(ctx context.Context) string {
    if correlationID := ctx.Value("correlation_id"); correlationID != nil {
        return correlationID.(string)
    }
    return GenerateCorrelationID()
}
```

### **Prometheus Metrics for Go**

**internal/metrics/metrics.go**

```go
package metrics

import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

type Metrics struct {
    // HTTP metrics
    HTTPRequestDuration prometheus.HistogramVec
    HTTPRequestTotal    prometheus.CounterVec

    // Business metrics
    EventsProcessed     prometheus.CounterVec
    EventProcessingTime prometheus.HistogramVec

    // Database metrics
    DBQueryDuration     prometheus.HistogramVec
    DBConnectionsActive prometheus.Gauge

    // Cache metrics
    CacheOperations     prometheus.CounterVec
}

func NewMetrics() *Metrics {
    return &Metrics{
        HTTPRequestDuration: *promauto.NewHistogramVec(
            prometheus.HistogramOpts{
                Name: "http_request_duration_seconds",
                Help: "Duration of HTTP requests in seconds",
                Buckets: []float64{0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1, 5, 10},
            },
            []string{"method", "route", "status_code"},
        ),

        HTTPRequestTotal: *promauto.NewCounterVec(
            prometheus.CounterOpts{
                Name: "http_requests_total",
                Help: "Total number of HTTP requests",
            },
            []string{"method", "route", "status_code"},
        ),

        EventsProcessed: *promauto.NewCounterVec(
            prometheus.CounterOpts{
                Name: "events_processed_total",
                Help: "Total number of events processed",
            },
            []string{"event_type", "status"},
        ),

        EventProcessingTime: *promauto.NewHistogramVec(
            prometheus.HistogramOpts{
                Name: "event_processing_duration_seconds",
                Help: "Duration of event processing in seconds",
                Buckets: []float64{0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1},
            },
            []string{"event_type"},
        ),

        DBQueryDuration: *promauto.NewHistogramVec(
            prometheus.HistogramOpts{
                Name: "database_query_duration_seconds",
                Help: "Duration of database queries in seconds",
                Buckets: []float64{0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1},
            },
            []string{"operation", "table"},
        ),

        DBConnectionsActive: promauto.NewGauge(
            prometheus.GaugeOpts{
                Name: "database_connections_active",
                Help: "Number of active database connections",
            },
        ),

        CacheOperations: *promauto.NewCounterVec(
            prometheus.CounterOpts{
                Name: "cache_operations_total",
                Help: "Total number of cache operations",
            },
            []string{"operation", "result"},
        ),
    }
}

// Record HTTP request
func (m *Metrics) RecordHTTPRequest(method, route, statusCode string, duration float64) {
    m.HTTPRequestDuration.WithLabelValues(method, route, statusCode).Observe(duration)
    m.HTTPRequestTotal.WithLabelValues(method, route, statusCode).Inc()
}

// Record event processing
func (m *Metrics) RecordEventProcessed(eventType, status string) {
    m.EventsProcessed.WithLabelValues(eventType, status).Inc()
}

// Record event processing duration
func (m *Metrics) RecordEventProcessingTime(eventType string, duration float64) {
    m.EventProcessingTime.WithLabelValues(eventType).Observe(duration)
}

// Record database query
func (m *Metrics) RecordDBQuery(operation, table string, duration float64) {
    m.DBQueryDuration.WithLabelValues(operation, table).Observe(duration)
}

// Update database connections
func (m *Metrics) UpdateDBConnections(count float64) {
    m.DBConnectionsActive.Set(count)
}

// Record cache operation
func (m *Metrics) RecordCacheOperation(operation, result string) {
    m.CacheOperations.WithLabelValues(operation, result).Inc()
}
```

---

## 📊 Docker Compose for Observability Stack

**docker-compose.observability.yml**

```yaml
version: "3.8"

services:
  # Prometheus
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./monitoring/alerts.yml:/etc/prometheus/alerts.yml
      - prometheus_data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--web.console.libraries=/usr/share/prometheus/console_libraries"
      - "--web.console.templates=/usr/share/prometheus/consoles"
      - "--web.enable-lifecycle"
      - "--web.enable-admin-api"

  # Grafana
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/provisioning:/etc/grafana/provisioning
      - ./monitoring/grafana/dashboards:/var/lib/grafana/dashboards
    depends_on:
      - prometheus

  # AlertManager
  alertmanager:
    image: prom/alertmanager:latest
    container_name: alertmanager
    ports:
      - "9093:9093"
    volumes:
      - ./monitoring/alertmanager.yml:/etc/alertmanager/alertmanager.yml
      - alertmanager_data:/alertmanager

  # Jaeger
  jaeger:
    image: jaegertracing/all-in-one:latest
    container_name: jaeger
    ports:
      - "16686:16686"
      - "14268:14268"
    environment:
      - COLLECTOR_ZIPKIN_HOST_PORT=:9411

  # Node Exporter
  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - "--path.procfs=/host/proc"
      - "--path.sysfs=/host/sys"
      - "--collector.filesystem.ignored-mount-points"
      - "^/(sys|proc|dev|host|etc|rootfs/var/lib/docker/containers|rootfs/var/lib/docker/overlay2|rootfs/run/docker/netns|rootfs/var/lib/docker/aufs)($$|/)"

volumes:
  prometheus_data:
  grafana_data:
  alertmanager_data:
```

**Prometheus Configuration (monitoring/prometheus.yml)**

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - "alerts.yml"

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "chat-service"
    static_configs:
      - targets: ["host.docker.internal:3000"]
    metrics_path: "/metrics"

  - job_name: "analytics-service"
    static_configs:
      - targets: ["host.docker.internal:8080"]
    metrics_path: "/metrics"

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]
```

**Alert Rules (monitoring/alerts.yml)**

```yaml
groups:
  - name: service_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_requests_total{status_code=~"5.."}[5m]) > 0.1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is above 10% for {{ $labels.job }}"

      - alert: HighLatency
        expr: histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m])) > 1
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High latency detected"
          description: "95th percentile latency is above 1 second"

      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Service is down"
          description: "{{ $labels.job }} service is down"
```

---

## 📈 Grafana Dashboard Configuration

**Sample Dashboard JSON (monitoring/grafana/dashboards/chat-service.json)**

```json
{
  "dashboard": {
    "id": null,
    "title": "Chat Service Dashboard",
    "tags": ["chat", "nodejs"],
    "timezone": "browser",
    "panels": [
      {
        "id": 1,
        "title": "Request Rate",
        "type": "stat",
        "targets": [
          {
            "expr": "sum(rate(http_requests_total[5m]))",
            "legendFormat": "Requests/sec"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "reqps"
          }
        }
      },
      {
        "id": 2,
        "title": "Error Rate",
        "type": "stat",
        "targets": [
          {
            "expr": "sum(rate(http_requests_total{status_code=~\"5..\"}[5m])) / sum(rate(http_requests_total[5m])) * 100",
            "legendFormat": "Error Rate %"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "unit": "percent",
            "thresholds": {
              "steps": [
                { "color": "green", "value": null },
                { "color": "yellow", "value": 1 },
                { "color": "red", "value": 5 }
              ]
            }
          }
        }
      },
      {
        "id": 3,
        "title": "Response Time",
        "type": "timeseries",
        "targets": [
          {
            "expr": "histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))",
            "legendFormat": "p50"
          },
          {
            "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))",
            "legendFormat": "p95"
          }
        ]
      }
    ]
  }
}
```

---

## ✅ Implementation Checklist

- [ ] Structured logging implemented in both services
- [ ] Prometheus metrics collection active
- [ ] Grafana dashboards created
- [ ] Jaeger tracing configured
- [ ] Alert rules defined
- [ ] Log aggregation working
- [ ] Correlation IDs tracked across services
- [ ] Performance monitoring dashboards
- [ ] Error rate alerting
- [ ] Business metrics tracked

---

## 🚀 Next Steps

Navigate to `08-security/` to implement comprehensive security measures.

---

## 🎯 Key Takeaways

1. **Three pillars work together** - Logs, metrics, and traces provide complete picture
2. **Correlation IDs are crucial** - Track requests across service boundaries
3. **Structured logging enables analysis** - JSON logs are machine-readable
4. **Metrics drive alerting** - Proactive monitoring prevents outages
5. **Observability is not optional** - Essential for production systems
