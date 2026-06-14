# Unit VII: Transactions, Concurrency Control and Recovery Systems

## 7. Introduction to Transactions, Concurrency Control and Recovery

A database system must support multiple users accessing data at the same time while maintaining correctness and consistency.

A **transaction** is a sequence of database operations that performs a logical unit of work.

Examples:

- Bank money transfer
- Online shopping order
- Airline reservation


Main objectives:

- Maintain data consistency
- Support multiple users
- Prevent data conflicts
- Recover from failures


---

# 7.1 Simple Transaction Models

A transaction consists of a series of read and write operations.


Example:

Bank Transfer:

Transaction T:

1. Read account A balance
2. Subtract money from A
3. Write new balance
4. Read account B balance
5. Add money to B
6. Write new balance


Represented as:

```
T:
Read(A)
A = A - 1000
Write(A)

Read(B)
B = B + 1000
Write(B)
```


---

# Transaction States

A transaction passes through different states.


## 1. Active State

Transaction is currently executing.


Example:

Reading and writing data.


---

## 2. Partially Committed State

All operations completed but changes are not permanently saved.


---

## 3. Committed State

Transaction successfully completed.

Changes are permanently stored.


---

## 4. Failed State

Transaction cannot continue due to error.


---

## 5. Aborted State

Database returns to previous state.


---

# Transaction Operations


## READ(X)

Reads data item X from database.


Example:

```
READ(Account)
```


---

## WRITE(X)

Writes modified value into database.


Example:

```
WRITE(Account)
```


---

# 7.2 Transaction Atomicity, Isolation and Durability


Transaction properties are known as ACID properties.


---

# 1. Atomicity

Atomicity means a transaction must execute completely or not execute at all.


Example:

Bank transfer:

Money deducted from A

Money added to B


If adding money fails, deduction must be cancelled.


Atomicity provides:

- Rollback mechanism
- Failure protection


---

# 2. Consistency

A transaction must take the database from one valid state to another valid state.


Example:

Total bank balance remains unchanged after transfer.


---

# 3. Isolation

Multiple transactions executing together should not affect each other.


Example:

Two users updating same account simultaneously.


---

# 4. Durability

Once a transaction commits, changes remain permanent.


Even after:

- Power failure
- System crash


---

# 7.3 Transaction Isolation Levels


Isolation level controls how one transaction can see changes made by another transaction.


SQL provides four isolation levels:


---

# 1. Read Uncommitted

Lowest isolation level.

Allows reading uncommitted data.


Problem:

Dirty Read


Example:

Transaction A changes value.

Transaction B reads it before commit.

If A fails, B has incorrect data.


---

# 2. Read Committed

Only committed data can be read.


Prevents:

- Dirty reads


Allows:

- Non-repeatable reads


---

# 3. Repeatable Read

Ensures repeated reading gives same result.


Prevents:

- Dirty reads
- Non-repeatable reads


---

# 4. Serializable

Highest isolation level.


Transactions execute as if they are running one by one.


Prevents:

- Dirty reads
- Non-repeatable reads
- Phantom reads


---

# Isolation Problems


## Dirty Read

Reading uncommitted data.


---

## Non-repeatable Read

Same query returns different results during one transaction.


---

## Phantom Read

New rows appear during repeated queries.


---

# 7.4 Serializability


Serializability ensures concurrent transactions produce the same result as some serial execution.


## Serial Schedule

Transactions execute one after another.


Example:

```
T1 → T2
```


---

## Concurrent Schedule

Transactions execute together.


Example:

```
T1
T2
T1
T2
```


---

# Types of Serializability


## 1. Conflict Serializability

Based on conflicting operations.


Two operations conflict if:

- They belong to different transactions
- They access same data item
- At least one operation is WRITE


Examples:

Read-Write conflict

Write-Write conflict


---

# Precedence Graph

Used to test conflict serializability.


Rules:

- Transaction = node
- Conflict = edge


If graph has no cycle:

Schedule is serializable.


---

## 2. View Serializability

Two schedules are view equivalent if:

- Same initial reads
- Same final writes


More general than conflict serializability.


---

# 7.5 Lock-Based Protocols


Locks control access to data during transactions.


A lock prevents multiple transactions from modifying the same data simultaneously.


---

# Types of Locks


## 1. Shared Lock (S-Lock)

Used for reading data.


Multiple transactions can hold shared locks.


Example:

T1 reads data

T2 reads same data


Allowed.


---

## 2. Exclusive Lock (X-Lock)

