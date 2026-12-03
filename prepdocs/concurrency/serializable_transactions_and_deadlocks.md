# **SERIALIZABLE TRANSACTIONS & DEADLOCKS**

Interview Reference Guide — Concurrency

*From "we used SERIALIZABLE and the PK as a lock" to "here is exactly which lock deadlocked, and why"*

Stack used in examples: **SQL Server + C# (ADO.NET / Dapper)**. A PostgreSQL contrast is at the end, because the two engines implement SERIALIZABLE completely differently.


# **0. THE BASIC CONCEPT: WHAT "SERIALIZABLE" MEANS**

## **0.1 The problem: transactions interleave**

A database runs many transactions at the same time. Their individual steps (reads and writes) get **interleaved**. Each transaction is correct on its own, but the interleaving can produce a result that no correct program would produce.

Classic example: two withdrawals of 30 from an account holding 100.

```
Time  Txn A (withdraw 30)            Txn B (withdraw 30)
────  ─────────────────────────────  ─────────────────────────────
t1    read balance → 100
t2                                   read balance → 100
t3    write balance = 100 - 30 = 70
t4                                   write balance = 100 - 30 = 70
t5    COMMIT                         COMMIT

Final balance: 70.   Correct answer: 40.   (lost update)
```

Neither transaction has a bug. The **interleaving** is the bug.

## **0.2 Serial vs serializable**

- A **serial** schedule runs transactions strictly one after another: all of A, then all of B (or all of B, then all of A). No interleaving, so no anomalies. But no concurrency either, so it is slow.
- A **serializable** schedule is allowed to interleave, **as long as the final result equals the result of *some* serial order**.

```
Serial A→B:      A reads 100, writes 70.  B reads 70, writes 40.   → 40
Serial B→A:      B reads 100, writes 70.  A reads 70, writes 40.   → 40
Interleaved:     both read 100, both write 70                      → 70  ✗ matches no serial order
```

So the interleaved run above is **not serializable**, and an engine running at SERIALIZABLE must not let it commit as-is.

Two details people get wrong:
- It is **"some"** serial order, not a specific one (not "in the order they started" or "in the order they committed").
- It is a guarantee about the **outcome**, not about execution. Transactions still run concurrently.

**An analogy.** Two people edit the same shared spreadsheet.
- **Serial** = only one person may have the sheet open at a time. The other waits outside.
- **Serializable** = both can edit at the same time. But when both are done, the sheet must look as if person 1 finished first and then person 2 started (or the other way round). If their edits can't be explained that way, one person's work is thrown away and they have to redo it.

**How to check any interleaving yourself: the "who must go first" test**

For every pair of transactions, ask: *"Did X **read** something that Y later **wrote**?"* If yes, then X saw the **old** value, so in an equivalent serial order X must come **before** Y. Draw an arrow X → Y.

Apply it to the withdrawals above:

```
A read balance (100), then B wrote balance   →  A must be before B    (A → B)
B read balance (100), then A wrote balance   →  B must be before A    (B → A)

A → B  and  B → A   =  a cycle  =  no serial order exists  =  NOT serializable
```

If the arrows form a **cycle**, no serial order can explain the result. That is the only thing a SERIALIZABLE engine is really watching for:
- A **locking** engine (SQL Server) stops the cycle from forming: it blocks the second transaction, and if both end up blocked, kills one.
- An **optimistic** engine (Postgres) lets both run, spots the cycle, and aborts one.

## **0.3 Why the weaker levels aren't enough: write skew**

Lower isolation levels block *specific* anomalies (dirty reads, non-repeatable reads, phantoms; see §1). SERIALIZABLE blocks **all** of them, including the one that's hardest to see: **write skew**. Two transactions read the same data, make a decision, and each writes a **different** row, so no row-level conflict ever happens.

Rule: *at least one doctor must be on call.* Alice and Bob are both on call, and both ask to go off at the same moment:

```
Time  Txn A (Alice goes off call)               Txn B (Bob goes off call)
────  ────────────────────────────────────────  ────────────────────────────────────────
t1    SELECT COUNT(*) WHERE on_call → 2
t2                                              SELECT COUNT(*) WHERE on_call → 2
t3    2 ≥ 2, OK → UPDATE Alice SET on_call = 0
t4                                              2 ≥ 2, OK → UPDATE Bob SET on_call = 0
t5    COMMIT                                    COMMIT

Result: 0 doctors on call. Invariant broken.
```

- In any **serial** order, the second transaction would see `COUNT = 1` and refuse. So this outcome is not serializable.
- The two txns update **different rows**, so row locks on the writes don't help, and SNAPSHOT doesn't detect it either.
- Only SERIALIZABLE catches it, because it protects what you **read** (the `WHERE on_call` predicate), not just what you wrote.

> **Key point:** SERIALIZABLE protects the **decisions** your transaction made from its reads. Weaker levels mostly protect individual rows.

Applying the "who must go first" test: A read Bob's row (to count him) and B later changed Bob → A → B. B read Alice's row and A later changed Alice → B → A. Cycle, so not serializable.

## **0.4 Watching SERIALIZABLE work, step by step**

