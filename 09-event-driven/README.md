# 📨 Event-Driven Architecture with Kafka

## 🎯 Learning Objectives
- Implement Kafka message broker for event-driven architecture
- Connect Node.js chat service with Go analytics service
- Understand producer/consumer patterns
- Learn event sourcing and CQRS concepts
- Handle message ordering, partitioning, and failure scenarios

## 🚀 What We'll Build

Event-driven communication system:
- **Event Producer** - Node.js chat service publishes events
- **Event Consumer** - Go analytics service processes events
- **Message Schemas** - Consistent event structure
- **Dead Letter Queues** - Failed message handling
- **Event Replay** - Reprocessing capabilities

```
┌─────────────┐    Events    ┌─────────────┐    Events    ┌─────────────┐
│ Chat Service│─────────────►│    Kafka    │─────────────►│ Analytics   │
│ (Node.js)   │              │   Broker    │              │ Service(Go) │
│             │              │             │              │             │
│ • Messages  │              │ • Topics    │              │ • Stats     │
│ • Users     │              │ • Partitions│              │ • Reports   │
│ • Rooms     │              │ • Replicas  │              │ • Alerts    │
└─────────────┘              └─────────────┘              └─────────────┘
```

---

## 🎓 Messaging Patterns Comparison

### **Event-Driven vs Request-Response**

#### **Request-Response (Synchronous)**
```javascript
// Direct API call
const stats = await analyticsService.updateStats(roomId, messageCount);
```

**Pros:**
- ✅ **Immediate feedback**
- ✅ **Simple error handling**
- ✅ **Strong consistency**

**Cons:**
- ❌ **Tight coupling**
- ❌ **Blocking operations**
- ❌ **Single point of failure**

#### **Event-Driven (Asynchronous)**
```javascript
// Publish event
await eventPublisher.publish('message.sent', {
  roomId,
  userId,
  messageId,
  timestamp: Date.now()
});
```

**Pros:**
- ✅ **Loose coupling**
- ✅ **Scalable**
- ✅ **Resilient**
- ✅ **Audit trail**

**Cons:**
- ❌ **Eventually consistent**
- ❌ **Complex debugging**
- ❌ **Ordering challenges**

### **Kafka vs Other Message Brokers**

| Feature | Kafka | RabbitMQ | Redis Pub/Sub |
|---------|--------|----------|---------------|
| **Persistence** | ✅ Durable | ✅ Optional | ❌ Memory only |
| **Ordering** | ✅ Per partition | ❌ Limited | ❌ No guarantee |
| **Replay** | ✅ Yes | ❌ No | ❌ No |
| **Throughput** | ✅ Very high | 🔶 Medium | ✅ High |
| **Complexity** | ❌ High | 🔶 Medium | ✅ Low |
| **Use Case** | Event sourcing | Task queues | Real-time updates |

---

## 🔧 Kafka Setup & Configuration

### **Docker Compose Setup**

**docker-compose.kafka.yml**
```yaml
version: '3.8'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    ports:
      - "2181:2181"
    volumes:
      - zookeeper_data:/var/lib/zookeeper/data
      - zookeeper_log:/var/lib/zookeeper/log

  kafka:
    image: confluentinc/cp-kafka:latest
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
      - "9094:9094"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092,PLAINTEXT_HOST://localhost:9094
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: true
      KAFKA_DELETE_TOPIC_ENABLE: true
      KAFKA_LOG_RETENTION_HOURS: 168
      KAFKA_LOG_SEGMENT_BYTES: 1073741824
      KAFKA_LOG_RETENTION_CHECK_INTERVAL_MS: 300000
    volumes:
      - kafka_data:/var/lib/kafka/data

  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    ports:
      - "8080:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    depends_on:
      - kafka

volumes:
  zookeeper_data:
  zookeeper_log:
  kafka_data:
```

**Start Kafka:**
```bash
docker-compose -f docker-compose.kafka.yml up -d
```

### **Topic Configuration**

**scripts/create-topics.sh**
```bash
#!/bin/bash

KAFKA_CONTAINER="learn-be_kafka_1"

# Create topics with specific configurations
docker exec $KAFKA_CONTAINER kafka-topics --create \
  --topic chat.events \
  --bootstrap-server localhost:9092 \
  --partitions 3 \
  --replication-factor 1 \
  --config retention.ms=604800000 \
  --config segment.ms=86400000

docker exec $KAFKA_CONTAINER kafka-topics --create \
  --topic analytics.events \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1 \
  --config retention.ms=86400000

docker exec $KAFKA_CONTAINER kafka-topics --create \
  --topic dead-letter-queue \
  --bootstrap-server localhost:9092 \
  --partitions 1 \
  --replication-factor 1

echo "Topics created successfully"
```

