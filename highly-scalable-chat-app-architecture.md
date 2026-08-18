# Highly Scalable Chat Application

A production-oriented, highly scalable realtime chat platform designed to evolve from a **modular monolith** into a **distributed microservice architecture** as scale and operational requirements increase.

The project is intentionally being built with future scalability in mind while avoiding premature microservice complexity during the initial development stages.

---

## 1. Vision

The goal is to build a large-scale chat application that can support:

- Realtime one-to-one and group messaging
- Large numbers of concurrent WebSocket connections
- Horizontal scaling across multiple application instances
- Durable message persistence
- Presence and typing indicators
- Delivery and read receipts
- Notifications
- Asynchronous background processing
- Event-driven communication
- Fault tolerance and graceful failure
- Observability and operational monitoring
- Eventual decomposition into independently deployable microservices

The architecture will start as a **modular monolith**, but its boundaries will be designed so that individual domains can later be extracted into microservices.

> **Principle:** Start simple enough to build, but architect the boundaries for the scale we eventually want.

---

# 2. Technology Stack

## Runtime

**Node.js**

Node.js is being selected instead of Bun or Deno because the project prioritizes:

- Mature production ecosystem
- Long-term ecosystem stability
- Broad library compatibility
- Excellent support for distributed systems tooling
- Strong NestJS integration
- Mature support for Redis, Kafka, PostgreSQL, OpenTelemetry, Docker, Kubernetes and AWS

## Language

**TypeScript**

TypeScript will be used throughout the backend.

Benefits:

- Strong typing
- Better domain modeling
- Safer refactoring
- Shared contracts
- Better developer experience
- Excellent NestJS integration

## Backend Framework

**NestJS**

NestJS will provide the application framework.

It gives us:

- Modular architecture
- Dependency injection
- Controllers
- Providers
- Guards
- Interceptors
- Pipes
- Exception filters
- WebSocket gateways
- Microservice abstractions
- Testing utilities

NestJS should be treated as the application framework, not as the architecture itself.

The architecture will be organized around **business domains and bounded contexts**.

---

# 3. High-Level Architecture

Initial architecture:

```text
                         ┌─────────────────────┐
                         │       Clients       │
                         │                     │
                         │ Web / Mobile / API  │
                         └──────────┬──────────┘
                                    │
                         HTTP / WebSocket
                                    │
                         ┌──────────▼──────────┐
                         │    Load Balancer     │
                         └──────────┬──────────┘
                                    │
                   ┌────────────────┼────────────────┐
                   │                │                │
                   ▼                ▼                ▼
            ┌────────────┐   ┌────────────┐   ┌────────────┐
            │ NestJS #1  │   │ NestJS #2  │   │ NestJS #3  │
            │            │   │            │   │            │
            │ HTTP API   │   │ HTTP API   │   │ HTTP API   │
            │ WebSocket  │   │ WebSocket  │   │ WebSocket  │
            └─────┬──────┘   └─────┬──────┘   └─────┬──────┘
                  │                │                │
                  └────────────────┼────────────────┘
                                   │
                      ┌────────────┴────────────┐
                      │                         │
              ┌───────▼────────┐       ┌──────▼───────┐
              │   PostgreSQL   │       │     Redis     │
              │                │       │               │
              │ Durable State  │       │ Ephemeral     │
              │ Source of Truth │       │ Distributed   │
              │                │       │ State         │
              └────────────────┘       └───────────────┘
```

This is the **initial deployment model**, not the final architecture.

---

# 4. Architectural Evolution

The system is intentionally designed to evolve.

## Phase 1 — Modular Monolith

```text
                    NestJS Application
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
      Auth             Messaging          Presence
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                    Infrastructure
                     │            │
                     ▼            ▼
                 PostgreSQL     Redis
```

All domains live inside one deployable application.

However, domains remain isolated internally.

---

## Phase 2 — Event-Driven Architecture

As asynchronous workloads grow:

```text
                    NestJS Application
                           │
                           ▼
                      Event Bus
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
        Message        Notification   Analytics
         Worker           Worker        Worker
```

This allows work to be processed asynchronously without blocking realtime request handling.

Potential event infrastructure:

- Kafka
- NATS
- Redis Streams

The broker will be selected based on actual requirements rather than introduced prematurely.

---

## Phase 3 — Microservice Architecture

