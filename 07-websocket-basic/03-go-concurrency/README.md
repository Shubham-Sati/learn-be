# 🔀 Go Concurrency Patterns

## 🎯 Learning Objectives
- Master Go goroutines and channels
- Understand concurrent processing patterns
- Implement worker pools and pipelines
- Compare Go concurrency vs Node.js async
- Build concurrent analytics processing

## 🚀 What We'll Build

Concurrent processing features:
- **Goroutine Patterns** - Concurrent task execution
- **Channel Communication** - Safe data passing
- **Worker Pools** - Parallel processing
- **Event Processing** - Real-time analytics
- **Rate Limiting** - Concurrent request handling

```
┌─────────────┐    Channel     ┌─────────────┐
│  Producer   │──────────────►│  Consumer   │
│ Goroutine   │     Data       │ Goroutine   │
└─────────────┘                └─────────────┘
       │                              │
       ▼                              ▼
┌─────────────┐                ┌─────────────┐
│   Worker    │                │   Worker    │
│   Pool      │                │   Pool      │
└─────────────┘                └─────────────┘
```

---

## 🔄 Go Concurrency vs Node.js Comparison

### **Node.js Event Loop Model**
```javascript
// Single-threaded with event loop
console.log('1. Sync operation');

setTimeout(() => {
  console.log('3. Async callback');
}, 0);

setImmediate(() => {
  console.log('4. Immediate callback');
});

console.log('2. Sync operation end');

// Output: 1, 2, 3, 4
```

**Characteristics:**
- ✅ **Single thread** - No race conditions
- ✅ **Non-blocking I/O** - Great for I/O operations
- ❌ **CPU blocking** - Compute-heavy tasks block everything
- ❌ **No true parallelism** - One operation at a time

### **Go Goroutine Model**
```go
package main

import (
    "fmt"
    "runtime"
    "sync"
    "time"
)

func main() {
    fmt.Println("1. Starting program")
    
    var wg sync.WaitGroup
    
    // Start multiple goroutines
    for i := 0; i < 3; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            fmt.Printf("Goroutine %d running on thread %d\n", id, runtime.NumGoroutine())
            time.Sleep(100 * time.Millisecond)
            fmt.Printf("Goroutine %d finished\n", id)
        }(i)
    }
    
    fmt.Println("2. Goroutines started")
    wg.Wait()
    fmt.Println("3. All goroutines finished")
}
```

**Characteristics:**
- ✅ **True parallelism** - Multiple cores utilized
- ✅ **Lightweight threads** - Millions of goroutines possible
- ✅ **CPU-bound friendly** - Great for compute-heavy tasks
- ❌ **Race conditions** - Need synchronization
- ❌ **More complex** - Requires careful design

### **Performance Comparison**

| Task Type | Node.js | Go | Winner |
|-----------|---------|-----|--------|
| **I/O Heavy** | Excellent | Good | Node.js |
| **CPU Heavy** | Poor | Excellent | Go |
| **Mixed Workload** | Good | Excellent | Go |
| **Memory Usage** | High | Low | Go |
| **Startup Time** | Fast | Fast | Tie |

---

## 🏗️ Goroutine Fundamentals

### **Basic Goroutine Usage**

**internal/concurrency/basics.go**
```go
package concurrency

import (
    "fmt"
    "sync"
    "time"
)

// BasicGoroutineExample demonstrates simple goroutine usage
func BasicGoroutineExample() {
    fmt.Println("=== Basic Goroutine Example ===")
    
    // Sequential execution
    fmt.Println("Sequential execution:")
    start := time.Now()
    task("Task 1")
    task("Task 2") 
    task("Task 3")
    fmt.Printf("Sequential took: %v\n\n", time.Since(start))
    
    // Concurrent execution
    fmt.Println("Concurrent execution:")
    start = time.Now()
    
    var wg sync.WaitGroup
    tasks := []string{"Task 1", "Task 2", "Task 3"}
    
    for _, taskName := range tasks {
        wg.Add(1)
        go func(name string) {
            defer wg.Done()
            task(name)
        }(taskName)
    }
    
    wg.Wait()
    fmt.Printf("Concurrent took: %v\n\n", time.Since(start))
}

func task(name string) {
    fmt.Printf("Starting %s\n", name)
    time.Sleep(1 * time.Second) // Simulate work
    fmt.Printf("Finished %s\n", name)
}

// GoroutineWithReturn demonstrates returning values from goroutines
func GoroutineWithReturn() {
    fmt.Println("=== Goroutine with Return Values ===")
    
    type Result struct {
        ID    int
        Value string
        Error error
    }
    
    resultChan := make(chan Result, 3)
    
    // Start multiple workers
    for i := 1; i <= 3; i++ {
        go func(id int) {
            // Simulate work that might fail
            time.Sleep(time.Duration(id) * 500 * time.Millisecond)
            
            if id == 2 {
                resultChan <- Result{ID: id, Error: fmt.Errorf("task %d failed", id)}
            } else {
                resultChan <- Result{ID: id, Value: fmt.Sprintf("Result from task %d", id)}
            }
        }(i)
    }
    
    // Collect results
    for i := 0; i < 3; i++ {
        result := <-resultChan
        if result.Error != nil {
            fmt.Printf("Task %d failed: %v\n", result.ID, result.Error)
        } else {
            fmt.Printf("Task %d succeeded: %s\n", result.ID, result.Value)
        }
    }
}
```

