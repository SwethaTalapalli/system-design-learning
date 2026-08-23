# Availability

## Definition

Availability is the percentage of time a system is operational and accessible to users.

In simple terms, availability answers:

**Is the system available when users need it?**

---

## Availability Formula

```text
Availability = Uptime / Total Time × 100
```

Example:

If a service is available for 99 hours out of 100 hours:

```text
Availability = 99 / 100 × 100
             = 99%
```

---

## Common Availability Targets

| Availability | Approximate Downtime per Year |
|---|---:|
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.99% | 52.6 minutes |
| 99.999% | 5.26 minutes |

Higher availability usually requires more redundancy and cost.

---

## Why Availability Matters

Availability is critical for systems such as:

- Banking
- Payments
- Healthcare
- E-commerce
- Cloud platforms
- Messaging systems
- Emergency services

Downtime can cause:

- Lost revenue
- Poor user experience
- Data loss
- SLA violations
- Reputation damage

---

## High Availability Architecture

A single server creates risk:

```text
Users
  |
  v
Server
```

If the server fails, the application becomes unavailable.

A highly available design introduces redundancy:

```text
             Load Balancer
            /             \
           v               v
       Server 1         Server 2
```

If one server fails, traffic can be routed to another.

---

## Techniques to Improve Availability

- Redundant servers
- Load balancing
- Health checks
- Automatic failover
- Database replication
- Multi-zone deployment
- Multi-region deployment
- Backups
- Auto-scaling
- Disaster recovery
- Monitoring and alerting

---

## Active-Active Architecture

Multiple instances serve traffic simultaneously.

```text
Users
  |
  v
Load Balancer
 /         \
v           v
Node A    Node B
```

Advantages:

- Better resource utilization
- Fast failover
- Higher availability

Disadvantages:

- More complex data consistency
- Higher infrastructure cost

---

## Active-Passive Architecture

One instance handles traffic while another waits as backup.

```text
Active Node ---> Traffic
Passive Node -> Standby
```

If the active node fails, the passive node takes over.

---

## Availability vs Reliability

### Availability

Is the system accessible when needed?

### Reliability

Does the system continue to operate correctly over time?

A system may recover quickly from frequent failures and therefore have high availability, but still have lower reliability.

---

## Availability vs Fault Tolerance

Availability focuses on minimizing downtime.

Fault tolerance focuses on continuing operation even when individual components fail.

Fault tolerance is one technique used to improve availability.

---

## SLA, SLO, and SLI

### SLI

Service Level Indicator — an actual measured metric.

Example:

```text
99.96% successful requests
```

### SLO

Service Level Objective — an internal target.

Example:

```text
Target availability = 99.95%
```

### SLA

Service Level Agreement — a contractual commitment to customers.

---

## Interview Questions

1. What is availability?
2. How is availability calculated?
3. What does 99.99% availability mean?
4. How can redundancy improve availability?
5. What is active-active architecture?
6. What is active-passive architecture?
7. What is failover?
8. What is the difference between availability and reliability?
9. What is the difference between an SLA, SLO, and SLI?
10. How would you design a highly available web application?

---

## Key Takeaways

- Availability measures how often a system is accessible and operational.
- Higher availability usually requires redundancy.
- Load balancing, replication, failover, and multi-zone deployment improve availability.
- A single point of failure can reduce availability.
- Fault tolerance contributes to high availability.
- SLA, SLO, and SLI are commonly used to define and measure service targets.
