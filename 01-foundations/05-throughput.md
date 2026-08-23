# Throughput

## Definition

Throughput is the amount of work a system can complete within a given period of time.

In simple terms, throughput answers:

**How much work can the system process?**

Common measurements include:

- Requests per second (RPS)
- Transactions per second (TPS)
- Messages per second
- Jobs per minute
- Megabytes per second (MB/s)

---

## Why Throughput Matters

A system may respond quickly for one user but fail when thousands of users send requests at the same time.

Throughput helps determine whether a system can handle the required workload.

It matters for:

- High-traffic APIs
- Payment systems
- Streaming systems
- Message queues
- Databases
- Batch-processing systems
- Data pipelines

---

## Example

Suppose an API can process:

```text
10,000 requests in 10 seconds
```

Then:

```text
Throughput = 10,000 / 10
           = 1,000 requests per second
```

---

## Throughput in a Distributed System

```text
                  Load Balancer
                /      |       \
               v       v        v
            Server 1 Server 2 Server 3
```

If each server can process 1,000 requests per second, the theoretical application throughput may be approximately:

```text
3 × 1,000 = 3,000 requests per second
```

In practice, shared dependencies may reduce this number.

---

## Factors That Affect Throughput

- CPU capacity
- Memory
- Disk I/O
- Network bandwidth
- Database capacity
- Lock contention
- Number of workers
- Queue capacity
- External service limits
- Request complexity

---

## Ways to Improve Throughput

- Add more application servers
- Use load balancing
- Increase worker count
- Batch operations
- Use asynchronous processing
- Use caching
- Optimize database access
- Partition workloads
- Use message queues
- Remove bottlenecks

---

## Latency vs Throughput

| Latency | Throughput |
|---|---|
| Time taken per request | Work completed per unit time |
| Measured in ms or seconds | Measured in RPS, TPS, MB/s, etc. |
| Focuses on responsiveness | Focuses on capacity |
| Lower is generally better | Higher is generally better |

---

## Example of the Trade-off

Batching database writes can increase throughput.

Instead of writing one row at a time:

```text
Write 1
Write 2
Write 3
...
```

A system may combine them:

```text
Batch Write: 100 records
```

This can improve throughput but may increase latency because individual requests wait for the batch to fill.

---

## Throughput and Bottlenecks

Increasing the number of application servers does not guarantee higher throughput.

Example:

```text
        App Servers
       /    |     \
      v     v      v
        Database
```

If the database can process only 2,000 queries per second, it may limit the entire system.

The slowest constrained component often determines overall throughput.

---

## Backpressure

Backpressure is a mechanism that prevents producers from overwhelming consumers.

Example:

```text
Producer -> Queue -> Consumer
```

If the producer generates 10,000 messages/sec but the consumer handles only 5,000 messages/sec, the queue will continuously grow unless the system slows the producer, adds consumers, or rejects work.

---

## Interview Questions

1. What is throughput?
2. How is throughput measured?
3. What is the difference between latency and throughput?
4. How can horizontal scaling improve throughput?
5. What factors limit throughput?
6. How can batching improve throughput?
7. What is backpressure?
8. Can high throughput coexist with high latency?
9. How would you increase the throughput of a message-processing system?
10. Why may adding more servers fail to improve throughput?

---

## Key Takeaways

- Throughput measures how much work a system processes over time.
- High throughput is important for high-volume systems.
- CPU, network, storage, databases, and downstream services may limit throughput.
- Horizontal scaling, batching, caching, and asynchronous processing can improve throughput.
- The system's bottleneck often determines its maximum throughput.
- Throughput and latency should be considered together.