### **Channel Patterns**

**internal/concurrency/channels.go**
```go
package concurrency

import (
    "fmt"
    "math/rand"
    "sync"
    "time"
)

// ChannelBasics demonstrates different channel patterns
func ChannelBasics() {
    fmt.Println("=== Channel Basics ===")
    
    // Unbuffered channel
    unbufferedDemo()
    
    // Buffered channel
    bufferedDemo()
    
    // Channel directions
    channelDirectionsDemo()
    
    // Select statement
    selectDemo()
}

func unbufferedDemo() {
    fmt.Println("Unbuffered channel (synchronous):")
    
    ch := make(chan string)
    
    go func() {
        time.Sleep(1 * time.Second)
        ch <- "Hello from goroutine!"
    }()
    
    fmt.Println("Waiting for message...")
    message := <-ch
    fmt.Printf("Received: %s\n\n", message)
}

func bufferedDemo() {
    fmt.Println("Buffered channel (asynchronous):")
    
    ch := make(chan int, 3) // Buffer of 3
    
    // Send values (won't block until buffer is full)
    ch <- 1
    ch <- 2
    ch <- 3
    
    fmt.Printf("Sent 3 values, buffer full\n")
    
    // Receive values
    for i := 0; i < 3; i++ {
        value := <-ch
        fmt.Printf("Received: %d\n", value)
    }
    fmt.Println()
}

func channelDirectionsDemo() {
    fmt.Println("Channel directions:")
    
    ch := make(chan string, 1)
    
    // Send-only channel
    go sender(ch)
    
    // Receive-only channel
    go receiver(ch)
    
    time.Sleep(1 * time.Second)
    fmt.Println()
}

func sender(ch chan<- string) {
    ch <- "Message from sender"
}

func receiver(ch <-chan string) {
    message := <-ch
    fmt.Printf("Receiver got: %s\n", message)
}

func selectDemo() {
    fmt.Println("Select statement:")
    
    ch1 := make(chan string, 1)
    ch2 := make(chan string, 1)
    
    go func() {
        time.Sleep(time.Duration(rand.Intn(100)) * time.Millisecond)
        ch1 <- "from ch1"
    }()
    
    go func() {
        time.Sleep(time.Duration(rand.Intn(100)) * time.Millisecond)
        ch2 <- "from ch2"
    }()
    
    for i := 0; i < 2; i++ {
        select {
        case msg1 := <-ch1:
            fmt.Printf("Received %s\n", msg1)
        case msg2 := <-ch2:
            fmt.Printf("Received %s\n", msg2)
        case <-time.After(200 * time.Millisecond):
            fmt.Println("Timeout!")
        }
    }
    fmt.Println()
}
```

### **Worker Pool Pattern**

