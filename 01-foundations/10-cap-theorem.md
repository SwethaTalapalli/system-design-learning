# CAP Theorem

## Definition

The CAP theorem states that a distributed data system cannot simultaneously guarantee all three of the following during a network partition:

- Consistency
- Availability
- Partition Tolerance

When a partition occurs, the system must choose between **Consistency** and **Availability**.

---

## The Three Properties

### Consistency

Every read receives the most recent successful write or an error.

All clients observe a consistent view of the data.

### Availability

Every request to a non-failing node receives a response, even if the response may not contain the latest data.

### Partition Tolerance

The system continues operating even when network communication between nodes is interrupted.

---

## Network Partition Example

```text
Node A   X   Node B
```

The nodes cannot communicate because of a network failure.

Suppose a client writes new data to Node A.

Node B cannot immediately receive the update.

The system must choose what to do with reads reaching Node B.

---

## CP System

A CP system chooses:

- Consistency
- Partition tolerance

During a partition, some requests may be rejected or delayed to avoid returning stale data.

```text
Partition occurs
      |
      v
Reject some requests
      |
      v
Preserve consistency
```

Examples commonly associated with configurable or CP-oriented behavior include systems using strong quorum semantics.

---

## AP System

An AP system chooses:

- Availability
- Partition tolerance

During a partition, nodes continue responding even if some responses may contain stale data.

```text
Partition occurs
      |
      v
Continue serving requests
      |
      v
Reconcile data later
```

This often uses eventual consistency.

---

## What About CA?

A system can provide consistency and availability when there is no partition.

However, in a genuinely distributed system, network partitions are possible.

Therefore, the important CAP decision is generally:

```text
When partition happens:
Choose C or A
```

---

## CAP Is About Partitions

A common misunderstanding is that a system permanently chooses only two properties.

CAP specifically describes behavior **during a network partition**.

When no partition exists, a distributed system may provide both strong consistency and availability.

---

## Eventual Consistency

In an eventually consistent system, replicas may temporarily hold different values, but converge over time if no new writes occur.

Example:

```text
Time T1:
Replica A = 10
Replica B = 9

Later:
Replica A = 10
Replica B = 10
```

---

## CAP Example

Imagine a banking balance system.

During a partition, returning an old balance could allow incorrect transactions.

Such a system may prefer consistency over availability for critical operations.

A social-media "like" count may instead remain available and tolerate temporary inconsistency.

---

## Interview Questions

1. What is the CAP theorem?
2. What does consistency mean in CAP?
3. What does availability mean in CAP?
4. What is partition tolerance?
5. What is a CP system?
6. What is an AP system?
7. Why is partition tolerance important in distributed systems?
8. Can a distributed system be CA?
9. What is eventual consistency?
10. Why is CAP frequently misunderstood?

---

## Key Takeaways

- CAP applies to distributed systems during network partitions.
- Consistency means reads observe the latest successful write or fail.
- Availability means non-failing nodes continue responding.
- Partition tolerance means the system handles network splits.
- During a partition, a system must trade off consistency against availability.
- CP systems may reject requests to protect correctness.
- AP systems may serve stale data to remain available.