---

## 🟢 Node.js Kafka Producer

### **Event Schema Definition**

**src/events/schemas.js**
```javascript
// Event schemas for validation and consistency
const eventSchemas = {
  'user.registered': {
    type: 'object',
    properties: {
      userId: { type: 'string' },
      email: { type: 'string' },
      username: { type: 'string' },
      timestamp: { type: 'number' }
    },
    required: ['userId', 'email', 'username', 'timestamp']
  },

  'user.login': {
    type: 'object',
    properties: {
      userId: { type: 'string' },
      sessionId: { type: 'string' },
      ipAddress: { type: 'string' },
      timestamp: { type: 'number' }
    },
    required: ['userId', 'timestamp']
  },

  'room.created': {
    type: 'object',
    properties: {
      roomId: { type: 'string' },
      name: { type: 'string' },
      createdBy: { type: 'string' },
      roomType: { type: 'string' },
      timestamp: { type: 'number' }
    },
    required: ['roomId', 'name', 'createdBy', 'timestamp']
  },

  'room.joined': {
    type: 'object',
    properties: {
      roomId: { type: 'string' },
      userId: { type: 'string' },
      role: { type: 'string' },
      timestamp: { type: 'number' }
    },
    required: ['roomId', 'userId', 'timestamp']
  },

  'message.sent': {
    type: 'object',
    properties: {
      messageId: { type: 'string' },
      roomId: { type: 'string' },
      userId: { type: 'string' },
      content: { type: 'string' },
      messageType: { type: 'string' },
      timestamp: { type: 'number' }
    },
    required: ['messageId', 'roomId', 'userId', 'content', 'timestamp']
  },

  'message.deleted': {
    type: 'object',
    properties: {
      messageId: { type: 'string' },
      roomId: { type: 'string' },
      userId: { type: 'string' },
      timestamp: { type: 'number' }
    },
    required: ['messageId', 'roomId', 'userId', 'timestamp']
  }
};

module.exports = eventSchemas;
```

### **Kafka Producer Implementation**

