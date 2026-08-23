# Reliability

## Definition

Reliability is the ability of a system to perform its intended function correctly and consistently over time.

A reliable system should:

- Produce correct results
- Avoid unexpected failures
- Preserve data correctly
- Behave predictably

---

## Why Reliability Matters

A system that is available but frequently returns incorrect results is not reliable.

Reliability is especially important for:

- Financial systems
- Healthcare systems
- Storage systems
- Payment platforms
- Distributed databases
- Mission-critical applications

---

## Example

Consider a payment service.

A reliable payment service should ensure that:

- A payment is not charged twice
- Completed transactions are not lost
- Failed transactions are handled correctly
- Data remains consistent

---

## Reliability vs Availability

| Reliability | Availability |
|---|---|
| Focuses on correct operation | Focuses on whether the service is accessible |
| Avoids failures | Minimizes downtime |
| Measures consistency over time | Measures uptime percentage |
| Concerned with correctness | Concerned with accessibility |

A system may be available but unreliable if it returns errors or incorrect data.

---

## Common Reliability Techniques

- Replication
- Redundancy
- Checksums
- Retries
- Timeouts
- Idempotency
- Data validation
- Transactions
- Durable storage
- Backups
- Monitoring
- Graceful degradation

---

## Retries

Retries help recover from temporary failures.

```text
Request
  |
  v
Service Failure
  |
  v
Retry
```

Retries should be used carefully because excessive retries may overload a failing service.

Common techniques include:

- Exponential backoff
- Jitter
- Retry limits

---

## Idempotency

An idempotent operation can be repeated without causing unintended additional effects.

Example:

A payment API may accept an idempotency key so that retrying the same request does not charge the user twice.

---

## Mean Time Between Failures

MTBF measures the average operating time between system failures.

```text
MTBF = Total Operating Time / Number of Failures
```

Higher MTBF generally indicates greater reliability.

---

## Mean Time to Repair

MTTR measures how quickly a system recovers after a failure.

```text
MTTR = Total Repair Time / Number of Failures
```

Lower MTTR improves operational resilience and availability.

---

## Reliability in Distributed Systems

Distributed systems experience failures such as:

- Network partitions
- Node crashes
- Message duplication
- Message loss
- Partial failures
- Clock differences
- Dependency failures

Reliable distributed systems assume failures can happen and design mechanisms to recover safely.

---

## Graceful Degradation

A reliable system does not necessarily have to provide every feature during a failure.

Example:

An e-commerce site may temporarily disable recommendations while keeping product search and checkout available.

---

## Interview Questions

1. What is reliability?
2. How is reliability different from availability?
3. What is MTBF?
4. What is MTTR?
5. How do retries improve reliability?
6. What is exponential backoff?
7. What is idempotency?
8. How do you avoid duplicate operations when retrying requests?
9. What is graceful degradation?
10. How would you improve the reliability of a payment service?

---

## Key Takeaways

- Reliability means a system operates correctly and consistently over time.
- High availability does not automatically mean high reliability.
- Retries, idempotency, replication, validation, and durable storage improve reliability.
- Distributed systems must be designed for partial failures.
- MTBF and MTTR are useful reliability metrics.
- Graceful degradation allows critical functionality to remain usable during failures.
