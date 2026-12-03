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

## CLOUD-NATIVE PATTERNS: THE TWELVE-FACTOR APP

### 26. Twelve-Factor App Overview
**Q:** Walk through the 12 factors. How does each map to a .NET / Azure / Kubernetes stack?

**A:**

| # | Factor | Principle | .NET / Azure / K8s Implementation |
|---|--------|-----------|-----------------------------------|
| I | **Codebase** | One codebase per app, tracked in VCS, many deploys | One repo (or one folder in a monorepo) per service; same artifact goes to dev/test/prod |
| II | **Dependencies** | Explicitly declare and isolate | `PackageReference` + lock files (`packages.lock.json`), no reliance on GAC or machine-installed tools; container image bundles runtime |
| III | **Config** | Store config in the environment | `IConfiguration` env-var provider, K8s ConfigMaps/Secrets, Azure App Configuration, Key Vault references. Never in `appsettings.Production.json` committed to git |
| IV | **Backing Services** | Treat DBs, queues, caches as attached resources | Connection strings via config; swap local SQL for Azure SQL without code change |
| V | **Build, Release, Run** | Strictly separate stages | CI builds an immutable image (build) → image + env config = release (Helm values / tagged deployment) → K8s runs it. No editing code on the server |
| VI | **Processes** | Stateless, share-nothing processes | No in-memory session/sticky sessions; state goes to Redis/SQL/Blob |
| VII | **Port Binding** | Self-contained, export service via port | Kestrel listens on `ASPNETCORE_URLS`; no dependency on IIS being installed |
| VIII | **Concurrency** | Scale out via the process model | Horizontal scaling (HPA, KEDA on queue length), separate process types (web vs. worker) |
| IX | **Disposability** | Fast startup, graceful shutdown | `IHostApplicationLifetime`, `StopAsync` drains in-flight work, `terminationGracePeriodSeconds`, idempotent consumers so a killed process is safe |
| X | **Dev/Prod Parity** | Keep environments as similar as possible | Docker Compose / Testcontainers with the *same* Postgres/RabbitMQ versions as prod; same IaC (Bicep/Terraform) for every env |
| XI | **Logs** | Treat logs as event streams | Write structured logs to stdout (Serilog JSON console sink); platform ships them (Container Insights, Fluent Bit → Log Analytics/ELK). App never manages log files |
| XII | **Admin Processes** | Run one-off tasks as one-off processes | DB migrations as a K8s `Job` / init container / pipeline step using the same image and config, not run from a developer laptop |

- **Interview soundbite:** "12-factor is the contract between the app and the platform. If the app honors it, the platform (K8s, App Service, Container Apps) can scale, restart, move and replace it freely."

---

### 27. Beyond Twelve Factors (the "15-Factor" Extensions)
**Q:** The original 12 factors are from 2011. What's missing for modern cloud-native systems?

**A:**
- **API First:** design the contract (OpenAPI / AsyncAPI) before the code so teams can work in parallel and generate clients/stubs.
- **Telemetry:** metrics, traces and health beyond logs. OpenTelemetry, `/health/live` + `/health/ready` probes, RED/USE metrics.
- **Authentication & Authorization:** security is a factor, not a bolt-on. Zero trust, mTLS between services, managed identity instead of secrets in config.
- **Also commonly added:** health probes, graceful degradation, immutable infrastructure, GitOps.

---

### 28. Factor III — Config: Where Does Config Actually Live?
**Q:** "Store config in the environment." Does that mean everything goes into environment variables?

**A:**
- **The real rule:** config that varies between deploys (URLs, credentials, feature toggles, resource handles) must be outside the build artifact. The **litmus test**: could you open-source the codebase right now without leaking credentials?
- **Layered config in .NET:** `appsettings.json` (safe defaults) → env vars / ConfigMap → Key Vault (secrets) → command line. Later providers override earlier.
- **Secrets:** never in ConfigMaps or env vars in plain text in git. Use Key Vault + CSI Secrets Store driver, or managed identity so there's *no* secret at all.
- **Centralized dynamic config:** Azure App Configuration + `IOptionsMonitor<T>` for hot reload without restart (ties to Scenario 20).
- **Anti-pattern:** `if (env == "Production")` branches in code. Config should be data, not code paths.

