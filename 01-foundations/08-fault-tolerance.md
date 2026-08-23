# Fault Tolerance

## Definition

Fault tolerance is the ability of a system to continue operating correctly even when one or more components fail.

The goal is to prevent individual failures from bringing down the entire system.

---

## Why Fault Tolerance Matters

Failures are unavoidable in distributed systems.

Possible failures include:

- Server crashes
- Disk failures
- Network failures
- Database failures
- Availability-zone outages
- Dependency failures

A fault-tolerant system expects failures and continues serving users whenever possible.

---

## Example

Without fault tolerance:

```text
Users
  |
  v
Single Server
```

If the server fails, the service is unavailable.

With fault tolerance:

```text
             Load Balancer
            /             \
           v               v
       Server 1         Server 2
```

If Server 1 fails, Server 2 can continue handling traffic.

---

## Fault Tolerance Techniques

- Redundancy
- Replication
- Failover
- Load balancing
- Multi-zone deployment
- Multi-region deployment
- Retry mechanisms
- Circuit breakers
- Data backups
- Health checks
- Quorum-based systems

---

## Failover

Failover is the process of switching to a healthy backup component after the primary component fails.

```text
Primary Database
       X
       |
       v
Replica Database becomes Primary
```

Failover may be:

- Manual
- Automatic

Automatic failover generally reduces downtime.

---

## Circuit Breaker

A circuit breaker prevents repeated calls to a failing service.

States commonly include:

```text
Closed -> Open -> Half-Open -> Closed
```

This helps prevent cascading failures.

---

## Fault Tolerance vs High Availability

### High Availability

Focuses on minimizing downtime.

### Fault Tolerance

Focuses on continuing operation despite failures.

A fault-tolerant design is usually highly available, but high availability may still include brief failover downtime.

---

## Fault Tolerance vs Disaster Recovery

Fault tolerance handles failures while the system is running.

Disaster recovery focuses on restoring systems after a major failure or disaster.

Examples of disaster recovery mechanisms:

- Backups
- Cross-region snapshots
- Recovery procedures
- Restore testing

---

## Trade-offs

Fault tolerance increases:

- Infrastructure cost
- Architecture complexity
- Operational overhead
- Data consistency complexity

The required level of fault tolerance should depend on business needs.

---

## Interview Questions

1. What is fault tolerance?
2. How is fault tolerance different from availability?
3. What is failover?
4. What is a circuit breaker?
5. How does redundancy improve fault tolerance?
6. What is a cascading failure?
7. Why should distributed systems assume partial failure?
8. What is the difference between fault tolerance and disaster recovery?
9. How would you make a database layer fault tolerant?
10. What are the trade-offs of fault-tolerant architecture?

---

## Key Takeaways

- Fault tolerance allows a system to continue working when components fail.
- Redundancy and replication are core fault-tolerance techniques.
- Failover moves traffic or responsibility to healthy components.
- Circuit breakers can prevent cascading failures.
- Fault tolerance improves availability but adds cost and complexity.
- Distributed systems should be designed with failure as an expected condition.