**src/services/KafkaProducer.js**
```javascript
const { Kafka } = require('kafkajs');
const Ajv = require('ajv');
const eventSchemas = require('../events/schemas');

class KafkaProducer {
  constructor() {
    this.kafka = new Kafka({
      clientId: 'chat-service',
      brokers: [process.env.KAFKA_BROKERS || 'localhost:9092'],
      retry: {
        initialRetryTime: 100,
        retries: 8
      }
    });

    this.producer = null;
    this.isConnected = false;
    this.ajv = new Ajv();
    
    // Compile schemas
    this.validators = {};
    Object.keys(eventSchemas).forEach(eventType => {
      this.validators[eventType] = this.ajv.compile(eventSchemas[eventType]);
    });

    // Metrics
    this.metrics = {
      published: 0,
      failed: 0,
      validated: 0,
      validationErrors: 0
    };
  }

  async connect() {
    try {
      this.producer = this.kafka.producer({
        allowAutoTopicCreation: true,
        transactionTimeout: 30000,
        retry: {
          retries: 5
        }
      });

      await this.producer.connect();
      this.isConnected = true;
      
      console.log('Kafka producer connected successfully');
      return true;
    } catch (error) {
      console.error('Kafka producer connection failed:', error);
      throw error;
    }
  }

  async disconnect() {
    try {
      if (this.producer) {
        await this.producer.disconnect();
        this.isConnected = false;
        console.log('Kafka producer disconnected');
      }
    } catch (error) {
      console.error('Error disconnecting Kafka producer:', error);
      throw error;
    }
  }

  // Validate event against schema
  validateEvent(eventType, eventData) {
    const validator = this.validators[eventType];
    if (!validator) {
      console.warn(`No schema found for event type: ${eventType}`);
      return { valid: true }; // Allow unknown events
    }

    const valid = validator(eventData);
    this.metrics.validated++;

    if (!valid) {
      this.metrics.validationErrors++;
      return {
        valid: false,
        errors: validator.errors
      };
    }

    return { valid: true };
  }

  // Publish single event
  async publishEvent(eventType, eventData, options = {}) {
    try {
      if (!this.isConnected) {
        throw new Error('Producer not connected');
      }

      // Add metadata
      const enrichedEvent = {
        ...eventData,
        eventType,
        eventId: this.generateEventId(),
        timestamp: eventData.timestamp || Date.now(),
        version: '1.0',
        source: 'chat-service'
      };

      // Validate event
      const validation = this.validateEvent(eventType, enrichedEvent);
      if (!validation.valid) {
        throw new Error(`Event validation failed: ${JSON.stringify(validation.errors)}`);
      }

      // Determine partition key (for message ordering)
      const partitionKey = this.getPartitionKey(eventType, enrichedEvent);

      // Publish to Kafka
      const result = await this.producer.send({
        topic: options.topic || 'chat.events',
        messages: [{
          key: partitionKey,
          value: JSON.stringify(enrichedEvent),
          timestamp: enrichedEvent.timestamp,
          headers: {
            'event-type': eventType,
            'source': 'chat-service',
            'content-type': 'application/json'
          }
        }]
      });

      this.metrics.published++;
      console.log(`Event published: ${eventType} (${enrichedEvent.eventId})`);
      
      return {
        success: true,
        eventId: enrichedEvent.eventId,
        result
      };

    } catch (error) {
      this.metrics.failed++;
      console.error('Event publish failed:', error);
      
      // Send to dead letter queue
      await this.sendToDeadLetterQueue(eventType, eventData, error.message);
      
      return {
        success: false,
        error: error.message
      };
    }
  }

  // Publish multiple events in batch
  async publishBatch(events, options = {}) {
    try {
      if (!this.isConnected) {
        throw new Error('Producer not connected');
      }

      const messages = events.map(event => {
        const enrichedEvent = {
          ...event.data,
          eventType: event.type,
          eventId: this.generateEventId(),
          timestamp: event.data.timestamp || Date.now(),
          version: '1.0',
          source: 'chat-service'
        };

        // Validate event
        const validation = this.validateEvent(event.type, enrichedEvent);
        if (!validation.valid) {
          throw new Error(`Event validation failed for ${event.type}: ${JSON.stringify(validation.errors)}`);
        }

        return {
          key: this.getPartitionKey(event.type, enrichedEvent),
          value: JSON.stringify(enrichedEvent),
          timestamp: enrichedEvent.timestamp,
          headers: {
            'event-type': event.type,
            'source': 'chat-service',
            'content-type': 'application/json'
          }
        };
      });

      const result = await this.producer.send({
        topic: options.topic || 'chat.events',
        messages
      });

      this.metrics.published += events.length;
      console.log(`Batch published: ${events.length} events`);
      
      return {
        success: true,
        count: events.length,
        result
      };

    } catch (error) {
      this.metrics.failed += events.length;
      console.error('Batch publish failed:', error);
      
      return {
        success: false,
        error: error.message
      };
    }
  }

  // Send failed events to dead letter queue
  async sendToDeadLetterQueue(eventType, eventData, errorMessage) {
    try {
      const dlqEvent = {
        originalEventType: eventType,
        originalEventData: eventData,
        error: errorMessage,
        failedAt: Date.now(),
        source: 'chat-service'
      };

      await this.producer.send({
        topic: 'dead-letter-queue',
        messages: [{
          key: `dlq-${eventType}`,
          value: JSON.stringify(dlqEvent),
          timestamp: Date.now()
        }]
      });

      console.log(`Event sent to DLQ: ${eventType}`);
    } catch (dlqError) {
      console.error('Failed to send to dead letter queue:', dlqError);
    }
  }

  // Get partition key for message ordering
  getPartitionKey(eventType, eventData) {
    switch (eventType) {
      case 'message.sent':
      case 'message.deleted':
        return eventData.roomId; // All messages for a room go to same partition
      case 'room.created':
      case 'room.joined':
      case 'room.left':
        return eventData.roomId;
      case 'user.registered':
      case 'user.login':
      case 'user.logout':
        return eventData.userId;
      default:
        return eventType; // Default partitioning
    }
  }

  // Generate unique event ID
  generateEventId() {
    const timestamp = Date.now();
    const random = Math.random().toString(36).substr(2, 9);
    return `evt_${timestamp}_${random}`;
  }

  // Get producer metrics
  getMetrics() {
    return {
      ...this.metrics,
      connected: this.isConnected,
      success_rate: this.metrics.published / (this.metrics.published + this.metrics.failed) || 0
    };
  }

  // Health check
  async healthCheck() {
    try {
      if (!this.isConnected) {
        return { status: 'disconnected' };
      }

      // Send a test message to verify connectivity
      const testResult = await this.producer.send({
        topic: 'health-check',
        messages: [{
          key: 'health',
          value: JSON.stringify({ timestamp: Date.now() })
        }]
      });

      return {
        status: 'healthy',
        connected: this.isConnected,
        metrics: this.getMetrics(),
        test_result: testResult
      };
    } catch (error) {
      return {
        status: 'unhealthy',
        error: error.message
      };
    }
  }
}

module.exports = new KafkaProducer();
```

### **Integration with Chat Service**

