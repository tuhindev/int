# Microservices Terminology Reference
## With Examples, Design Decisions, and .NET/Azure/Angular Context

---

## PART 1: CORE ARCHITECTURAL CONCEPTS

### 1. Microservices
**Definition:** Architecture style where application decomposed into loosely coupled, independently deployable services.

**What it solves:**
- Monolithic bottleneck (single team can't ship fast)
- Technology lock-in (entire app same tech stack)
- Scaling inefficiency (scale entire app, not just hot service)

**What it creates:**
- Operational complexity (10 services = 10 deployment pipelines, 10 monitoring setups)
- Network latency (process calls now network calls)
- Distributed transaction complexity (ACID impossible across services)

**Design decision:**
- When: Team > 10 people, multiple independent business domains, different scaling needs per domain
- When NOT: Single team, simple CRUD app, high consistency critical, network latency intolerable

**Example (.NET/Azure):**
```
Order Service (.NET Core)
  ├─ REST API on App Service
  ├─ Azure SQL for orders
  └─ Publishes OrderCreated event to Service Bus

Inventory Service (.NET Core)
  ├─ gRPC service on Azure Container Instances
  ├─ Cosmos DB for stock levels
  └─ Subscribes to OrderCreated, updates stock

Notification Service (Node.js)
  ├─ Azure Function (serverless)
  ├─ No persistent data (calls other services)
  └─ Subscribes to OrderCreated, sends email
```

**Tradeoff:** Each service deployable independently, but Orders + Inventory + Notifications must coordinate (saga pattern, eventual consistency).

---

### 2. Domain-Driven Design (DDD)
**Definition:** Design approach where code structure mirrors business domain, organized around bounded contexts.

**Core concepts:**
- **Entity:** object with identity (Order, Customer). Identity persists across transactions.
- **Value Object:** object without identity (Money, Address). Two MoneyValue(100, USD) = same even if different instances.
- **Aggregate:** cluster of entities + value objects with boundary. Aggregate root (Order) controls access to child entities (OrderLine).
- **Bounded Context:** clear boundary around a domain area. Order BC doesn't care how Inventory BC stores stock.
- **Ubiquitous Language:** shared vocabulary between developers and business (not "transaction" but "Order placed").

**Why it matters in microservices:**
- Bounded Context ≈ microservice boundary (natural service decomposition).
- Aggregate ≈ consistency boundary (all changes to Order aggregate atomic, but Order + Inventory changes eventual consistency).

**Design decision:**
- Service boundaries from domain experts, not technology. "Should Inventory be separate service?" → Ask business: do they change independently? Different team? Different SLA?

**Example (.NET/Azure):**
```csharp
// Order Bounded Context
public class Order : AggregateRoot
{
    public OrderId Id { get; }
    public CustomerId CustomerId { get; }
    public List<OrderLine> Lines { get; } // child entities
    public OrderStatus Status { get; private set; }
    public Money TotalPrice { get; private set; } // value object
    
    // Aggregate enforces invariants
    public void AddLine(Product product, Quantity qty)
    {
        if (Status == OrderStatus.Placed) throw new InvalidOperationException();
        Lines.Add(new OrderLine(product, qty));
        RecalculateTotal(); // aggregate maintains consistency
    }
}

// Inventory Bounded Context (separate service)
public class Stock : AggregateRoot
{
    public StockId Id { get; }
    public ProductId ProductId { get; }
    public Quantity Available { get; private set; }
    
    public void Reserve(Quantity qty)
    {
        if (Available < qty) throw new InsufficientStockException();
        Available -= qty;
    }
}
```

**Design call:** Order service owns OrderAggregate, Inventory service owns Stock aggregate. OrderCreated event published, Inventory reserves stock asynchronously (eventual consistency).

---

### 3. Bounded Context
**Definition:** explicit boundary around a domain area where a set of models apply consistently.

**Practical implication:** what's inside the boundary is cohesive, what's outside is external (call via API/event).

**Design decision:**
- Per-service database (Inventory DB separate from Order DB). Neither service accesses other's tables directly.
- API contracts between contexts (OrderService.CreateOrder returns OrderDto, not internal Order aggregate).

**Example:**
```
Order Bounded Context          Inventory Bounded Context
├─ Order Aggregate            ├─ Stock Aggregate
├─ Customer (reference only)  ├─ Product Aggregate
├─ OrderLine                  ├─ Reservation (internal)
└─ OrderRepository            └─ StockRepository

Cross-boundary:
Order BC → publishes OrderCreated
Inventory BC → subscribes, updates Stock
(No direct DB access, no synchronous coupling)
```

**Why Azure SQL not shared:** if both contexts query same table, changes in one schema break the other. Separate DB forces API design (good decoupling).

---

### 4. Aggregate Root
**Definition:** entity that serves as the entry point to an aggregate, enforcing consistency within the boundary.

**Rule:** external callers access aggregate ONLY through root, never direct child entities.

**Example:**
```csharp
// WRONG: accessing OrderLine directly
var line = orderRepo.GetOrderLine(lineId);
line.Quantity = 10; // bypass Order aggregate logic

// RIGHT: access through Order aggregate root
var order = orderRepo.Get(orderId);
order.UpdateLine(lineId, quantity: 10); // Order enforces rules
```

**Why it matters:** Order root ensures consistency (e.g., no OrderLine with quantity > stock reserved, total price stays in sync).

**Design decision (.NET/Azure):**
- Order aggregate root lives in Order service.
- Other services do NOT load Order's child entities (OrderLine).
- Other services consume OrderCreated event, not Order aggregate itself.

---

### 5. Ubiquitous Language
**Definition:** shared vocabulary between developers and business domain experts, reflected in code.

**Example:**
```csharp
// Bad code: generic terms
public class Transaction { }
public void Process() { }

// Good code: ubiquitous language (talk to business, use their words)
public class Order { } // business says "order", not "transaction"
public class OrderPlaced { } // business says "order placed"
public void PlaceOrder() { } // code mirrors business language
```

**Why it matters in microservices:**
- Service names from ubiquitous language (Order Service, not "TransactionService").
- Event names from business language (OrderPlaced, not "DataUpdated").
- Reduces translation loss between business requirements and code.

**Design decision:** Event naming.
```csharp
// Service Bus Topic: Orders
// Event: OrderPlaced (vs. OrderCreated, OrderInitialized, etc.)
// Use term business stakeholders use in meetings
```

---

## PART 2: COMMUNICATION PATTERNS

### 6. Synchronous Communication
**Definition:** caller waits for response before proceeding.

**Mechanisms:**
- REST/HTTP (request-response, stateless)
- gRPC (binary protocol, multiplexed, low latency)
- Direct service-to-service calls (.NET HttpClient, gRPC client)

**Pros:**
- Simple: caller knows immediately if succeeded or failed
- Transactional: can roll back if response is error
- Debugging: call stack visible (Service A → Service B → Service C)

**Cons:**
- Tight coupling: B down = A fails
- Latency: A waits for B + B waits for C = cumulative
- Scaling: high concurrency = many threads blocked waiting

**Design decision:**
- Use when: immediate response needed (inventory check before checkout), low latency required
- Avoid when: non-critical data, high concurrency expected

**Example (.NET/Azure):**
```csharp
// Order Service calls Inventory Service synchronously
public class OrderService
{
    private readonly HttpClient _httpClient;
    
    public async Task PlaceOrderAsync(CreateOrderRequest req)
    {
        // Synchronous call to Inventory
        var inventoryResponse = await _httpClient.PostAsync(
            "https://inventory-service/api/reserve",
            new { productId = req.ProductId, quantity = req.Quantity }
        );
        
        if (!inventoryResponse.IsSuccessStatusCode)
            throw new InsufficientStockException();
            
        // Only after inventory confirms, create order
        var order = new Order(req.CustomerId, req.ProductId, req.Quantity);
        await _orderRepository.SaveAsync(order);
    }
}
```

**Problem:** if Inventory service slow, Order service hangs (blocked thread). At 50K concurrent requests, thread pool exhausted.

---

### 7. Asynchronous Communication
**Definition:** caller sends message, does not wait for response.

**Mechanisms:**
- Message Broker (Azure Service Bus, Kafka, RabbitMQ)
- Event Streaming (Kafka, Event Hubs)
- Fire-and-forget callbacks

**Pros:**
- Decoupled: publisher doesn't care about subscriber (doesn't need to know it exists)
- Resilient: subscriber down, message queued, retried later
- Scales: high throughput, multiple subscribers process in parallel