Same two stories as above, now run at SERIALIZABLE. Follow the **locks** line under each step; that is the whole mechanism.

### **Example 1: the two withdrawals (SQL Server)**

```sql
CREATE TABLE dbo.Account (Id INT PRIMARY KEY, Balance DECIMAL(18,2));
INSERT dbo.Account VALUES (1, 100);

-- Both Txn A and Txn B run this:
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN TRAN;
    DECLARE @b DECIMAL(18,2);
    SELECT @b = Balance FROM dbo.Account WHERE Id = 1;        -- read
    UPDATE dbo.Account SET Balance = @b - 30 WHERE Id = 1;    -- write
COMMIT;
```

```
Time  Txn A                                  Txn B
────  ─────────────────────────────────────  ─────────────────────────────────────
t1    SELECT → 100
        locks on row 1:  A=S
t2                                           SELECT → 100
        locks on row 1:  A=S, B=S            (two S locks are compatible)
t3    UPDATE → needs X on row 1
        → B holds S → A WAITS ⏳
t4                                           UPDATE → needs X on row 1
                                             → A holds S → B WAITS ⏳
t5    ── A waits for B, B waits for A: deadlock. SQL Server picks B as the victim. ──
                                             B is ROLLED BACK, error 1205.
        locks on row 1:  A=S                 (B's lock is gone)
t6    UPDATE proceeds → X → balance = 70
t7    COMMIT                                 (all of A's locks released)
t8                                           app RETRIES B from the start:
                                             SELECT → 70
t9                                           UPDATE → 40, COMMIT

Final balance: 40 ✓   Same as serial order A → B.
```

What happened, in plain words:
1. Both transactions were allowed to read at the same time. SERIALIZABLE did **not** make them queue up.
2. Each read left an S lock behind that stays **until commit**. Each lock means: "I based a decision on this value, don't change it under me."
3. When each tried to write, it found the other's "don't change it" lock. Neither could continue, so one was killed.
4. The **retry** is what creates the second half of the serial order. Without the retry, B's withdrawal simply never happens.

**Compare with READ COMMITTED:** the S lock is released as soon as the SELECT finishes. At t3 A gets X straight away and writes 70. B waits only until A commits, then writes `@b - 30` with its stale `@b = 100` → 70. Lost update, no error. SERIALIZABLE turned a **silent wrong answer** into a **loud error you can retry**.

(The fix `WITH (UPDLOCK)` on the SELECT makes B wait at t2, so there is no deadlock at all; see §4.1.)

### **Example 1 again, in PostgreSQL (optimistic)**

```
Time  Txn A                                  Txn B
────  ─────────────────────────────────────  ─────────────────────────────────────
t1    SELECT → 100   (reads a snapshot, takes no blocking lock)
t2                                           SELECT → 100   (snapshot)
t3    UPDATE → 70    (row now locked by A)
t4                                           UPDATE → waits for A's row lock ⏳
t5    COMMIT
t6                                           ERROR 40001: could not serialize access
                                             due to concurrent update → rolled back
t7                                           app RETRIES: SELECT → 70, UPDATE → 40, COMMIT

Final balance: 40 ✓
```

Different machinery, same end result: one transaction fails and must be retried.

### **Example 2: the doctors (write skew) in SQL Server**

```sql
CREATE TABLE dbo.Doctor (Id INT PRIMARY KEY, Name NVARCHAR(50), OnCall BIT);
INSERT dbo.Doctor VALUES (1, 'Alice', 1), (2, 'Bob', 1);

-- Alice's transaction (Bob's is the same with Id = 2):
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN TRAN;
    DECLARE @n INT;
    SELECT @n = COUNT(*) FROM dbo.Doctor WHERE OnCall = 1;
    IF @n >= 2
        UPDATE dbo.Doctor SET OnCall = 0 WHERE Id = 1;
COMMIT;
```

There is no index on `OnCall`, so `COUNT(*)` has to scan every row. Under SERIALIZABLE it leaves a shared range lock on **every row it looked at** (Alice, Bob) and on the end-of-table gap.

```
Time  Txn A (Alice off)                      Txn B (Bob off)
────  ─────────────────────────────────────  ─────────────────────────────────────
t1    COUNT → 2
        A holds shared locks on: Alice, Bob, end-of-table gap
t2                                           COUNT → 2
        B holds shared locks on: Alice, Bob, end-of-table gap   (shared + shared OK)
t3    UPDATE Alice → needs X on Alice
        → B holds S on Alice → A WAITS ⏳
t4                                           UPDATE Bob → needs X on Bob
                                             → A holds S on Bob → B WAITS ⏳
t5    ── deadlock → B is the victim, rolled back (1205) ──
t6    UPDATE Alice → OnCall = 0, COMMIT
t7                                           app RETRIES: COUNT → 1
                                             1 < 2 → does NOT go off call, COMMIT

Result: Bob is still on call ✓  Invariant holds.
```

Notice that **neither transaction ever wrote a row the other wrote.** A conflict still happened because B **read** Alice's row (to count it) and A wanted to **change** it. That is what "SERIALIZABLE protects your reads" means in practice. At READ COMMITTED or SNAPSHOT, nothing in this timeline would block, and both doctors would go off call.