---

### 29. Factors VI & IX — Stateless Processes and Disposability
**Q:** K8s kills your pod mid-request during a rolling deploy. What has to be true about the service for this to be safe?

**A:**
- **Stateless (VI):** no user session, upload buffers or caches that only live in this pod. Anything that must survive goes to a backing service.
- **Graceful shutdown (IX):**
  ```csharp
  builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25));
  // SIGTERM → readiness fails → load balancer stops routing → in-flight requests finish → StopAsync on hosted services
  ```
- **Readiness vs. liveness:** fail readiness on shutdown so no new traffic arrives; liveness only fails when the process is truly stuck.
- **preStop hook:** short sleep so endpoint removal propagates before the app stops accepting connections.
- **Message consumers:** stop fetching, finish/abandon current message, don't ack until done. With at-least-once delivery + idempotent handlers, a hard kill only causes a redelivery, not data loss.
- **Fast startup:** avoid heavy warm-up in the request path; use startup probes; consider ReadyToRun/Native AOT for scale-from-zero.

---

### 30. Scenario: Legacy .NET Framework App Moving to Kubernetes
**Q:** You're containerizing an app that writes logs to `C:\logs`, stores session in-proc, reads `web.config` per environment, and runs EF migrations on startup. Which factors does it violate and how do you fix each?

**A:**
- **Logs to disk → Factor XI:** switch to stdout JSON logging; let the cluster collect. Disk in a container is ephemeral.
- **In-proc session → Factor VI:** move session to Redis (or make it token-based/JWT). Remove sticky sessions.
- **web.config per env → Factor III & V:** one image for all envs; inject config via env vars/App Configuration. Per-env transforms mean per-env builds, which breaks build/release/run separation.
- **Migrations on startup → Factor XII & IX:** with 10 replicas, 10 pods race to migrate; slow startup also hurts disposability. Run migrations as a one-off K8s Job / pipeline step before rollout, and keep schema changes backward compatible (expand → migrate → contract).
- **Prioritize:** stateless + config first (blockers for scaling), then logs, then admin processes.

---

## SHARED CONTRACTS ACROSS SERVICE BOUNDARIES

### 31. What Is a Contract and Who Owns It?
**Q:** Order Service publishes `OrderPlaced`; Billing, Shipping and Notifications consume it. Where should the message definition live and who owns it?

**A:**
- **Contract = the public API of the service**: HTTP request/response schemas, event/message schemas, and their semantics (meaning, ordering, delivery guarantees).
- **Owner = the producer** (upstream). The producer's team approves changes; consumers influence it via consumer-driven contracts (Q36).
- **DDD terms:**
  - **Published Language:** a well-documented, shared schema intended for integration (e.g. `OrderPlaced v1`).
  - **Open Host Service:** the producer exposes a stable protocol for many consumers instead of custom integrations.
  - **Anti-Corruption Layer (ACL):** the consumer translates the external contract into its own domain model so upstream changes don't ripple through its code.
  - **Conformist:** the consumer just uses the upstream model as-is (acceptable for low-value or stable integrations).
- **Golden rule:** the contract is *not* the domain model. Never publish your internal aggregate/entity directly.

---

### 32. Domain Events vs. Integration Events
**Q:** Should you publish your domain events directly to the message broker?

**A:**
- **Domain event:** internal to the bounded context, rich, can change freely (`OrderLineAdded`, carries internal types).
- **Integration event:** public contract crossing service boundaries, minimal, versioned, stable (`OrderPlacedIntegrationEvent`).
- **Pattern:** domain event handler maps → integration event → written to the **Outbox** in the same transaction → relayed to the broker.
  ```csharp
  // Internal
  public record OrderPlaced(OrderId Id, Money Total, IReadOnlyList<OrderLine> Lines);

  // Public contract (Contracts project, no domain references)
  public record OrderPlacedV1(Guid OrderId, string CustomerId, decimal TotalAmount, string Currency, DateTimeOffset PlacedAt);
  ```
- **Why:** refactoring the domain shouldn't be a breaking change for five other teams.

---