**Cons:**
- Eventual consistency: subscriber may lag, data temporarily inconsistent
- Debugging: no call stack, must trace via correlation ID
- Complexity: retry logic, dead-letter queues, duplicate handling

**Design decision:**
- Use when: non-critical notifications, eventual consistency OK, high throughput needed
- Avoid when: must know immediately if succeeded, strong consistency required

**Example (.NET/Azure Service Bus):**
```csharp
// Order Service publishes event
public class OrderService
{
    private readonly ServiceBusClient _serviceBusClient;
    
    public async Task PlaceOrderAsync(CreateOrderRequest req)
    {
        var order = new Order(req.CustomerId, req.ProductId, req.Quantity);
        await _orderRepository.SaveAsync(order);
        
        // Publish event, don't wait for subscribers
        var sender = _serviceBusClient.CreateSender("orders-topic");
        var message = new ServiceBusMessage(JsonSerializer.Serialize(
            new OrderPlaced { OrderId = order.Id, ProductId = req.ProductId, Quantity = req.Quantity }
        ));
        await sender.SendMessageAsync(message);
        
        // Returns immediately, even if no subscribers yet
    }
}

// Inventory Service subscribes independently
public class InventorySubscriber
{
    public async Task HandleOrderPlacedAsync(OrderPlaced evt)
    {
        var stock = await _stockRepository.GetAsync(evt.ProductId);
        stock.Reserve(evt.Quantity);
        await _stockRepository.SaveAsync(stock);
    }
}
```

**Benefit:** if Inventory down, Order already created, event queued. When Inventory comes back, processes event. No ordering failure.

---

### 8. Request-Response Pattern
**Definition:** synchronous messaging where sender expects structured response.

**Example:** REST API call, gRPC method call.

**Status codes (REST):**
- 2xx: success (200 OK, 201 Created)
- 4xx: client error (400 bad request, 404 not found)
- 5xx: server error (500 internal error, 503 unavailable)

**Design decision (.NET/Azure):**
```csharp
// Order Service exposes REST endpoint
[ApiController]
[Route("api/orders")]
public class OrdersController
{
    [HttpPost]
    public async Task<IActionResult> CreateOrderAsync(CreateOrderRequest req)
    {
        if (req.Quantity <= 0)
            return BadRequest("Quantity must be > 0"); // 400
            
        try
        {
            var order = await _orderService.PlaceOrderAsync(req);
            return CreatedAtAction(nameof(GetOrder), new { id = order.Id }, order); // 201
        }
        catch (InsufficientStockException)
        {
            return BadRequest("Out of stock"); // 400
        }
        catch (Exception ex)
        {
            return StatusCode(500, "Internal error"); // 500
        }
    }
}
```

---

### 9. Publish-Subscribe Pattern
**Definition:** publisher sends messages to topic, multiple subscribers receive independently.

