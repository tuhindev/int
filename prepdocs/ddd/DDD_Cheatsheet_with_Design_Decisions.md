# DDD Cheat Sheet: Design Decisions & Failure Modes

Every pattern has a design choice. Every design choice prevents a failure mode. This cheatsheet shows both.

## How to Read This

For each concept: (1) Definition, (2) Wrong design + failure mode, (3) Right design + why it prevents failure, (4) Two production examples

## When to Actually Use DDD

Don't: CRUD app, report engine, data pipeline → use anemic models

Do: Complex business logic, rules scattered across codebase, team needs shared mental model

## The Aggregate: Your Real Bottleneck (80% of DDD)

Definition: Single consistency boundary (one transaction, one database hit). External code talks to root only. Child entities can change only through root's public methods.

Example 1: Employee + Addresses (The Lock Contention Problem)

Scenario: HR department updates employee addresses daily. Payroll reads employee records every hour to calculate paychecks. Both operations happen simultaneously.

**❌ Wrong Design: Address as Child Entity**
```csharp
public class Employee {
    public EmployeeId Id { get; }
    public HomeAddress HomeAddress { get; private set; }
    public WorkAddress WorkAddress { get; private set; }
    public MailingAddress MailingAddress { get; private set; }
    public void UpdateWorkAddress(string line1,
    string city) {
        WorkAddress = new WorkAddress(line1, city);
    }
}
```

Failure Mode: Lock Contention

1. HR updates work address → SaveChangesAsync locks Employee row (holds lock 200ms)

2. Payroll reads Employee for paycheck → waits for lock (blocked)

3. At scale (100 concurrent HR updates, 1000 Payroll reads) → database lock queue forms

4. Result: Payroll runs slow, timeouts at night, you get paged at 2am

**✅ Right Design: Address as Separate Aggregate**
```csharp
public class Employee {
    public EmployeeId Id { get; }
    public AddressId WorkAddressId { get; private set; }
    public AddressId HomeAddressId { get; private set; }
    public AddressId MailingAddressId { get; private set; }
    public void UpdateWorkAddress(AddressId newAddressId) {
        if (newAddressId == null)
        throw new InvalidOperationException(
        "Address required");
        WorkAddressId = newAddressId;
    }
}
public class Address {
    public AddressId Id { get; }
    public string Line1 { get; private set; }
    public string City { get; private set; }
    public string ZipCode { get; private set; }
    public void Update(string line1,
    string city, string zip) {
        Line1 = line1;
        City = city;
        ZipCode = zip;
    }
}
```

Why This Prevents Failure:

1. HR updates address → only Address row locks (100ms)

2. Payroll reads Employee → no lock (Employee untouched)

3. Both run in parallel → no contention

4. Result: Both systems fast, payroll runs on time

Example 2: Order + OrderLines (The Aggregate Size Problem)

Scenario: E-commerce system. Orders average 50 lines. Report needs to read 1000 orders per minute to generate daily summary. Each order load takes 500ms because OrderLines load with Order.

**❌ Wrong Design: OrderLine Always Loaded with Order**
```csharp
public class Order {
    public OrderId Id { get; }
    public CustomerId CustomerId { get; }
    public List<OrderLine> Lines { get; }
    // 50 lines per order × 1000 orders = 50,000 entities
    // EF tracks all 50k in ChangeTracker
    // Memory pressure, GC pauses
}
// Report query
var orders = await dbContext.Orders
.Include(o => o.Lines)
.Where(o => o.PlacedDate > yesterday)
.ToListAsync();
```

Failure Mode: Memory Exhaustion + GC Pressure

1. Report loads 1000 orders × 50 lines = 50,000 entities

2. EF ChangeTracker tracks all 50k (even though read-only)

3. Heap grows to 500MB for one query

4. GC kicks in, app freezes for 2 seconds

5. Result: Report times out, report server crashes at 11pm

**✅ Right Design: Keep Aggregate Small**
```csharp
public class Order {
    public OrderId Id { get; }
    public CustomerId CustomerId { get; }
    public List<OrderLine> Lines { get; }
    // Rule: OrderLine can only change through Order methods
    // Report DOESN'T load full aggregate
}
// Report query - AsNoTracking (no ChangeTracker)
var orderSummaries = await dbContext.Orders
.AsNoTracking()
.Where(o => o.PlacedDate > yesterday)
.Select(o => new {
    o.Id,
    o.CustomerId,
    LineCount = o.Lines.Count,
    Total = o.TotalPrice
})
.ToListAsync();
// No entity tracking, minimal memory
```

Why This Prevents Failure:

1. Report loads only what it needs (Id, CustomerId, aggregates)

2. No ChangeTracker overhead

3. Query memory: 50MB (not 500MB)

4. Report completes in 10 seconds

5. Production stable, no 2am pages

## Value Objects: Prevent Invalid States

Definition: Immutable, identity-less objects. Once created, never change. Invalid states impossible to represent.

Example 1: Mutable Salary (The Multi-Field Race Condition Problem)

Scenario: HR updates an employee's salary AND the effective date. Because the domain model exposes public setters, the update happens as two separate save operations. Payroll calculates this month's paycheck between those two saves.

**❌ Wrong Design: Mutable Salary with Separate Field Updates**