Used for writing data.


Only one transaction can hold exclusive lock.


Example:

Updating account balance.


---

# Lock Compatibility


|Lock|Shared|Exclusive|
|-|-|-|
|Shared|Allowed|Not allowed|
|Exclusive|Not allowed|Not allowed|


---

# Two Phase Locking Protocol (2PL)


Ensures serializability.


Two phases:


## 1. Growing Phase

Transaction obtains locks.


No locks are released.


---

## 2. Shrinking Phase

Transaction releases locks.


No new locks can be obtained.


---

# Types of 2PL


## Basic 2PL

Provides conflict serializability.


---

## Conservative 2PL

Obtains all locks before execution.


Prevents deadlock.


---

## Strict 2PL

Holds write locks until commit.


Prevents cascading rollback.


---

# 7.6 Deadlock Handling


A deadlock occurs when transactions wait forever for each other.


Example:


T1 locks A

T2 locks B


T1 waits for B

T2 waits for A


Both wait forever.


---

# Deadlock Prevention


Avoid deadlock before it occurs.


Methods:


## Wait-Die Scheme

Older transaction waits.

Younger transaction aborts.


---

## Wound-Wait Scheme

Older transaction forces younger transaction to abort.


---

# Deadlock Detection


System allows deadlock and detects it later.


Uses:

## Wait-For Graph


Cycle indicates deadlock.


---

# Deadlock Recovery


After detecting deadlock:

- Abort transaction
- Release locks
- Restart transaction


---

# 7.7 Concurrency Control Mechanisms


Concurrency control manages simultaneous transactions.


Goals:

- Maintain consistency
- Increase performance
- Avoid conflicts


---

# 1. Lock-Based Control

Uses locks.

Examples:

- Shared lock
- Exclusive lock


---

# 2. Timestamp-Based Control


Each transaction gets a timestamp.


Operations are executed according to timestamp order.


Advantages:

- No deadlock


Disadvantage:

- Transaction may restart frequently


---

# 3. Validation-Based Control


Also called optimistic concurrency control.


Three phases:


## Read Phase

Transaction reads data.


## Validation Phase

Checks conflicts.


## Write Phase

Changes are applied.


---

# 4. Multiversion Concurrency Control (MVCC)


Maintains multiple versions of data.


Allows:

- Readers and writers to work together


Used in:

- PostgreSQL
- Oracle


---

# 7.8 Recovery Algorithms


Recovery restores database after failures.


Types of failures:


## 1. Transaction Failure

Example:

- Invalid input
- Constraint violation


---

## 2. System Failure

Example:

- Power failure
- Operating system crash


---

## 3. Media Failure

Example:

- Disk damage


---

# Recovery Techniques


# 1. Log-Based Recovery


Database maintains a log file.


Log contains:

- Transaction start
- Data changes
- Commit status


Example:


```
<T1, A, old value, new value>
```


---

# Undo Operation

Cancels incomplete transactions.


---

# Redo Operation

Reapplies committed transactions.


---

# 2. Immediate Database Modification


Changes are written immediately.


Requires:

Undo and Redo operations.


---

# 3. Deferred Database Modification


Changes are stored temporarily.


Database updated only after commit.


Requires:

Redo only.


---

# 4. Checkpoint Recovery


A checkpoint saves database state.


During recovery:

System starts from latest checkpoint.


Advantages:

- Faster recovery


---

# Shadow Paging


Maintains two page tables:

- Shadow page
- Current page


If failure occurs:

Shadow copy is restored.


---

# 7.10 Remote Backup Systems


Remote backup systems provide protection against major failures.


A backup database is stored at another location.


Example:

Primary server:

```
Main Database
```


Remote server:

```
Backup Database
```


---

# Types of Remote Backup


## 1. Synchronous Backup

Changes are copied immediately.


Advantages:

- No data loss


Disadvantage:

- Slower


---

## 2. Asynchronous Backup

Changes are copied later.


Advantages:

- Faster performance


Disadvantage:

- Possible data loss


---

# Disaster Recovery


Recovery process after:

- Hardware failure
- Natural disaster
- Network failure


---

# Advantages of Remote Backup

- High availability
- Data protection
- Disaster recovery
- Business continuity


---

# Unit VII Summary

Transactions ensure reliable database operations through ACID properties. Concurrency control allows multiple users to access databases safely using locks, timestamps, and validation methods. Serializability ensures correct execution order. Recovery systems protect databases from failures using logs, checkpoints, and backup systems.