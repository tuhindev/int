#  Microservices Interview — Q&A List

## DIRECT TECHNICAL QUESTIONS

### 1. Service Discovery & Load Balancing
**Q:** In a microservices architecture without a service mesh, how do you implement service discovery? What are the trade-offs between client-side and server-side discovery?

**A:** 
- **Client-side:** Client holds service registry (Consul, Eureka), queries directly. Low latency, client logic complex, client updated on registry changes.
- **Server-side:** Load balancer queries registry, client connects to LB. Client simple, extra network hop, LB becomes bottleneck.
- Trade-off: client-side scales better but couples clients to discovery logic.

---

### 2. Saga Pattern Implementation
**Q:** How would you implement the Saga pattern for a distributed transaction spanning 3 microservices? What's the difference between choreography and orchestration?

**A:**
- **Choreography:** each service subscribes to events, triggers next step independently. Decoupled, hard to debug, circular dependencies possible.
- **Orchestration:** central orchestrator (saga state machine) calls each service sequentially. Easier debugging, central dependency, orchestrator becomes bottleneck.
- Implementation in .NET: MassTransit for choreography, Temporal/Durable Functions for orchestration.

---

### 3. API Gateway Responsibilities
**Q:** What should and should NOT live in an API gateway in a microservices architecture?

**A:**
- **SHOULD:** routing, rate limiting, request/response transformation, authentication (token validation only).
- **SHOULD NOT:** business logic, data aggregation across services, complex orchestration, data persistence.
- Over-loaded gateway becomes a monolith bottleneck. Aggregation should live in BFF (Backend for Frontend) layer, not gateway.

---

### 4. Inter-Service Communication Patterns
**Q:** When would you use REST vs. gRPC vs. async messaging between microservices? Give a concrete example for each.

**A:**
- **REST:** simple query lookups (inventory stock check). Sync, stateless, easy debugging.
- **gRPC:** high-throughput streaming (real-time trading, video chunks). Binary, multiplexed, low latency.
- **Async messaging:** order processing, notifications, event-driven workflows. Decoupled, eventually consistent, resilient to failures.

---

### 5. Database per Service Isolation
**Q:** How do you query data from another service's database in a microservices architecture without violating isolation?

**A:** 
- **Wrong:** query another service's DB directly. Breaks isolation, creates implicit coupling.
- **Right:** call the service's API, cache aggressively if reads frequent.
- **Better:** aggregate data in a read model / CQRS projection that materializes the join.
- **Trade-off:** duplication vs. consistency vs. coupling.

---

### 6. Circuit Breaker Pattern
**Q:** Explain circuit breaker states. What happens if a circuit opens but the downstream service recovers?

**A:**
- **Closed:** requests pass through.
- **Open:** requests fail immediately without calling downstream (fail-fast).
- **Half-open:** periodic test request sent, success closes circuit, failure opens again.
- Recovery: must reach half-open state before retrying. If service recovers during open state, circuit remains open until timeout triggers half-open.

---

### 7. Resilience & Retry Logic
**Q:** Is it safe to retry all HTTP methods? What's idempotency and why does it matter for retries?

**A:**
- **GET, PUT, DELETE:** idempotent, safe to retry.
- **POST:** not idempotent by default (each retry = duplicate action), unsafe unless service handles duplicates.
- **Idempotency key:** client sends unique ID per operation, service deduplicates repeated calls with same ID.
- Retry without idempotency = duplicate charges, double orders, data inconsistency.

---

### 8. Distributed Tracing
**Q:** How do you correlate logs and traces across 5 services in a call chain? What gets captured in a distributed trace?

**A:**
- Correlation ID: passed in request headers across all hops.
- Trace ID: OpenTelemetry or Application Insights automatically tracks call chain.
- Captured: request entry → service A → calls service B → calls service C, response back. Timing per hop.
- Each service logs with correlation ID, central sink aggregates logs by ID.
- Missing: if service logs without correlation ID, chain breaks (orphaned logs).

---

### 9. Event Sourcing Basics
**Q:** What's the difference between storing state and storing events? Give an example.

**A:**
- **State store:** current order status = "completed". If wrong, correction overwrites history.
- **Event store:** OrderCreated → OrderShipped → OrderDelivered → OrderReturned. Events immutable, state derived from replaying events.
- Benefit: audit trail, temporal queries (state at time T), recovery.
- Cost: event deduplication required, eventual consistency on read models.

---

### 10. Polyglot Persistence
**Q:** When would you use PostgreSQL vs. MongoDB vs. Cosmos DB in a microservices architecture?