In **PostgreSQL**, nothing blocks: both UPDATEs succeed immediately because they touch different rows. A commits fine. When B tries to COMMIT, Postgres sees the cycle (A read Bob/B changed Bob; B read Alice/A changed Alice) and fails B with **40001**. The retry sees `COUNT = 1` and refuses, as above.

### **Example 3: phantoms (a new row appears mid-transaction)**

Txn A counts on-call doctors twice in the same transaction (say, once to validate and once to write a report). Meanwhile Txn C hires Carol and puts her on call.

```
Time  Txn A                                  Txn C
────  ─────────────────────────────────────  ─────────────────────────────────────
t1    COUNT WHERE OnCall = 1 → 2
        A holds range locks covering Alice, Bob and the gap after Bob
t2                                           INSERT Carol (Id 3, OnCall 1)
                                             → Carol's key would go in the gap after Bob
                                             → A's range lock covers it → C WAITS ⏳
t3    COUNT WHERE OnCall = 1 → 2   ✓ same answer
t4    COMMIT
t5                                           INSERT proceeds, COMMIT
```

At REPEATABLE READ there is no range lock, so C's INSERT goes through at t2 and A's second COUNT returns **3**. That new row is the "phantom". Locking the rows you read isn't enough; you also have to lock the **gaps** where new matching rows could appear. That is what key-range locks are for (§2.2).

## **0.5 What SERIALIZABLE does NOT block**

Transactions that don't touch each other's data run fully in parallel, with no waiting:

```
Txn A: withdraw 30 from account 1     → locks only row 1
Txn B: withdraw 50 from account 2     → locks only row 2
```

No overlap means no arrows between them in the "who must go first" test, so any order gives the same result and there is nothing to protect. This is the difference between **serial** (everyone waits in line) and **serializable** (only transactions that actually overlap get blocked or aborted).

The catch is that "don't touch each other's data" is judged by **what the engine physically locked**, not by what you meant:
- No index on the `WHERE` column → the query scans the whole table → it locks the whole table → everything overlaps (Example 2 above).
- Looking up a key that doesn't exist locks the **gap** around it, which other keys share (§3.2, Deadlock #2).

> **One-sentence mental model:** under SERIALIZABLE, everything you **read** (every row, and every gap your `WHERE` searched) is a promise: *"this will still be true when I commit."* SQL Server keeps the promise by **blocking** anyone who would break it (and kills one side if two block each other). Postgres keeps it by **aborting** whoever broke it.

## **0.6 How an engine can guarantee it: three strategies**

| Strategy | How it works | Who uses it | What goes wrong |
|---|---|---|---|
| **Actually run serially** | One thread executes transactions one at a time | Redis, VoltDB | Throughput limited to one core; long transactions stall everyone |
| **Pessimistic: Two-Phase Locking (2PL)** | Lock everything you read and write; release **nothing** until commit | **SQL Server**, MySQL InnoDB | Readers block writers → waiting → **deadlocks** |
| **Optimistic: Serializable Snapshot Isolation (SSI)** | Let everyone run on snapshots, track read/write dependencies, **abort** a txn if a cycle would form | **PostgreSQL**, CockroachDB | **Serialization failures**; txns get aborted and must retry |

**Two-Phase Locking in one line:** a transaction has a *growing* phase (only acquires locks) and a *shrinking* phase (only releases them). "Strict" 2PL, which SQL Server uses, does the whole shrinking phase at COMMIT. This is why locks taken by a plain `SELECT` stay held to the end of the transaction.

**Why locking rows isn't enough: phantoms.** In the doctors example, the protected thing is the **predicate** `WHERE on_call = 1`, not a specific row. If another txn *inserts* a new on-call doctor, no existing row lock would notice. So a locking engine must also lock the **range** the query searched. SQL Server does this with **key-range locks** on an index (§2.2). Without a usable index, the "range" becomes the whole table.

## **0.7 The price you always pay**

Whatever the strategy, a serializable engine sometimes has to say **"no"** to one transaction:

- Locking engine (SQL Server) → it **blocks**, and when two transactions block each other it kills one: **deadlock, error 1205**.
- Optimistic engine (Postgres) → it **aborts** one: **serialization failure, SQLSTATE 40001**.

Either way: **under SERIALIZABLE, a failed transaction is normal behaviour, not a bug. The application must retry it.** The rest of this guide is about making those failures rare in SQL Server and handling them correctly when they happen.

## **0.8 SQL Server in one paragraph**

SERIALIZABLE does **not** mean "transactions run one after another". It means "the result must look as if they did." SQL Server does this with **locks**: every row you *read* stays share-locked (S) until commit, and every *range* you searched is locked too (key-range locks), so nobody can insert a row into it. Two transactions can both take those shared locks at the same time because shared locks are compatible. Then **both try to write**, each needs an exclusive lock the other is blocking, and neither can move. That is a deadlock. SQL Server picks one as the victim and kills it with **error 1205**.

> **Key point:** with SERIALIZABLE, the deadlock usually comes from the **read** at the start of the transaction, not from the write.


# **1. ISOLATION LEVELS: WHAT EACH ONE PREVENTS**

