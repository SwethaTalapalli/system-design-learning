# Latency

## Definition

Latency is the amount of time it takes for a request to travel through a system and receive a response.

In simple terms, latency answers:

**How long does one operation take?**

Latency is usually measured in:

- Nanoseconds (ns)
- Microseconds (µs)
- Milliseconds (ms)
- Seconds (s)

---

## Why Latency Matters

Users expect applications to respond quickly.

High latency can make a system feel slow even when it is able to handle a large number of requests.

Latency affects:

- Page load time
- API response time
- Database queries
- Search results
- Real-time applications
- Video calls
- Gaming
- Financial systems

---

## Example

Suppose a user sends a request to an application:

```text
User
  |
  v
Load Balancer
  |
  v
Application Server
  |
  v
Database
  |
  v
Response
```

The total latency may include:

```text
Network latency      = 20 ms
Application logic    = 10 ms
Database query       = 40 ms
Serialization        = 5 ms
---------------------------
Total latency        = 75 ms
```

---

## Types of Latency

### Network Latency

Time required for data to travel across the network.

### Processing Latency

Time spent executing application logic.

### Database Latency

Time spent reading or writing data in a database.

### Queueing Latency

Time a request waits before being processed.

### Disk Latency

Time required to read or write data from storage.

---

## Common Causes of High Latency

- Long network distance
- Slow database queries
- Too many service calls
- Disk I/O
- CPU contention
- Lock contention
- Large payloads
- Cache misses
- Queue buildup
- Third-party API delays

---

## Ways to Reduce Latency

- Use caching
- Use a CDN
- Optimize database queries
- Add database indexes
- Reduce unnecessary network calls
- Keep services geographically close to users
- Use connection pooling
- Compress payloads
- Process work asynchronously when possible
- Avoid unnecessary serialization/deserialization

---

## Percentile Latency

Average latency alone may hide slow requests.

Systems commonly track percentiles such as:

- P50
- P90
- P95
- P99
- P99.9

Example:

```text
P50 = 80 ms
P95 = 200 ms
P99 = 800 ms
```

This means 99% of requests complete within 800 ms.

P99 is especially important because it highlights tail latency.

---

## Latency vs Throughput

### Latency

How long does one request take?

### Throughput

How many requests can the system process in a period of time?

A system can have:

- Low latency but low throughput
- High throughput but high latency
- Both low latency and high throughput

---

## Latency vs Response Time

Latency is often used interchangeably with response time, but they can be slightly different.

- **Latency** may refer to delay before useful work or transfer begins.
- **Response time** usually refers to total time from request to final response.

In system design interviews, latency commonly means overall request delay.

---

## Trade-offs

Reducing latency may require:

- More caching
- More memory
- Replication closer to users
- Additional infrastructure
- Increased cost
- More complex consistency handling

---

## Interview Questions

1. What is latency?
2. What causes high latency?
3. What is P99 latency?
4. Why is average latency not always enough?
5. How does caching reduce latency?
6. How does a CDN reduce latency?
7. What is the difference between latency and throughput?
8. How would you debug increasing API latency?
9. How can database latency be reduced?
10. Why does geographic distance affect latency?

---

## Key Takeaways

- Latency measures how long an operation takes.
- Low latency improves user experience.
- Network, application, database, and queueing delays contribute to total latency.
- Percentile metrics such as P95 and P99 are more informative than averages alone.
- Caching, CDNs, optimized queries, and fewer network calls can reduce latency.
- Latency and throughput are related but measure different system characteristics.
