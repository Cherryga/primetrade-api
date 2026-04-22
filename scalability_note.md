# Scalability Note — Primetrade API

This document outlines how the Primetrade API is designed for growth and how it can be scaled horizontally and vertically as user demand increases.

---

## Current Architecture

The current implementation is a monolithic FastAPI application with:
- SQLite for local development (swappable with PostgreSQL)
- Stateless JWT authentication (no server-side session storage)
- Modular router/model/schema structure that cleanly separates concerns

The stateless JWT design is intentional — it means **any number of API instances can run simultaneously** without needing to share session state, which is the foundation for horizontal scaling.

---

## Path to Scale

### 1. Database — Move to PostgreSQL + Connection Pooling

SQLite is single-writer and not suited for concurrent production traffic. The first production step is:

```python
# database.py
SQLALCHEMY_DATABASE_URL = "postgresql://user:pass@db-host/primetrade"
engine = create_engine(SQLALCHEMY_DATABASE_URL, pool_size=20, max_overflow=10)
```

For very high read loads, add a **read replica** and route `GET` queries there.

---

### 2. Horizontal Scaling — Multiple API Instances

Since the API is stateless (JWT carries all auth state), you can run multiple instances behind a **load balancer**:

```
             ┌─────────────────────┐
 Clients ──► │   Load Balancer     │  (NGINX / AWS ALB)
             └──────┬──────┬───────┘
                    │      │
             ┌──────▼─┐  ┌─▼──────┐
             │ API #1 │  │ API #2 │  (Uvicorn workers)
             └────────┘  └────────┘
                    │      │
             ┌──────▼──────▼───────┐
             │     PostgreSQL      │
             └─────────────────────┘
```

Run multiple Uvicorn workers with Gunicorn:
```bash
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker
```

---

### 3. Caching — Redis for Repeated Reads

For endpoints like `GET /tasks` that are called frequently, introduce **Redis caching** to reduce database load:

```python
# Cache user task list for 60 seconds
await redis.setex(f"tasks:{user_id}", 60, json.dumps(tasks))
```

Redis also supports **rate limiting** per user/IP to protect the API from abuse.

---

### 4. Async Database Queries

Migrate from synchronous SQLAlchemy to `asyncpg` + SQLAlchemy async session for non-blocking I/O under high concurrency:

```python
from sqlalchemy.ext.asyncio import create_async_engine, AsyncSession

engine = create_async_engine("postgresql+asyncpg://user:pass@host/primetrade")
```

This allows FastAPI to handle many more simultaneous requests without blocking threads.

---

### 5. Microservices — Splitting by Domain

As the product grows, the monolith can be split into independent services:

| Service | Responsibility |
|---|---|
| `auth-service` | Registration, login, token issuance |
| `task-service` | Task CRUD, ownership rules |
| `notification-service` | Emails, alerts (async, via queue) |
| `user-service` | Profile management, role changes |

Services communicate via **REST** or a message queue (**RabbitMQ / Kafka**) for async events (e.g., "task completed" triggers a notification).

---

### 6. Containerization & Orchestration

Package the API into a Docker image for consistent deployments:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Use **Kubernetes** (or AWS ECS) to auto-scale pods based on CPU/memory metrics.

---

### 7. Structured Logging & Monitoring

Add structured logging (JSON format) so logs can be aggregated in tools like **Datadog** or **Grafana Loki**:

```python
import logging
logging.basicConfig(format='{"time":"%(asctime)s","level":"%(levelname)s","msg":"%(message)s"}')
```

Pair with **Prometheus** metrics endpoint for request rates, error rates, and latency tracking.

---

### 8. API Versioning

The project already implements versioning via the `/api/v1/` prefix. Adding a v2 is non-breaking:

```python
app.include_router(v2_router, prefix="/api/v2")
```

This allows gradual migration of clients without downtime.

---

## Scalability Checklist

- [x] Stateless JWT — ready for multi-instance deployment
- [x] Modular router structure — easy to extract into microservices
- [x] Pydantic validation — input sanitization at the edge
- [x] API versioning — backward-compatible evolution
- [ ] PostgreSQL migration — first production step
- [ ] Redis caching — reduce DB load on read-heavy endpoints
- [ ] Docker + Kubernetes — containerized auto-scaling
- [ ] Async SQLAlchemy — maximize concurrency per instance
- [ ] Structured logging + Prometheus — observability at scale

---

## Summary

The current architecture makes zero breaking changes to scale. The stateless auth, clean module boundaries, and FastAPI's async-first design mean this API can grow from a single SQLite instance to a distributed, containerized microservices system with minimal rework at each stage.