| Anomaly | What it is | READ UNCOMMITTED | READ COMMITTED | REPEATABLE READ | SNAPSHOT | SERIALIZABLE |
|---|---|---|---|---|---|---|
| Dirty read | You see another txn's uncommitted change | ✗ | ✓ | ✓ | ✓ | ✓ |
| Non-repeatable read | You read a row twice and get different values | ✗ | ✗ | ✓ | ✓ | ✓ |
| Phantom | You run the same `WHERE` twice and **new rows** appear | ✗ | ✗ | ✗ | ✓* | ✓ |
| Lost update / write skew | Two txns read, decide, write; one decision is based on stale data | ✗ | ✗ | partial | detects some (update conflict 3960) | ✓ |

✓ = prevented, ✗ = can happen. *SNAPSHOT avoids phantoms by reading row versions, not by locking.

**How SQL Server enforces each one (lock-based, default mode):**

| Level | S lock on read held… | Range locks? |
|---|---|---|
| READ COMMITTED | only while reading that row | No |
| REPEATABLE READ | **until commit** | No, so phantoms can still appear |
| SERIALIZABLE | **until commit** | **Yes**: the gaps between keys are locked too |

The jump from REPEATABLE READ to SERIALIZABLE is the **key-range lock**, and that is where most surprise deadlocks come from.


# **2. THE LOCKS YOU NEED TO KNOW**

## **2.1 Basic row (key) locks**

| Mode | Taken by | Meaning |
|---|---|---|
| **S** (Shared) | `SELECT` | "I'm reading this; don't change it." |
| **U** (Update) | `UPDLOCK` hint, or the search phase of an `UPDATE` | "I'm reading this **and plan to change it**." Only one U allowed at a time. |
| **X** (Exclusive) | `INSERT` / `UPDATE` / `DELETE` | "I'm changing this; nobody else touches it." |

**Compatibility (can the requester get it while someone else holds it?):**

| Requested ↓ / Held → | S | U | X |
|---|---|---|---|
| **S** | ✓ | ✓ | ✗ |
| **U** | ✓ | **✗** | ✗ |
| **X** | ✗ | ✗ | ✗ |

The cell to remember is **U vs U = ✗**. Because a second U request has to wait, the *second* transaction stops at the read, before it holds anything that would block the first transaction's write. That is why `UPDLOCK` fixes so many deadlocks.

## **2.2 Key-range locks (SERIALIZABLE only)**

A range lock sits on an **index key** and covers that key **plus the gap before it** (between it and the previous key).

```
Index on ProductId:   ...  [10]  ~~gap~~  [20]  ~~gap~~  [30]  ...
                                  ^^^^^^^^^^^^
            RangeS-S on key 20 locks the gap (10,20] and key 20 itself
```

| Mode | Taken when | Meaning |
|---|---|---|
| **RangeS-S** | SERIALIZABLE `SELECT` scans/seeks a range, **or seeks a key that doesn't exist** | "No one may insert into this gap." |
| **RangeS-U** | Same, with `UPDLOCK` | Same, but only one holder at a time. |
| **RangeI-N** | `INSERT` under SERIALIZABLE checking the gap | "I want to insert into this gap." Short-lived. |
| **RangeX-X** | Delete/update of a key in a range | Exclusive on the key and the gap. |

**Range compatibility (the part that bites):**

| Requested ↓ / Held → | RangeS-S | RangeS-U | RangeI-N | RangeX-X |
|---|---|---|---|---|
| **RangeS-S** | ✓ | ✓ | ✗ | ✗ |
| **RangeS-U** | ✓ | **✗** | ✗ | ✗ |
| **RangeI-N** | **✗** | ✗ | ✓ | ✗ |

**RangeS-S + RangeS-S = compatible**, but **RangeI-N vs RangeS-S = blocked**. That pair causes the upsert deadlock in §3.2.

> **Equality seek on a unique index (e.g. PK):**
> - Row **exists** → SQL Server takes a plain **S** key lock (uniqueness means no phantom is possible).
> - Row **doesn't exist** → SQL Server takes **RangeS-S on the *next* key** (or on the end-of-index marker), which locks the gap where your row would go.
>
> So "lock by PK" for a row that doesn't exist yet actually locks a **gap**, and that gap can be shared with other, unrelated PKs.


# **3. YOUR SCENARIO, REPRODUCED**

## **3.1 Setup**

A table that two batch writers update at the same time (think price feed, inventory sync, ledger postings):

```sql
CREATE TABLE dbo.ProductPrice
(
    ProductId   INT            NOT NULL CONSTRAINT PK_ProductPrice PRIMARY KEY CLUSTERED,
    Price       DECIMAL(18,2)  NOT NULL,
    UpdatedAt   DATETIME2      NOT NULL DEFAULT SYSUTCDATETIME()
);

INSERT dbo.ProductPrice (ProductId, Price) VALUES (10, 100), (20, 200), (30, 300);
```

## **3.2 ✗ WRONG: the "check-then-write in a SERIALIZABLE loop" batch**

This is the most common way to write it, and it deadlocks under load:

```csharp
public async Task UpsertBatchAsync(IEnumerable<PriceRow> rows)
{
    await using var conn = new SqlConnection(_connectionString);
    await conn.OpenAsync();

    // "We need correctness, so SERIALIZABLE"
    await using var tx = await conn.BeginTransactionAsync(IsolationLevel.Serializable);

    foreach (var row in rows)                       // (A) arbitrary order
    {
        var exists = await conn.ExecuteScalarAsync<int?>(
            "SELECT 1 FROM dbo.ProductPrice WHERE ProductId = @ProductId",   // (B) plain read
            new { row.ProductId }, tx);

        if (exists is null)
            await conn.ExecuteAsync(
                "INSERT dbo.ProductPrice (ProductId, Price) VALUES (@ProductId, @Price)",
                row, tx);
        else
            await conn.ExecuteAsync(
                "UPDATE dbo.ProductPrice SET Price = @Price, UpdatedAt = SYSUTCDATETIME() WHERE ProductId = @ProductId",
                row, tx);
    }

    await tx.CommitAsync();                         // (C) all locks held until here
}
```

This code has **three separate deadlock causes**. Each one is shown below.

---

### **Deadlock #1: S → X conversion deadlock (row exists)**

Both batches contain `ProductId = 20`.

```
Time  Txn A (batch 1)                          Txn B (batch 2)
────  ───────────────────────────────────────  ───────────────────────────────────────
t1    SELECT ... WHERE ProductId=20
      → S lock on key 20  ✓ (held to commit)
t2                                             SELECT ... WHERE ProductId=20
                                               → S lock on key 20  ✓ (S+S compatible)
t3    UPDATE ... WHERE ProductId=20
      → needs X on key 20
      → BLOCKED by B's S  ⏳
t4                                             UPDATE ... WHERE ProductId=20
                                               → needs X on key 20
                                               → BLOCKED by A's S  ⏳

      ┌──────────── A waits for B ────────────┐
      └──────────── B waits for A ────────────┘   → DEADLOCK → one gets error 1205
```

Under READ COMMITTED this **would not deadlock**, because the S lock is released right after the SELECT. SERIALIZABLE keeps it until commit, so it turns into a trap.

---

### **Deadlock #2: Range-lock insert deadlock (row does NOT exist)**

Batch 1 inserts `ProductId = 15`, batch 2 inserts `ProductId = 17`. **Different PKs, same gap (10, 20).**

```
Time  Txn A (inserting 15)                     Txn B (inserting 17)
────  ───────────────────────────────────────  ───────────────────────────────────────
t1    SELECT ... WHERE ProductId=15
      → not found → RangeS-S on key 20 ✓
t2                                             SELECT ... WHERE ProductId=17
                                               → not found → RangeS-S on key 20 ✓
                                                 (RangeS-S + RangeS-S compatible)
t3    INSERT 15
      → needs RangeI-N in gap before 20
      → BLOCKED by B's RangeS-S ⏳
t4                                             INSERT 17
                                               → needs RangeI-N in gap before 20
                                               → BLOCKED by A's RangeS-S ⏳
                                                                       → DEADLOCK
```

This is why **"we use the PK as the lock identifier"** isn't enough on its own: for a row that doesn't exist yet, the lock is on the **neighbouring key**, and two different PKs can share it. If both batches append at the end of the index (identity-like or increasing keys), they **all** share the gap before the end-of-index marker, so every concurrent inserter collides.

---

### **Deadlock #3: Lock ordering in batches**

Even with perfect hints, batches that touch the same keys in **different orders** deadlock:

```
Batch A = [10, 30]        Batch B = [30, 10]

t1  A locks 10 ✓
t2                         B locks 30 ✓
t3  A wants 30 → waits on B ⏳
t4                         B wants 10 → waits on A ⏳   → DEADLOCK
```

This is the classic "two forks" problem. Batches built from a `Dictionary`, a `HashSet`, a message queue, or parallel partitions arrive in effectively random order.

---

### **Contributing factors that make it worse**

| Factor | Why it amplifies deadlocks |
|---|---|
| **Big batch in one transaction** | Locks build up for the whole batch, so the window for collisions is the whole batch's duration. |
| **Row-by-row round trips** | Each row = network latency while holding every lock taken so far. |
| **Lock escalation** | ~5,000 locks on one object in one statement → SQL Server may escalate to a **table** lock. Two escalated batches can now block or deadlock regardless of PKs. |
| **Missing index on the predicate** | If the `WHERE` column has no index, SERIALIZABLE range-locks **the whole scanned range** (possibly the whole table). |
| **Non-clustered indexes** | An UPDATE also locks keys in every NCI that contains the changed column. Two txns can reach the same row via different indexes in different order. |
| **`new TransactionScope()`** | **Defaults to SERIALIZABLE** in .NET. Many teams are running SERIALIZABLE without knowing it. |


# **4. ✓ RIGHT: FIXING IT, IN ORDER OF IMPACT**

## **4.1 Take the *write* intent at *read* time: `UPDLOCK, HOLDLOCK`**

```sql
SELECT 1 FROM dbo.ProductPrice WITH (UPDLOCK, HOLDLOCK)
WHERE ProductId = @ProductId;
```