**internal/concurrency/workerpool.go**
```go
package concurrency

import (
    "context"
    "fmt"
    "sync"
    "time"
)

// Job represents a unit of work
type Job struct {
    ID       int
    Data     interface{}
    Callback func(interface{}) (interface{}, error)
}

// Result represents the result of a job
type Result struct {
    JobID  int
    Data   interface{}
    Error  error
    Duration time.Duration
}

// WorkerPool manages a pool of workers
type WorkerPool struct {
    jobs    chan Job
    results chan Result
    workers int
    wg      sync.WaitGroup
    ctx     context.Context
    cancel  context.CancelFunc
}

// NewWorkerPool creates a new worker pool
func NewWorkerPool(numWorkers, jobBufferSize, resultBufferSize int) *WorkerPool {
    ctx, cancel := context.WithCancel(context.Background())
    
    return &WorkerPool{
        jobs:    make(chan Job, jobBufferSize),
        results: make(chan Result, resultBufferSize),
        workers: numWorkers,
        ctx:     ctx,
        cancel:  cancel,
    }
}

// Start starts the worker pool
func (wp *WorkerPool) Start() {
    fmt.Printf("Starting worker pool with %d workers\n", wp.workers)
    
    for i := 0; i < wp.workers; i++ {
        wp.wg.Add(1)
        go wp.worker(i)
    }
}

// Stop stops the worker pool
func (wp *WorkerPool) Stop() {
    close(wp.jobs)
    wp.wg.Wait()
    wp.cancel()
    close(wp.results)
    fmt.Println("Worker pool stopped")
}

// SubmitJob submits a job to the pool
func (wp *WorkerPool) SubmitJob(job Job) {
    select {
    case wp.jobs <- job:
        // Job submitted successfully
    case <-wp.ctx.Done():
        // Pool is shutting down
    }
}

// Results returns the results channel
func (wp *WorkerPool) Results() <-chan Result {
    return wp.results
}

// worker processes jobs from the jobs channel
func (wp *WorkerPool) worker(id int) {
    defer wp.wg.Done()
    
    fmt.Printf("Worker %d started\n", id)
    
    for {
        select {
        case job, ok := <-wp.jobs:
            if !ok {
                fmt.Printf("Worker %d: jobs channel closed\n", id)
                return
            }
            
            start := time.Now()
            data, err := job.Callback(job.Data)
            duration := time.Since(start)
            
            result := Result{
                JobID:    job.ID,
                Data:     data,
                Error:    err,
                Duration: duration,
            }
            
            select {
            case wp.results <- result:
                // Result sent successfully
            case <-wp.ctx.Done():
                return
            }
            
        case <-wp.ctx.Done():
            fmt.Printf("Worker %d: context cancelled\n", id)
            return
        }
    }
}

// WorkerPoolExample demonstrates worker pool usage
func WorkerPoolExample() {
    fmt.Println("=== Worker Pool Example ===")
    
    // Create worker pool
    pool := NewWorkerPool(3, 10, 10)
    pool.Start()
    
    // Submit jobs
    numJobs := 10
    for i := 1; i <= numJobs; i++ {
        job := Job{
            ID:   i,
            Data: i,
            Callback: func(data interface{}) (interface{}, error) {
                num := data.(int)
                // Simulate work
                time.Sleep(time.Duration(num*100) * time.Millisecond)
                return num * num, nil
            },
        }
        pool.SubmitJob(job)
    }
    
    // Collect results
    go func() {
        for result := range pool.Results() {
            if result.Error != nil {
                fmt.Printf("Job %d failed: %v\n", result.JobID, result.Error)
            } else {
                fmt.Printf("Job %d result: %v (took %v)\n", 
                    result.JobID, result.Data, result.Duration)
            }
        }
    }()
    
    // Wait a bit then stop
    time.Sleep(2 * time.Second)
    pool.Stop()
    fmt.Println()
}
```

---

## 📊 Analytics Service with Concurrency

### **Concurrent Event Processing**

