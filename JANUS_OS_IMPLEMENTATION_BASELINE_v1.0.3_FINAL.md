# JANUS OS IMPLEMENTATION BASELINE v1.0.3 FINAL

* **Document Classification:** Enterprise Implementation Baseline[cite: 2]
* **Version:** v1.0.3 (Frozen Final)[cite: 1, 2]
* **Status:** APPROVED & FROZEN[cite: 2, 3]
* **Architecture Model:** Modular Monolith V1[cite: 1, 2]
* **Runtime Authority:** RuntimeCore ONLY[cite: 1, 2]

---

## 1. Executive Summary & Immutability Contract
This document establishes the definitive, frozen technical implementation baseline for JANUS OS v1.0.3[cite: 1, 2]. All engineering, security, compliance, and platform deployment activities must strictly adhere to these specifications. No architectural drift is permitted[cite: 1, 2].

## 2. Standardized Technology Stack
* **Language:** Python 3.12+ (Strict type hinting via `mypy --strict`)[cite: 2]
* **API Framework:** FastAPI 0.110+[cite: 2]
* **ORM / Data Access:** SQLAlchemy 2.0+ (Async IO engine, strict mapping)[cite: 2]
* **Data Validation:** Pydantic v2.x[cite: 2]
* **Migrations:** Alembic 1.13+ (Linear migration scripts only)[cite: 2]
* **Database:** PostgreSQL 16.x (Relational storage only; single DB cluster)[cite: 1, 2]
* **Temporary State / Cache:** Redis 7.x (Session caching, lock management, temp queue)[cite: 2]
* **Infrastructure:** Docker Compose 2.x[cite: 2]

### Forbidden Technology Stack
* NO Kubernetes, Helm, or Cloud Orchestrators[cite: 1, 2]
* NO Distributed Workflows or Task Queues (e.g., Celery with RabbitMQ/Kafka, Ray, Temporal)[cite: 2]
* NO Alternative Databases (e.g., MongoDB, Neo4j, Cassandra)[cite: 2]
* NO Direct Event Bus or Message Brokers (e.g., Apache Kafka, RabbitMQ)[cite: 1, 2]

## 3. Standardized Runtime Pipeline Authority
The official, immutable execution pipeline enforced across all modules and components is:
1. Task Acceptance[cite: 1]
2. Validation[cite: 1]
3. Manifest Validation[cite: 1]
4. Approval Gate[cite: 1]
5. Model Routing[cite: 1]
6. Execution[cite: 1]
7. Evaluation[cite: 1]
8. Memory Storage[cite: 1]
9. Learning Proposal Generation[cite: 1]
10. Governance Review[cite: 1]

## 4. Standardized Middleware Authority
The official ASGI middleware execution stack is strictly ordered as follows:
1. `CorrelationIDMiddleware`
2. `AuthenticationMiddleware`
3. `RBACMiddleware`
4. `FastAPI Router`
5. `RuntimeCore`

## 5. PostgreSQL 5-Table Persistence Boundary
Database persistence is strictly restricted to the following five approved entities[cite: 1, 2, 3]:
1. `tasks`[cite: 1, 2, 3]
2. `executions`[cite: 1, 2, 3]
3. `agents`[cite: 1, 2, 3]
4. `evaluations`[cite: 1, 2, 3]
5. `memories`[cite: 1, 2, 3]

## 6. Learning Governance Invariants
* **Memory System $\neq$ Learning System**[cite: 1, 2]
* Learning operations are strictly proposal-only and require mandatory human governance approval[cite: 1, 3].
* Learning modules **MUST NOT** modify code, prompts, runtime behavior, manifests, or execute self-deployments[cite: 3].