- `UPDLOCK` → takes **U** (or **RangeS-U** for a missing key) instead of S. U is **not compatible with U**, so the second transaction **waits at the SELECT**, before it holds anything that blocks the first.
- `HOLDLOCK` = SERIALIZABLE for this statement only, so the range lock is kept until commit (this lets you run the transaction itself at READ COMMITTED).

Replaying Deadlock #1 with the hint:

```
t1  A: SELECT WITH(UPDLOCK) on 20 → U ✓
t2  B: SELECT WITH(UPDLOCK) on 20 → needs U → BLOCKED by A ⏳   (waits, not deadlocked)
t3  A: UPDATE 20 → U→X conversion ✓ (B holds nothing on 20)
t4  A: COMMIT → releases
t5  B: gets U, sees A's committed row, proceeds ✓
```

Result: **blocking instead of deadlocking**. Blocking resolves on its own; a deadlock kills a transaction.

## **4.2 Always acquire locks in a deterministic order**

```csharp
foreach (var row in rows.OrderBy(r => r.ProductId))   // same order in every writer
```

This fixes Deadlock #3. It is the cheapest fix with the biggest effect for batch writers. If two writers always lock in ascending PK order, a cycle can't form.

## **4.3 Go set-based: one statement per batch (TVP)**

Row-by-row loops hold locks across N round trips. Send the batch as a table-valued parameter instead:

```sql
CREATE TYPE dbo.ProductPriceTvp AS TABLE
(
    ProductId INT NOT NULL PRIMARY KEY,   -- sorted, unique input
    Price     DECIMAL(18,2) NOT NULL
);
```

```sql
-- dbo.UpsertProductPrices
CREATE OR ALTER PROCEDURE dbo.UpsertProductPrices @Rows dbo.ProductPriceTvp READONLY
AS
BEGIN
    SET NOCOUNT ON;
    SET XACT_ABORT ON;

    BEGIN TRAN;

    UPDATE t
       SET t.Price = s.Price, t.UpdatedAt = SYSUTCDATETIME()
      FROM dbo.ProductPrice AS t WITH (UPDLOCK, SERIALIZABLE)
      JOIN @Rows AS s ON s.ProductId = t.ProductId;

    INSERT dbo.ProductPrice (ProductId, Price)
    SELECT s.ProductId, s.Price
      FROM @Rows AS s
     WHERE NOT EXISTS (SELECT 1 FROM dbo.ProductPrice AS t WITH (UPDLOCK, SERIALIZABLE)
                        WHERE t.ProductId = s.ProductId);

    COMMIT;
END
```

> Why UPDATE then INSERT instead of `MERGE`? `MERGE` needs `WITH (HOLDLOCK)` to be safe under concurrency, and it has a long history of edge-case bugs. UPDATE-then-INSERT with the same hints is easier to reason about. If you do use MERGE: `MERGE dbo.ProductPrice WITH (HOLDLOCK) AS t ...`.

> **Note:** set-based doesn't *guarantee* lock order (the optimizer chooses the plan), but sorted, PK-keyed TVP input usually gives an ordered seek. It also shrinks the lock-hold window from "N round trips" to "one statement". Keep the retry in §4.5 anyway.

```csharp
public async Task UpsertBatchAsync(IReadOnlyCollection<PriceRow> rows)
{
    var tvp = new DataTable();
    tvp.Columns.Add("ProductId", typeof(int));
    tvp.Columns.Add("Price", typeof(decimal));
    foreach (var r in rows.OrderBy(r => r.ProductId))
        tvp.Rows.Add(r.ProductId, r.Price);

    await using var conn = new SqlConnection(_connectionString);
    await conn.ExecuteAsync(
        "dbo.UpsertProductPrices",
        new { Rows = tvp.AsTableValuedParameter("dbo.ProductPriceTvp") },
        commandType: CommandType.StoredProcedure);
}
```

## **4.4 Keep transactions small: chunk the batch**

```csharp
foreach (var chunk in rows.OrderBy(r => r.ProductId).Chunk(1_000))   // < escalation threshold
    await UpsertBatchAsync(chunk);
```

Each chunk commits on its own, so locks are held for less time and lock escalation is avoided. The trade-off is that the whole batch is no longer atomic. If you need all-or-nothing, use a staging table + one final swap/merge, or make each chunk idempotent so a re-run is safe.

## **4.5 Expect 1205 and retry the whole transaction**

Deadlocks can be made **rare**, not **impossible**. A lead-level design treats 1205 as a transient error:

```csharp
private static readonly AsyncRetryPolicy DeadlockRetry = Policy
    .Handle<SqlException>(ex => ex.Number is 1205      // deadlock victim
                                       or 1222)       // lock request timeout (if LOCK_TIMEOUT set)
    .WaitAndRetryAsync(3, attempt =>
        TimeSpan.FromMilliseconds(50 * Math.Pow(2, attempt) + Random.Shared.Next(0, 50)));  // jitter

await DeadlockRetry.ExecuteAsync(() => UpsertBatchAsync(chunk));
```

