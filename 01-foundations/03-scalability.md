# Scalability

## Definition

Scalability is the ability of a system to handle increasing amounts of traffic, users, requests, or data without a major drop in performance.

A scalable system should be able to grow as demand increases.

---

## Why Scalability Matters

A system may work well for 1,000 users but fail when the number of users grows to 1 million.

Scalability helps the system handle:

- More users
- More requests
- More stored data
- Higher traffic
- Future growth

---

## Types of Scalability

### 1. Vertical Scaling

Vertical scaling means increasing the resources of a single machine.

This is also called **scaling up**.

Example:

```text
Before:
4 CPU
8 GB RAM

After:
16 CPU
64 GB RAM
```

#### Advantages

- Simple to implement
- No major architecture change
- Easier to manage initially

#### Disadvantages

- Hardware has a maximum limit
- Can become expensive
- May create a single point of failure

---

### 2. Horizontal Scaling

Horizontal scaling means adding more machines or servers.

This is also called **scaling out**.

Example:

```text
             Load Balancer
            /      |      \
           v       v       v
       Server 1 Server 2 Server 3
```

#### Advantages

- Can handle much larger traffic
- Better fault tolerance
- Easier to continue scaling
- Common in distributed systems

#### Disadvantages

- More complex
- Requires load balancing
- Data consistency becomes harder
- Session management can become difficult

---

## Vertical vs Horizontal Scaling

| Vertical Scaling | Horizontal Scaling |
|---|---|
| Increase machine capacity | Add more machines |
| Scale up | Scale out |
| Simpler | More complex |
| Hardware limit exists | Can scale much further |
| Possible single point of failure | Better fault tolerance |
| Good for smaller systems | Preferred for large systems |

---

## Example

Imagine an e-commerce application.

Initially:

```text
Users
  |
  v
Application Server
  |
  v
Database
```

As traffic increases, one application server may no longer be enough.

We can horizontally scale it:

```text
                Load Balancer
              /      |       \
             v       v        v
          App 1    App 2    App 3
              \      |      /
                   Database
```

Now requests can be distributed across multiple application servers.

---

## What Components Can Be Scaled?

Scalability is not only about application servers.

Different parts of the system may need independent scaling:

- Application servers
- Databases
- Caches
- Message queues
- Storage
- Search systems
- Background workers

---

## Stateless Applications and Scalability

Stateless application servers are easier to horizontally scale.

A stateless server does not depend on locally stored user session information.

Example:

```text
             Load Balancer
            /             \
           v               v
       Server 1         Server 2
```

Any request can be sent to either server.

If session information is stored only inside Server 1, routing requests to Server 2 becomes more difficult.

This is why shared session stores or stateless authentication are commonly used in scalable architectures.

---

## Bottlenecks

Adding more application servers does not automatically make the entire system scalable.

Example:

```text
           Load Balancer
          /      |      \
       App 1   App 2   App 3
          \      |      /
             Database
```

If all application servers depend on one overloaded database, the database becomes the bottleneck.

So scalability requires identifying and removing bottlenecks across the complete system.

---

## Common Techniques Used for Scalability

- Horizontal scaling
- Load balancing
- Caching
- Database replication
- Database sharding
- Content Delivery Networks (CDNs)
- Message queues
- Asynchronous processing
- Auto-scaling

---

## Scalability vs Performance

### Performance

**How fast does the system work at the current load?**

### Scalability

**How well does the system continue working as load increases?**

Example:

A system may respond in **50 ms** for 100 users.

If response time becomes **5 seconds** for 100,000 users, the system may have good initial performance but poor scalability.

---

## Scalability vs Availability

### Scalability

Can the system handle increasing load?

### Availability

Is the system accessible when users need it?

A system can be scalable but still have poor availability.

---

## Trade-offs

Horizontal scaling can introduce:

- Distributed data
- Network communication
- Consistency problems
- More infrastructure
- Increased operational complexity
- Higher cost

The goal is not to scale everything immediately.

The goal is to scale based on actual system requirements.

---

## Interview Questions

1. What is scalability?
2. What is the difference between vertical and horizontal scaling?
3. Why is horizontal scaling preferred for large distributed systems?
4. What are the disadvantages of horizontal scaling?
5. How does stateless architecture help scalability?
6. What is a bottleneck?
7. Does adding more servers always improve scalability?
8. What components can become scalability bottlenecks?
9. What is the difference between scalability and performance?
10. How would you scale an application from 1,000 users to 1 million users?

---

## Key Takeaways

- Scalability is the ability of a system to handle growth.
- Vertical scaling increases the capacity of one machine.
- Horizontal scaling adds more machines.
- Horizontal scaling is generally preferred for large distributed systems.
- Stateless services are easier to horizontally scale.
- Scaling application servers alone may not be enough.
- Databases, caches, queues, and storage can also become bottlenecks.
- Scalability involves trade-offs between complexity, performance, reliability, and cost.