When domain scale, team boundaries, deployment independence or operational requirements justify it:

```text
                         ┌─────────────────┐
                         │   API Gateway   │
                         └────────┬────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
          ▼                       ▼                       ▼
   ┌──────────────┐       ┌──────────────┐       ┌──────────────┐
   │ Auth Service │       │ Chat Service │       │ User Service │
   └──────────────┘       └──────┬───────┘       └──────────────┘
                                  │
                         ┌────────▼────────┐
                         │    Event Bus    │
                         └────────┬────────┘
                                  │
              ┌───────────────────┼───────────────────┐
              │                   │                   │
              ▼                   ▼                   ▼
      ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
      │   Presence   │    │ Notification │    │   Analytics  │
      │   Service    │    │   Service    │    │   Service    │
      └──────────────┘    └──────────────┘    └──────────────┘
```

The important rule is:

> **Microservices are introduced because the system needs them, not because the project started with them.**

---

# 5. Core Domain Modules

The initial application will be divided into clear domain modules.

```text
src/
│
├── modules/
│   │
│   ├── auth/
│   │
│   ├── users/
│   │
│   ├── conversations/
│   │
│   ├── messages/
│   │
│   ├── presence/
│   │
│   ├── notifications/
│   │
│   └── media/
│
├── infrastructure/
│   │
│   ├── database/
│   ├── redis/
│   ├── websocket/
│   └── observability/
│
└── main.ts
```

Each domain should have clear ownership of its business logic.

A future microservice should be extractable from a domain module with minimal changes to its core business logic.

---

# 6. Realtime Communication

Realtime communication is a first-class part of the architecture.

The system will use:

```text
Client
  │
  │ WebSocket
  ▼
NestJS WebSocket Gateway
  │
  ▼
Application Service
  │
  ├── PostgreSQL
  │
  └── Redis / Event Infrastructure
```

WebSockets will be used for:

- Message delivery
- Typing indicators
- Presence updates
- Delivery acknowledgements
- Read receipts
- Realtime conversation updates
- Connection lifecycle management

HTTP/REST will continue to handle operations that do not require persistent realtime connections.

---

# 7. Message Lifecycle

A message should not simply be treated as:

```text
Client → Database
```

The intended lifecycle is:

```text
User sends message
        │
        ▼
WebSocket Gateway
        │
        ▼
Authentication
        │
        ▼
Payload Validation
        │
        ▼
Conversation Authorization
        │
        ▼
Message ID / Idempotency
        │
        ▼
Message Persistence
        │
        ▼
Event Publication
        │
        ▼
Realtime Fanout
        │
        ▼
Client Acknowledgement
        │
        ▼
Delivery / Read State
```

This lifecycle will evolve as the system becomes distributed.

Important concerns include:

- Message ordering
- Idempotency
- Duplicate delivery
- Retries
- Delivery guarantees
- Failure recovery
- Backpressure
- Fanout
- Consistency
- Acknowledgements

These are core system-design concerns and should be explicitly modeled.

---

# 8. PostgreSQL

PostgreSQL will be the primary source of truth for durable application state.

Expected core entities include:

```text
users
conversations
conversation_members
messages
message_reactions
attachments
read_receipts
sessions
```

PostgreSQL will own data that must survive application restarts and infrastructure failures.

Potential future capabilities:

- Read replicas
- Connection pooling
- Query optimization
- Composite indexes
- Partitioning
- Full-text search
- Archival strategies
- Database sharding if the scale eventually requires it

Database optimization should be driven by actual workload characteristics.

---

# 9. Redis

Redis will be used for **ephemeral and distributed state**, not as the primary source of truth.

Potential uses:

```text
Presence
Typing indicators
WebSocket connection metadata
Session state
Rate limiting
Distributed locks
Short-lived caching
Realtime fanout
```

Example:

```text
user:123 → online
conversation:456 → connected users
```

Redis Pub/Sub may initially be used for realtime fanout.

However:

> **Redis Pub/Sub is not a durable event system.**

If durable event processing becomes necessary, the architecture can introduce Redis Streams, NATS or Kafka.

---

# 10. Event-Driven Architecture

Asynchronous processing will eventually be separated from synchronous request handling.

Example:

```text
Message Service
      │
      │ MessageCreated
      ▼
   Event Bus
      │
      ├──────────────► Notification Worker
      │
      ├──────────────► Analytics Worker
      │
      ├──────────────► Search Worker
      │
      └──────────────► Moderation Worker
```

This prevents secondary workloads from blocking the critical realtime messaging path.

The initial implementation should avoid adding a message broker until there is a concrete asynchronous workload that benefits from one.

---

# 11. Scaling Strategy

The system will scale horizontally.

```text
                    Load Balancer
                         │
        ┌────────────────┼────────────────┐
        ▼                ▼                ▼
     Node #1           Node #2           Node #3
        │                │                │
        └────────────────┼────────────────┘
                         │
                  Shared Infrastructure
                    │             │
                    ▼             ▼
                PostgreSQL      Redis
```

Application servers should remain as stateless as practical.

State that must be shared between instances belongs in infrastructure such as:

- PostgreSQL
- Redis
- Object storage
- Event broker

This allows additional application replicas to be added without migrating application state between instances.

---

# 12. WebSocket Scaling

WebSocket connections are inherently stateful at the connection level.

A client may connect to:

```text
Chat Server #1
```

while another client in the same conversation connects to:

```text
Chat Server #2
```

Therefore, direct in-memory communication between application instances cannot be relied upon.

Instead:

```text
Server #1
    │
    ▼
Shared Realtime Infrastructure
    │
    ▼
Server #2
```

Redis or a dedicated realtime/event infrastructure will provide cross-instance communication.

This is one of the key challenges the project is intended to explore.

---

# 13. Authentication

The initial authentication architecture will use:

```text
Access Token
+
Refresh Token
```

The system should eventually address:

- Token rotation
- Revocation
- Session management
- Device/session tracking
- Expiration
- Secure storage
- Authorization
- Conversation membership checks

Authentication and authorization should remain separate concepts.

```text
Authentication
→ Who are you?

Authorization
→ Are you allowed to perform this operation?
```

---

# 14. Observability

Observability will be designed into the application from the beginning.

Target stack:

```text
Application
    │
    ├── Logs
    ├── Metrics
    └── Traces
          │
          ▼
    OpenTelemetry
          │
    ┌─────┼─────┐
    ▼     ▼     ▼
  Logs  Metrics Traces
    │     │      │
    ▼     ▼      ▼
  Loki  Prometheus Tempo/Jaeger
    │     │      │
    └─────┼──────┘
          ▼
       Grafana
```

The exact observability backend may evolve.

Important metrics will include:

- Active WebSocket connections
- Messages per second
- Message delivery latency
- API latency
- Database latency
- Redis latency
- Event processing latency
- Error rate
- Connection failures
- CPU / memory usage
- Queue depth
- Worker throughput

---

# 15. Reliability Principles

The system should be designed around failure as a normal operating condition.

Important principles:

### Idempotency

A retried request should not accidentally create duplicate messages.

### Retryability

Transient infrastructure failures should be recoverable.

### Timeouts

Network calls should never wait indefinitely.

### Backpressure

The system should protect itself when downstream components cannot keep up.

### Graceful degradation

Non-critical features should fail without taking down core messaging.

### Circuit breaking

Repeated failures in downstream dependencies should not cascade through the system.

### Dead-letter handling

Events that repeatedly fail processing should be isolated for investigation and recovery.

---

# 16. Initial Repository Direction

The repository should initially represent a modular monolith.

Example:

```text
chat-app/
│
├── src/
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── conversations/
│   │   ├── messages/
│   │   ├── presence/
│   │   ├── notifications/
│   │   └── media/
│   │
│   ├── infrastructure/
│   │   ├── database/
│   │   ├── redis/
│   │   ├── websocket/
│   │   └── observability/
│   │
│   └── main.ts
│
├── test/
├── docker/
├── docs/
├── .env.example
├── docker-compose.yml
├── package.json
├── tsconfig.json
└── README.md
```

The repository structure can later evolve into a monorepo when services are extracted.

For example:

```text
chat-platform/
│
├── apps/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── chat-service/
│   ├── presence-service/
│   ├── notification-service/
│   └── analytics-service/
│
├── packages/
│   ├── contracts/
│   ├── database/
│   ├── observability/
│   ├── messaging/
│   └── shared/
│
└── infrastructure/
    ├── docker/
    ├── kubernetes/
    └── terraform/
```