Rules:
- Retry the **entire transaction** (re-read, re-decide, re-write), never just the failed statement. The victim's transaction has already been rolled back.
- The operation must be **idempotent** (upserts usually are; "add 10 to balance" isn't unless you store a request id).
- EF Core: `options.UseSqlServer(cs, o => o.EnableRetryOnFailure())` treats 1205 as transient, but with user-initiated transactions you must wrap the work in `db.Database.CreateExecutionStrategy().ExecuteAsync(...)`.

## **4.6 "PK as lock identifier", done explicitly: application locks**

If what you really want is "only one writer per business key at a time", lock the **key name**, not the index structure. Then gaps and neighbouring keys don't matter:

```sql
DECLARE @r INT;
EXEC @r = sp_getapplock
        @Resource    = N'ProductPrice:20',   -- the PK as the lock name
        @LockMode    = 'Exclusive',
        @LockOwner   = 'Transaction',        -- released automatically on COMMIT/ROLLBACK
        @LockTimeout = 5000;
IF @r < 0 THROW 50001, 'Could not acquire lock for ProductPrice:20', 1;
```

For a batch: acquire app locks **in sorted PK order**, then do the writes at plain **READ COMMITTED**. You get per-key mutual exclusion without range locks on neighbouring keys. Caveat: every writer to that table must go through the same app lock; it's a convention, not a constraint the engine enforces.

## **4.7 Ask whether you need SERIALIZABLE at all**

Often the real requirement is "don't create duplicates" or "don't lose an update", and that is cheaper to enforce:

| Real requirement | Cheaper mechanism |
|---|---|
| No duplicate rows | **Unique constraint** + catch error **2627/2601** → treat as "exists", then update |
| No lost update on one row | `UPDATE ... SET x = x + @d` (atomic), or optimistic concurrency with a `rowversion` column |
| Readers shouldn't block writers | `READ_COMMITTED_SNAPSHOT ON` at DB level |
| Invariant across many rows ("sum ≤ limit") | This is where SERIALIZABLE (or an explicit lock on a parent/aggregate row) is actually needed |

Optimistic version (no long-held locks):

```sql
ALTER TABLE dbo.ProductPrice ADD RowVer ROWVERSION;

UPDATE dbo.ProductPrice
   SET Price = @Price
 WHERE ProductId = @ProductId AND RowVer = @ExpectedRowVer;
-- @@ROWCOUNT = 0 → someone else changed it → reload and retry (or report a conflict)
```


# **5. REPRODUCE IT YOURSELF (two SSMS windows)**

**Window 1:**
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN TRAN;
SELECT * FROM dbo.ProductPrice WHERE ProductId = 15;    -- missing → RangeS-S on key 20
-- now switch to window 2 and run its SELECT, then come back:
INSERT dbo.ProductPrice (ProductId, Price) VALUES (15, 150);   -- blocks
```

**Window 2:**
```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
BEGIN TRAN;
SELECT * FROM dbo.ProductPrice WHERE ProductId = 17;    -- missing → RangeS-S on key 20
-- after window 1's INSERT is blocked:
INSERT dbo.ProductPrice (ProductId, Price) VALUES (17, 170);   -- → one window gets Msg 1205
```

**Watch the locks (window 3) before the INSERTs:**
```sql
SELECT  l.request_session_id AS spid,
        l.resource_type,
        l.resource_description,     -- hashed key, e.g. (8194443284a0)
        l.request_mode,             -- S, U, X, RangeS-S, RangeI-N ...
        l.request_status            -- GRANT / WAIT
FROM    sys.dm_tran_locks AS l
WHERE   l.resource_database_id = DB_ID()
  AND   l.resource_type IN ('KEY', 'PAGE', 'OBJECT')
ORDER BY l.request_session_id;
```

Then repeat both scripts with `WITH (UPDLOCK, HOLDLOCK)` on the SELECTs. Window 2 now **waits** at its SELECT and finishes after window 1 commits. No 1205.

**See which key a lock refers to:**
```sql
SELECT %%lockres%% AS lock_resource, * FROM dbo.ProductPrice;   -- match against resource_description
```


# **6. DIAGNOSING A PRODUCTION DEADLOCK**

SQL Server records every deadlock in the built-in `system_health` Extended Events session. You don't need to set anything up:

```sql
SELECT  x.value('(@timestamp)[1]', 'datetime2') AS occurred_at,
        x.query('.')                            AS deadlock_graph
FROM (
    SELECT CAST(event_data AS XML) AS ev
    FROM   sys.fn_xe_file_target_read_file('system_health*.xel', NULL, NULL, NULL)
    WHERE  object_name = 'xml_deadlock_report'
) AS d
CROSS APPLY d.ev.nodes('/event') AS t(x)
ORDER BY occurred_at DESC;
```

Open the XML (save as `.xdl` for the SSMS graph view) and look for:

| Element | Tells you |
|---|---|
| `<victim-list>` | Which session was killed |
| `<process ... isolationlevel="serializable (4)">` | Confirms the isolation level. Often a surprise from `TransactionScope`. |
| `<inputbuf>` / `<frame>` | The exact statements involved |
| `<keylock ... mode="RangeS-S">` + `<waiter ... requestType="wait" mode="RangeI-N">` | **Deadlock #2** (range/insert) |
| `<keylock ... mode="S">` + waiter `mode="X"` on the same key | **Deadlock #1** (conversion) |
| Two different `keylock`s, each owned by one and wanted by the other | **Deadlock #3** (ordering) |

**Mapping the graph to a fix:**

| Graph pattern | Fix |
|---|---|
| S held, X wanted, same key | `UPDLOCK` on the read (§4.1) |
| RangeS-S held, RangeI-N wanted | `UPDLOCK, HOLDLOCK` on the existence check, or unique constraint + catch 2627 (§4.7), or app lock (§4.6) |
| Cross-key cycle | Sort keys (§4.2), smaller transactions (§4.4) |
| `OBJECT` / `PAGE` locks in the graph | Lock escalation or missing index; chunk the batch, add index |


# **7. POSTGRESQL CONTRAST (same word, different machine)**

| | SQL Server SERIALIZABLE | PostgreSQL SERIALIZABLE |
|---|---|---|
| Mechanism | Pessimistic: **locks** (S + key-range), held to commit | Optimistic: **SSI** (Serializable Snapshot Isolation). Reads take *SIRead* "predicate locks" that **never block** |
| Failure mode | **Deadlock**, error **1205** | **Serialization failure**, SQLSTATE **40001** at statement or commit time |
| Readers block writers? | Yes | No |
| Fix | Hints, ordering, retry | **Always retry on 40001.** That's part of the contract. |

Postgres equivalents of the SQL Server fixes:

```sql
-- Pessimistic row lock (≈ UPDLOCK on an existing row)
SELECT * FROM product_price WHERE product_id = 20 FOR UPDATE;

-- Atomic upsert (no read-then-write race at all)
INSERT INTO product_price (product_id, price) VALUES (15, 150)
ON CONFLICT (product_id) DO UPDATE SET price = EXCLUDED.price;

-- "PK as lock identifier" (≈ sp_getapplock), released at commit
SELECT pg_advisory_xact_lock(hashtext('product_price:20'));
```

Postgres can still deadlock (SQLSTATE `40P01`) with `FOR UPDATE` or plain UPDATEs in inconsistent order, so **sorting keys** applies there too.


# **8. INTERVIEW Q&A**

**Q: Does SERIALIZABLE mean transactions run one at a time?**
No. They run concurrently; the engine guarantees the *outcome* matches *some* serial order. SQL Server does it by locking (blocking + deadlocks); Postgres does it by detecting conflicts and aborting (40001). Either way the application must handle a failed transaction.

**Q: We lock by PK under SERIALIZABLE, so how did two batches with different PKs deadlock?**
For a PK that doesn't exist yet, the seek takes **RangeS-S on the next existing key**, which covers the gap. Two batches inserting different keys into the same gap (very common with increasing keys at the end of the index) both get RangeS-S. Each INSERT then needs RangeI-N, which conflicts with the other's RangeS-S, so they deadlock.

**Q: Why does `UPDLOCK` prevent the deadlock instead of just moving it?**
U is incompatible with U. The second transaction blocks **at the read**, before it holds anything that blocks the first. A deadlock needs a cycle; a one-way wait is just blocking.

**Q: Why did this only appear under load?**
Deadlocks need two transactions interleaving inside the same window. Long transactions (big batches, row-by-row round trips) make that window wide. Low traffic hides it; the bug was there all along.

**Q: Is retrying on 1205 a hack?**
No, it's required. Deadlocks can be reduced but never fully ruled out in a concurrent system. Retry the whole unit of work, with backoff + jitter, and make it idempotent. Also alert on the rate: a rising deadlock rate is a design signal.

**Q: When is SERIALIZABLE actually the right tool?**
When the invariant spans **multiple rows or a predicate** ("no two bookings overlap", "total allocation ≤ budget") and no single unique constraint or atomic UPDATE can express it. Even then, prefer locking a **parent/aggregate row** (`UPDLOCK` on the Budget row) over range-locking the child table.

**Q: A .NET service shows `isolationlevel="serializable"` in deadlock graphs, but nobody set it. Why?**
`new TransactionScope()` defaults to `IsolationLevel.Serializable`. Always construct it with `new TransactionOptions { IsolationLevel = IsolationLevel.ReadCommitted }` unless you mean it.


# **9. CHEAT SHEET**

```
SERIALIZABLE in SQL Server = S locks held to commit + key-range locks on searched gaps

Deadlock recipes:
  read S ──► write X on same row by 2 txns         → conversion deadlock
  seek missing key ──► RangeS-S on next key ──► INSERT needs RangeI-N → range deadlock
  batch A [1,2], batch B [2,1]                     → ordering deadlock

Fix order:
  1. Sort keys in every writer                     (kills ordering deadlocks)
  2. WITH (UPDLOCK, HOLDLOCK) on read-before-write (block instead of deadlock)
  3. Set-based TVP, one statement per chunk        (shorter lock window)
  4. Chunk < ~5000 rows                            (avoid lock escalation)
  5. Retry 1205 with backoff + jitter, idempotent  (always)
  6. Question SERIALIZABLE: unique constraint / rowversion / atomic UPDATE / app lock

Diagnose: system_health XE → xml_deadlock_report → read lock modes in the graph
Gotcha:   new TransactionScope() == SERIALIZABLE
```