**src/services/EventService.js**
```javascript
const KafkaProducer = require('./KafkaProducer');

class EventService {
  constructor() {
    this.producer = KafkaProducer;
  }

  // User events
  async userRegistered(user) {
    return await this.producer.publishEvent('user.registered', {
      userId: user.id,
      email: user.email,
      username: user.username,
      timestamp: Date.now()
    });
  }

  async userLoggedIn(userId, sessionData) {
    return await this.producer.publishEvent('user.login', {
      userId,
      sessionId: sessionData.sessionId,
      ipAddress: sessionData.ipAddress,
      userAgent: sessionData.userAgent,
      timestamp: Date.now()
    });
  }

  // Room events
  async roomCreated(room) {
    return await this.producer.publishEvent('room.created', {
      roomId: room.id,
      name: room.name,
      description: room.description,
      createdBy: room.created_by,
      roomType: room.room_type,
      timestamp: Date.now()
    });
  }

  async userJoinedRoom(roomId, userId, role) {
    return await this.producer.publishEvent('room.joined', {
      roomId,
      userId,
      role,
      timestamp: Date.now()
    });
  }

  async userLeftRoom(roomId, userId) {
    return await this.producer.publishEvent('room.left', {
      roomId,
      userId,
      timestamp: Date.now()
    });
  }

  // Message events
  async messageSent(message) {
    return await this.producer.publishEvent('message.sent', {
      messageId: message.id,
      roomId: message.room_id,
      userId: message.user_id,
      content: message.content,
      messageType: message.message_type,
      timestamp: Date.now()
    });
  }

  async messageDeleted(messageId, roomId, userId) {
    return await this.producer.publishEvent('message.deleted', {
      messageId,
      roomId,
      userId,
      timestamp: Date.now()
    });
  }

  // Bulk events for batch processing
  async publishBulkEvents(events) {
    return await this.producer.publishBatch(events);
  }
}

module.exports = new EventService();
```

**Update Message Controller to publish events:**
```javascript
// In src/controllers/messageController.js
const EventService = require('../services/EventService');

async create(req, res, next) {
  try {
    const { roomId, content, messageType = 'text', replyTo } = req.body;
    const userId = req.user.id; // From auth middleware

    // Create message in database
    const message = await MessageRepository.create({
      roomId,
      userId,
      content,
      messageType,
      replyTo
    });

    // Publish event (async, don't wait)
    EventService.messageSent(message).catch(error => {
      console.error('Failed to publish message event:', error);
    });

    res.status(201).json({
      success: true,
      data: message
    });
  } catch (error) {
    next(error);
  }
}
```

---

## 🔵 Go Kafka Consumer

### **Kafka Consumer Implementation**

