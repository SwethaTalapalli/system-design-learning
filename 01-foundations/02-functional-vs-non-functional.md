# Functional vs Non-Functional Requirements

## Definition

Requirements describe what a system should do and how well it should perform.

They are mainly divided into:

- Functional Requirements
- Non-Functional Requirements

---

## Functional Requirements

Functional requirements describe the features and behaviors of the system.

They answer:

> What should the system do?

### Example: URL Shortener

Functional requirements may include:

- User can submit a long URL.
- System generates a short URL.
- User can access the original URL using the short URL.
- User can optionally set an expiration date.
- User can view basic analytics.

### Example: Food Delivery App

- User can search for restaurants.
- User can add food items to cart.
- User can place an order.
- User can make payment.
- User can track delivery status.

---

## Non-Functional Requirements

Non-functional requirements describe the quality attributes and constraints of the system.

They answer:

> How well should the system work?

Examples include:

- Scalability
- Availability
- Reliability
- Performance
- Low latency
- Security
- Durability
- Fault tolerance
- Maintainability

---

## Functional vs Non-Functional Requirements

| Functional Requirements | Non-Functional Requirements |
|---|---|
| Describe system features | Describe system quality |
| What the system does | How well the system does it |
| User actions and business logic | Performance and operational expectations |
| Example: create an order | Example: support 1M users |
| Example: send a message | Example: message delivery under 200 ms |

---

## Example: WhatsApp

### Functional Requirements

- User can send messages.
- User can receive messages.
- User can create groups.
- User can send images and videos.
- User can see message delivery status.

### Non-Functional Requirements

- Messages should have low latency.
- System should be highly available.
- Messages should not be lost.
- System should support millions of concurrent users.
- Communication should be secure.

---

## Why Requirements Matter in System Design

Requirements influence almost every architecture decision.

For example:

If the requirement is:

> Support 10 million users

You need to think about:

- Horizontal scaling
- Load balancing
- Database scaling
- Caching

If the requirement is:

> Messages must never be lost

You need to think about:

- Durable storage
- Replication
- Message queues
- Retry mechanisms

---

## What to Ask During a System Design Interview

Before designing the system, clarify the requirements.

### Functional Questions

Ask questions such as:

- What are the main features?
- Who are the users?
- What operations should users perform?
- Are there any features we can exclude?

### Non-Functional Questions

Ask:

- How many users should we support?
- What is the expected traffic?
- Is low latency important?
- Is strong consistency required?
- What availability target is expected?
- How durable should the data be?

---

## Example Interview Conversation

Suppose the interviewer says:

> Design a URL shortener.

You can ask:

### Functional

- Should users be able to create short URLs?
- Should custom aliases be supported?
- Should links expire?
- Do we need analytics?

### Non-Functional

- How many URLs are created per day?
- How many redirects happen per second?
- What latency is acceptable?
- Should the system be highly available?
- How long should URLs be stored?

---

## Common Mistake

A common mistake is immediately drawing architecture before clarifying requirements.

Instead follow:

Requirements  
↓  
Scale  
↓  
Constraints  
↓  
Architecture

---

## Interview Questions

1. What is the difference between functional and non-functional requirements?
2. Why should requirements be clarified before designing a system?
3. Give examples of non-functional requirements.
4. How do non-functional requirements influence architecture?
5. What questions would you ask before designing WhatsApp?
6. What questions would you ask before designing a URL shortener?

---

## Key Takeaways

- Functional requirements describe what the system should do.
- Non-functional requirements describe how well the system should perform.
- Always clarify requirements before designing the architecture.
- Functional requirements define features.
- Non-functional requirements drive scalability, reliability, latency, consistency, and availability decisions.