**internal/services/event_processor.go**
```go
package services

import (
    "context"
    "encoding/json"
    "fmt"
    "sync"
    "time"
)

// Event represents a chat event
type Event struct {
    ID        string                 `json:"id"`
    Type      string                 `json:"type"`
    RoomID    string                 `json:"room_id,omitempty"`
    UserID    string                 `json:"user_id,omitempty"`
    Data      map[string]interface{} `json:"data"`
    Timestamp time.Time             `json:"timestamp"`
}

// EventProcessor handles concurrent event processing
type EventProcessor struct {
    eventChan    chan Event
    workerCount  int
    processors   []EventHandler
    ctx          context.Context
    cancel       context.CancelFunc
    wg           sync.WaitGroup
    metrics      *ProcessingMetrics
}

// EventHandler defines interface for event processing
type EventHandler interface {
    CanHandle(event Event) bool
    Process(event Event) error
    GetName() string
}

// ProcessingMetrics tracks processing statistics
type ProcessingMetrics struct {
    mu                sync.RWMutex
    TotalProcessed    int64
    ProcessingErrors  int64
    ProcessingTimeSum time.Duration
    EventsByType      map[string]int64
}

// NewEventProcessor creates a new event processor
func NewEventProcessor(workerCount int, bufferSize int) *EventProcessor {
    ctx, cancel := context.WithCancel(context.Background())
    
    return &EventProcessor{
        eventChan:   make(chan Event, bufferSize),
        workerCount: workerCount,
        processors:  make([]EventHandler, 0),
        ctx:         ctx,
        cancel:      cancel,
        metrics: &ProcessingMetrics{
            EventsByType: make(map[string]int64),
        },
    }
}

// RegisterHandler registers an event handler
func (ep *EventProcessor) RegisterHandler(handler EventHandler) {
    ep.processors = append(ep.processors, handler)
}

// Start starts the event processor
func (ep *EventProcessor) Start() {
    fmt.Printf("Starting event processor with %d workers\n", ep.workerCount)
    
    for i := 0; i < ep.workerCount; i++ {
        ep.wg.Add(1)
        go ep.worker(i)
    }
}

// Stop stops the event processor
func (ep *EventProcessor) Stop() {
    close(ep.eventChan)
    ep.wg.Wait()
    ep.cancel()
    fmt.Println("Event processor stopped")
}

// ProcessEvent submits an event for processing
func (ep *EventProcessor) ProcessEvent(event Event) error {
    select {
    case ep.eventChan <- event:
        return nil
    case <-ep.ctx.Done():
        return fmt.Errorf("event processor is shutting down")
    default:
        return fmt.Errorf("event channel is full")
    }
}

// worker processes events from the channel
func (ep *EventProcessor) worker(id int) {
    defer ep.wg.Done()
    
    fmt.Printf("Event worker %d started\n", id)
    
    for {
        select {
        case event, ok := <-ep.eventChan:
            if !ok {
                fmt.Printf("Event worker %d: channel closed\n", id)
                return
            }
            
            ep.processEvent(event)
            
        case <-ep.ctx.Done():
            fmt.Printf("Event worker %d: context cancelled\n", id)
            return
        }
    }
}

// processEvent processes a single event
func (ep *EventProcessor) processEvent(event Event) {
    start := time.Now()
    
    // Update metrics
    ep.metrics.mu.Lock()
    ep.metrics.TotalProcessed++
    ep.metrics.EventsByType[event.Type]++
    ep.metrics.mu.Unlock()
    
    // Find and execute appropriate handlers
    for _, handler := range ep.processors {
        if handler.CanHandle(event) {
            if err := handler.Process(event); err != nil {
                ep.metrics.mu.Lock()
                ep.metrics.ProcessingErrors++
                ep.metrics.mu.Unlock()
                
                fmt.Printf("Handler %s failed to process event %s: %v\n", 
                    handler.GetName(), event.ID, err)
            }
        }
    }
    
    // Update processing time
    ep.metrics.mu.Lock()
    ep.metrics.ProcessingTimeSum += time.Since(start)
    ep.metrics.mu.Unlock()
}

// GetMetrics returns current processing metrics
func (ep *EventProcessor) GetMetrics() ProcessingMetrics {
    ep.metrics.mu.RLock()
    defer ep.metrics.mu.RUnlock()
    
    // Create a copy to avoid race conditions
    metrics := ProcessingMetrics{
        TotalProcessed:    ep.metrics.TotalProcessed,
        ProcessingErrors:  ep.metrics.ProcessingErrors,
        ProcessingTimeSum: ep.metrics.ProcessingTimeSum,
        EventsByType:      make(map[string]int64),
    }
    
    for k, v := range ep.metrics.EventsByType {
        metrics.EventsByType[k] = v
    }
    
    return metrics
}
```

### **Event Handlers Implementation**