```csharp
public class Salary {
    public decimal Amount { get; set; }
    public string Currency { get; set; }
    public DateTime EffectiveDate { get; set; }
}

public class Employee {
    public Salary CurrentSalary { get; set; }
}

// Thread 1: HR updates salary (TWO SEPARATE SAVES = TWO SEPARATE SQL UPDATES)
var emp = repository.GetById(empId);
emp.CurrentSalary.Amount = 60000;
await repository.Save(emp);          // Update 1: commits Amount = 60000 alone

emp.CurrentSalary.EffectiveDate = nextMonth;
await repository.Save(emp);          // Update 2: commits EffectiveDate separately

// Thread 2: Payroll reads between Update 1 and Update 2 commits
var emp2 = repository.GetById(empId);
var currentSalary = emp2.CurrentSalary;
// currentSalary.Amount = 60000 ✓ (Update 1 already committed)
// currentSalary.EffectiveDate = today ✗ (Update 2 hasn't committed yet)

// Corrupted state: Amount is new, EffectiveDate is old
// Payroll thinks: "60k effective TODAY"
// Reality should be: "60k effective NEXT MONTH"

if (currentSalary.EffectiveDate <= DateTime.UtcNow) {
    var monthlyPay = currentSalary.Amount / 12; // 5000
    // WRONG: Uses 60k for this month when it should only apply next month
}
```

**Failure Mode: Corrupted Multi-Field State**

1. HR calls Save() after setting Amount to 60000 — this commits on its own (Update 1)
2. HR calls Save() again after setting EffectiveDate to next month — a second, separate commit (Update 2)
3. Payroll reads between those two commits
4. Payroll sees: Amount = 60000 (new), EffectiveDate = today (old)
5. Payroll's effective date check passes: `EffectiveDate <= today` = true
6. Payroll calculates this month's check using 60k (premature)
7. Result: Employee overpaid by $833 (60k - 50k) for this month

**Why This Matters:** Two related fields must be treated as an atomic unit — committed together in one transaction. Public setters on a mutable object make it easy for a caller to persist a partial change (one Save() per field), leaving a window where another thread reads mismatched data. Note: batching both mutations before a *single* `SaveChangesAsync()` call would generate one SQL UPDATE and avoid the read window — the real defect is the API shape allowing (and here, forcing) two separate saves. Immutability closes that gap structurally, not just by convention.

**✅ Right Design: Immutable Salary Value Object**

```csharp
public record Salary(
    decimal Amount,
    string Currency,
    DateTime EffectiveDate) {
    
    public Salary(decimal amount, string currency, DateTime effective)
        : this(amount, currency, effective) {
        if (amount < 0)
            throw new ArgumentException("Cannot be negative");
        if (string.IsNullOrWhiteSpace(currency))
            throw new ArgumentException("Currency required");
    }
    
    // Replace entire salary atomically
    public Salary WithNewSalary(decimal newAmount, DateTime newEffectiveDate) {
        return new Salary(newAmount, Currency, newEffectiveDate);
    }
}

public class Employee {
    public Salary CurrentSalary { get; private set; }
    
    public void UpdateSalaryEffective(decimal newAmount, DateTime effectiveDate) {
        CurrentSalary = CurrentSalary.WithNewSalary(newAmount, effectiveDate);
    }
}

// Thread 1: HR updates
var emp = repository.GetById(empId);
emp.UpdateSalaryEffective(60000, nextMonth);  // Creates ONE NEW Salary object
await repository.Save(emp);
// Both Amount AND EffectiveDate updated together

// Thread 2: Payroll (gets consistent snapshot)
var emp2 = repository.GetById(empId);
if (emp2.CurrentSalary.EffectiveDate <= DateTime.UtcNow) {
    var monthlyPay = emp2.CurrentSalary.Amount / 12;
}

// Possible outcomes:
// Outcome 1: emp2 loaded BEFORE update
//   → Sees Salary(50000, today) → effective date check passes
//   → Calculates: 50000/12 = 4166.67 ✓
//
// Outcome 2: emp2 loaded AFTER update
//   → Sees Salary(60000, nextMonth) → effective date check FAILS
//   → Doesn't use this salary (waits until nextMonth) ✓
//
// Outcome 3: IMPOSSIBLE
//   → Mixed state Salary(60000, today) can never happen
//   → Because WithNewSalary creates one new object with both fields
```

**Why This Prevents Failure:**

1. `WithNewSalary()` creates ONE NEW Salary object with both Amount and EffectiveDate set together
2. Payroll thread gets either: old snapshot `Salary(50000, today)` OR new snapshot `Salary(60000, nextMonth)`
3. Never a corrupted mix like `Salary(60000, today)`
4. Effective date check always matches the Amount being used
5. Result: Payroll always calculates correct amount for the right month

Example 2: Money Without Value Object (The Arithmetic Problem)

Scenario: Calculate order totals in multiple places. Decimal arithmetic is loosely typed.

**❌ Wrong Design: Bare Decimals**
```csharp
public class Order {
    public decimal TotalPrice { get; set; }
    public decimal TaxAmount { get; set; }
    public decimal Subtotal { get; set; }
    public void AddLine(decimal unitPrice, int qty) {
        var lineTotal = unitPrice * qty; // Decimal
        Subtotal += lineTotal;
        TaxAmount = Subtotal * 0.1m; // Wrong currency mix
        TotalPrice = Subtotal + TaxAmount;
    }
}
// Bug: Developer forgets currency check
var order1 = new Order(); // USD
order1.AddLine(10.50m, 2); // $21
var order2 = new Order(); // EUR
order2.AddLine(10.50m, 2); // €21
var combined = order1.TotalPrice + order2.TotalPrice;
// Result: 42 (mixes USD + EUR, currency lost)
```

Failure Mode: Currency Mixing / Accounting Error

1. Developer accidentally mixes USD and EUR decimals

2. Code compiles (both are decimal)

3. Accounting system receives $50 + €50 as 100 (no currency)

4. Reports show wrong consolidated totals

5. Result: Audit fails, financial statements wrong

