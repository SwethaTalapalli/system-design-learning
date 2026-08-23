# Stateless vs Stateful Systems

## Definition

The difference between stateless and stateful systems depends on whether a server stores client-specific state between requests.

---

## Stateless System

A stateless server does not store client session information locally between requests.

Each request contains everything needed for the server to process it.

Example:

```text
Request 1 -> Server 1
Request 2 -> Server 2
Request 3 -> Server 3
```

Any server can process any request.

---

## Stateful System

A stateful server stores information about a client or session between requests.

Example:

```text
User Session
     |
     v
  Server 1
```

Future requests may need to return to Server 1 because the session state exists there.

---

## Stateless Example

A REST API using JWT authentication may receive:

```text
Authorization: Bearer <token>
```

The token contains or identifies the information needed to authenticate the request.

The application server does not need to store session state locally.

---

## Stateful Example

A traditional web application may store session data in server memory:

```text
Server 1
Session ID -> User 123
```

If the next request reaches Server 2, Server 2 may not know the session.

---

## Comparison

| Stateless | Stateful |
|---|---|
| Does not store local session state | Stores session or application state |
| Easier to horizontally scale | Scaling can be more complex |
| Any server can handle a request | Requests may depend on a specific server |
| Better for elastic infrastructure | Useful when ongoing context is required |
| Failover is simpler | State recovery may be required |

---

## Sticky Sessions

Sticky sessions route requests from the same user to the same server.

```text
User A -> Server 1
User A -> Server 1
User A -> Server 1
```

This can support stateful servers but reduces flexibility.

Problems include:

- Uneven load distribution
- Harder failover
- Reduced scalability

---

## Shared Session Store

Instead of storing session state inside one application server, it can be stored externally.

```text
              Load Balancer
             /            \
        Server 1        Server 2
             \            /
              Shared Redis
```

This makes application servers effectively stateless while preserving session data.

---

## When Stateful Systems Are Useful

Stateful behavior may be appropriate for:

- Databases
- Multiplayer game sessions
- Stateful streaming
- Long-running workflows
- WebSocket connections
- Stateful computation

---

## Interview Questions

1. What is a stateless system?
2. What is a stateful system?
3. Why are stateless services easier to scale?
4. What are sticky sessions?
5. What problems do sticky sessions create?
6. How can Redis help make application servers stateless?
7. Are databases stateless or stateful?
8. How does stateless architecture improve failover?
9. Can WebSocket systems be stateful?
10. When would you intentionally choose a stateful design?

---

## Key Takeaways

- Stateless servers do not keep client-specific session state locally.
- Stateful servers remember information across requests.
- Stateless services are generally easier to horizontally scale.
- Sticky sessions can support stateful architectures but reduce flexibility.
- Shared stores such as Redis can separate session state from application servers.
- Many real systems combine stateless application layers with stateful data stores.
