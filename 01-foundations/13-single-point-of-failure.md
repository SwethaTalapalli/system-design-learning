# Single Point of Failure

## Definition

A Single Point of Failure (SPOF) is a component whose failure can cause an entire system or critical service to become unavailable.

---

## Example

```text
Users
  |
  v
Single Load Balancer
  |
  v
Application Servers
```

Even if multiple application servers exist, the load balancer is a single point of failure if there is only one.

If it fails, users cannot reach the application servers.

---

## Common Single Points of Failure

- Single application server
- Single load balancer
- Single database
- Single DNS provider
- Single network connection
- Single availability zone
- Single cache node
- Single message broker
- Single storage device
- Single authentication service

---

## Database SPOF Example

```text
        App 1
          \
        App 2 ---> Single Database
          /
        App 3
```

Multiple application servers do not help if the only database becomes unavailable.

---

## Removing a SPOF

Use redundancy.

Before:

```text
Application
    |
    v
Database
```

After:

```text
Application
    |
    v
Primary Database
    |
    v
Replica Database
```

With failover, the replica can replace the primary if needed.

---

## Redundant Load Balancers

```text
             Users
            /     \
           v       v
      Load Balancer A
      Load Balancer B
             |
             v
      Application Servers
```

The exact architecture may use virtual IPs, DNS, managed load balancers, or other failover mechanisms.

---

## Multi-Zone Deployment

Running all infrastructure in one availability zone can create a zone-level SPOF.

```text
Zone A
- App Servers
- Database
```

A more resilient design distributes components:

```text
Zone A             Zone B
App Servers        App Servers
DB Replica   <-->  DB Replica
```

---

## SPOF vs Bottleneck

A bottleneck limits performance or capacity.

A SPOF threatens availability.

A component may be:

- A bottleneck but not a SPOF
- A SPOF but not currently a bottleneck
- Both

---

## How to Identify SPOFs

Ask:

> If this component fails, can the system continue serving users?

Review:

- Compute
- Load balancing
- Databases
- Caches
- Queues
- DNS
- Network links
- Cloud regions/zones
- External dependencies

---

## Trade-offs

Removing every SPOF may be expensive.

Redundancy adds:

- Infrastructure cost
- Operational complexity
- Data synchronization complexity

Critical paths should receive the highest protection.

---

## Interview Questions

1. What is a single point of failure?
2. Give examples of common SPOFs.
3. How do you remove a database SPOF?
4. Can a load balancer be a SPOF?
5. How does multi-zone deployment reduce SPOFs?
6. What is the difference between a SPOF and a bottleneck?
7. Can an external API become a SPOF?
8. Is DNS a possible SPOF?
9. How would you identify SPOFs in an architecture diagram?
10. Is eliminating every SPOF always worth the cost?

---

## Key Takeaways

- A SPOF is a component whose failure can break a critical service.
- Redundancy is the primary technique for eliminating SPOFs.
- Databases, load balancers, DNS, zones, and external dependencies can all become SPOFs.
- Multiple application servers alone do not guarantee high availability.
- SPOFs should be identified across the complete request path.
- Removing SPOFs improves resilience but increases cost and complexity.