**internal/messaging/kafka_consumer.go**
```go
package messaging

import (
    "context"
    "encoding/json"
    "fmt"
    "log"
    "strings"
    "sync"
    "time"

    "github.com/Shopify/sarama"
)

// Event represents a Kafka event
type Event struct {
    EventType string                 `json:"eventType"`
    EventID   string                 `json:"eventId"`
    Timestamp int64                  `json:"timestamp"`
    Version   string                 `json:"version"`
    Source    string                 `json:"source"`
    Data      map[string]interface{} `json:",inline"`
}

// EventHandler defines interface for handling events
type EventHandler interface {
    CanHandle(eventType string) bool
    Handle(event Event) error
    GetName() string
}

// KafkaConsumer handles Kafka message consumption
type KafkaConsumer struct {
    brokers         []string
    groupID         string
    topics          []string
    handlers        []EventHandler
    consumer        sarama.ConsumerGroup
    ctx             context.Context
    cancel          context.CancelFunc
    wg              sync.WaitGroup
    metrics         *ConsumerMetrics
}

// ConsumerMetrics tracks consumption statistics
type ConsumerMetrics struct {
    mu               sync.RWMutex
    MessagesConsumed int64
    ProcessingErrors int64
    ProcessingTime   time.Duration
    LastProcessed    time.Time
}

// NewKafkaConsumer creates a new Kafka consumer
func NewKafkaConsumer(brokers []string, groupID string, topics []string) (*KafkaConsumer, error) {
    config := sarama.NewConfig()
    config.Consumer.Group.Rebalance.Strategy = sarama.BalanceStrategyRoundRobin
    config.Consumer.Offsets.Initial = sarama.OffsetOldest
    config.Consumer.Group.Session.Timeout = 10 * time.Second
    config.Consumer.Group.Heartbeat.Interval = 3 * time.Second
    config.Consumer.MaxProcessingTime = 1 * time.Minute
    config.Version = sarama.V2_6_0_0

    consumer, err := sarama.NewConsumerGroup(brokers, groupID, config)
    if err != nil {
        return nil, fmt.Errorf("failed to create consumer group: %w", err)
    }

    ctx, cancel := context.WithCancel(context.Background())

    return &KafkaConsumer{
        brokers:  brokers,
        groupID:  groupID,
        topics:   topics,
        handlers: make([]EventHandler, 0),
        consumer: consumer,
        ctx:      ctx,
        cancel:   cancel,
        metrics: &ConsumerMetrics{
            LastProcessed: time.Now(),
        },
    }, nil
}

// RegisterHandler registers an event handler
func (kc *KafkaConsumer) RegisterHandler(handler EventHandler) {
    kc.handlers = append(kc.handlers, handler)
    log.Printf("Registered event handler: %s", handler.GetName())
}

// Start starts consuming messages
func (kc *KafkaConsumer) Start() error {
    log.Printf("Starting Kafka consumer for topics: %s", strings.Join(kc.topics, ", "))

    kc.wg.Add(1)
    go func() {
        defer kc.wg.Done()
        for {
            select {
            case <-kc.ctx.Done():
                return
            default:
                if err := kc.consumer.Consume(kc.ctx, kc.topics, kc); err != nil {
                    log.Printf("Consumer error: %v", err)
                }
            }
        }
    }()

    // Monitor consumer errors
    kc.wg.Add(1)
    go func() {
        defer kc.wg.Done()
        for err := range kc.consumer.Errors() {
            log.Printf("Consumer error: %v", err)
        }
    }()

    return nil
}

// Stop stops the consumer
func (kc *KafkaConsumer) Stop() error {
    log.Println("Stopping Kafka consumer...")
    
    kc.cancel()
    kc.wg.Wait()
    
    return kc.consumer.Close()
}

// Setup implements sarama.ConsumerGroupHandler
func (kc *KafkaConsumer) Setup(sarama.ConsumerGroupSession) error {
    log.Println("Consumer group session started")
    return nil
}

// Cleanup implements sarama.ConsumerGroupHandler
func (kc *KafkaConsumer) Cleanup(sarama.ConsumerGroupSession) error {
    log.Println("Consumer group session ended")
    return nil
}

// ConsumeClaim implements sarama.ConsumerGroupHandler
func (kc *KafkaConsumer) ConsumeClaim(session sarama.ConsumerGroupSession, claim sarama.ConsumerGroupClaim) error {
    for {
        select {
        case message := <-claim.Messages():
            if message == nil {
                return nil
            }

            start := time.Now()
            
            // Process message
            if err := kc.processMessage(message); err != nil {
                log.Printf("Failed to process message: %v", err)
                kc.updateMetrics(false, time.Since(start))
            } else {
                kc.updateMetrics(true, time.Since(start))
            }

            // Mark message as processed
            session.MarkMessage(message, "")

        case <-kc.ctx.Done():
            return nil
        }
    }
}

// processMessage processes a single Kafka message
func (kc *KafkaConsumer) processMessage(message *sarama.ConsumerMessage) error {
    // Parse event
    var event Event
    if err := json.Unmarshal(message.Value, &event); err != nil {
        return fmt.Errorf("failed to unmarshal event: %w", err)
    }

    log.Printf("Processing event: %s (ID: %s)", event.EventType, event.EventID)

    // Find and execute appropriate handlers
    handled := false
    for _, handler := range kc.handlers {
        if handler.CanHandle(event.EventType) {
            if err := handler.Handle(event); err != nil {
                return fmt.Errorf("handler %s failed: %w", handler.GetName(), err)
            }
            handled = true
        }
    }

    if !handled {
        log.Printf("No handler found for event type: %s", event.EventType)
    }

    return nil
}

// updateMetrics updates consumer metrics
func (kc *KafkaConsumer) updateMetrics(success bool, processingTime time.Duration) {
    kc.metrics.mu.Lock()
    defer kc.metrics.mu.Unlock()

    kc.metrics.MessagesConsumed++
    kc.metrics.ProcessingTime += processingTime
    kc.metrics.LastProcessed = time.Now()

    if !success {
        kc.metrics.ProcessingErrors++
    }
}

// GetMetrics returns current consumer metrics
func (kc *KafkaConsumer) GetMetrics() map[string]interface{} {
    kc.metrics.mu.RLock()
    defer kc.metrics.mu.RUnlock()

    avgProcessingTime := time.Duration(0)
    if kc.metrics.MessagesConsumed > 0 {
        avgProcessingTime = kc.metrics.ProcessingTime / time.Duration(kc.metrics.MessagesConsumed)
    }

    errorRate := float64(0)
    if kc.metrics.MessagesConsumed > 0 {
        errorRate = float64(kc.metrics.ProcessingErrors) / float64(kc.metrics.MessagesConsumed)
    }

    return map[string]interface{}{
        "messages_consumed":   kc.metrics.MessagesConsumed,
        "processing_errors":   kc.metrics.ProcessingErrors,
        "error_rate":         errorRate,
        "avg_processing_ms":   avgProcessingTime.Milliseconds(),
        "last_processed":     kc.metrics.LastProcessed,
    }
}

// HealthCheck performs consumer health check
func (kc *KafkaConsumer) HealthCheck() map[string]interface{} {
    metrics := kc.GetMetrics()
    
    status := "healthy"
    lastProcessed := kc.metrics.LastProcessed
    
    // Consider unhealthy if no messages processed in last 5 minutes
    if time.Since(lastProcessed) > 5*time.Minute && kc.metrics.MessagesConsumed > 0 {
        status = "stale"
    }

    return map[string]interface{}{
        "status":         status,
        "group_id":       kc.groupID,
        "topics":         kc.topics,
        "handlers_count": len(kc.handlers),
        "metrics":        metrics,
    }
}
```