**✅ Right Design: Money Value Object**
```csharp
public record Money(decimal Amount,
string Currency) {
    public Money(decimal amount, string currency)
    : this(amount, currency) {
        if (amount < 0)
        throw new ArgumentException();
        if (string.IsNullOrWhiteSpace(currency))
        throw new ArgumentException();
    }
    public Money Add(Money other) {
        if (other.Currency != Currency)
        throw new InvalidOperationException(
        "Cannot add different currencies");
        return new Money(Amount + other.Amount, Currency);
    }
}
public class Order {
    public Money TotalPrice { get; private set; }
    public Money Subtotal { get; private set; }
    public void AddLine(Money unitPrice, int qty) {
        var lineTotal = new Money(
        unitPrice.Amount * qty, unitPrice.Currency);
        Subtotal = Subtotal.Add(lineTotal);
    }
}
// Now type-safe
var order1 = new Order(); // Specify currency
order1.AddLine(new Money(10.50m, "USD"), 2);
var order2 = new Order();
order2.AddLine(new Money(10.50m, "EUR"), 2);
// This throws error (prevents bug)
var combined = order1.TotalPrice.Add(
order2.TotalPrice); // InvalidOperationException
```

Why This Prevents Failure:

1. Money carries Currency as part of the type

2. Add() validates currency match before arithmetic

3. Bug caught at runtime (not in audit)

4. Accounting system always receives Money with currency

5. Financial statements correct

## Bounded Contexts: Team Language, Not Shared Models

Definition: An explicit boundary where a ubiquitous language applies consistently. Different contexts own separate models, communicate via translation.

Example 1: Shared Order Entity (The Change Cascade Problem)

Scenario: Sales, Fulfillment, and Billing all use one Order class from a shared database. Sales adds a field for "customer notes". Fulfillment doesn't care about notes, Billing doesn't need them.

**❌ Wrong Design: One Order Class for All**
```csharp
// Shared entity - everybody depends on this
public class Order {
    public int Id { get; set; }
    public int CustomerId { get; set; }
    public string CustomerNotes { get; set; } // Sales adds
    public List<OrderItem> Items { get; set; } // Everyone
    public decimal TotalPrice { get; set; } // Billing
    public OrderStatus Status { get; set; } // Everyone
    public List<string> PickedBins { get; set; } // Fulfillment
    public DateTime PickedDate { get; set; } // Fulfillment
    public string InvoiceNumber { get; set; } // Billing
    public DateTime RevenueRecognizedDate { get; set; } // Billing
    // Grows to 40+ fields over time
}
// Table bloats to 8KB row size limit
// Change tracking nightmare
// No clear ownership of fields
```

Failure Mode: Breaking Changes & Coupling

1. Sales adds CustomerNotes field → database migration

2. Fulfillment test loads Order, expects PickedBins (now lazy-loaded) → test slow

3. Billing adds RevenueRecognizedDate → migration takes 10 minutes (table lock)

4. During lock, Sales, Fulfillment, Billing all blocked

5. One context's change breaks tests in other contexts

6. No clear who owns what → bugs blame game

7. Result: CI/CD pipeline fragile, deployments coordinated across teams, slow iteration

**✅ Right Design: Separate Models Per Context**
```csharp
// Sales context
namespace Sales {
    public class Order {
        public OrderId Id { get; }
        public CustomerId CustomerId { get; }
        public CustomerName CustomerName { get; }
        public string CustomerNotes { get; private set; }
        public List<OrderItem> Items { get; }
        public Money TotalPrice { get; }
        public OrderStatus Status { get; }
    }
}
// Fulfillment context
namespace Fulfillment {
    public class PickList {
        public PickListId Id { get; }
        public OrderId OrderId { get; } // Just the ID
        public List<PickItem> Items { get; }
        public List<string> PickedBins { get; }
        public DateTime PickedDate { get; }
        public PickStatus Status { get; }
    }
}
// Billing context
namespace Billing {
    public class Invoice {
        public InvoiceId Id { get; }
        public OrderId OrderId { get; } // Just the ID
        public List<InvoiceLine> Lines { get; }
        public Money SubTotal { get; }
        public Money Tax { get; }
        public DateTime RevenueRecognizedDate { get; }
        public PaymentStatus Status { get; }
    }
}
// Communication
public class OrderPlacedEvent {
    public OrderId OrderId { get; }
    public List<OrderItemDto> Items { get; }
    public DateTime PlacedAt { get; }
}
// Fulfillment subscribes
public class OrderPlacedEventHandler {
    public async Task Handle(OrderPlacedEvent evt) {
        var pickList = new PickList(evt.OrderId);
        foreach (var item in evt.Items) {
            pickList.AddItem(item.Sku, item.Qty);
        }
        await _pickListRepo.Save(pickList);
    }
}
```

Why This Prevents Failure:

1. Sales changes Notes → only Sales Order table updated (no lock on Fulfillment or Billing tables)

2. Fulfillment deployment independent of Sales (separate schema)

3. Billing adds RevenueRecognizedDate → zero impact on Sales or Fulfillment

4. Teams deploy independently, parallel development

5. Each context owns its fields (clear responsibility)

6. Result: CI/CD fast, teams move independently, no coordination needed

Example 2: Shared Database Table (The Data Confusion Problem)

Scenario: Notifications team builds messaging service. They query shared Order table to send confirmation emails. Marketing wants order data for campaigns. Both use the same table but need different fields.

**❌ Wrong Design: Notifications Queries Shared Order Table**
```csharp
// Notifications context
public class NotificationService {
    public async Task SendOrderConfirmation(int orderId) {
        var order = dbContext.Orders
        .FirstOrDefault(o => o.Id == orderId);
        var email = $"Hi {order.CustomerName}, " +
        $"your order {order.Id} is confirmed.";
        await emailService.Send(
        order.CustomerEmail, email);
    }
}
// Problem: What if Sales populates order.Id before
// customer email is written?
// Null reference exception
// Notifications team can't control Order schema
```

