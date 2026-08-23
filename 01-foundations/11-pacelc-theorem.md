# PACELC Theorem

## Definition

PACELC extends the CAP theorem by explaining trade-offs both during network partitions and during normal operation.

PACELC stands for:

```text
If Partition (P): choose Availability (A) or Consistency (C)
Else (E): choose Latency (L) or Consistency (C)
```

---

## Why PACELC Is Needed

CAP focuses mainly on what happens when a network partition occurs.

But partitions are relatively uncommon compared with normal system operation.

Even when there is no partition, distributed systems must make trade-offs between:

- Strong consistency
- Low latency

PACELC captures this additional decision.

---

## PACELC Structure

```text
Partition occurs?

Yes:
Choose Availability or Consistency

No:
Choose Latency or Consistency
```

---

## During a Partition

The system chooses between:

### Availability

Continue responding even if some data is stale.

### Consistency

Delay or reject some requests until consistency can be guaranteed.

This corresponds to the CAP trade-off.

---

## During Normal Operation

When there is no partition, the system may choose between:

### Low Latency

Respond quickly, possibly before all replicas confirm the operation.

### Strong Consistency

Wait for coordination or acknowledgements from replicas before responding.

This may increase latency.

---

## Example

Suppose data is replicated across regions:

```text
India Region <----> Europe Region <----> US Region
```

For a strongly consistent write, the system may wait for remote replicas.

That improves consistency but increases response latency because of geographic distance.

Alternatively, it may acknowledge the local write immediately and replicate later.

That reduces latency but may temporarily weaken consistency.

---

## Common PACELC Classifications

Systems can be described conceptually as:

- PA/EL — prefer availability during partitions and latency otherwise
- PA/EC — prefer availability during partitions and consistency otherwise
- PC/EL — prefer consistency during partitions and latency otherwise
- PC/EC — prefer consistency during partitions and consistency otherwise

Actual databases may support configurable consistency, so classifications are often simplified descriptions rather than absolute rules.

---

## CAP vs PACELC

| CAP | PACELC |
|---|---|
| Focuses on network partitions | Covers partitions and normal operation |
| Trade-off: Consistency vs Availability | Adds Latency vs Consistency |
| Useful foundational model | More realistic for practical systems |

---

## Interview Questions

1. What is PACELC?
2. How does PACELC extend CAP?
3. What does the "ELC" part mean?
4. Why does strong consistency increase latency?
5. How does cross-region replication affect PACELC trade-offs?
6. What does PA/EL mean?
7. Can a database have configurable PACELC behavior?
8. Why is PACELC more practical than CAP alone?
9. How does quorum replication affect latency and consistency?
10. When would you choose consistency over latency?

---

## Key Takeaways

- PACELC extends CAP beyond partition scenarios.
- During a partition, systems trade availability against consistency.
- During normal operation, systems often trade latency against consistency.
- Strong consistency commonly requires additional coordination.
- Cross-region coordination increases latency.
- PACELC is useful when discussing real-world distributed database design.