### **Event Handlers Implementation**

**internal/handlers/analytics_event_handlers.go**
```go
package handlers

import (
    "analytics-service/internal/models"
    "analytics-service/internal/messaging"
    "analytics-service/internal/services"
    "log"
    "time"
)

// StatsEventHandler handles statistics-related events
type StatsEventHandler struct {
    statsService *services.StatsService
}

func NewStatsEventHandler(statsService *services.StatsService) *StatsEventHandler {
    return &StatsEventHandler{
        statsService: statsService,
    }
}

func (h *StatsEventHandler) CanHandle(eventType string) bool {
    return eventType == "message.sent" || 
           eventType == "room.created" || 
           eventType == "room.joined" ||
           eventType == "user.registered"
}

func (h *StatsEventHandler) Handle(event messaging.Event) error {
    switch event.EventType {
    case "message.sent":
        return h.handleMessageSent(event)
    case "room.created":
        return h.handleRoomCreated(event)
    case "room.joined":
        return h.handleUserJoinedRoom(event)
    case "user.registered":
        return h.handleUserRegistered(event)
    default:
        return nil
    }
}

func (h *StatsEventHandler) GetName() string {
    return "StatsEventHandler"
}

func (h *StatsEventHandler) handleMessageSent(event messaging.Event) error {
    roomID, ok := event.Data["roomId"].(string)
    if !ok {
        return fmt.Errorf("missing or invalid roomId in message.sent event")
    }

    userID, ok := event.Data["userId"].(string)
    if !ok {
        return fmt.Errorf("missing or invalid userId in message.sent event")
    }

    // Update room stats
    roomStats, err := h.statsService.GetRoomStats(roomID)
    if err != nil {
        // Create new room stats if not exists
        roomStats = &models.RoomStats{
            RoomID:       roomID,
            Name:         "Unknown Room",
            MessageCount: 0,
            UserCount:    0,
            CreatedAt:    time.Now(),
            LastActivity: time.Now(),
            IsActive:     true,
        }
    }

    // Increment message count
    h.statsService.UpdateRoomStats(roomID, roomStats.MessageCount+1, roomStats.UserCount)

    // Log user activity
    activity := models.UserActivity{
        UserID:       userID,
        RoomID:       &roomID,
        ActivityType: "message_sent",
        Metadata:     event.Data,
        CreatedAt:    time.Unix(event.Timestamp/1000, 0),
    }

    // Store activity (implement bulk insert later for performance)
    h.statsService.LogUserActivity(activity)

    log.Printf("Processed message.sent event for room %s by user %s", roomID, userID)
    return nil
}

func (h *StatsEventHandler) handleRoomCreated(event messaging.Event) error {
    roomID, ok := event.Data["roomId"].(string)
    if !ok {
        return fmt.Errorf("missing or invalid roomId in room.created event")
    }

    roomName, _ := event.Data["name"].(string)
    createdBy, _ := event.Data["createdBy"].(string)

    // Initialize room stats
    roomStats := &models.RoomStats{
        RoomID:       roomID,
        Name:         roomName,
        MessageCount: 0,
        UserCount:    1, // Creator is first member
        CreatedAt:    time.Unix(event.Timestamp/1000, 0),
        LastActivity: time.Unix(event.Timestamp/1000, 0),
        IsActive:     true,
    }

    h.statsService.CreateRoomStats(roomStats)

    log.Printf("Processed room.created event for room %s created by %s", roomID, createdBy)
    return nil
}

func (h *StatsEventHandler) handleUserJoinedRoom(event messaging.Event) error {
    roomID, ok := event.Data["roomId"].(string)
    if !ok {
        return fmt.Errorf("missing or invalid roomId in room.joined event")
    }

    userID, ok := event.Data["userId"].(string)
    if !ok {
        return fmt.Errorf("missing or invalid userId in room.joined event")
    }

    // Update room user count
    roomStats, err := h.statsService.GetRoomStats(roomID)
    if err != nil {
        log.Printf("Room stats not found for room %s, skipping user count update", roomID)
        return nil
    }

    h.statsService.UpdateRoomStats(roomID, roomStats.MessageCount, roomStats.UserCount+1)

    log.Printf("Processed room.joined event for user %s joining room %s", userID, roomID)
    return nil
}

func (h *StatsEventHandler) handleUserRegistered(event messaging.Event) error {
    userID, ok := event.Data["userId"].(string)
    if !ok {
        return fmt.Errorf("missing or invalid userId in user.registered event")
    }

    // Initialize user stats
    userStats := &models.UserStats{
        UserID:       userID,
        MessagesSent: 0,
        RoomsJoined:  0,
        LastActive:   time.Unix(event.Timestamp/1000, 0),
        JoinedAt:     time.Unix(event.Timestamp/1000, 0),
    }

    h.statsService.CreateUserStats(userStats)

    log.Printf("Processed user.registered event for user %s", userID)
    return nil
}

// AlertEventHandler handles alerting based on events
type AlertEventHandler struct {
    alertService *services.AlertService
}

func NewAlertEventHandler(alertService *services.AlertService) *AlertEventHandler {
    return &AlertEventHandler{
        alertService: alertService,
    }
}

func (h *AlertEventHandler) CanHandle(eventType string) bool {
    return eventType == "message.sent" || eventType == "user.registered"
}

func (h *AlertEventHandler) Handle(event messaging.Event) error {
    switch event.EventType {
    case "message.sent":
        return h.checkSpamAlert(event)
    case "user.registered":
        return h.checkRegistrationAlert(event)
    default:
        return nil
    }
}

func (h *AlertEventHandler) GetName() string {
    return "AlertEventHandler"
}

func (h *AlertEventHandler) checkSpamAlert(event messaging.Event) error {
    userID, ok := event.Data["userId"].(string)
    if !ok {
        return nil // Skip if no user ID
    }

    // Check if user is sending too many messages
    // This would integrate with your alerting service
    if h.alertService.CheckSpamThreshold(userID) {
        h.alertService.SendSpamAlert(userID)
    }

    return nil
}

func (h *AlertEventHandler) checkRegistrationAlert(event messaging.Event) error {
    // Check for suspicious registration patterns
    // This could detect bot registrations, etc.
    return nil
}
```

