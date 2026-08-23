# Redundancy

## Definition

Redundancy means having additional components, copies, or resources so that the system can continue operating if one component fails.

In simple terms:

**Do not depend on only one critical component.**

---

## Why Redundancy Matters

Hardware, networks, software, and cloud infrastructure can fail.

Redundancy reduces the impact of those failures.

It improves:

- Availability
- Fault tolerance
- Reliability
- Disaster recovery

---

## Basic Example

Without redundancy:

```text
Users
  |
  v
Server 1
```

With redundancy:

```text
             Load Balancer
            /             \
           v               v
       Server 1         Server 2
```

If Server 1 fails, Server 2 can continue serving traffic.

---

## Types of Redundancy

### Compute Redundancy

Run multiple application instances.

```text
App 1
App 2
App 3
```

### Database Redundancy

Maintain replicas of database data.

```text
Primary DB
   |
   +----> Replica 1
   +----> Replica 2
```

### Storage Redundancy

Keep multiple copies of data across disks or nodes.

### Network Redundancy

Use multiple network paths or providers.

### Geographic Redundancy

Deploy infrastructure across multiple zones or regions.

---

## Active-Active Redundancy

Multiple components actively serve traffic.

```text
             Traffic
            /       \
           v         v
       Node A      Node B
```

Benefits:

- Better resource utilization
- Fast failover
- Higher availability

Challenges:

- Synchronization
- Consistency
- Routing complexity

---

## Active-Passive Redundancy

One component serves traffic while another waits as standby.

```text
Active Node   -> Serving traffic
Passive Node  -> Standby
```

If the active node fails, the passive node takes over.

Benefits:

- Simpler consistency model

Challenges:

- Standby resources may be underused
- Failover may take time

---

## N+1 Redundancy

N+1 means having one additional component beyond what is required for normal operation.

Example:

If 3 servers are needed to handle traffic:

```text
Required = 3
Provisioned = 4
```

The extra server provides capacity if one server fails.

---

## Redundancy vs Replication

Redundancy is the broader concept of having backup capacity or duplicate components.

Replication specifically refers to maintaining copies of data or state.

Database replication is one form of redundancy.

---

## Redundancy vs Backup

Redundancy helps the system continue operating during failures.

Backups are mainly used to restore lost or corrupted data.

A replica should not always be treated as a backup because accidental deletion or corruption may be replicated too.

---

## Trade-offs

Redundancy increases:

- Cost
- Infrastructure usage
- Operational complexity
- Synchronization complexity

Too little redundancy creates risk.

Too much redundancy may waste resources.

The right amount depends on business requirements and failure tolerance.

---

## Interview Questions

1. What is redundancy?
2. How does redundancy improve availability?
3. What is active-active redundancy?
4. What is active-passive redundancy?
5. What is N+1 redundancy?
6. What is the difference between redundancy and replication?
7. What is the difference between redundancy and backup?
8. Why should replicas not be treated as the only backup?
9. How does multi-region deployment provide redundancy?
10. What are the trade-offs of redundancy?

---

## Key Takeaways

- Redundancy adds backup capacity or duplicate components.
- It reduces dependence on individual components.
- Compute, databases, storage, networks, zones, and regions can all be redundant.
- Active-active and active-passive are common redundancy models.
- Replication is one type of redundancy.
- Backups and redundancy solve different problems.
- Redundancy improves resilience but adds cost and complexity.