Failure Mode: Data Availability Coupling

1. Notifications queries Order table

2. Sales writes order.Id first, then customer email (2 updates)

3. Notifications reads between updates → null email address

4. Email send fails → customer doesn't get confirmation

5. Notifications team blames Sales for incomplete data

6. Sales team blames Notifications for not waiting

7. Result: Blame game, tight coupling, hard to debug

**✅ Right Design: Anti-Corruption Layer + Events**
```csharp
// Sales context publishes event
public class OrderService {
    public async Task PlaceOrder(Order order) {
        await _orderRepo.Save(order);
        await _eventBus.Publish(new OrderPlacedEvent {
            OrderId = order.Id,
            CustomerEmail = order.CustomerEmail,
            CustomerName = order.CustomerName,
            Items = order.Items.ToDto()
        });
    }
}
// Notifications context - separate model
namespace Notifications {
    public class OrderConfirmation {
        public OrderId OrderId { get; }
        public string CustomerEmail { get; }
        public string CustomerName { get; }
    }
    // Adapter: translate event to model
    public class OrderPlacedEventHandler {
        public async Task Handle(OrderPlacedEvent evt) {
            var confirmation = new OrderConfirmation {
                OrderId = evt.OrderId,
                CustomerEmail = evt.CustomerEmail,
                CustomerName = evt.CustomerName
            };
            await _confirmationService
            .SendConfirmation(confirmation);
        }
    }
}
```

Why This Prevents Failure:

1. Sales publishes OrderPlacedEvent with all required data

2. Notifications receives complete event (email is there)

3. No partial reads mid-update

4. Notifications owns OrderConfirmation model (not coupled to Sales Order schema)

5. Sales can change Order schema → Notifications unaffected

6. Result: Loose coupling, clear contracts, teams independent

## Repositories: Hide Query Logic

Definition: Abstraction over persistence. Query logic lives in repo, not spread across application.

Example 1: Query Logic in Consumer (The N+1 Problem)

Scenario: Report needs recent orders with customer details. Consumer calls FindAll() and filters in memory.

**❌ Wrong Design: Repository.FindAll() Leaks Filtering**
```csharp
// Repository
public interface IOrderRepository {
    Task<List<Order>> FindAll();
}
// Consumer (Report service)
var orders = await orderRepo.FindAll();
var recent = orders
.Where(o => o.PlacedDate > yesterday)
.ToList();
// SQL Generated:
// SELECT * FROM Orders
// Then: Filter 100,000 rows in memory
// 500MB memory, 5 second load
```

Failure Mode: Memory Exhaustion

1. Report calls FindAll() → loads entire Orders table (100k rows)

2. EF loads into memory

3. C# filters in memory (yesterday's filter)

4. Memory spike to 500MB

5. GC pause, report timeouts

**✅ Right Design: Repository Owns Query Logic**
```csharp
// Repository
public interface IOrderRepository {
    Task<List<Order>> GetRecentOrders(
    int daysSince);
}
public class OrderRepository : IOrderRepository {
    public async Task<List<Order>> GetRecentOrders(
    int daysSince) {
        var cutoffDate = DateTime.UtcNow
        .AddDays(-daysSince);
        return await dbContext.Orders
        .Where(o => o.PlacedDate > cutoffDate)
        .ToListAsync();
    }
}
// Consumer
var recent = await orderRepo.GetRecentOrders(1);
// SQL: SELECT * FROM Orders WHERE PlacedDate > @cutoff
// Database filters, returns only 50 rows
// Memory: 5MB, load time: 200ms
```

Why This Prevents Failure:

1. Database filters at SQL layer (WHERE clause)

2. Only recent orders returned (50 rows, not 100k)

3. Memory stays small (5MB)

4. Report completes in 200ms

5. No GC pauses

## Domain Services: Logic Spanning Aggregates

Definition: Stateless service that orchestrates multiple aggregates. No persistence, no external calls inside the service. External deps injected, called explicitly.

Example 1: Stateful Service (The Hidden State Problem)

Scenario: Service needs to fulfill orders (coordinate Order + Inventory).

**❌ Wrong Design: Stateful Service**
```csharp
public class OrderFulfillmentService {
    private IInventoryClient _inventory;
    private string _lastOrderId; // State!
    public OrderFulfillmentService(
    IInventoryClient inventory) {
        _inventory = inventory;
    }
    public async Task FulfillOrder(OrderId id) {
        _lastOrderId = id.Value; // Storing state
        var order = await _orders.GetById(id);
        var reserved = await _inventory
        .ReserveStock(order.LineItems);
        order.MarkAsFulfilled();
        await _orders.Save(order);
    }
    public OrderId GetLastOrder() => _lastOrderId;
}
```

Failure Mode: Shared State Corruption

1. DI container registers service as Singleton

2. Thread 1 calls FulfillOrder(order123) → _lastOrderId = '123'

3. Thread 2 calls FulfillOrder(order456) → _lastOrderId = '456'

4. Thread 1 calls GetLastOrder() → '456' (wrong order)

5. Result: Audits show wrong fulfillment data

**✅ Right Design: Stateless Service**
```csharp
public class OrderFulfillmentService {
    private readonly IOrderRepository _orders;
    private readonly IInventoryClient _inventory;
    public OrderFulfillmentService(
    IOrderRepository orders,
    IInventoryClient inventory) {
        _orders = orders;
        _inventory = inventory;
    }
    public async Task FulfillOrder(OrderId id) {
        var order = await _orders.GetById(id);
        var reserved = await _inventory
        .ReserveStock(order.LineItems);
        if (!reserved.Success)
        throw new InsufficientStockException();
        order.MarkAsFulfilled();
        await _orders.Save(order);
        // No state retained
    }
}
```