**A:**
- **PostgreSQL:** structured relational data, ACID critical, queries complex joins.
- **MongoDB:** flexible schema, document nesting, scale-out reads, transactions limited to single shard.
- **Cosmos DB:** global distribution, multi-region writes, eventual consistency, cost high.
- Wrong choice: picking NoSQL because "microservices = NoSQL". Still use SQL if relational.

---

### 11. Backward & Forward Compatibility
**Q:** You change an API contract (add a required field). How do you do this without breaking clients?

**A:**
- **Wrong:** add required field, all old clients break.
- **Right:** add optional field, set default server-side, gradually migrate clients to send new field.
- **Better:** versioning API (/v1, /v2) allows old clients to stay on v1 indefinitely.
- **Contract test:** consumer-driven contracts ensure provider changes don't break consumers unknowingly.

---

## SCENARIO-BASED QUESTIONS

### 12. Scenario: Payment Service Failure During Order Checkout
**Q:** Customer places order, payment service is down for 5 minutes. What happens to the order? Walk through your approach: client-side, service-side, data-side.

**A:**
- **Immediate:** Order creation succeeds (optimistic write, payment deferred).
- **Client:** show "payment pending" UI, retry with exponential backoff.
- **Server:** order in PENDING state, async task polls payment service.
- **Payment recovery:** when service restores, retry payment → order moves to CONFIRMED.
- **Customer experience:** order appears in "My Orders" as pending, updates when payment confirmed.
- **Risk:** if retry never succeeds, order stuck in PENDING forever (needs manual intervention or timeout + cancellation).

---

### 13. Scenario: Inventory Race Condition
**Q:** Two orders placed simultaneously, both requesting last item in stock. Both succeed because stock check happened before write. Design a solution.

**A:**
- **Root cause:** stock check and stock decrement not atomic across services.
- **Solution 1:** pessimistic lock (row-level lock in DB, hold until order confirmed). Blocks concurrent reads.
- **Solution 2:** optimistic lock (version column, retry on conflict). Client retries if version mismatch.
- **Solution 3:** saga pattern (Inventory service decrements stock, Order service commits only if inventory confirmed). Eventually consistent, rollback on failure.
- **Trade-off:** lock = simple but slow; optimistic = fast but retry overhead; saga = distributed but complex failure handling.

---

### 14. Scenario: Cascading Failure Across Services
**Q:** Service A depends on B, B depends on C. C crashes. Walk through failure propagation and recovery.