### **Consumer Setup in Main Application**

**cmd/server/main.go** (Updated)
```go
package main

import (
    "analytics-service/internal/database"
    "analytics-service/internal/handlers"
    "analytics-service/internal/messaging"
    "analytics-service/internal/services"
    "log"
    "os"
    "os/signal"
    "strings"
    "syscall"

    "github.com/gin-gonic/gin"
    "github.com/joho/godotenv"
)

func main() {
    // Load environment variables
    if err := godotenv.Load(); err != nil {
        log.Println("No .env file found")
    }

    // Initialize database
    dbConfig := &database.Config{
        Host:         os.Getenv("DB_HOST"),
        Port:         5432,
        User:         os.Getenv("DB_USER"),
        Password:     os.Getenv("DB_PASSWORD"),
        DBName:       os.Getenv("DB_NAME"),
        SSLMode:      "disable",
        MaxOpenConns: 25,
        MaxIdleConns: 10,
        MaxLifetime:  time.Hour,
    }

    db := database.NewDatabase(dbConfig)
    if err := db.Connect(); err != nil {
        log.Fatal("Failed to connect to database:", err)
    }
    defer db.Close()

    // Initialize services
    statsService := services.NewStatsService()
    alertService := services.NewAlertService()

    // Initialize Kafka consumer
    brokers := strings.Split(os.Getenv("KAFKA_BROKERS"), ",")
    if len(brokers) == 1 && brokers[0] == "" {
        brokers = []string{"localhost:9092"}
    }

    consumer, err := messaging.NewKafkaConsumer(
        brokers,
        "analytics-service",
        []string{"chat.events"},
    )
    if err != nil {
        log.Fatal("Failed to create Kafka consumer:", err)
    }

    // Register event handlers
    consumer.RegisterHandler(handlers.NewStatsEventHandler(statsService))
    consumer.RegisterHandler(handlers.NewAlertEventHandler(alertService))

    // Start Kafka consumer
    if err := consumer.Start(); err != nil {
        log.Fatal("Failed to start Kafka consumer:", err)
    }

    // Initialize HTTP server
    if os.Getenv("GIN_MODE") == "production" {
        gin.SetMode(gin.ReleaseMode)
    }

    router := gin.New()
    router.Use(gin.Logger())
    router.Use(gin.Recovery())

    // Health check endpoint
    router.GET("/health", func(c *gin.Context) {
        dbHealth := db.HealthCheck()
        kafkaHealth := consumer.HealthCheck()
        
        status := "healthy"
        if dbHealth["status"] != "healthy" || kafkaHealth["status"] != "healthy" {
            status = "unhealthy"
        }

        c.JSON(200, gin.H{
            "status":   status,
            "database": dbHealth,
            "kafka":    kafkaHealth,
        })
    })

    // Metrics endpoint
    router.GET("/metrics", func(c *gin.Context) {
        c.JSON(200, gin.H{
            "kafka_consumer": consumer.GetMetrics(),
        })
    })

    // Start HTTP server
    port := os.Getenv("PORT")
    if port == "" {
        port = "8080"
    }

    // Graceful shutdown
    c := make(chan os.Signal, 1)
    signal.Notify(c, syscall.SIGINT, syscall.SIGTERM)

    go func() {
        <-c
        log.Println("Shutting down...")
        
        if err := consumer.Stop(); err != nil {
            log.Printf("Error stopping Kafka consumer: %v", err)
        }
        
        os.Exit(0)
    }()

    log.Printf("Analytics service starting on port %s", port)
    if err := router.Run(":" + port); err != nil {
        log.Fatal("Failed to start server:", err)
    }
}
```