Why This Prevents Failure:

1. Service has no fields (stateless)

2. Can be Singleton safely (no shared state)

3. Each call independent (no crosstalk)

4. Thread-safe by design

5. Result: Correct audits, reliable fulfillment

## TDD in DDD: Test Domain Logic, Not Infrastructure

Definition: Red-Green-Refactor works perfectly in DDD because domain logic is pure (no DB, no HTTP). Test aggregates in isolation.

Example 1: Testing Infrastructure Instead of Domain

Scenario: Order aggregate with duplicate line check.

**❌ Wrong Design: Test Couples to Database**
```csharp
[Fact]
public async Task AddLine_PersistsToDatabase() {
    // Arrange
    var order = new Order(new OrderId(Guid.NewGuid()));
    await _repo.Save(order); // Write to DB
    // Act
    order.AddLine(productId, price, qty);
    await _repo.Save(order); // Write to DB
    // Assert
    var loaded = await _repo.GetById(order.Id);
    Assert.NotNull(loaded.Lines[0]);
    // Tests EF Core, not Order logic
}
```

Failure Mode: Tests are Slow & Brittle

1. Each test hits database (1+ seconds per test)

2. Database state leaks between tests (cleanup issues)

3. CI/CD pipeline slow (100 tests × 2 seconds = 3 minutes)

4. Tests fail flakily when DB is slow

5. Developers skip tests during development (not fast enough)

**✅ Right Design: Test Domain Logic in Isolation**
```csharp
[Fact]
public void AddLine_PreventsDuplicates() {
    // Arrange
    var order = new Order(new OrderId(Guid.NewGuid()));
    var productId = new ProductId(Guid.NewGuid());
    var price = new Money(10m, "USD");
    // Act
    order.AddLine(productId, price, 1);
    // Assert - should throw on duplicate
    var ex = Assert.Throws<InvalidOperationException>(
    () => order.AddLine(productId, price, 1));
    Assert.Equal("Duplicate product", ex.Message);
}
[Fact]
public void AddLine_RecalculatesTotal() {
    var order = new Order(new OrderId(Guid.NewGuid()));
    order.AddLine(productId1, new Money(10m, "USD"), 2);
    order.AddLine(productId2, new Money(5m, "USD"), 1);
    Assert.Equal(new Money(25m, "USD"),
    order.TotalPrice);
}
```

Why This Prevents Failure:

1. Tests run in-memory, no database (10ms per test)

2. No shared state (each test independent)

3. 100 tests run in 1 second

4. CI/CD fast (developers run before commit)

5. Tests are reliable (no flakiness)

6. Developers write more tests (speed encourages coverage)

## Anti-Corruption Layer: Isolate Your Domain from External Schemas

Definition: Adapter that translates between external schema and your domain model. Sits at context boundary. Your domain never sees external structure.

Example 1: Direct External Schema Usage (The Schema Coupling Problem)

Scenario: HR onboards employees. Data comes from legacy Workday API. API has 50 fields, HR domain needs 5.

**❌ Wrong Design: Use Workday DTO Directly**
```csharp
// Workday API
public class WorkdayEmployeeDto {
    public string EmployeeId { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string SocialSecurityNumber { get; set; }
    public DateTime HireDate { get; set; }
    public string Department { get; set; }
    public decimal Salary { get; set; }
    // ... 45 more fields
}
// HR domain uses it directly
public class HRService {
    public async Task OnboardEmployee(
    string workdayId) {
        var dto = await _workday.GetEmployee(workdayId);
        var emp = new Employee {
            Name = dto.FirstName + dto.LastName,
            Id = dto.EmployeeId,
            Status = "Active"
        };
        await _empRepo.Save(emp);
    }
}
```

Failure Mode: Breaking Changes

1. Workday adds mandatory field 'MiddleInitial'

2. Workday API changes, EmployeeId becomes EmployeeNumber

3. HR code breaks (EmployeeId is now null)

4. HR team needs to update code, redeploy

5. If field renamed again, another deploy

6. HR domain tightly coupled to Workday's schema decisions

7. Result: Every Workday change ripples into HR domain

**✅ Right Design: Anti-Corruption Layer Adapter**
```csharp
// HR domain model (our language)
public record EmployeeId(string Value);
public record Employee(
EmployeeId Id,
string FirstName,
string LastName,
EmploymentStatus Status);
// Adapter (sits at boundary)
public class WorkdayAdapter {
    public Employee TranslateEmployee(
    WorkdayEmployeeDto dto) {
        if (string.IsNullOrWhiteSpace(dto.EmployeeId))
        throw new InvalidOperationException(
        "No employee ID from Workday");
        return new Employee(
        new EmployeeId(dto.EmployeeId),
        dto.FirstName,
        dto.LastName,
        EmploymentStatus.Active);
        // Ignores SSN, salary, etc. (HR doesn't need)
    }
}
// HR service never touches DTO
public class HRService {
    private readonly WorkdayAdapter _adapter;
    public async Task OnboardEmployee(string id) {
        var workdayEmp = await _workday
        .GetEmployee(id);
        var employee = _adapter
        .TranslateEmployee(workdayEmp);
        await _empRepo.Save(employee);
    }
}
```

Why This Prevents Failure:

1. Workday adds/renames fields → adapter changes only

2. HR domain untouched (no recompile, no retest)

3. Adapter handles mapping (OneWay coupling)

4. HR team controls what fields they use (Security: SSN stays out)

5. Multiple adapters can exist (different Workday versions)

6. Result: Workday changes don't break HR

## Microservices & DDD: When to Split

Reasons to split: (1) Independent scaling, (2) Separate teams, (3) Different tech stacks, (4) Independent business decisions. NOT: deployment frequency, hypothetical future growth, hype.

