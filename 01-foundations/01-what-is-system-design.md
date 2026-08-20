# What is System Design?

## Definition

System Design is the process of defining the architecture, components, interfaces, data flow, and infrastructure needed to build a software system.

It focuses on how different parts of a system work together to satisfy business and technical requirements.

---

## Why is System Design Important?

System Design helps us build systems that are:

- Scalable
- Reliable
- Available
- Maintainable
- Secure
- Cost-efficient

A system that works for 100 users may not work efficiently for 10 million users. Good system design helps prepare the application for growth.

---

## High-Level System Design

High-Level Design, or HLD, focuses on the overall architecture of the system.

Example:

Client → Load Balancer → Application Server → Database

It answers questions such as:

- What major components are required?
- How do the components communicate?
- Where is data stored?
- How will the system scale?

---

## Low-Level System Design

Low-Level Design, or LLD, focuses on the internal implementation of individual components.

It includes:

- Classes
- Objects
- Interfaces
- Methods
- Design patterns

Example:

For an e-commerce system, LLD may define classes such as:

- User
- Product
- Cart
- Order
- Payment

---

## HLD vs LLD

| High-Level Design | Low-Level Design |
|---|---|
| Overall architecture | Internal implementation |
| Services and components | Classes and objects |
| Databases and infrastructure | Methods and interfaces |
| Scalability and reliability | Code organization |

---

## Typical System Design Flow

During a System Design interview:

1. Understand the requirements
2. Estimate the scale
3. Identify major components
4. Define APIs
5. Choose the database
6. Design the high-level architecture
7. Identify bottlenecks
8. Improve scalability and reliability
9. Discuss trade-offs

---

## Simple Example

Suppose we are designing an online shopping application.

A very basic architecture could be:

User
  ↓
Web / Mobile App
  ↓
API Server
  ↓
Database

As traffic increases, the architecture may evolve into:

Users
  ↓
Load Balancer
  ↓
Application Servers
  ↓
Cache
  ↓
Database

---

## System Design is About Trade-offs

There is usually no single perfect architecture.

For example:

- Higher consistency may increase latency.
- More redundancy improves availability but increases cost.
- Caching improves performance but can introduce stale data.

A good system designer understands these trade-offs and chooses an appropriate solution.

---

## Interview Questions

1. What is System Design?
2. Why do we need System Design?
3. What is the difference between HLD and LLD?
4. What are the main steps in designing a system?
5. Why are trade-offs important in System Design?

---

## Key Takeaways

- System Design defines how a software system is structured.
- HLD focuses on architecture.
- LLD focuses on implementation details.
- Good design considers scalability, reliability, availability, and cost.
- System Design is primarily about making appropriate trade-offs.