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
```
public class Employee

{

    public EmployeeId Id { get; }

    public HomeAddress HomeAddress { get; private set; }

    public WorkAddress WorkAddress { get; private set; }

    public MailingAddress MailingAddress { get; private set; }


    public void UpdateWorkAddress(string line1,

    string city)

    {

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
```
public class Employee

{

    public EmployeeId Id { get; }

    public AddressId WorkAddressId { get; private set; }

    public AddressId HomeAddressId { get; private set; }

    public AddressId MailingAddressId { get; private set; }


    public void UpdateWorkAddress(AddressId newAddressId)

    {

        if (newAddressId == null)

            throw new InvalidOperationException(

            "Address required");

        WorkAddressId = newAddressId;

    }

}


public class Address

{

    public AddressId Id { get; }

    public string Line1 { get; private set; }

    public string City { get; private set; }

    public string ZipCode { get; private set; }


    public void Update(string line1,

    string city, string zip)

    {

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
```
public class Order

{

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
```
public class Order

{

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

.Select(o => new

{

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

Example 1: Mutable Salary (The Race Condition Problem)

Scenario: HR updates an employee's salary. Simultaneously, Payroll calculates this month's paycheck. Both read Salary object at nearly the same time.

**❌ Wrong Design: Mutable Salary**
```
public class Salary

{

    public decimal Amount { get; set; }

    public string Currency { get; set; }

    public DateTime EffectiveDate { get; set; }

}


public class Employee

{

    public Salary CurrentSalary { get; set; }

}


// Thread 1: HR updates salary

var emp = repository.GetById(empId);

emp.CurrentSalary.Amount = 60000; // from 50k

await repository.Save(emp);


// Thread 2: Payroll calculates check (mid-update)

var emp2 = repository.GetById(empId);

var monthlyPay = emp2.CurrentSalary.Amount / 12; // Sees 60k

                                                 // Expected 50k/12 = 4166.67

                                                 // Actual: 60k/12 = 5000 (employee gets overpaid)
```
Failure Mode: Race Condition / Overpayment

1. HR changes Salary.Amount from 50k to 60k

2. Payroll reads mutable Salary object mid-update

3. Payroll sees 60k instead of 50k

4. Paycheck calculated with wrong salary

5. Result: Employee overpaid, payroll audit nightmare, legal issue

**✅ Right Design: Immutable Salary Value Object**


Why This Prevents Failure:

1. Salary is snapshot in time (immutable)

2. HR creates NEW Salary object, doesn't mutate old one

3. Payroll gets either old snapshot or new snapshot, never corrupted state

4. No race condition window

5. Paycheck always correct

Example 2: Money Without Value Object (The Arithmetic Problem)

Scenario: Calculate order totals in multiple places. Decimal arithmetic is loosely typed.

**❌ Wrong Design: Bare Decimals**
```
public class Order
{

    public decimal TotalPrice { get; set; }

    public decimal TaxAmount { get; set; }

    public decimal Subtotal { get; set; }


    public void AddLine(decimal unitPrice, int qty)
    {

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
```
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

var combined = order1.TotalPrice.Add(order2.TotalPrice); // InvalidOperationException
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
```
// Shared entity - everybody depends on this

public class Order
{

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
```
// Sales context

namespace Sales
{

    public class Order
    {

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

namespace Fulfillment
{

    public class PickList
    {

        public PickListId Id { get; }

        public OrderId OrderId { get; } // Just the ID

        public List<PickItem> Items { get; }

        public List<string> PickedBins { get; }

        public DateTime PickedDate { get; }

        public PickStatus Status { get; }

    }

}


// Billing context

namespace Billing
{

    public class Invoice
    {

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

public class OrderPlacedEvent
{

    public OrderId OrderId { get; }

    public List<OrderItemDto> Items { get; }

    public DateTime PlacedAt { get; }

}


// Fulfillment subscribes

public class OrderPlacedEventHandler
{

    public async Task Handle(OrderPlacedEvent evt)
    {

        var pickList = new PickList(evt.OrderId);

        foreach (var item in evt.Items)
        {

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
```
// Notifications context

public class NotificationService
{

    public async Task SendOrderConfirmation(int orderId)
    {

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

Failure Mode: Memory Exhaustion

1. Report calls FindAll() → loads entire Orders table (100k rows)

2. EF loads into memory

3. C# filters in memory (yesterday's filter)

4. Memory spike to 500MB

5. GC pause, report timeouts

**✅ Right Design: Repository Owns Query Logic**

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

Failure Mode: Shared State Corruption

1. DI container registers service as Singleton

2. Thread 1 calls FulfillOrder(order123) → _lastOrderId = '123'

3. Thread 2 calls FulfillOrder(order456) → _lastOrderId = '456'

4. Thread 1 calls GetLastOrder() → '456' (wrong order)

5. Result: Audits show wrong fulfillment data

**✅ Right Design: Stateless Service**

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

Failure Mode: Tests are Slow & Brittle

1. Each test hits database (1+ seconds per test)

2. Database state leaks between tests (cleanup issues)

3. CI/CD pipeline slow (100 tests × 2 seconds = 3 minutes)

4. Tests fail flakily when DB is slow

5. Developers skip tests during development (not fast enough)

**✅ Right Design: Test Domain Logic in Isolation**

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

Failure Mode: Breaking Changes

1. Workday adds mandatory field 'MiddleInitial'

2. Workday API changes, EmployeeId becomes EmployeeNumber

3. HR code breaks (EmployeeId is now null)

4. HR team needs to update code, redeploy

5. If field renamed again, another deploy

6. HR domain tightly coupled to Workday's schema decisions

7. Result: Every Workday change ripples into HR domain

**✅ Right Design: Anti-Corruption Layer Adapter**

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

Why This Prevents Failure:

1. Single process, single transaction boundary

2. Order + Invoice + Notification in one ACID tx

3. If any step fails, entire transaction rolls back

4. Consistent state guaranteed

5. No manual recovery needed

6. No sagas, no orchestration complexity

7. Result: Simple, reliable, easy to reason about


## Summary: Design Decisions Frame Everything

Every DDD pattern has a design choice. Every choice prevents a failure mode. When you explain your design, you're explaining which failures you prevent. When interviews ask "why did you pick this?", you answer with the failure mode, not the pattern name.