**internal/handlers/event_handlers.go**
```go
package handlers

import (
    "analytics-service/internal/models"
    "analytics-service/internal/services"
    "fmt"
    "log"
    "time"
)

// MessageEventHandler handles message-related events
type MessageEventHandler struct {
    statsService *services.StatsService
}

func NewMessageEventHandler(statsService *services.StatsService) *MessageEventHandler {
    return &MessageEventHandler{
        statsService: statsService,
    }
}

func (h *MessageEventHandler) CanHandle(event services.Event) bool {
    return event.Type == "message.sent" || event.Type == "message.deleted"
}

func (h *MessageEventHandler) Process(event services.Event) error {
    switch event.Type {
    case "message.sent":
        return h.handleMessageSent(event)
    case "message.deleted":
        return h.handleMessageDeleted(event)
    default:
        return fmt.Errorf("unknown message event type: %s", event.Type)
    }
}

func (h *MessageEventHandler) GetName() string {
    return "MessageEventHandler"
}

func (h *MessageEventHandler) handleMessageSent(event services.Event) error {
    roomID := event.RoomID
    userID := event.UserID
    
    // Update room stats
    if roomStats, err := h.statsService.GetRoomStats(roomID); err == nil {
        h.statsService.UpdateRoomStats(roomID, roomStats.MessageCount+1, roomStats.UserCount)
    }
    
    // Update user stats
    if userStats, err := h.statsService.GetUserStats(userID); err == nil {
        // Create updated user stats
        updatedStats := &models.UserStats{
            UserID:       userStats.UserID,
            MessagesSent: userStats.MessagesSent + 1,
            RoomsJoined:  userStats.RoomsJoined,
            LastActive:   time.Now(),
            JoinedAt:     userStats.JoinedAt,
        }
        
        h.statsService.UpdateUserStats(userID, updatedStats)
    }
    
    log.Printf("Processed message sent: room=%s, user=%s", roomID, userID)
    return nil
}

func (h *MessageEventHandler) handleMessageDeleted(event services.Event) error {
    // Handle message deletion logic
    log.Printf("Processed message deleted: %s", event.ID)
    return nil
}

// UserEventHandler handles user-related events
type UserEventHandler struct {
    statsService *services.StatsService
}

func NewUserEventHandler(statsService *services.StatsService) *UserEventHandler {
    return &UserEventHandler{
        statsService: statsService,
    }
}

func (h *UserEventHandler) CanHandle(event services.Event) bool {
    return event.Type == "user.joined" || event.Type == "user.left"
}

func (h *UserEventHandler) Process(event services.Event) error {
    switch event.Type {
    case "user.joined":
        return h.handleUserJoined(event)
    case "user.left":
        return h.handleUserLeft(event)
    default:
        return fmt.Errorf("unknown user event type: %s", event.Type)
    }
}

func (h *UserEventHandler) GetName() string {
    return "UserEventHandler"
}

func (h *UserEventHandler) handleUserJoined(event services.Event) error {
    roomID := event.RoomID
    userID := event.UserID
    
    // Update room user count
    if roomStats, err := h.statsService.GetRoomStats(roomID); err == nil {
        h.statsService.UpdateRoomStats(roomID, roomStats.MessageCount, roomStats.UserCount+1)
    }
    
    log.Printf("Processed user joined: room=%s, user=%s", roomID, userID)
    return nil
}

func (h *UserEventHandler) handleUserLeft(event services.Event) error {
    roomID := event.RoomID
    userID := event.UserID
    
    // Update room user count
    if roomStats, err := h.statsService.GetRoomStats(roomID); err == nil {
        newCount := roomStats.UserCount - 1
        if newCount < 0 {
            newCount = 0
        }
        h.statsService.UpdateRoomStats(roomID, roomStats.MessageCount, newCount)
    }
    
    log.Printf("Processed user left: room=%s, user=%s", roomID, userID)
    return nil
}
```

### **Concurrent Data Aggregation**