Example 1: Premature Microservices (The Operational Complexity Problem)

Scenario: Three business domains (Orders, Invoicing, Notifications). Single team. Same deployment cycle (every sprint). Tempted to split because "it's modern".

**❌ Wrong Design: Microservices Too Early**
```csharp
// Three services
OrderService (port 8001)
InvoicingService (port 8002)
NotificationService (port 8003)
// Problem: Workflow requires all three
OrderService -> call InvoicingService (HTTP)
-> call NotificationService (HTTP)
// Failure: What if Invoicing is down?
public async Task PlaceOrder(Order order) {
    await _orderRepo.Save(order);
    try {
        await _invoicingService.CreateInvoice(
        order.Id); // Timeout (Invoicing down)
    } catch {
        // Order saved, but no invoice created
        // Inconsistent state, manual recovery needed
    }
}
```

Failure Mode: Distributed Transactions

1. OrderService publishes OrderPlacedEvent

2. InvoicingService consumes → creates invoice

3. InvoicingService fails mid-processing

4. Order is saved, but no invoice

5. Manual intervention needed to fix

6. Team now has to maintain sagas, orchestration, DLQs

7. Operational burden increases 10x

8. Result: On-call pager for 3-service saga failures

**✅ Right Design: Monolith with Bounded Contexts**
```csharp
// One .NET service, three contexts
OrderService/
├─ Domain/ (Order aggregate)
└─ Handlers/
InvoicingService/
├─ Domain/ (Invoice aggregate)
└─ Handlers/
NotificationService/
├─ Domain/ (Notification aggregate)
└─ Handlers/
// Workflow: Single transaction
public async Task PlaceOrder(Order order) {
    await _orderRepo.Save(order);
    var invoice = new Invoice(order.Id);
    await _invoiceRepo.Save(invoice);
    await _notificationService
    .QueueConfirmation(order.Id);
    // All or nothing - ACID
}
```

Why This Prevents Failure:

1. Single process, single transaction boundary

2. Order + Invoice + Notification in one ACID tx

3. If any step fails, entire transaction rolls back

4. Consistent state guaranteed

5. No manual recovery needed

6. No sagas, no orchestration complexity

7. Result: Simple, reliable, easy to reason about


## Full Layered Examples: Domain → Application → Infrastructure → API

Everything above shows isolated wrong/right snippets. These two examples show a complete vertical slice — every layer, in one consistent DDD architecture, for a scenario not covered elsewhere in this doc.

### Example 1: Library Loan System

Scenario: A patron checks out a book. The system must enforce a 5-book borrowing limit, set a 14-day due date, and calculate late fees on return — all without leaking persistence or transport concerns into the domain model.

```
┌────────────────────────────────────────────┐
│              API Layer                       │
│  LoansController                              │
│    POST /loans/checkout                       │
│    POST /loans/{id}/return                     │
└───────────────────┬────────────────────────┘
                    │ commands
┌───────────────────▼────────────────────────┐
│           Application Layer                  │
│  CheckOutBookHandler                          │
│  ReturnBookHandler                            │
│  (orchestrates domain + repository, no rules)  │
└───────────────────┬────────────────────────┘
                    │ uses
┌───────────────────▼────────────────────────┐
│              Domain Layer                     │
│  Loan (Aggregate Root)                        │
│  LoanPeriod, LateFee (Value Objects)          │
│  PatronId, BookId, LoanId (Identity VOs)      │
│  ILoanRepository (interface only)             │
│  BookCheckedOutEvent (Domain Event)           │
└───────────────────▲────────────────────────┘
                    │ implements
┌───────────────────┴────────────────────────┐
│           Infrastructure Layer                │
│  EfLoanRepository : ILoanRepository            │
│  LibraryDbContext (EF Core)                    │
└────────────────────────────────────────────┘
```

**Domain Layer** — pure C#, no EF/HTTP references, all invariants enforced here.

```csharp
// Identity value objects
public record LoanId(Guid Value);
public record BookId(Guid Value);
public record PatronId(Guid Value);

// LoanPeriod: immutable, computes due date and late fee itself
public record LoanPeriod {
    public DateTime CheckedOutAt { get; }
    public DateTime DueDate { get; }
    private const int LoanDays = 14;
    private const decimal DailyLateFee = 0.25m;

    public LoanPeriod(DateTime checkedOutAt) {
        CheckedOutAt = checkedOutAt;
        DueDate = checkedOutAt.AddDays(LoanDays);
    }

    public decimal CalculateLateFee(DateTime returnedAt) {
        if (returnedAt <= DueDate) return 0m;
        var daysLate = (returnedAt - DueDate).Days;
        return daysLate * DailyLateFee;
    }
}

// Loan: the aggregate root — the only entry point for changing loan state
public class Loan {
    public LoanId Id { get; }
    public BookId BookId { get; }
    public PatronId PatronId { get; }
    public LoanPeriod Period { get; private set; }
    public DateTime? ReturnedAt { get; private set; }
    public bool IsReturned => ReturnedAt.HasValue;

    private readonly List<object> _domainEvents = new();
    public IReadOnlyList<object> DomainEvents => _domainEvents.AsReadOnly();

    private Loan(LoanId id, BookId bookId, PatronId patronId, LoanPeriod period) {
        Id = id;
        BookId = bookId;
        PatronId = patronId;
        Period = period;
    }

    public static Loan CheckOut(BookId bookId, PatronId patronId, DateTime now) {
        var loan = new Loan(new LoanId(Guid.NewGuid()), bookId, patronId, new LoanPeriod(now));
        loan._domainEvents.Add(new BookCheckedOutEvent(loan.Id, bookId, patronId, loan.Period.DueDate));
        return loan;
    }

    public decimal Return(DateTime returnedAt) {
        if (IsReturned)
            throw new InvalidOperationException("Loan already returned");
        ReturnedAt = returnedAt;
        return Period.CalculateLateFee(returnedAt);
    }
}

public record BookCheckedOutEvent(LoanId LoanId, BookId BookId, PatronId PatronId, DateTime DueDate);

// Repository contract lives in the domain — only an interface, no EF here
public interface ILoanRepository {
    Task<Loan> GetById(LoanId id);
    Task<int> CountActiveLoansForPatron(PatronId patronId);
    Task Add(Loan loan);
    Task Save(Loan loan);
}
```