---

## 🧪 Testing Event-Driven Architecture

### **Integration Testing**

**tests/integration/kafka.test.js**
```javascript
const KafkaProducer = require('../../src/services/KafkaProducer');
const EventService = require('../../src/services/EventService');

describe('Kafka Integration Tests', () => {
  beforeAll(async () => {
    await KafkaProducer.connect();
  });

  afterAll(async () => {
    await KafkaProducer.disconnect();
  });

  test('should publish and handle message.sent event', async () => {
    const messageEvent = {
      messageId: 'test-message-123',
      roomId: 'test-room-456',
      userId: 'test-user-789',
      content: 'Test message content',
      messageType: 'text',
      timestamp: Date.now()
    };

    const result = await EventService.messageSent(messageEvent);
    
    expect(result.success).toBe(true);
    expect(result.eventId).toBeDefined();
    
    // Wait for event processing (in real tests, use proper event verification)
    await new Promise(resolve => setTimeout(resolve, 1000));
  });

  test('should handle event validation errors', async () => {
    const invalidEvent = {
      // Missing required fields
      content: 'Test message'
    };

    const result = await KafkaProducer.publishEvent('message.sent', invalidEvent);
    
    expect(result.success).toBe(false);
    expect(result.error).toContain('validation failed');
  });
});
```

### **Event Replay Testing**

**scripts/replay-events.js**
```javascript
const { Kafka } = require('kafkajs');

async function replayEvents(fromTimestamp, toTimestamp) {
  const kafka = Kafka({
    clientId: 'event-replay',
    brokers: ['localhost:9092']
  });

  const admin = kafka.admin();
  const consumer = kafka.consumer({ groupId: 'replay-group' });

  try {
    await consumer.connect();
    
    // Subscribe to topic
    await consumer.subscribe({ topic: 'chat.events', fromBeginning: true });

    const eventsToReplay = [];

    await consumer.run({
      eachMessage: async ({ message }) => {
        const timestamp = parseInt(message.timestamp);
        
        if (timestamp >= fromTimestamp && timestamp <= toTimestamp) {
          const event = JSON.parse(message.value.toString());
          eventsToReplay.push(event);
        }
      }
    });

    console.log(`Found ${eventsToReplay.length} events to replay`);
    return eventsToReplay;

  } finally {
    await consumer.disconnect();
    await admin.disconnect();
  }
}

// Usage
replayEvents(
  Date.now() - 24 * 60 * 60 * 1000, // 24 hours ago
  Date.now()
).then(events => {
  console.log('Events found:', events.length);
}).catch(console.error);
```

---

## ✅ Implementation Checklist

- [ ] Kafka cluster running
- [ ] Topics created with proper configuration
- [ ] Node.js producer publishing events
- [ ] Go consumer processing events
- [ ] Event schemas validated
- [ ] Dead letter queue handling
- [ ] Consumer group management
- [ ] Event replay capability
- [ ] Monitoring and metrics
- [ ] Error handling and retries

---

## 🚀 Next Steps

Navigate to `07-observability/` to implement comprehensive monitoring and logging.

---

## 🎯 Key Takeaways

1. **Event-driven architecture enables loose coupling** - Services don't directly depend on each other
2. **Kafka provides reliable messaging** - Durable, ordered, and scalable
3. **Event schemas ensure consistency** - Validate events at boundaries
4. **Dead letter queues handle failures** - Don't lose important events
5. **Consumer groups enable scaling** - Parallel processing of events