**internal/services/aggregation_service.go**
```go
package services

import (
    "context"
    "fmt"
    "sync"
    "time"
)

// AggregationService handles concurrent data aggregation
type AggregationService struct {
    statsService *StatsService
    intervals    map[string]time.Duration
    ctx          context.Context
    cancel       context.CancelFunc
    wg           sync.WaitGroup
}

// NewAggregationService creates a new aggregation service
func NewAggregationService(statsService *StatsService) *AggregationService {
    ctx, cancel := context.WithCancel(context.Background())
    
    return &AggregationService{
        statsService: statsService,
        intervals: map[string]time.Duration{
            "minutely": 1 * time.Minute,
            "hourly":   1 * time.Hour,
            "daily":    24 * time.Hour,
        },
        ctx:    ctx,
        cancel: cancel,
    }
}

// Start begins the aggregation processes
func (as *AggregationService) Start() {
    fmt.Println("Starting aggregation service")
    
    for name, interval := range as.intervals {
        as.wg.Add(1)
        go as.aggregationWorker(name, interval)
    }
}

// Stop stops the aggregation service
func (as *AggregationService) Stop() {
    as.cancel()
    as.wg.Wait()
    fmt.Println("Aggregation service stopped")
}

// aggregationWorker runs periodic aggregation
func (as *AggregationService) aggregationWorker(name string, interval time.Duration) {
    defer as.wg.Done()
    
    ticker := time.NewTicker(interval)
    defer ticker.Stop()
    
    fmt.Printf("Started %s aggregation worker\n", name)
    
    for {
        select {
        case <-ticker.C:
            as.performAggregation(name)
        case <-as.ctx.Done():
            fmt.Printf("Aggregation worker %s stopped\n", name)
            return
        }
    }
}

// performAggregation performs data aggregation
func (as *AggregationService) performAggregation(aggregationType string) {
    start := time.Now()
    fmt.Printf("Starting %s aggregation\n", aggregationType)
    
    switch aggregationType {
    case "minutely":
        as.aggregateMinutely()
    case "hourly":
        as.aggregateHourly()
    case "daily":
        as.aggregateDaily()
    }
    
    duration := time.Since(start)
    fmt.Printf("Completed %s aggregation in %v\n", aggregationType, duration)
}

// aggregateMinutely performs minute-level aggregation
func (as *AggregationService) aggregateMinutely() {
    // Simulate real-time metrics aggregation
    allRooms := as.statsService.GetAllRoomStats()
    
    var totalMessages int64
    var totalUsers int32
    
    // Use goroutines for concurrent processing
    type result struct {
        messages int64
        users    int32
    }
    
    resultChan := make(chan result, len(allRooms))
    
    for _, room := range allRooms {
        go func(roomStats *models.RoomStats) {
            // Simulate processing time
            time.Sleep(10 * time.Millisecond)
            
            resultChan <- result{
                messages: roomStats.MessageCount,
                users:    roomStats.UserCount,
            }
        }(room)
    }
    
    // Collect results
    for i := 0; i < len(allRooms); i++ {
        res := <-resultChan
        totalMessages += res.messages
        totalUsers += res.users
    }
    
    fmt.Printf("Minute aggregation: %d messages, %d users across %d rooms\n", 
        totalMessages, totalUsers, len(allRooms))
}

// aggregateHourly performs hour-level aggregation
func (as *AggregationService) aggregateHourly() {
    // Simulate hourly trend calculation
    fmt.Println("Calculating hourly trends...")
    
    // Use worker pool pattern for heavy aggregation
    jobs := make(chan string, 10)
    results := make(chan map[string]interface{}, 10)
    
    // Start workers
    numWorkers := 3
    var wg sync.WaitGroup
    
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func(workerID int) {
            defer wg.Done()
            
            for roomID := range jobs {
                // Simulate complex aggregation work
                time.Sleep(100 * time.Millisecond)
                
                trend := map[string]interface{}{
                    "room_id": roomID,
                    "growth":  fmt.Sprintf("%.2f%%", float64(workerID*10+5)),
                    "peak":    time.Now().Format("15:04"),
                }
                
                results <- trend
            }
        }(i)
    }
    
    // Submit jobs
    allRooms := as.statsService.GetAllRoomStats()
    go func() {
        defer close(jobs)
        for _, room := range allRooms {
            jobs <- room.RoomID
        }
    }()
    
    // Close results channel when workers are done
    go func() {
        wg.Wait()
        close(results)
    }()
    
    // Collect results
    trends := make([]map[string]interface{}, 0)
    for trend := range results {
        trends = append(trends, trend)
    }
    
    fmt.Printf("Hourly aggregation: calculated %d room trends\n", len(trends))
}

// aggregateDaily performs day-level aggregation
func (as *AggregationService) aggregateDaily() {
    fmt.Println("Generating daily reports...")
    
    // Pipeline pattern for multi-stage processing
    input := make(chan *models.RoomStats)
    processed := make(chan map[string]interface{})
    output := make(chan string)
    
    // Stage 1: Process room data
    go func() {
        defer close(processed)
        for room := range input {
            // Simulate data enrichment
            time.Sleep(50 * time.Millisecond)
            
            enriched := map[string]interface{}{
                "room_id":        room.RoomID,
                "name":          room.Name,
                "message_count": room.MessageCount,
                "user_count":    room.UserCount,
                "activity_score": float64(room.MessageCount) / float64(room.UserCount+1),
            }
            
            processed <- enriched
        }
    }()
    
    // Stage 2: Generate reports
    go func() {
        defer close(output)
        for data := range processed {
            // Simulate report generation
            time.Sleep(30 * time.Millisecond)
            
            report := fmt.Sprintf("Daily report for %s: %.2f activity score", 
                data["name"], data["activity_score"])
            
            output <- report
        }
    }()
    
    // Feed input data
    go func() {
        defer close(input)
        allRooms := as.statsService.GetAllRoomStats()
        for _, room := range allRooms {
            input <- room
        }
    }()
    
    // Collect final reports
    reports := make([]string, 0)
    for report := range output {
        reports = append(reports, report)
    }
    
    fmt.Printf("Daily aggregation: generated %d reports\n", len(reports))
}
```

