# Back-of-the-Envelope Estimation

## Definition

Back-of-the-envelope estimation is a quick way to approximate system requirements using simple assumptions and arithmetic.

It helps estimate:

- Traffic
- Storage
- Bandwidth
- Memory
- Number of servers
- Cache size

The goal is not perfect accuracy.

The goal is to determine the approximate scale of the system.

---

## Why It Matters in System Design

Before designing a system, you should understand whether it needs to handle:

- 100 requests per second
- 10,000 requests per second
- 1 million requests per second

The architecture can change significantly depending on scale.

---

## Useful Time Approximations

```text
1 minute  = 60 seconds
1 hour    = 3,600 seconds
1 day     ≈ 86,400 seconds ≈ 100,000 seconds
1 month   ≈ 2.6 million seconds
1 year    ≈ 31.5 million seconds
```

For interviews, rounded values often make calculations easier.

---

## Useful Storage Approximations

```text
1 KB ≈ 1,000 bytes
1 MB ≈ 1,000 KB
1 GB ≈ 1,000 MB
1 TB ≈ 1,000 GB
1 PB ≈ 1,000 TB
```

---

## Estimating Requests Per Second

Suppose an application has:

```text
10 million daily active users
20 requests per user per day
```

Daily requests:

```text
10,000,000 × 20
= 200,000,000 requests/day
```

Average RPS:

```text
200,000,000 / 86,400
≈ 2,315 requests/sec
```

Round to:

```text
≈ 2,300 RPS average
```

---

## Peak Traffic

Traffic is rarely evenly distributed.

A common interview assumption is:

```text
Peak traffic = 2× to 5× average traffic
```

If average traffic is 2,300 RPS and peak factor is 4:

```text
Peak RPS ≈ 9,200
```

---

## Estimating Storage

Suppose the system stores:

```text
1 million new records per day
Each record = 2 KB
```

Daily storage:

```text
1,000,000 × 2 KB
= 2 GB/day
```

Yearly storage:

```text
2 GB × 365
≈ 730 GB/year
```

Add extra capacity for:

- Replication
- Indexes
- Metadata
- Backups

---

## Estimating Bandwidth

Suppose:

```text
10,000 requests/sec
Average response size = 100 KB
```

Bandwidth:

```text
10,000 × 100 KB
= 1,000,000 KB/sec
≈ 1 GB/sec
```

In bits:

```text
1 GB/sec × 8
≈ 8 Gbps
```

---

## Estimating Cache Size

Suppose:

```text
100 million objects
20% of objects receive 80% of reads
Each object = 1 KB
```

Caching the hot 20%:

```text
20 million × 1 KB
≈ 20 GB
```

With overhead, you may provision significantly more.

---

## Estimating Number of Servers

Suppose:

```text
Peak traffic = 50,000 RPS
One server handles = 2,500 RPS
```

Servers required:

```text
50,000 / 2,500
= 20 servers
```

Then add headroom for:

- Failures
- Traffic spikes
- Deployments
- Capacity growth

---

## Recommended Estimation Flow

1. Estimate users.
2. Estimate actions per user.
3. Calculate average RPS.
4. Estimate peak RPS.
5. Estimate request/response size.
6. Estimate bandwidth.
7. Estimate storage growth.
8. Estimate cache requirements.
9. Estimate machine count if needed.
10. State assumptions clearly.

---

## Interview Questions

1. Why do system design interviews use back-of-the-envelope estimates?
2. How do you calculate RPS from daily requests?
3. How do you estimate peak traffic?
4. How do you estimate storage growth?
5. How do you estimate bandwidth?
6. What assumptions should you state explicitly?
7. Why is exact precision unnecessary?
8. How do replication and indexes affect storage estimates?
9. How would you estimate cache size?
10. How do estimates influence architecture decisions?

---

## Key Takeaways

- Back-of-the-envelope estimates help identify system scale quickly.
- Use rounded values and clear assumptions.
- Calculate average and peak traffic separately.
- Estimate storage, bandwidth, cache, and server capacity when relevant.
- Precision is less important than correct order of magnitude and reasoning.
- Estimates should guide architecture decisions, not become an unnecessary math exercise.