**Mechanics:**
- Publisher → Topic/Channel (no knowledge of subscribers)
- Subscribers → Topic/Channel (pull messages, process independently)
- One event, N subscribers (can fail independently)

**Design decision:**
- When: one action triggers multiple independent reactions (order placed → send email, update analytics, trigger fulfillment)
- Event schema versioning: if event changes, old subscribers must still work (add field with default value, don't remove fields)

**Example (Azure Service Bus):**
```
Topic: Orders.Events.OrderPlaced

Subscribers:
├─ Inventory.Service → decrements stock
├─ Notification.Service → sends email
├─ Analytics.Service → logs event
└─ Fulfillment.Service → creates shipment

All receive same OrderPlaced event independently.
If Notification service fails, others still process.
```

**Gotcha:** if Inventory processes 1 second before Analytics, customer sees inventory decremented but analytics not updated (eventual consistency).

---

### 10. Event-Driven Architecture
**Definition:** system where services communicate primarily via events, not direct calls.

**Flow:**
1. Service A changes state
2. Service A publishes event
3. Service B receives event
4. Service B reacts (may publish new event)
5. Service C receives event from B
... chain continues

**Benefits:**
- Services decoupled (B doesn't know A exists)
- Scalable (add new subscriber without touching publisher)
- Auditable (event log is history of all state changes)

**Design decision (.NET/Azure):**
- Event schema: who publishes, who subscribes?
- Event format: JSON? Protobuf?
- Delivery guarantee: at-least-once (duplicate), exactly-once (impossible distributed), at-most-once (message loss OK)?

**Example topology:**
```
Order Placed (event published to Service Bus topic)
    ↓
    ├─ Inventory.Consumer (DurableTask/background job)
    │   ├─ Decrements Stock aggregate
    │   └─ Publishes StockReserved event
    │
    ├─ Notification.Consumer (Azure Function on Service Bus trigger)
    │   └─ Sends OrderConfirmation email
    │
    └─ Analytics.Consumer (Azure Stream Analytics / Function)
        └─ Updates read model for dashboard

Eventual state: Order created, Stock decremented, Email sent, Dashboard updated
(not simultaneous, slight lag acceptable)
```

---

## PART 3: DATA PATTERNS

### 11. Database per Service
**Definition:** each microservice has own database, no shared database.

**Enforcement:**
- Different connection strings per service
- Schema owns by service only (other services can't query directly)
- Cross-service queries via API calls or event-driven read models

**Why it matters:**
- Data independence: Inventory schema changes don't break Order service
- Scaling: Order DB optimized for Order workload, Inventory DB optimized for Stock workload
- Tech choice: Order uses Azure SQL (relational), Inventory uses Cosmos DB (document)

**Design decision:**
- Sharing database breaks microservices isolation (tight coupling)
- But also adds operational burden (N databases to manage)
- Good trade-off: share server/resource group, separate databases per service

**Example (.NET/Azure):**
```csharp
// Order Service
public class OrderDbContext : DbContext
{
    public DbSet<Order> Orders { get; set; }
    public DbSet<OrderLine> OrderLines { get; set; }
    
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlServer(
            "Server=orders-db.database.windows.net;Database=OrderDb;..." // Order service DB
        );
    }
}

// Inventory Service
public class InventoryDbContext : DbContext
{
    public DbSet<Stock> Stocks { get; set; }
    
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlServer(
            "Server=inventory-db.database.windows.net;Database=InventoryDb;..." // Inventory service DB
        );
    }
}

// WRONG: Order service accessing Inventory DB
var stock = inventoryDbContext.Stocks.Where(s => s.ProductId == id).FirstOrDefault();

// RIGHT: Order service calling Inventory API
var stock = await _inventoryClient.GetStockAsync(productId);
```

---

### 12. CQRS (Command Query Responsibility Segregation)
**Definition:** separate write model (command) from read model (query).

**Write model (Commands):**
- Handles state changes (CreateOrder, PlaceOrder, CancelOrder)
- Transactional, consistent, slow
- Source of truth

**Read model (Queries):**
- Denormalized, optimized for reads
- Eventually consistent with write model
- Fast, can be distributed

**Design decision:**
- Implement when: read/write patterns diverge (few writes, many reads)
- Not worth it when: balanced read/write, simple queries, consistency critical

**Example (.NET/Azure):**
```csharp
// Write model: transactional, normalized
public class Order : AggregateRoot
{
    public OrderId Id { get; }
    public CustomerId CustomerId { get; }
    public List<OrderLine> Lines { get; } // normalized
    public OrderStatus Status { get; private set; }
}

// Read model: denormalized, optimized for queries
public class OrderSummary
{
    public OrderId OrderId { get; set; }
    public string CustomerName { get; set; } // joined from Customer BC
    public int LineCount { get; set; } // precalculated
    public decimal TotalPrice { get; set; } // precalculated
    public string Status { get; set; }
    public DateTime CreatedDate { get; set; }
}

// Write model stores Order aggregate in OrderDb
// Event OrderPlaced published
// Consumer updates OrderSummary in ReadDb (eventually, separate DB)

// Query side: fast, no joins
var summary = await readDb.OrderSummaries
    .Where(o => o.CustomerId == customerId)
    .ToListAsync(); // single table scan, no joins
```

**Tradeoff:** extra complexity (two models to sync), but extreme read throughput gains.

---

### 13. Event Sourcing
**Definition:** store state as immutable sequence of events, derive current state from replaying events.

**Example:**
```
Instead of: Order.Status = "Completed"
Store:     OrderCreated → OrderConfirmed → OrderShipped → OrderDelivered

Current state: replay events from start, last event = current state
History: can answer "what was state at 2 PM?" (replay up to 2 PM)
```

**Design decision:**
- When: audit trail critical (financial), temporal queries needed, event replay useful
- When NOT: simple CRUD, no audit requirement, storage expensive

**Example (.NET/Azure):**
```csharp
// Event store (append-only log)
public class OrderEventStore
{
    public async Task AppendAsync(AggregateId id, DomainEvent @event)
    {
        // INSERT INTO OrderEvents (AggregateId, EventType, Payload, Timestamp)
        await _dbContext.OrderEvents.AddAsync(
            new OrderEventRecord 
            { 
                AggregateId = id, 
                EventType = @event.GetType().Name,
                Payload = JsonSerializer.Serialize(@event),
                Timestamp = DateTime.UtcNow
            }
        );
        await _dbContext.SaveChangesAsync();
    }
}

// Replay to get current state
public class OrderRepository
{
    public async Task<Order> GetAsync(OrderId id)
    {
        var events = await _eventStore.GetEventsAsync(id);
        var order = Order.CreateEmpty(id);
        foreach (var evt in events)
        {
            order.ApplyEvent(evt); // Replay each event to rebuild state
        }
        return order;
    }
}

// Snapshots (optimization): store state every 100 events
// Replay only from last snapshot (don't replay 10,000 events every time)
```

**Complexity:** every query requires replay (slow), snapshots help but add complexity.

---

### 14. Read Model / Projection
**Definition:** denormalized view of data optimized for specific query pattern, updated asynchronously from events.

**Example:**
```
Write model event: OrderPlaced { OrderId, CustomerId, Total, Items[] }
Read model projection: OrderSummary { OrderId, CustomerName, ItemCount, Total, Status }

Projection logic:
- Subscribe to OrderPlaced
- Join with Customer data
- Flatten Items[]
- Calculate fields
- Upsert into ReadModel DB
```

**Design decision:**
- Per-query projection (one projection per UI screen)
- Separate read DB (Redis, Elasticsearch, SQL)
- Async updates (eventually consistent)

**Example (.NET/Azure):**
```csharp
// Event: OrderPlaced
public class OrderPlacedHandler : IEventHandler<OrderPlaced>
{
    private readonly ReadModelDb _readDb;
    
    public async Task HandleAsync(OrderPlaced evt)
    {
        var customer = await _customerService.GetAsync(evt.CustomerId);
        
        // Build projection
        var summary = new OrderSummary
        {
            OrderId = evt.OrderId,
            CustomerName = customer.Name, // joined
            LineCount = evt.Items.Count, // aggregated
            TotalPrice = evt.Items.Sum(i => i.Price * i.Quantity), // calculated
            Status = "Pending",
            CreatedDate = DateTime.UtcNow
        };
        
        // Write to read model (separate DB, not order aggregate store)
        await _readDb.OrderSummaries.Upsert(summary);
    }
}

// Query: extremely fast (no joins, no aggregation)
var summaries = await _readDb.OrderSummaries
    .Where(o => o.CustomerName.StartsWith("John"))
    .ToListAsync();
```

---

### 15. Consistency Models
**Definition:** guarantees about data correctness across services.

**Atomic Consistency:** state changes instantly, all observers see same state
- Used in: single service, ACID transactions
- Cost: locks, blocking, slower

**Eventual Consistency:** state eventually converges, temporary inconsistency OK
- Used in: distributed systems, microservices, multi-region
- Cost: complexity (duplicate handling, compensation)

**Causal Consistency:** if event A causes event B, all observers see A before B
- Used in: event-driven systems, message ordering

**Design decision (.NET/Azure):**
```csharp
// Atomic: Order creation blocks until Inventory confirms stock
var order = PlaceOrder(customerId, productId, quantity); // waits for inventory check

// Eventual: Order created first, Inventory decremented async
var order = PlaceOrder(customerId, productId, quantity);
PublishEvent(OrderPlaced); // Inventory subscribes, decrements async
// moment after: order exists but inventory not decremented yet (inconsistent, OK)
```

**Trade-off:** atomic = consistent but slow + tight coupling. Eventual = fast + loose coupling but complex.

---

## PART 4: DEPLOYMENT PATTERNS

### 16. Blue-Green Deployment
**Definition:** two identical environments (Blue, Green). Traffic switches from Blue to Green instantly.

**Process:**
1. V1 runs on Blue (production)
2. Deploy V2 to Green (not receiving traffic yet)
3. Test Green (smoke tests)
4. Switch traffic Blue → Green instantly
5. Green now production, Blue standby

**Pros:**
- Instant rollback (switch back to Blue if Green fails)
- No downtime (traffic switches instantly)
- Test in production environment before traffic

**Cons:**
- Double infrastructure cost (two environments running)
- Database migration tricky (shared DB, can't upgrade twice)

**Design decision (.NET/Azure):**
```
Blue-Green in Azure App Service:
┌─ App Service Slot: Production (Blue) v1.0
│  ├─ Traffic: 100%
│  └─ Scale: 3 instances
│
└─ App Service Slot: Staging (Green) v2.0
   ├─ Traffic: 0%
   ├─ Scale: 3 instances
   └─ Same DB (both use same connection string)

Deployment:
1. Deploy v2.0 to Staging slot (zero downtime, separate instances)
2. Run smoke tests against Staging
3. Swap slots (Staging → Production, production traffic instantly to v2.0)
4. Old Blue (v1.0) now Staging (standby for rollback)
```

---

### 17. Canary Deployment
**Definition:** gradual traffic shift to new version (10% → 50% → 100%).

**Process:**
1. V2 deployed, 10% traffic
2. Monitor errors, latency (5 minutes)
3. If good: 50% traffic
4. Monitor (5 minutes)
5. If good: 100% traffic
6. If bad at any point: rollback to V1

**Pros:**
- Low blast radius (only 10% impacted by bad deploy)
- Real-world testing (actual load, real data patterns)
- Gradual confidence increase

**Cons:**
- Slower rollout (not instant like blue-green)
- Complex state during transition (both v1 and v2 running)
- Database schema compatibility needed (both versions must work with same schema)

**Design decision (.NET/Azure):**
```
Canary in Azure App Service:
┌─ Instance 1-3: v1.0 (90% traffic)
│  └─ Traffic weight: 90%
│
└─ Instance 4: v2.0 (10% traffic)
   └─ Traffic weight: 10%

Monitoring (Kusto KQL):
customMetrics
| where name == "OrdersProcessed"
| where timestamp > ago(5m)
| summarize count() by tostring(version)

If v2.0 errors spike: revert weight, instance 4 stays v2.0 (no traffic)
If v2.0 stable: adjust to 50%, then 100%
```

**Gotcha:** if v1.0 and v2.0 schema incompatible (v2 adds required field), deployment fails (both must handle both schemas).

---

### 18. Rolling Deployment
**Definition:** replace instances one at a time, no downtime.

**Process:**
1. 5 instances running v1.0
2. Take instance 1 offline, deploy v2.0, bring online
3. Take instance 2 offline, deploy v2.0, bring online
... repeat until all v2.0

**Pros:**
- Gradual (errors caught early)
- No double infrastructure (blue-green)
- Natural (incrementally update fleet)

**Cons:**
- Slow (rolling takes minutes)
- State sync tricky (v1.0 and v2.0 instances coexist, must handle schema differences)
- Rollback slower (if bad, must roll back each instance)

**Design decision (.NET/Azure Kubernetes Service):**
```yaml
# Kubernetes rolling update strategy
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1          # max 1 instance down at a time
      maxSurge: 1                # max 1 extra instance (for transition)
  replicas: 5
  template:
    spec:
      containers:
      - image: orderservice:v2.0  # new image
```

**Instance lifecycle during rolling:**
```
Before: [v1.0] [v1.0] [v1.0] [v1.0] [v1.0]
Step 1: [v1.0] [v1.0] [v1.0] [v1.0] [v2.0]  (v1 + v2 coexist, both handle requests)
Step 2: [v1.0] [v1.0] [v1.0] [v2.0] [v2.0]
...
Final: [v2.0] [v2.0] [v2.0] [v2.0] [v2.0]
```

---

### 19. Feature Flags
**Definition:** toggle feature on/off at runtime, no code deployment.

**Use cases:**
- Gradual rollout (10% users see new feature)
- A/B testing (50% users see feature A, 50% see feature B)
- Kill switch (disable broken feature without redeployment)

**Design decision (.NET/Azure):**
```csharp
// Feature flag service (Azure App Configuration)
public class FeatureFlagService
{
    private readonly IConfigurationRefresh _refresh;
    private readonly IConfiguration _config;
    
    public bool IsNewOrderUIEnabled(string userId)
    {
        // At runtime, read flag from Azure App Configuration
        var flag = _config["FeatureFlags:NewOrderUI"];
        
        if (flag == "on-for-all")
            return true;
        
        if (flag == "on-for-10-percent")
        {
            // Consistent hashing: same user always gets same variant
            return Math.Abs(userId.GetHashCode()) % 100 < 10;
        }
        
        return false;
    }
}

// Usage in Angular frontend
[HttpGet("api/features/new-order-ui")]
public async Task<bool> IsNewOrderUIEnabledAsync()
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    return _featureFlagService.IsNewOrderUIEnabled(userId);
}

// Angular:
constructor(private featureService: FeatureService) {}

async ngOnInit()
{
    this.useNewUI = await this.featureService.isNewOrderUIEnabled();
}
```

---

## PART 5: RESILIENCE & FAULT HANDLING

### 20. Circuit Breaker
**Definition:** detect failures, stop sending requests to failing service, recover gracefully.

**States:**
- **Closed:** requests pass through (normal)
- **Open:** requests fail immediately (service detected as down)
- **Half-open:** test requests sent, success closes, failure opens again

**Design decision (.NET/Azure):**
```csharp
// Using Polly library
var circuitBreakerPolicy = Policy
    .Handle<HttpRequestException>()
    .CircuitBreaker(
        handledEventsAllowedBeforeBreaking: 5, // open after 5 failures
        durationOfBreak: TimeSpan.FromSeconds(30) // stay open 30 seconds
    );

var httpPolicy = Policy
    .Timeout<HttpResponseMessage>(TimeSpan.FromSeconds(2)) // timeout
    .Wrap(circuitBreakerPolicy); // wrap with circuit breaker

var response = await httpPolicy.ExecuteAsync(async () =>
{
    return await _httpClient.GetAsync("https://inventory-service/api/stock");
});

// If Inventory down:
// - Request 1-5: fail with timeout, circuit records
// - Request 6: circuit open, fails instantly (no call made)
// - Requests 7-N: fail instantly (circuit open)
// - After 30 seconds: half-open (test request sent)
// - If test succeeds: circuit closes (normal)
// - If test fails: circuit opens again (recovery delayed)
```

---

### 21. Retry Logic
**Definition:** attempt failed request multiple times with backoff.

**Backoff strategies:**
- **Immediate:** retry right away (for transient errors)
- **Linear:** wait 1s, 2s, 3s... (predictable)
- **Exponential:** wait 1s, 2s, 4s, 8s... (exponential reduction of load)
- **Exponential with jitter:** 1s±10%, 2s±10%, 4s±10%... (spread load, avoid thundering herd)

**Design decision (.NET/Azure):**
```csharp
// Exponential backoff with jitter
var retryPolicy = Policy
    .Handle<HttpRequestException>()
    .Or<TimeoutException>()
    .WaitAndRetryAsync(
        retryCount: 3,
        sleepDurationProvider: attempt => TimeSpan.FromSeconds(Math.Pow(2, attempt)) + 
                                           TimeSpan.FromMilliseconds(Random.Shared.Next(0, 100)),
        onRetry: (outcome, delay, retryCount, context) =>
        {
            _logger.LogWarning($"Retry {retryCount} after {delay.TotalMilliseconds}ms");
        }
    );

var response = await retryPolicy.ExecuteAsync(() =>
    _httpClient.GetAsync("https://inventory-service/api/stock")
);

// Timeline:
// T=0ms: Request 1 fails
// T=1000ms + jitter: Request 2 fails
// T=3000ms + jitter: Request 3 fails
// T=7000ms + jitter: Request 4 succeeds or throws exception
```

**Idempotency requirement:** retries must be safe (POST with idempotency key, not raw POST).

---

### 22. Bulkhead Pattern
**Definition:** isolate resources (thread pools, connections) to prevent cascading failure.

**Example:** Service A calls Service B and Service C. If B is slow, don't starve C.

**Design decision (.NET/Azure):**
```csharp
// Separate thread pools per dependency
var inventoryPolicy = Policy
    .Timeout<HttpResponseMessage>(TimeSpan.FromSeconds(5))
    .WrapAsync(circuitBreakerPolicy);

var notificationPolicy = Policy
    .Timeout<HttpResponseMessage>(TimeSpan.FromSeconds(10))
    .WrapAsync(circuitBreakerPolicy);

// In ASP.NET Core Startup:
services.AddHttpClient("inventory")
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("https://inventory-service"))
    .AddPolicyHandler(inventoryPolicy)
    .AddTransientHttpErrorPolicy(p => p.WaitAndRetryAsync(2, _ => TimeSpan.FromSeconds(1)));

services.AddHttpClient("notification")
    .ConfigureHttpClient(c => c.BaseAddress = new Uri("https://notification-service"))
    .AddPolicyHandler(notificationPolicy);

// Separate HttpClient instances = separate connection pools + distinct timeout policies
// If inventory-service hangs, notification-service still responsive
```

**Benefit:** Inventory timeout (5s) vs. Notification timeout (10s) don't interfere.

---

### 23. Outbox Pattern
**Definition:** guarantee event delivery by writing both state change AND event in same transaction.

**Problem it solves:**
```
Without outbox:
1. Write Order to DB
2. Publish OrderPlaced event to Service Bus
→ If step 2 fails (network down), event lost but order written

With outbox:
1. Write Order to DB
2. Write OrderPlaced to OutboxMessages table (same transaction)
3. If both succeed: commit
4. Background poller: read OutboxMessages, publish to Service Bus, mark as published
→ Event delivery guaranteed (at-least-once semantics)
```

**Design decision (.NET/Azure):**
```csharp
// Order aggregate writes to outbox in same transaction
public class Order : AggregateRoot
{
    private List<DomainEvent> _events = new();
    
    public void PlaceOrder(CustomerId customerId, ProductId productId, Quantity qty)
    {
        // State change
        this.CustomerId = customerId;
        this.ProductId = productId;
        this.Quantity = qty;
        this.Status = OrderStatus.Placed;
        
        // Event added (not published yet, just recorded)
        _events.Add(new OrderPlaced { OrderId = this.Id, ProductId, Quantity });
    }
    
    public IReadOnlyList<DomainEvent> GetUnpublishedEvents() => _events.AsReadOnly();
}

// EF Core Interceptor: writes events to OutboxMessages table on SaveChanges
public class OutboxInterceptor : SaveChangesInterceptor
{
    public override async ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData, InterceptionResult<int> result, CancellationToken ct)
    {
        var dbContext = eventData.Context;
        
        var entities = dbContext.ChangeTracker.Entries()
            .Where(e => e.Entity is AggregateRoot)
            .Select(e => (AggregateRoot)e.Entity)
            .ToList();
        
        var outboxMessages = new List<OutboxMessage>();
        foreach (var entity in entities)
        {
            foreach (var evt in entity.GetUnpublishedEvents())
            {
                outboxMessages.Add(new OutboxMessage
                {
                    Id = Guid.NewGuid(),
                    EventType = evt.GetType().Name,
                    Payload = JsonSerializer.Serialize(evt),
                    CreatedAt = DateTime.UtcNow,
                    Published = false
                });
            }
        }
        
        await dbContext.OutboxMessages.AddRangeAsync(outboxMessages, ct);
        
        return await base.SavingChangesAsync(eventData, result, ct);
    }
}

// Background worker: publish outbox messages
public class OutboxPublisher : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var unpublished = await _dbContext.OutboxMessages
                .Where(m => !m.Published)
                .ToListAsync(ct);
            
            foreach (var msg in unpublished)
            {
                await _serviceBus.SendAsync(msg.Payload);
                msg.Published = true;
            }
            
            await _dbContext.SaveChangesAsync(ct);
            await Task.Delay(TimeSpan.FromSeconds(5), ct); // poll every 5 seconds
        }
    }
}
```

**Guarantee:** event in DB = event will eventually publish (unless DB deleted, which is catastrophic anyway).

---

### 24. Compensation Pattern
**Definition:** if distributed operation fails partway, undo previous successful steps (manual rollback).

**Contrast to transactions:**
- Transaction: all-or-nothing atomic (ACID)
- Compensation: partial success, manually undo on failure

**Example:**
```
Order Saga:
1. Order created ✓
2. Inventory reserved ✓
3. Payment processed ✗ (fails)
→ Compensate: Undo inventory reservation, delete order
```

**Design decision (.NET/Azure Durable Functions):**
```csharp
// Saga orchestrator
[FunctionName("PlaceOrderSaga")]
public static async Task PlaceOrderSaga(
    [OrchestrationTrigger] IDurableOrchestrationContext context,
    CreateOrderRequest request)
{
    var order = new Order(request.CustomerId, request.ProductId, request.Quantity);
    
    try
    {
        // Step 1: Create order
        await context.CallActivityAsync("CreateOrder", order);
        
        // Step 2: Reserve inventory
        await context.CallActivityAsync("ReserveInventory", 
            new { OrderId = order.Id, ProductId = request.ProductId, Quantity = request.Quantity });
        
        // Step 3: Process payment
        await context.CallActivityAsync("ProcessPayment",
            new { OrderId = order.Id, Amount = order.TotalPrice });
        
        // All steps succeeded
        await context.CallActivityAsync("ConfirmOrder", order);
    }
    catch (FunctionFailedException)
    {
        // Any step failed: compensate in reverse order
        
        // Undo payment (refund)
        await context.CallActivityAsync("RefundPayment", order.Id);
        
        // Undo inventory (unreserve)
        await context.CallActivityAsync("UnreserveInventory", order.Id);
        
        // Undo order (delete)
        await context.CallActivityAsync("CancelOrder", order.Id);
        
        throw; // or set order status to Failed
    }
}
```

---

## PART 6: OBSERVABILITY & OPERATIONS

### 25. Distributed Tracing
**Definition:** track request flow across multiple services, see timing and failures at each step.

**Mechanism:**
- Correlation ID: unique ID per request, passed in headers
- Trace ID: OpenTelemetry/Application Insights automatically creates
- Span: timing of single operation (service call, DB query)

**Design decision (.NET/Azure Application Insights):**
```csharp
// Automatic tracing in .NET (no code needed)
public async Task<Order> CreateOrderAsync(CreateOrderRequest req)
{
    // Application Insights automatically:
    // 1. Creates TraceId for this request
    // 2. Logs start of CreateOrderAsync method
    // 3. Times HTTP call to Inventory service
    // 4. Logs result
    
    var order = new Order(req.CustomerId, req.ProductId, req.Quantity);
    await _orderRepository.SaveAsync(order); // DB call automatically traced
    
    var inventoryResponse = await _httpClient.PostAsync("https://inventory/api/reserve", ...); // HTTP call traced
    
    // Application Insights sees:
    // TraceId: abc123
    // ├─ CreateOrderAsync (200ms total)
    // │  ├─ SaveAsync to Order DB (50ms)
    // │  ├─ HTTP POST to Inventory (100ms)
    // │  │  └─ [Inventory service sees same TraceId, traces its work]
    // │  └─ JSON serialization (50ms)
    // └─ Response sent
}

// Query in Kusto KQL:
traces
| where cloud_RoleName == "OrderService"
| where timestamp > ago(1h)
| where customDimensions.TraceId == "abc123"
| order by timestamp asc
```

**Benefit:** see entire request flow end-to-end, identify slow service in chain.

---

### 26. Structured Logging
**Definition:** log with named fields (key-value pairs), not unstructured text, so queries are accurate.

**Bad (unstructured):**
```
"Order 123 created for customer 456 with total 1000"
(human readable, machine hard to parse)
```

**Good (structured):**
```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "Information",
  "message": "Order created",
  "orderId": 123,
  "customerId": 456,
  "totalPrice": 1000,
  "traceId": "abc123",
  "serviceName": "OrderService"
}
```

**Design decision (.NET/Azure):**
```csharp
// Using Serilog (structured logging)
var logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.ApplicationInsights(new TelemetryClient(), TelemetryConverter.Traces)
    .CreateLogger();

public class OrderService
{
    public async Task CreateOrderAsync(CreateOrderRequest req)
    {
        // Structured log with named properties
        _logger.Information("Creating order",
            new { 
                OrderId = order.Id,
                CustomerId = req.CustomerId,
                ProductId = req.ProductId,
                Quantity = req.Quantity,
                TotalPrice = order.TotalPrice
            });
        
        // Query later:
        // logs | where customDimensions.OrderId == 123
    }
}
```

**Benefit:** query logs by field ("find all orders > 5000", "trace failures by customer"), metrics aggregation.

---

### 27. Health Checks
**Definition:** lightweight endpoint reporting service health (ready to serve traffic?, dependencies working?).

**Checks:**
- **Liveness:** is service running? (if not, kill + restart)
- **Readiness:** is service ready to serve traffic? (if not, remove from load balancer, but keep running)

**Design decision (.NET/Azure):**
```csharp
// ASP.NET Core health checks
services.AddHealthChecks()
    .AddSqlServer(connectionString) // checks Order DB
    .AddServiceBusQueue("orders-topic") // checks Service Bus
    .AddUri("https://inventory-service/health") // checks Inventory service dependency
    .AddCheck<CustomDependencyCheck>("CustomCheck");

app.MapHealthChecks("/health/live"); // liveness (quick check, minimal logic)
app.MapHealthChecks("/health/ready"); // readiness (full checks)

// Kubernetes uses health checks:
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: order-service
    livenessProbe:
      httpGet:
        path: /health/live
        port: 8080
      initialDelaySeconds: 10
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 8080
      initialDelaySeconds: 10
      periodSeconds: 5

# Kubernetes behavior:
# - Liveness fails: kill pod, restart
# - Readiness fails: remove from load balancer (no traffic), but keep running
```

---

### 28. Metrics & Alerting
**Definition:** numeric measurements (request count, latency, error rate) and thresholds that trigger alerts.

**Key metrics:**
- Request rate (requests/sec)
- Error rate (errors/sec, % of requests)
- Latency (p50, p95, p99 response time)
- Availability (% of requests successful)

**Design decision (.NET/Azure Application Insights):**
```csharp
// Custom metrics
_telemetryClient.TrackEvent("OrderCreated",
    new Dictionary<string, string>
    {
        { "CustomerId", req.CustomerId.ToString() },
        { "ProductId", req.ProductId.ToString() }
    },
    new Dictionary<string, double>
    {
        { "TotalPrice", order.TotalPrice },
        { "ItemCount", order.Items.Count }
    });

// Alert query (KQL):
customMetrics
| where name == "OrderCreated"
| where timestamp > ago(5m)
| summarize Count = count(), ErrorCount = countif(severity == "error") by bin(timestamp, 1m)
| where (ErrorCount / Count) > 0.05 // alert if error rate > 5%
```

---

## PART 7: ANTI-PATTERNS TO AVOID

### 29. Distributed Monolith
**Definition:** multiple services that call each other synchronously in a chain (all change together, tight coupling).

**Symptom:**
```
OrderService → InventoryService → WarehouseService → ShippingService
(4-service call chain, all serialized)

If any service slow: entire chain slow
If any service fails: chain breaks
Deploy OrderService: must verify InventoryService still works (coupling)
```

**Why it's bad:** you get operational complexity of microservices but none of the benefits (independent deployment, scaling, resilience).

**Fix:** decouple via events.
```
OrderService publishes OrderPlaced
├─ InventoryService subscribes (async)
├─ WarehouseService subscribes (async)
└─ ShippingService subscribes (async)
(all parallel, no blocking)
```

---

### 30. Database as Shared Contract
**Definition:** two services directly query same database (no API boundary).

**Why it's bad:**
```
Order service schema:
ALTER TABLE Orders ADD COLUMN TrackingNumber VARCHAR(50);

Impact: Inventory service reading Orders table also impacted
(couple breaking change)
```

**Fix:** strict API boundary.
```
// Inventory service does NOT query Orders DB
var order = await _orderClient.GetAsync(orderId); // API call instead
```

---

### 31. Synchronous Call Chains
**Definition:** Service A waits for B, B waits for C, C waits for D.

**Why it's bad:**
```
Latency = A wait + B wait + C wait + D wait
Uptime = A uptime × B uptime × C uptime × D uptime

If each service 99.9% uptime (8 hours down/month):
4 services = 99.6% = 29 hours down/month (3.6x worse)
```

**Fix:** async via events + caching.
```
A publishes event, continues (doesn't wait for B, C, D)
B, C, D process independently
A caches result if needed immediately
```

---

### 32. Shared Library Between Services
**Definition:** both services depend on shared NuGet package (tight coupling).

**Why it's bad:**
```
Shared.dll v2.0 changes
Order service upgrades Shared.dll → must redeploy Order service
Inventory service still on Shared.dll v1.0 → compatible?
(version mismatch, subtle bugs)
```

**Fix:** interface-based contract.
```csharp
// Shared interface (stable, rarely changes)
public interface IOrderPlaced
{
    Guid OrderId { get; }
    Guid CustomerId { get; }
    decimal TotalPrice { get; }
}

// Order service implements for events it publishes
public class OrderPlaced : IOrderPlaced { }

// Inventory service implements for events it consumes
public class OrderPlaced : IOrderPlaced { }
(two implementations, loose coupling)
```

---

### 33. Ignoring Eventual Consistency
**Definition:** building UI/logic as if all services synchronized instantly (they're not).

**Why it's bad:**
```csharp
// User places order
var order = await _orderService.CreateAsync(...);

// Immediately query inventory (might not be decremented yet)
var stock = await _inventoryService.GetAsync(productId);
// stock.Available might not have changed (eventual consistency lag)
```

**Fix:** design around eventual consistency.
```csharp
// After CreateAsync, return optimistic data
var order = await _orderService.CreateAsync(...); // returns OrderDto with price
// Don't query inventory immediately
// Show "Order confirmed" UI, let it update when inventory decrements

// Or implement read-your-own-writes pattern
var stock = await _inventoryService.GetStockForUser(productId, userId);
// queries write DB for this user's recent activity if available
```

---

## SUMMARY TABLE

| Concept | .NET Implementation | Azure Service | When to Use |
|---------|-------------------|-----------------|----------|
| **Service Discovery** | IServiceCollection, DI Container | Service Bus endpoints, APIM | Multiple instances, need routing |
| **Async Messaging** | MassTransit, NServiceBus | Service Bus, Event Grid | Decoupling, high throughput |
| **Retry Logic** | Polly library | Automatic (some services) | Transient failures, resilience |
| **Circuit Breaker** | Polly library | Not automatic | Cascading failure prevention |
| **Distributed Tracing** | Application Insights SDK | Application Insights | Cross-service debugging |
| **Health Checks** | AspNetCore.HealthChecks | Not automatic (but used by AKS) | Orchestration, load balancing |
| **Structured Logging** | Serilog + Application Insights | Application Insights | Queryable logs, metrics |
| **Feature Flags** | Custom or LaunchDarkly | App Configuration | Gradual rollouts, A/B testing |
| **Event Sourcing** | Custom + Event Store | Service Bus, Event Grid | Audit trail, temporal queries |
| **CQRS** | Custom architecture | Service Bus (pub-sub) | Read/write divergence |
| **Blue-Green Deploy** | App Service slots | App Service, AKS | Zero-downtime deployments |
| **Canary Deploy** | Custom (traffic split) | API Management, AKS | Gradual rollouts, safety |
| **Outbox Pattern** | EF Core Interceptor | Service Bus (consumer-side) | Guaranteed event delivery |

---

**Document version:** 1.0  
**Target audience:** .NET architects, 13+ years experience  
**Focus:** Practical design decisions, not theoretical definitions