### 33. Pattern: Shared Contracts Package (NuGet)
**Q:** Teams want a `Company.Orders.Contracts` NuGet package shared by producer and consumers. Good or bad idea?

**A:**
- **Acceptable when it contains only contracts:** DTOs/records, enums, event names. No logic, no domain types, no third-party dependencies beyond the BCL.
- **Rules that keep it safe:**
  - One contracts package **per producing service**, not one giant `Company.Shared` package.
  - SemVer: additive change = minor, breaking change = major + new message type.
  - Consumers are **not forced to upgrade**; old and new versions must coexist on the wire.
  - Consider a **Tolerant Reader** on the consumer side (Q37) so extra fields don't break deserialization.
- **Anti-pattern: "shared kernel" creep.** Adding helpers, validation, base entities or EF mappings to the package creates a **distributed monolith**: one change forces every service to rebuild and redeploy in lockstep.
- **Polyglot problem:** a NuGet package doesn't help a Java or Node consumer. Prefer schema-first (Q34) when languages differ.

---

### 34. Pattern: Schema-First Contracts + Schema Registry
**Q:** How do you share message contracts across services written in different languages and enforce compatibility?

**A:**
- **Define the schema, not the class:** Avro, Protobuf or JSON Schema files are the source of truth; code is generated per language (C# records, Java classes, TS types).
- **Schema Registry** (Confluent Schema Registry, Azure Event Hubs Schema Registry, Apicurio):
  - Producer registers schema; message carries a schema ID instead of the full schema.
  - Registry enforces a **compatibility mode** on every new version:

| Mode | Guarantee | Allowed Changes | Upgrade Order |
|------|-----------|-----------------|---------------|
| **BACKWARD** | New consumers can read old data | Delete fields, add optional fields | Consumers first |
| **FORWARD** | Old consumers can read new data | Add fields, delete optional fields | Producers first |
| **FULL** | Both directions | Add/remove optional fields only | Any order |
| **\*_TRANSITIVE** | Holds against *all* previous versions, not just the last | Same, stricter | Needed for replay/event sourcing |

- **Documentation:** AsyncAPI for events (like OpenAPI for HTTP) → generates docs, stubs and validators.
- **CI gate:** fail the build on breaking changes (`buf breaking` for Protobuf, registry compatibility check, `oasdiff` for OpenAPI).

---

### 35. Pattern: Message Envelope (CloudEvents)
**Q:** Every team invents its own headers for message ID, type and version. How do you standardize?

**A:**
- **Separate envelope from payload.** The envelope is a cross-cutting contract shared by all services; the payload is owned by each producer.
- **CloudEvents (CNCF spec)** is the standard envelope:
  ```jsonc
  {
    "specversion": "1.0",
    "id": "8f1c...",                       // dedupe / idempotency key
    "source": "/services/orders",
    "type": "com.shop.orders.order-placed.v1",
    "subject": "order/12345",              // also a good partition key
    "time": "2026-11-20T10:15:00Z",
    "datacontenttype": "application/json",
    "dataschema": "https://schemas.shop.com/orders/order-placed/1.json",
    "traceparent": "00-4bf9...-01",        // distributed tracing extension
    "data": { "orderId": "12345", "totalAmount": 99.90, "currency": "EUR" }
  }
  ```
- **Benefits:** generic middleware (dedupe, tracing, routing, dead-lettering) works without knowing payload types; version is explicit in `type`/`dataschema`.
- **Supported by:** Azure Event Grid natively, CloudEvents SDKs for .NET, Kafka/Service Bus bindings, Dapr.

---

### 36. Pattern: Consumer-Driven Contract Testing
**Q:** How does the producer know a change won't break any of its consumers before it deploys?

**A:**
- **Consumer-driven contracts (Pact / PactNet):**
  1. Each consumer writes a test describing the messages/fields it actually uses → generates a **pact file**.
  2. Pacts are published to a **Pact Broker**.
  3. Producer CI verifies its real output against every consumer's pact.
  4. `can-i-deploy` gate blocks a release that would break a consumer in that environment.
- **Works for async too:** message pacts verify that the producer's `OrderPlaced` contains what Billing reads.
- **Why better than shared integration tests:** no need to spin up all services; each side tests independently; the producer learns exactly which fields are in use (and which are safe to remove).
- **Complements, not replaces,** schema-registry compatibility checks: the registry checks *structure*, pacts check *what consumers really depend on*.

---

### 37. Pattern: Tolerant Reader & Versioning Messages
**Q:** How should producers evolve a message and consumers read it so that independent deployment keeps working?

**A:**
- **Tolerant Reader (consumer side, Postel's Law):** be liberal in what you accept.
  - Ignore unknown fields (`System.Text.Json` does by default; don't enable `UnmappedMemberHandling.Disallow` on integration events).
  - Read only the fields you need; default missing optional fields.
  - Don't bind to enum ordinals; handle unknown enum values gracefully.
- **Producer-side evolution rules:**
  - **Additive changes only** within a version: add optional fields, never rename/remove/change type/change meaning.
  - **Breaking change → new message type** (`OrderPlaced.v2`), and **publish both v1 and v2 in parallel** until all consumers migrate, then retire v1.
  - **Expand → migrate → contract** (parallel change): add new field alongside old, consumers switch, remove old field in a later major version.
- **Event-sourced stores:** old events live forever, so use **upcasters** that transform v1 events into the v2 shape on read.
- **Version location:** in the message `type` / header (preferred) or a topic per version (`orders.v2`) for large breaking changes.

---

### 38. Scenario: Shared Contracts Library Forces Lockstep Deploys
**Q:** A `Company.Common` NuGet package contains DTOs, base entities, validation and logging helpers. Every change forces 12 services to update and redeploy together. How do you untangle it?

**A:**
- **Diagnosis:** this is a distributed monolith. Coupling via a shared library is just as strong as coupling via a shared database.
- **Step 1, split by purpose:**
  - Cross-cutting *infrastructure* (logging, telemetry, resilience) → separate, versioned platform packages that services may upgrade at their own pace (or move into a sidecar/service mesh).
  - *Contracts* → one small package or schema set **per producer** (`Orders.Contracts`, `Payments.Contracts`).
  - *Domain types/base entities* → copy into each service. Duplication is cheaper than coupling across boundaries.
- **Step 2, decouple wire format from binary:** consumers deserialize JSON/Avro, not shared CLR types; producer can ship a new minor version without consumers upgrading.
- **Step 3, guardrails:** schema registry compatibility checks + Pact verification in CI; deprecation policy (e.g. old versions supported 2 releases / 90 days).
- **Result:** a producer can release without coordinating; consumers upgrade when they need new fields.

---

### 39. Scenario: Producer Must Rename a Field Used by 4 Consumers
**Q:** `customerId` in `OrderPlaced` must become `accountId` (business rename). Four consumer teams, different release cycles. Walk through it.

**A:**
- **Never rename in place.** A rename is a delete + add = breaking.
- **Plan (expand/contract):**
  1. **Expand:** producer publishes both `customerId` and `accountId` (same value). Schema version 1.1, backward/forward compatible.
  2. **Migrate:** each consumer switches to reading `accountId` on its own schedule; Pact files show who still reads `customerId`.
  3. **Contract:** once no pact references `customerId`, remove it. If the registry mode forbids removal, ship `OrderPlaced.v2` and run v1 + v2 side by side until v1 has no subscribers.
- **Consumers with an ACL** only change one mapping class, not their domain.
- **Track it:** contract version metrics per consumer (which schema ID each consumer group is reading) tell you when it's safe to retire v1.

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
| **Twelve-Factor App** | containerized / PaaS / K8s workloads that must scale and restart freely | legacy apps not yet stateless (fix state/config first) |
| **Shared Contracts Package** | single-language org, contracts-only, one package per producer | package contains logic/domain types (distributed monolith) |
| **Schema Registry** | polyglot services, Kafka/Event Hubs, long-lived events | few consumers, simple HTTP-only integration |
| **CloudEvents Envelope** | many teams/brokers, generic middleware (tracing, dedupe) | single internal queue with one producer/consumer |
| **Consumer-Driven Contracts** | many consumers, independent deploys, need safe removal of fields | public APIs with unknown consumers (use versioning instead) |
| **Tolerant Reader** | any consumer of evolving contracts | strict validation is a security/regulatory requirement |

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