**Application Layer** — orchestrates the domain, contains zero business rules of its own.

```csharp
public record CheckOutBookCommand(Guid BookId, Guid PatronId);

public class CheckOutBookHandler {
    private const int MaxActiveLoans = 5;
    private readonly ILoanRepository _loans;
    private readonly IBookAvailabilityService _availability; // checks catalog, separate concern

    public CheckOutBookHandler(ILoanRepository loans, IBookAvailabilityService availability) {
        _loans = loans;
        _availability = availability;
    }

    public async Task<LoanId> Handle(CheckOutBookCommand command) {
        var patronId = new PatronId(command.PatronId);
        var bookId = new BookId(command.BookId);

        var activeLoans = await _loans.CountActiveLoansForPatron(patronId);
        if (activeLoans >= MaxActiveLoans)
            throw new InvalidOperationException("Patron has reached the borrowing limit");

        if (!await _availability.IsAvailable(bookId))
            throw new InvalidOperationException("Book is not available");

        var loan = Loan.CheckOut(bookId, patronId, DateTime.UtcNow);
        await _loans.Add(loan);
        // Domain events (BookCheckedOutEvent) get dispatched here, after persistence succeeds
        return loan.Id;
    }
}

public record ReturnBookCommand(Guid LoanId);

public class ReturnBookHandler {
    private readonly ILoanRepository _loans;

    public ReturnBookHandler(ILoanRepository loans) {
        _loans = loans;
    }

    public async Task<decimal> Handle(ReturnBookCommand command) {
        var loan = await _loans.GetById(new LoanId(command.LoanId));
        var lateFee = loan.Return(DateTime.UtcNow);
        await _loans.Save(loan);
        return lateFee;
    }
}
```

**Infrastructure Layer** — the only place that knows about EF Core.

```csharp
public class LibraryDbContext : DbContext {
    public DbSet<Loan> Loans => Set<Loan>();

    protected override void OnModelCreating(ModelBuilder modelBuilder) {
        modelBuilder.Entity<Loan>(entity => {
            entity.HasKey(l => l.Id);
            entity.Property(l => l.Id).HasConversion(id => id.Value, value => new LoanId(value));
            entity.Property(l => l.BookId).HasConversion(id => id.Value, value => new BookId(value));
            entity.Property(l => l.PatronId).HasConversion(id => id.Value, value => new PatronId(value));
            entity.OwnsOne(l => l.Period);
            entity.Ignore(l => l.DomainEvents);
        });
    }
}

public class EfLoanRepository : ILoanRepository {
    private readonly LibraryDbContext _db;

    public EfLoanRepository(LibraryDbContext db) {
        _db = db;
    }

    public async Task<Loan> GetById(LoanId id) {
        return await _db.Loans.FirstAsync(l => l.Id == id);
    }

    public async Task<int> CountActiveLoansForPatron(PatronId patronId) {
        return await _db.Loans.CountAsync(l => l.PatronId == patronId && l.ReturnedAt == null);
    }

    public async Task Add(Loan loan) {
        await _db.Loans.AddAsync(loan);
        await _db.SaveChangesAsync();
    }

    public async Task Save(Loan loan) {
        await _db.SaveChangesAsync();
    }
}
```

**API Layer** — thin, translates HTTP to commands and back.

```csharp
[ApiController]
[Route("loans")]
public class LoansController : ControllerBase {
    private readonly CheckOutBookHandler _checkOut;
    private readonly ReturnBookHandler _return;

    public LoansController(CheckOutBookHandler checkOut, ReturnBookHandler @return) {
        _checkOut = checkOut;
        _return = @return;
    }

    [HttpPost("checkout")]
    public async Task<IActionResult> CheckOut(CheckOutBookCommand command) {
        var loanId = await _checkOut.Handle(command);
        return Ok(new { loanId = loanId.Value });
    }

    [HttpPost("{id}/return")]
    public async Task<IActionResult> Return(Guid id) {
        var lateFee = await _return.Handle(new ReturnBookCommand(id));
        return Ok(new { lateFee });
    }
}
```

Why this layering matters: the `Loan` aggregate has zero references to EF Core, ASP.NET, or JSON — it can be unit tested with no infrastructure at all. `ILoanRepository` is defined in the domain and implemented in infrastructure (dependency inversion), so the domain never depends on persistence details. The application layer contains orchestration only — if `CheckOutBookHandler` starts making business decisions (e.g. computing due dates itself), that logic has leaked out of the aggregate and belongs back in `Loan`/`LoanPeriod`.

### Example 2: Bank Account Transfer

Scenario: A customer transfers money between two of their own accounts. Both accounts must update atomically — a transfer that debits one account but fails to credit the other is a lost-money bug, not an eventual-consistency inconvenience. This is the case where two aggregates are deliberately kept inside one transaction boundary, because the business requires it.