**A:**
- **Immediate:** C down → B times out waiting for C → B's circuit breaker opens → A times out waiting for B → A's circuit breaker opens.
- **User sees:** entire request fails (not just C's data unavailable).
- **Cascade:** if A is critical path, users see system down even though other services running.
- **Prevention:**
  - Timeout on every call (B doesn't wait forever for C).
  - Circuit breaker on every dependency (B stops trying after C fails 5x).
  - Bulkhead isolation (B's thread pool for C calls separate, if C fails doesn't starve B's other work).
  - Fallback (B returns stale cache if C down).
- **Recovery:** C recovers → half-open state → tests succeed → circuits close → traffic resumes.

---

### 15. Scenario: Eventual Consistency Bug
**Q:** Order placed, inventory decremented via async event, but event lost. Inventory shows wrong stock. Design safeguards.

**A:**
- **Root cause:** event published but not received (message broker crash, consumer crash, network partition).
- **Safeguard 1:** idempotent consumer (use order ID as dedup key, if order processed twice stock decremented once).
- **Safeguard 2:** outbox pattern (inventory write + event write in same transaction, background poller guarantees event delivery).
- **Safeguard 3:** dead-letter queue (failed events not lost, manual reprocessing).
- **Safeguard 4:** monitoring (alert if order created but inventory not decremented after N seconds).
- **Worst case:** manual reconciliation (compare order count vs. stock count, correct discrepancy).

---

### 16. Scenario: 50K Concurrent Users, API Latency Spikes
**Q:** Traffic spike, request latency goes from 200ms to 2 seconds. Walk through diagnosis and mitigation, in order.

**A:**
- **Diagnosis sequence:**
  1. Dependency latency (external API slow?) → check Application Insights dependencies.
  2. Database contention (lock wait time?) → check Azure SQL blocked processes.
  3. Connection pool exhaustion (connection string limit hit?) → check connection pool wait time.
  4. CPU/memory pressure (GC pause, thread pool starvation?) → check CPU %, Gen2 collections.
  5. Code bottleneck (N+1 query, loop doing work?) → check slow query log.
- **Mitigation (order of impact):**
  1. Scale horizontally (add instances). Fastest, if resource contention.
  2. Cache hot data (Redis for lookups). Immediate if DB is bottleneck.
  3. Async processing (offload heavy work to background). If sync processing.
  4. Connection pool tuning (increase limit). If connection starvation.
  5. Code optimization (fix N+1, reduce allocations). Longer fix.

---

### 17. Scenario: Service A Version 2 Deployment, Version 1 Still Running
**Q:** You deploy Service A v2 with new API contract, but v1 instances still running (blue-green deployment not synced). Some clients hit v1, some hit v2. Design solution.

**A:**
- **Problem:** clients see inconsistent responses.
- **Wrong approach:** immediate cutoff (breaks v1 clients).
- **Right approach:**
  1. Deploy v2, keep v1 running (both serving traffic).
  2. v2 handles both old and new contract (backward compatible).
  3. v1 gracefully shuts down after traffic drains (or on schedule).
  4. Load balancer gradually shifts traffic (10% v2 first, monitor, then 50%, then 100%).
- **Client compatibility:** old clients never need to know v2 exists. New clients can opt-in to v2.
- **Monitoring:** track requests per version, errors per version, latency per version.

---

### 18. Scenario: Read Model 30 Seconds Behind
**Q:** CQRS read model shows data 30 seconds old. User places order, checks "My Orders" immediately, sees nothing (order not in read model yet). How do you solve this at code level, UX level, infrastructure level?

**A:**
- **Code level:** after command succeeds, return order data in response (optimistic read). Don't fetch from read model immediately.
- **UX level:** show confirmation message from command response, not from query. "Order placed" ✓ (don't wait for read model).
- **Infrastructure:** faster event consumer (lower batch size, more threads), dedicated read DB with low latency.
- **Fallback:** read-your-own-writes pattern (query write DB for current user within 1 minute window).
- **Trade-off:** don't try to make read model real-time (defeats eventual consistency). Instead, design UX to work with eventual consistency (show optimistic write result first, update when read model catches up).

---

### 19. Scenario: New Microservice Pulls Data from 5 Other Services
**Q:** New analytics service needs user data, order data, inventory data, payment data, and shipping data. Calling 5 APIs per request. Design without creating a bottleneck.

**A:**
- **Problem:** 5 serial calls = 5x latency, 5 failure points.
- **Solution 1:** parallel calls (CompletionTask.WhenAll). Reduces latency but one failure fails all.
- **Solution 2:** materialized read model (analytics DB updated by event consumers, service queries one source). No serial calls, slight eventual consistency lag.
- **Solution 3:** BFF (Backend for Frontend) tier (aggregates calls for UI only). Couples BFF to UI needs, can't reuse across clients.
- **Best:** Solution 2 + async aggregation. Analytics DB updated by Kafka consumers from each service's events. Service queries single DB. Decoupled, no serial calls, eventual consistency acceptable for analytics.

---

### 20. Scenario: Configuration Change, Restart Required
**Q:** API needs connection string changed at 3 PM, peak traffic. Restarting causes 30-second downtime. Design zero-downtime config change.

**A:**
- **Immediate:** store config in external system (Azure Key Vault, feature flag service), read at request time.
- **Change process:**
  1. Update Key Vault with new connection string.
  2. API reads Key Vault on next request (no restart).
  3. Cached connection pools automatically refresh on next open.
- **Race condition:** connection from old pool may still use old connection string (acceptable, will fail, retry picks new pool).
- **Alternative:** feature flag (toggle between old/new connection string by percentage). Gradual rollout (10% new first, monitor, 100%).
- **Validation:** smoke test new connection string before making public (write to staging, verify no errors, then promote to production).

---

### 21. Scenario: External API Rate Limit Hit (100 req/min)
**Q:** Your service calls external payment gateway, rate limit is 100 req/min. You get 200 requests/min. Design solution without queuing requests (queue not acceptable in this case).

**A:**
- **Problem:** can't queue, must handle immediately.
- **Solution 1:** reject excess requests (HTTP 429, tell client to retry later). Client responsible for retry.
- **Solution 2:** circuit breaker + fallback (if payment service near limit, serve cached result or require manual review). Not ideal for payments.
- **Solution 3:** batch requests (collect 10 payment requests, call external API once, disburse results). Adds latency, complex logic.
- **Solution 4:** redistribute traffic (use multiple payment gateways, route 100 req/min to each). Requires business negotiation.
- **Honest answer:** without queue, you must either reject, batch (add latency), or multi-provider. Pick based on business tolerance.

---

### 22. Scenario: Microservice A Tightly Coupled to B, Both Deployed Separately
**Q:** A always calls B before responding. If B is slow, A is slow. They change independently, often breaking each other. How do you decouple?

**A:**
- **Immediate issue:** B deployment breaks A if contract changes. A deployment breaks B if calling pattern changes.
- **Decouple via events:** B publishes events (UserCreated, OrderUpdated), A subscribes instead of calling.
  - A doesn't wait for B (async).
  - A doesn't care about B's internals (contract less likely to break).
  - B changes don't immediately break A.
- **If sync call unavoidable:** contract tests (consumer-driven contracts force provider changes to be backward compatible).
- **Fallback:** versioning (A calls B/v1, B/v2 coexist, old clients stay on v1).

---

### 23. Scenario: New Service Needs to Read Historical Data from Another Service
**Q:** Analytics service onboarded, needs 2 years of order history from Order service. Can't call API 10 million times. Design data migration.

**A:**
- **Wrong:** call API 10M times (rate limits, slow, error-prone).
- **Right:** 
  1. Direct DB export from Order service (export orders table as CSV).
  2. Analytics service imports CSV into own DB.
  3. Going forward, Order service publishes OrderCreated/OrderUpdated events, Analytics subscribes.
- **Validation:** count mismatch check (orders in Order DB = orders in Analytics DB after import).
- **Backup plan:** if DB export not possible, bulk API calls with pagination + retry logic, monitor rate limits.

---

### 24. Scenario: Message Broker Partition Rebalancing
**Q:** Kafka partition rebalancing happens during consumer lag spike. Consumers pause, lag grows to 1 hour. Design solution.

**A:**
- **Problem:** rebalancing = stop-the-world for consumer group. Consumer lag = time between message publish and processing.
- **Root cause:** too many partitions, uneven partition assignment, consumer crash during rebalance.
- **Solution 1:** increase partition count (scale throughput horizontally). Temporary fix, triggers another rebalance.
- **Solution 2:** consumer config tuning (max.poll.interval.ms, session.timeout.ms). Balance responsiveness vs. stability.
- **Solution 3:** separate high-lag consumer group (analytics) from critical consumer group (billing). Lag on analytics OK, lag on billing = alert.
- **Monitoring:** partition lag per consumer, rebalance frequency, rebalance duration.
- **Recovery:** manual lag reset (seek to latest after hours, don't replay 1 hour of messages).

---

### 25. Scenario: API Versioning Without Multiple Deployments
**Q:** API has /v1 and /v2 endpoints, but single codebase. Two teams (v1 team, v2 team) deploy independently. Design without creating multiple binaries.

**A:**
- **Single binary, different behavior:** route at controller level.
  ```csharp
  [ApiRoute("api/v1/orders")]
  public OrdersV1Controller { }
  
  [ApiRoute("api/v2/orders")]
  public OrdersV2Controller { }
  ```
- **Shared logic:** both controllers call common service layer, differences only in request/response mapping.
- **Config-driven:** feature flags determine which version is active (v1 deprecated = return 410 Gone).
- **Data migration:** v1 data schema compatible with v2 (backward compatible DB).
- **Drawback:** single code push = both versions deployed simultaneously (can't deploy v2 without deploying v1 too).
- **Better:** separate services (v1 service, v2 service), each team deploys independently.

---

## KEY PATTERNS SUMMARY

| Pattern | Use When | Avoid When |
|---------|----------|-----------|
| **Saga (Choreography)** | loosely coupled services, simple flow | complex multi-step workflow, circular dependencies |
| **Saga (Orchestration)** | complex distributed transaction, need visibility | simple flows, too much coupling |
| **Event Sourcing** | audit trail critical, temporal queries needed | simple CRUD, no replay benefit |
| **CQRS** | read/write workloads diverge | CRUD only, adds complexity |
| **Outbox Pattern** | guaranteed event delivery | low-volume events, not critical |
| **Circuit Breaker** | external dependency risks | local calls, fast failures |
| **Bulkhead** | prevent cascading failure | low concurrency, shared resources OK |
| **Strangler Fig** | gradual migration from monolith | greenfield (use microservices from start) |

---

## INTERVIEW STRATEGY

- **Listen to the question fully before answering.** Confirm if they want architecture or code.
- **Clarify constraints:** throughput? consistency? availability? These change the answer.
- **Trade-offs over absolutes.** Every pattern has cost. Say it.
- **Admit unknowns.** "I'd need to measure before deciding" is honest. Better than guessing.
- **Diagram if asked.** Service A → Service B → Database. Show the flow, failure points, retry loop.
- **Mention monitoring.** How do you know if this works? What metric breaks first?

---

**Generated for:**  Microservices Interview  
**Experience Level:** 13+ years .NET, Azure, Angular  
**Focus:** Direct technical depth + scenario-based problem-solving