---

## 🧪 Testing Concurrent Code

### **Concurrency Tests**

**internal/concurrency/concurrency_test.go**
```go
package concurrency

import (
    "sync"
    "testing"
    "time"
)

func TestWorkerPool(t *testing.T) {
    pool := NewWorkerPool(3, 10, 10)
    pool.Start()
    defer pool.Stop()
    
    // Submit test jobs
    numJobs := 5
    for i := 1; i <= numJobs; i++ {
        job := Job{
            ID: i,
            Data: i,
            Callback: func(data interface{}) (interface{}, error) {
                num := data.(int)
                return num * 2, nil
            },
        }
        pool.SubmitJob(job)
    }
    
    // Collect results
    results := make(map[int]interface{})
    timeout := time.After(5 * time.Second)
    
    for len(results) < numJobs {
        select {
        case result := <-pool.Results():
            if result.Error != nil {
                t.Errorf("Job %d failed: %v", result.JobID, result.Error)
            } else {
                results[result.JobID] = result.Data
            }
        case <-timeout:
            t.Fatal("Timeout waiting for results")
        }
    }
    
    // Verify all jobs completed
    if len(results) != numJobs {
        t.Errorf("Expected %d results, got %d", numJobs, len(results))
    }
    
    // Verify results are correct
    for jobID, result := range results {
        expected := jobID * 2
        if result != expected {
            t.Errorf("Job %d: expected %d, got %v", jobID, expected, result)
        }
    }
}

func TestConcurrentCounter(t *testing.T) {
    var counter int64
    var mutex sync.Mutex
    
    numGoroutines := 100
    incrementsPerGoroutine := 1000
    
    var wg sync.WaitGroup
    
    for i := 0; i < numGoroutines; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            
            for j := 0; j < incrementsPerGoroutine; j++ {
                mutex.Lock()
                counter++
                mutex.Unlock()
            }
        }()
    }
    
    wg.Wait()
    
    expected := int64(numGoroutines * incrementsPerGoroutine)
    if counter != expected {
        t.Errorf("Expected counter to be %d, got %d", expected, counter)
    }
}

// Race condition test (should fail without proper synchronization)
func TestRaceCondition(t *testing.T) {
    if testing.Short() {
        t.Skip("Skipping race condition test in short mode")
    }
    
    // Run this test with: go test -race
    
    shared := 0
    done := make(chan bool)
    
    // Start multiple goroutines that modify shared variable
    for i := 0; i < 10; i++ {
        go func() {
            for j := 0; j < 1000; j++ {
                // This creates a race condition!
                temp := shared
                temp++
                shared = temp
            }
            done <- true
        }()
    }
    
    // Wait for all goroutines to complete
    for i := 0; i < 10; i++ {
        <-done
    }
    
    // The result will be unpredictable due to race condition
    t.Logf("Final value (with race condition): %d", shared)
    
    // This test demonstrates why synchronization is needed
    // Run with `go test -race` to detect the race condition
}

// Benchmark concurrent vs sequential processing
func BenchmarkSequential(b *testing.B) {
    work := func(n int) int {
        result := 0
        for i := 0; i < n; i++ {
            result += i
        }
        return result
    }
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        for j := 0; j < 100; j++ {
            work(1000)
        }
    }
}

func BenchmarkConcurrent(b *testing.B) {
    work := func(n int) int {
        result := 0
        for i := 0; i < n; i++ {
            result += i
        }
        return result
    }
    
    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        var wg sync.WaitGroup
        for j := 0; j < 100; j++ {
            wg.Add(1)
            go func() {
                defer wg.Done()
                work(1000)
            }()
        }
        wg.Wait()
    }
}
```

---

## 📊 Performance Analysis

### **Concurrency Monitoring**