```
┌────────────────────────────────────────────┐
│              API Layer                       │
│  AccountsController                           │
│    POST /accounts/transfer                     │
└───────────────────┬────────────────────────┘
                    │ command
┌───────────────────▼────────────────────────┐
│           Application Layer                  │
│  TransferFundsHandler                         │
│  (opens one transaction, calls domain service) │
└───────────────────┬────────────────────────┘
                    │ uses
┌───────────────────▼────────────────────────┐
│              Domain Layer                     │
│  Account (Aggregate Root)                      │
│  Money (Value Object)                          │
│  TransferService (Domain Service)              │
│  IAccountRepository (interface only)            │
│  InsufficientFundsException                     │
└───────────────────▲────────────────────────┘
                    │ implements
┌───────────────────┴────────────────────────┐
│           Infrastructure Layer                │
│  EfAccountRepository : IAccountRepository       │
│  BankDbContext (EF Core, single SaveChanges)    │
└────────────────────────────────────────────┘
```

**Domain Layer**

```csharp
public record AccountId(Guid Value);

public record Money(decimal Amount, string Currency) {
    public Money {
        if (Amount < 0) throw new ArgumentException("Money cannot be negative");
        if (string.IsNullOrWhiteSpace(Currency)) throw new ArgumentException("Currency required");
    }

    public static Money Zero(string currency) => new(0m, currency);

    public Money Add(Money other) {
        AssertSameCurrency(other);
        return new Money(Amount + other.Amount, Currency);
    }

    public Money Subtract(Money other) {
        AssertSameCurrency(other);
        return new Money(Amount - other.Amount, Currency);
    }

    public bool IsLessThan(Money other) {
        AssertSameCurrency(other);
        return Amount < other.Amount;
    }

    private void AssertSameCurrency(Money other) {
        if (other.Currency != Currency)
            throw new InvalidOperationException("Cannot operate on different currencies");
    }
}

public class InsufficientFundsException : Exception {
    public InsufficientFundsException() : base("Insufficient funds") { }
}

public class Account {
    public AccountId Id { get; }
    public Money Balance { get; private set; }

    public Account(AccountId id, Money openingBalance) {
        Id = id;
        Balance = openingBalance;
    }

    public void Withdraw(Money amount) {
        if (Balance.IsLessThan(amount))
            throw new InsufficientFundsException();
        Balance = Balance.Subtract(amount);
    }

    public void Deposit(Money amount) {
        Balance = Balance.Add(amount);
    }
}

// Domain service: coordinates two aggregates that must change atomically together
public class TransferService {
    public void Transfer(Account from, Account to, Money amount) {
        from.Withdraw(amount);
        to.Deposit(amount);
        // No persistence, no I/O here — pure domain logic only.
        // The application layer decides how/when this gets committed.
    }
}

public interface IAccountRepository {
    Task<Account> GetById(AccountId id);
    Task SaveAll(params Account[] accounts);
}
```

**Application Layer**

```csharp
public record TransferFundsCommand(Guid FromAccountId, Guid ToAccountId, decimal Amount, string Currency);

public class TransferFundsHandler {
    private readonly IAccountRepository _accounts;
    private readonly TransferService _transferService;

    public TransferFundsHandler(IAccountRepository accounts, TransferService transferService) {
        _accounts = accounts;
        _transferService = transferService;
    }

    public async Task Handle(TransferFundsCommand command) {
        var from = await _accounts.GetById(new AccountId(command.FromAccountId));
        var to = await _accounts.GetById(new AccountId(command.ToAccountId));
        var amount = new Money(command.Amount, command.Currency);

        _transferService.Transfer(from, to, amount);

        // Both aggregates saved in one transaction — this is the ACID boundary
        await _accounts.SaveAll(from, to);
    }
}
```

**Infrastructure Layer**

```csharp
public class BankDbContext : DbContext {
    public DbSet<Account> Accounts => Set<Account>();

    protected override void OnModelCreating(ModelBuilder modelBuilder) {
        modelBuilder.Entity<Account>(entity => {
            entity.HasKey(a => a.Id);
            entity.Property(a => a.Id).HasConversion(id => id.Value, value => new AccountId(value));
            entity.OwnsOne(a => a.Balance);
        });
    }
}

public class EfAccountRepository : IAccountRepository {
    private readonly BankDbContext _db;

    public EfAccountRepository(BankDbContext db) {
        _db = db;
    }

    public async Task<Account> GetById(AccountId id) {
        return await _db.Accounts.FirstAsync(a => a.Id == id);
    }

    public async Task SaveAll(params Account[] accounts) {
        // EF's change tracker already has both entities tracked from GetById;
        // a single SaveChangesAsync commits both updates in one transaction.
        await _db.SaveChangesAsync();
    }
}
```

**API Layer**

```csharp
[ApiController]
[Route("accounts")]
public class AccountsController : ControllerBase {
    private readonly TransferFundsHandler _transfer;

    public AccountsController(TransferFundsHandler transfer) {
        _transfer = transfer;
    }

    [HttpPost("transfer")]
    public async Task<IActionResult> Transfer(TransferFundsCommand command) {
        await _transfer.Handle(command);
        return Ok();
    }
}
```

Why this layering matters: `TransferService` sits in the domain layer, not the application layer, because *which invariants must hold together* (can't withdraw more than the balance, both sides must move together) is business logic, not orchestration. The application layer's only job is fetching the two aggregates and calling `SaveAll` once — it doesn't know or care that this results in a single SQL transaction; that's an infrastructure detail. Contrast this with the Bounded Contexts section earlier in this doc: there, Order/Invoice/Notification were split into separate aggregates deliberately updated via events, because eventual consistency was acceptable. Here it isn't — money can't temporarily disappear — so both `Account` aggregates are saved together in one repository call instead.


## Summary: Design Decisions Frame Everything

Every DDD pattern has a design choice. Every choice prevents a failure mode. When you explain your design, you're explaining which failures you prevent. When interviews ask "why did you pick this?", you answer with the failure mode, not the pattern name.