This extraction should happen only when justified.

---

# 17. Architecture Principles

The project will follow these principles.

### 1. Domain-first architecture

Business domains define boundaries.

### 2. Stateless application servers

Application instances should not depend on local memory for shared state.

### 3. Database as source of truth

Durable state belongs in PostgreSQL.

### 4. Redis for ephemeral/distributed state

Redis should not become an accidental primary database.

### 5. Events for asynchronous work

Long-running or non-critical processing should move away from the realtime path.

### 6. Horizontal scalability

The application should scale by adding instances rather than continuously increasing the size of one server.

### 7. Explicit failure handling

Timeouts, retries, idempotency and backpressure are architectural features.

### 8. Observability from the beginning

A system that cannot be observed cannot be reliably operated at scale.

### 9. Microservices only when justified

Service extraction should solve a real scaling, ownership or deployment problem.

### 10. Measure before optimizing

Performance decisions should be driven by profiling, load tests and production-like measurements.

---

# 18. Planned Technology Evolution

The architecture is expected to evolve approximately like this:

```text
V1
│
├── Node.js
├── TypeScript
├── NestJS
├── PostgreSQL
└── Redis
        │
        ▼
V2
│
├── Horizontal scaling
├── WebSocket fanout
├── Background workers
└── Event-driven processing
        │
        ▼
V3
│
├── Event broker
├── Dedicated workers
├── Read replicas
├── Object storage
└── Advanced observability
        │
        ▼
V4
│
├── API Gateway
├── Chat Service
├── Auth Service
├── Presence Service
├── Notification Service
├── Analytics Service
└── Independent databases where justified
        │
        ▼
V5
│
├── Kubernetes / orchestration
├── Advanced partitioning
├── Service-level autoscaling
├── Multi-region considerations
└── Further distributed-system optimization
```

The exact evolution will be based on measured requirements rather than predetermined technology choices.

---

# 19. What We Are NOT Doing Initially

We are intentionally avoiding:

- Microservices on day one
- Kafka without a real event-processing requirement
- Database sharding before it is necessary
- Kubernetes before containerized deployment is understood
- Multiple databases without clear ownership
- Redis as the primary database
- Premature performance optimization
- Complex distributed coordination without a concrete need

The objective is to **build the system progressively while preserving the ability to scale it significantly**.

---

# 20. Core System-Design Problems We Intend to Solve

This project is also intended as a practical exploration of distributed systems.

Key problems include:

```text
Realtime communication
        ↓
WebSocket lifecycle
        ↓
Horizontal scaling
        ↓
Connection ownership
        ↓
Presence
        ↓
Message ordering
        ↓
Message persistence
        ↓
Idempotency
        ↓
Delivery guarantees
        ↓
Event-driven processing
        ↓
Backpressure
        ↓
Failure recovery
        ↓
Database scaling
        ↓
Service decomposition
        ↓
Observability
        ↓
Multi-region architecture
```

The architecture should therefore evolve through real engineering problems rather than simply adding technologies.

---

# 21. Initial Decision Record

| Area | Decision |
|---|---|
| Runtime | Node.js |
| Language | TypeScript |
| Framework | NestJS |
| API | REST + WebSockets |
| Primary Database | PostgreSQL |
| Cache / Ephemeral State | Redis |
| Message Broker | To be introduced when justified |
| Architecture | Modular Monolith initially |
| Long-term Architecture | Microservices |
| Scaling | Horizontal |
| Containerization | Docker |
| Observability | OpenTelemetry + Prometheus + Grafana |
| Cloud | AWS |
| Frontend | Out of scope for initial backend design |

---

# 22. Guiding Philosophy

The end goal is not simply to make a chat application.

The goal is to build a system that demonstrates how a realtime application can evolve from:

```text
Simple application
        ↓
Modular monolith
        ↓
Horizontally scaled application
        ↓
Event-driven system
        ↓
Distributed microservices
        ↓
Highly scalable realtime platform
```

Every architectural decision should answer:

1. What problem are we solving?
2. Why does the current architecture fail to solve it?
3. What trade-offs does the new solution introduce?
4. How does this affect consistency, latency, reliability and cost?
5. Can we observe whether the change actually improved the system?

**Build simple. Measure. Identify the bottleneck. Solve it. Then scale the architecture.**