**internal/monitoring/concurrency_monitor.go**
```go
package monitoring

import (
    "runtime"
    "sync"
    "time"
)

// ConcurrencyMonitor tracks goroutine and performance metrics
type ConcurrencyMonitor struct {
    mu          sync.RWMutex
    startTime   time.Time
    snapshots   []RuntimeSnapshot
    maxSnapshots int
}

// RuntimeSnapshot captures runtime state at a point in time
type RuntimeSnapshot struct {
    Timestamp    time.Time `json:"timestamp"`
    Goroutines   int       `json:"goroutines"`
    CGoCalls     int64     `json:"cgo_calls"`
    HeapAlloc    uint64    `json:"heap_alloc"`
    HeapSys      uint64    `json:"heap_sys"`
    NumGC        uint32    `json:"num_gc"`
    GCPauseTotal uint64    `json:"gc_pause_total"`
}

// NewConcurrencyMonitor creates a new concurrency monitor
func NewConcurrencyMonitor(maxSnapshots int) *ConcurrencyMonitor {
    return &ConcurrencyMonitor{
        startTime:   time.Now(),
        snapshots:   make([]RuntimeSnapshot, 0),
        maxSnapshots: maxSnapshots,
    }
}

// TakeSnapshot captures current runtime state
func (cm *ConcurrencyMonitor) TakeSnapshot() RuntimeSnapshot {
    var m runtime.MemStats
    runtime.ReadMemStats(&m)
    
    snapshot := RuntimeSnapshot{
        Timestamp:    time.Now(),
        Goroutines:   runtime.NumGoroutine(),
        CGoCalls:     runtime.NumCgoCall(),
        HeapAlloc:    m.Alloc,
        HeapSys:      m.HeapSys,
        NumGC:        m.NumGC,
        GCPauseTotal: m.PauseTotalNs,
    }
    
    cm.mu.Lock()
    cm.snapshots = append(cm.snapshots, snapshot)
    
    // Keep only the most recent snapshots
    if len(cm.snapshots) > cm.maxSnapshots {
        cm.snapshots = cm.snapshots[1:]
    }
    cm.mu.Unlock()
    
    return snapshot
}

// GetSnapshots returns all captured snapshots
func (cm *ConcurrencyMonitor) GetSnapshots() []RuntimeSnapshot {
    cm.mu.RLock()
    defer cm.mu.RUnlock()
    
    result := make([]RuntimeSnapshot, len(cm.snapshots))
    copy(result, cm.snapshots)
    return result
}

// GetStats returns aggregated statistics
func (cm *ConcurrencyMonitor) GetStats() map[string]interface{} {
    cm.mu.RLock()
    defer cm.mu.RUnlock()
    
    if len(cm.snapshots) == 0 {
        return map[string]interface{}{"error": "no snapshots available"}
    }
    
    latest := cm.snapshots[len(cm.snapshots)-1]
    first := cm.snapshots[0]
    
    return map[string]interface{}{
        "uptime_seconds":     time.Since(cm.startTime).Seconds(),
        "current_goroutines": latest.Goroutines,
        "current_heap_mb":   float64(latest.HeapAlloc) / 1024 / 1024,
        "total_gc_runs":     latest.NumGC - first.NumGC,
        "gc_pause_ms":       float64(latest.GCPauseTotal-first.GCPauseTotal) / 1000000,
        "snapshot_count":    len(cm.snapshots),
    }
}

// StartPeriodicMonitoring starts periodic monitoring
func (cm *ConcurrencyMonitor) StartPeriodicMonitoring(interval time.Duration) chan bool {
    stop := make(chan bool)
    
    go func() {
        ticker := time.NewTicker(interval)
        defer ticker.Stop()
        
        for {
            select {
            case <-ticker.C:
                cm.TakeSnapshot()
            case <-stop:
                return
            }
        }
    }()
    
    return stop
}
```

---

## ✅ Implementation Checklist

- [ ] Basic goroutine patterns implemented
- [ ] Channel communication working
- [ ] Worker pool pattern functional
- [ ] Event processing with concurrency
- [ ] Data aggregation pipelines
- [ ] Race condition tests passing
- [ ] Performance benchmarks completed
- [ ] Monitoring and metrics working
- [ ] Load testing performed
- [ ] Memory usage optimized

---

## 🚀 Next Steps

Navigate to `04-connection-management/` to learn WebSocket connection state management.

---

## 🎯 Key Takeaways

1. **Goroutines are lightweight** - Can run thousands/millions
2. **Channels enable safe communication** - Prevent race conditions
3. **Worker pools manage resources** - Control concurrency levels
4. **Testing concurrent code is complex** - Use race detector
5. **Go excels at CPU-bound tasks** - True parallelism vs Node.js event loop