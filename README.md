# QueueForge
A fault-tolerant distributed async processing infrastructure built using Spring Boot, Redis, PostgreSQL, and Docker.

QueueForge is designed to simulate how modern backend systems handle asynchronous workloads at scale using distributed workers, retry orchestration, idempotency guarantees, and dead-letter recovery pipelines.

---

# Why QueueForge Exists

Modern production systems cannot process heavy workloads synchronously.

Instead of:

Client → API → Long-running task → Timeout

QueueForge follows:

Client → API → Queue → Distributed Workers → Result

This architecture is used in systems like:
- Stripe
- Uber
- Netflix
- AWS
- YouTube processing pipelines

---

# Core Features

## Async Job Processing
- Producer-consumer architecture
- Redis-backed distributed queue
- Non-blocking request lifecycle

## Distributed Workers
- Horizontally scalable worker nodes
- Independent task consumers
- Stateless worker architecture

## Retry Orchestration
- Exponential backoff retry strategy
- Failure-aware task execution
- Configurable retry limits

## Dead Letter Queue (DLQ)
- Failed jobs moved to DLQ
- Prevents infinite retry loops
- Enables failure inspection and debugging

## Idempotency Handling
- Prevents duplicate processing
- Redis-based request deduplication
- Production-grade retry safety

## Job Status Tracking
- Real-time job state monitoring
- Pending / Processing / Success / Failed / DLQ

## Observability
- Structured logging
- Queue metrics
- Worker execution tracking
- Failure analytics

## Dockerized Infrastructure
- Multi-service deployment
- API server
- Worker services
- PostgreSQL
- Redis

---

# Architecture

```text
                ┌────────────┐
                │   Client   │
                └─────┬──────┘
                      │
                HTTP Request
                      │
              ┌───────▼────────┐
              │ API Server     │
              │ Spring Boot    │
              └───────┬────────┘
                      │
              Validate Request
                      │
              Idempotency Check
                      │
               Push Job to Queue
                      │
              ┌───────▼────────┐
              │ Redis Queue    │
              └───────┬────────┘
                      │
         ┌────────────┴────────────┐
         │                         │
 ┌───────▼────────┐       ┌────────▼───────┐
 │ Worker Node 1  │       │ Worker Node 2 │
 └───────┬────────┘       └────────┬──────┘
         │                         │
         └────────────┬────────────┘
                      │
              PostgreSQL Storage
