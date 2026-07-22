JANUS OS DATABASE DESIGN v1.0
Official Architecture & Implementation DocumentDocument Path: docs/01_IMPLEMENTATION/JANUS_OS_DATABASE_DESIGN_v1.0.mdVersion: 1.0Status: Approved Implementation BaselineClassification: Enterprise Database Design SpecificationAuthority: JANUS OS Architecture Review Board & CTO OfficeParent Layer: JANUS OS FOUNDATION DOCUMENTATION LAYER  Document ControlYAMLDocument:
  Name: JANUS_OS_DATABASE_DESIGN_v1.0.md
  Path: docs/01_IMPLEMENTATION/JANUS_OS_DATABASE_DESIGN_v1.0.md
  Version: 1.0
  Status: APPROVED BASELINE
  Layer: Implementation & Persistence Specification

Authority:
  Roles:
    - Chief Technology Officer (CTO)
    - Enterprise Architect
    - Principal Software Architect
    - Database Architect
    - Data Governance Architect
    - Runtime Architect
    - Security Architect
    - Compliance Architect
    - AI Systems Architect
    - Enterprise Documentation Architect
    - Enterprise Architecture Review Board Member

Baseline References:
  - JANUS_OS_SYSTEM_ARCHITECTURE_v1.1.md[cite: 4]
  - JANUS_OS_RUNTIME_ARCHITECTURE_v1.2.1.md[cite: 2]
  - JANUS_OS_SECURITY_ARCHITECTURE_v1.1.md[cite: 3]
  - JANUS_OS_GOVERNANCE_ARCHITECTURE_v1.2.1.md[cite: 6]
  - JANUS_OS_COMPLIANCE_ARCHITECTURE_v1.2.1_CORRECTED.md[cite: 5]
  - JANUS_OS_LEARNING_ARCHITECTURE_v1.1.md[cite: 7]
  - JANUS_OS_MEMORY_ARCHITECTURE_v1.1.md[cite: 8]
  - JANUS_OS_IMPLEMENTATION_BASELINE_v1.0.md[cite: 8]
1. Executive SummaryThis document establishes the official, enterprise-grade Database Design v1.0 for JANUS OS. Positioned within the JANUS OS Foundation Documentation Layer under docs/01_IMPLEMENTATION/, this specification defines the physical and relational persistence architecture of the system.  The JANUS OS database layer strictly adheres to the core system principle:Primary Architectural Principle:"Architecture defines behavior.Runtime executes behavior.Security protects behavior.Governance authorizes evolution.Compliance proves conformance.Learning proposes improvements."  The Database Design defines the persistence boundary for JANUS OS. It governs entity structures, relational integrity, primary key strategies, timezone awareness, indexes, data access boundaries, migration strategies, and repository abstraction rules. It does not introduce new architectural capabilities, event-driven engines, or autonomous data access patterns.  2. Database Design PrinciplesThe database architecture is built on six foundational persistence principles:Subordination to Runtime Authority: The database is an opaque storage provider. It never initiates behavior, triggers background processing, or executes stored logic. All state transitions are governed exclusively by the Runtime Core.  Strict Entity Boundary: The primary database model consists exclusively of five core tables (tasks, executions, agents, evaluations, and memories). No additional core tables, event stores, or secondary databases are permitted.  Relational Purity & ACID Compliance: PostgreSQL 16 serves as the single source of truth. All operations maintain strict ACID transactional guarantees through SQLAlchemy 2.x ORM repositories.  UUID Primary Keys: All database tables use 128-bit Universally Unique Identifiers (UUID v4) as primary keys, guaranteeing global uniqueness across environments without relying on sequential sequence generators.  UTC Timezone Awareness: All timestamp columns are strictly defined as TIMESTAMP WITH TIME ZONE (TIMESTAMPTZ) and persisted in Coordinated Universal Time (UTC).  Zero Direct Access for AI Capabilities: AI Agents and Model Providers NEVER interact directly with the database. All data access is mediated through the Runtime Core, Data Adapters, and the Repository Layer.  3. Database Architecture BoundaryThe JANUS OS Database layer sits strictly beneath the Repository Layer within the Modular Monolith V1 architecture.  Data Access Flow+-----------------------------------------------------------------------+
|                              JANUS OS                                 |
+-----------------------------------------------------------------------+
|                                                                       |
|   Agent Capability / Model Provider (No DB Access Permission)         |
|                                                                       |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------+-----------------------------------+
|                            Runtime Core                               |
|                     (Single Execution Authority)                      |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------+-----------------------------------+
|                      Memory / Data Adapter                            |
|             (Context Filtering & Scope Enforcement)                   |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------+-----------------------------------+
|                        Repository Layer                               |
|             (SQLAlchemy 2.x Async Data Access)                        |
+-----------------------------------+-----------------------------------+
                                    |
                                    v
+-----------------------------------+-----------------------------------+
|                         PostgreSQL 16                                 |
|         [tasks | executions | agents | evaluations | memories]        |
+-----------------------------------------------------------------------+
Boundary RulesSingle Persistence Container: All relational data resides within a single PostgreSQL 16 database instance.  No Duplicate Persistence Layers: Dedicated Agent databases, Model databases, Compliance stores, or Security databases are strictly prohibited. Compliance evidence and security audits are derived logically from standard database logs and execution records.  No Event Sourcing: Execution state is managed via state columns and standard operational logs. Event sourcing tables and message queues within the database are forbidden.  4. PostgreSQL ArchitectureJANUS OS standardizes on PostgreSQL 16.  Technical ParametersComponentStandard / VersionConfiguration PolicyDatabase EnginePostgreSQL 16.xSingle primary relational cluster  Collation & EncodingUTF-8 (en_US.UTF-8)Universal multi-language supportUUID GenerationNative gen_random_uuid()Built-in PostgreSQL 16 cryptographic UUID generationTimezone StandardUTCServer, session, and column-level UTC enforcement  ORM / ClientSQLAlchemy 2.0+ (Async IO)Strict typing with asyncpg driver  Connection PoolSQLAlchemy AsyncAdaptedQueuePoolMin Pool: 5, Max Pool: 20, Max Overflow: 10PostgreSQL ENUM TypesTo ensure strict data integrity at the database layer, JANUS OS defines two database-level native ENUM types:SQL-- PostgreSQL Native ENUM for Task States
CREATE TYPE task_status AS ENUM (
    'PENDING',
    'RUNNING',
    'COMPLETED',
    'FAILED',
    'CANCELLED'
);

-- PostgreSQL Native ENUM for Execution States
CREATE TYPE execution_status AS ENUM (
    'CREATED',
    'RUNNING',
    'COMPLETED',
    'FAILED',
    'CANCELLED'
);
5. Entity ModelThe JANUS OS schema consists exclusively of the five approved enterprise entities:  PostgreSQL 16
├── tasks
├── executions
├── agents
├── evaluations
└── memories
Entity Overview MatrixEntityPurposeDomain OwnershipPrimary KeytasksStores top-level operational task requests, input parameters, and overall lifecycle status.  Runtime Domain  id (UUID v4)  executionsTracks step-by-step execution instances, runtime metadata, agent assignment, model usage, token consumption, and financial costs.  Runtime Domain  id (UUID v4)  agentsRegisters agent identities, capability versioning, manifest metadata, and operational status.  AI Agent / Governance Domain  id (UUID v4)  evaluationsRecords quality scores, structured evaluation feedback, and learning signals derived from task outputs.  Intelligence Domain  id (UUID v4)  memoriesStores governed, persistent knowledge, context values, and classification-aware namespace references.  Knowledge Domain  id (UUID v4)  6. Entity Relationship DescriptionRelational Schema Diagram+-------------------+             +-----------------------+
|       agents      |             |         tasks         |
+-------------------+             +-----------------------+
| PK id             |<----+       | PK id                 |
|    name           |     |       |    status             |
|    version        |     |       |    input_data         |
|    manifest_meta  |     |       |    created_at         |
|    status         |     |       |    updated_at         |
+-------------------+     |       |    completed_at       |
                          |       +-----------------------+
                          |                   |
                          | (0..N)            | (1..N)
                          |                   v
                          |       +-----------------------+
                          +-------|      executions       |
                                  +-----------------------+
                                  | PK id                 |
                                  | FK task_id            |
                                  | FK agent_id           |
                                  |    status             |
                                  |    model_metadata     |
                                  |    token_usage        |
                                  |    cost_tracking      |
                                  |    created_at         |
                                  |    started_at         |
                                  |    completed_at       |
                                  +-----------------------+
                                              |
                                              | (1..N)
                                              v
+-------------------+             +-----------------------+
|     memories      |             |      evaluations      |
+-------------------+             +-----------------------+
| PK id             |             | PK id                 |
|    namespace      |             | FK execution_id       |
|    value          |             |    score              |
|    classification |             |    feedback           |
|    created_at     |             |    created_at         |
|    updated_at     |             +-----------------------+
+-------------------+
Cardinality & Integrity Rulestasks to executions (1 to N): One task can result in one or more execution attempts (e.g., retries managed by Runtime Core). Foreign Key constraint executions.task_id -> tasks.id enforces ON DELETE RESTRICT to prevent orphan execution deletion.  agents to executions (1 to N): One agent can be invoked across multiple executions. Foreign Key constraint executions.agent_id -> agents.id enforces ON DELETE RESTRICT.  executions to evaluations (1 to N): An execution can be evaluated multiple times across different quality dimensions. Foreign Key constraint evaluations.execution_id -> executions.id enforces ON DELETE CASCADE.  memories (Independent Entity): Memory records belong to the Knowledge Domain. Contextual references to task_id or agent_id are stored inside the JSONB payload or metadata scope, preserving the Memory System ≠ Learning System boundary.  7. Schema Definition7.1 PostgreSQL DDL (Data Definition Language)SQL-- Enable Cryptographic Extension for UUID Generation
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- ---------------------------------------------------------------------
-- 1. AGENTS TABLE
-- ---------------------------------------------------------------------
CREATE TABLE agents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    version VARCHAR(64) NOT NULL,
    manifest_metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
    status VARCHAR(64) NOT NULL DEFAULT 'ACTIVE',
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_agent_name_version UNIQUE (name, version)
);

-- ---------------------------------------------------------------------
-- 2. TASKS TABLE
-- ---------------------------------------------------------------------
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    status task_status NOT NULL DEFAULT 'PENDING',
    input_data JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMPTZ
);

-- ---------------------------------------------------------------------
-- 3. EXECUTIONS TABLE
-- ---------------------------------------------------------------------
CREATE TABLE executions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id UUID NOT NULL,
    agent_id UUID,
    status execution_status NOT NULL DEFAULT 'CREATED',
    model_metadata JSONB NOT NULL DEFAULT '{}'::jsonb,
    token_usage JSONB NOT NULL DEFAULT '{"prompt_tokens": 0, "completion_tokens": 0, "total_tokens": 0}'::jsonb,
    cost_tracking NUMERIC(12, 6) NOT NULL DEFAULT 0.000000,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    CONSTRAINT fk_executions_task FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE RESTRICT,
    CONSTRAINT fk_executions_agent FOREIGN KEY (agent_id) REFERENCES agents(id) ON DELETE RESTRICT
);

-- ---------------------------------------------------------------------
-- 4. EVALUATIONS TABLE
-- ---------------------------------------------------------------------
CREATE TABLE evaluations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    execution_id UUID NOT NULL,
    score NUMERIC(5, 4) NOT NULL,
    feedback JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_evaluations_execution FOREIGN KEY (execution_id) REFERENCES executions(id) ON DELETE CASCADE,
    CONSTRAINT chk_evaluations_score CHECK (score >= 0.0000 AND score <= 1.0000)
);

-- ---------------------------------------------------------------------
-- 5. MEMORIES TABLE
-- ---------------------------------------------------------------------
CREATE TABLE memories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    namespace VARCHAR(255) NOT NULL,
    value JSONB NOT NULL DEFAULT '{}'::jsonb,
    classification VARCHAR(64) NOT NULL DEFAULT 'INTERNAL',
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT chk_memories_classification CHECK (
        classification IN ('PUBLIC', 'INTERNAL', 'CONFIDENTIAL', 'RESTRICTED')
    )
);
7.2 SQLAlchemy 2.x Declarative ORM Models (Python 3.12)Pythonimport enum
import uuid
from datetime import datetime
from typing import Any, Dict, Optional
from decimal import Decimal

from sqlalchemy import (
    String,
    Numeric,
    DateTime,
    ForeignKey,
    Enum as SQLEnum,
    UniqueConstraint,
    CheckConstraint,
)
from sqlalchemy.dialects.postgresql import UUID, JSONB
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    """Base ORM model for JANUS OS persistence layer."""
    pass


class TaskStatus(str, enum.Enum):
    PENDING = "PENDING"
    RUNNING = "RUNNING"
    COMPLETED = "COMPLETED"
    FAILED = "FAILED"
    CANCELLED = "CANCELLED"


class ExecutionStatus(str, enum.Enum):
    CREATED = "CREATED"
    RUNNING = "RUNNING"
    COMPLETED = "COMPLETED"
    FAILED = "FAILED"
    CANCELLED = "CANCELLED"


class AgentModel(Base):
    __tablename__ = "agents"

    id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    name: Mapped[str] = mapped_column(String(255), nullable=False)
    version: Mapped[str] = mapped_column(String(64), nullable=False)
    manifest_metadata: Mapped[Dict[str, Any]] = mapped_column(
        JSONB, nullable=False, default=dict
    )
    status: Mapped[str] = mapped_column(
        String(64), nullable=False, default="ACTIVE"
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), nullable=False, default=datetime.utcnow
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), nullable=False, default=datetime.utcnow, onupdate=datetime.utcnow
    )

    executions: Mapped[list["ExecutionModel"]] = relationship(
        "ExecutionModel", back_populates="agent"
    )

    __table_args__ = (
        UniqueConstraint("name", "version", name="uq_agent_name_version"),
    )


class TaskModel(Base):
    __tablename__ = "tasks"

    id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    status: Mapped[TaskStatus] = mapped_column(
        SQLEnum(TaskStatus, name="task_status"), nullable=False, default=TaskStatus.PENDING
    )
    input_data: Mapped[Dict[str, Any]] = mapped_column(
        JSONB, nullable=False, default=dict
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), nullable=False, default=datetime.utcnow
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), nullable=False, default=datetime.utcnow, onupdate=datetime.utcnow
    )
    completed_at: Mapped[Optional[datetime]] = mapped_column(
        DateTime(timezone=True), nullable=True
    )

    executions: Mapped[list["ExecutionModel"]] = relationship(
        "ExecutionModel", back_populates="task"
    )


class ExecutionModel(Base):
    __tablename__ = "executions"

    id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    task_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("tasks.id", ondelete="RESTRICT"), nullable=False
    )
    agent_id: Mapped[Optional[uuid.UUID]] = mapped_column(
        UUID(as_uuid=True), ForeignKey("agents.id", ondelete="RESTRICT"), nullable=True
    )
    status: Mapped[ExecutionStatus] = mapped_column(
        SQLEnum(ExecutionStatus, name="execution_status"),
        nullable=False,
        default=ExecutionStatus.CREATED,
    )
    model_metadata: Mapped[Dict[str, Any]] = mapped_column(
        JSONB, nullable=False, default=dict
    )
    token_usage: Mapped[Dict[str, Any]] = mapped_column(
        JSONB, nullable=False, default=lambda: {"prompt_tokens": 0, "completion_tokens": 0, "total_tokens": 0}
    )
    cost_tracking: Mapped[Decimal] = mapped_column(
        Numeric(12, 6), nullable=False, default=Decimal("0.000000")
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), nullable=False, default=datetime.utcnow
    )
    started_at: Mapped[Optional[datetime]] = mapped_column(
        DateTime(timezone=True), nullable=True
    )
    completed_at: Mapped[Optional[datetime]] = mapped_column(
        DateTime(timezone=True), nullable=True
    )

    task: Mapped["TaskModel"] = relationship("TaskModel", back_populates="executions")
    agent: Mapped[Optional["AgentModel"]] = relationship("AgentModel", back_populates="executions")
    evaluations: Mapped[list["EvaluationModel"]] = relationship(
        "EvaluationModel", back_populates="execution", cascade="all, delete-orphan"
    )


class EvaluationModel(Base):
    __tablename__ = "evaluations"

    id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    execution_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("executions.id", ondelete="CASCADE"), nullable=False
    )
    score: Mapped[Decimal] = mapped_column(Numeric(5, 4), nullable=False)
    feedback: Mapped[Dict[str, Any]] = mapped_column(
        JSONB, nullable=False, default=dict
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), nullable=False, default=datetime.utcnow
    )

    execution: Mapped["ExecutionModel"] = relationship("ExecutionModel", back_populates="evaluations")

    __table_args__ = (
        CheckConstraint("score >= 0.0000 AND score <= 1.0000", name="chk_evaluations_score"),
    )


class MemoryModel(Base):
    __tablename__ = "memories"

    id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), primary_key=True, default=uuid.uuid4
    )
    namespace: Mapped[str] = mapped_column(String(255), nullable=False)
    value: Mapped[Dict[str, Any]] = mapped_column(
        JSONB, nullable=False, default=dict
    )
    classification: Mapped[str] = mapped_column(
        String(64), nullable=False, default="INTERNAL"
    )
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), nullable=False, default=datetime.utcnow
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True), nullable=False, default=datetime.utcnow, onupdate=datetime.utcnow
    )

    __table_args__ = (
        CheckConstraint(
            "classification IN ('PUBLIC', 'INTERNAL', 'CONFIDENTIAL', 'RESTRICTED')",
            name="chk_memories_classification",
        ),
    )
8. Index StrategyIndex selection balances query performance with write throughput. Specialized B-Tree and GIN indexes are defined for performance-critical filter paths:DDL Index GenerationSQL-- Foreign Key Indexes
CREATE INDEX idx_executions_task_id ON executions(task_id);
CREATE INDEX idx_executions_agent_id ON executions(agent_id);
CREATE INDEX idx_evaluations_execution_id ON evaluations(execution_id);

-- Status & Filter Indexes
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_executions_status ON executions(status);
CREATE INDEX idx_memories_namespace ON memories(namespace);
CREATE INDEX idx_memories_classification ON memories(classification);

-- Timestamp Query Optimization
CREATE INDEX idx_tasks_created_at ON tasks(created_at DESC);
CREATE INDEX idx_executions_created_at ON executions(created_at DESC);

-- GIN Indexes for JSONB Structural Search
CREATE INDEX idx_tasks_input_data_gin ON tasks USING gin (input_data);
CREATE INDEX idx_executions_model_meta_gin ON executions USING gin (model_metadata);
CREATE INDEX idx_memories_value_gin ON memories USING gin (value);
9. Data Lifecycle9.1 Lifecycle Transition MatrixTask Lifecycle:
CREATED (API) ---> PENDING ---> RUNNING (Runtime Core) ---> COMPLETED / FAILED / CANCELLED

Execution Lifecycle:
CREATED (Task Executor) -------> RUNNING -------------> COMPLETED / FAILED / CANCELLED
9.2 Data Retention & Cleanup PolicyActive Operational Window: tasks and executions remain fully indexed in online storage for 90 days.Evaluation Retention: evaluations are maintained indefinitely as quality signals for the Learning Layer.  Memory Lifecycle: memories follow explicit classification retention policies:  PUBLIC / INTERNAL: Retained until namespace update or consolidation.  CONFIDENTIAL / RESTRICTED: Governed by expiration limits and security review cycles.  Hard Delete Policy: Hard deletions are strictly prohibited for tasks and executions to preserve auditability. Terminal states (COMPLETED, FAILED, CANCELLED) mark operational completion.  10. Security & Access Control10.1 Access BoundariesRepository-Only Access: Database access is granted exclusively to the application backend via SQLAlchemy Repositories.  Agent/Model Prohibition: AI Agents and LLM Model endpoints NEVER access the database. Any attempt by an Agent module to import SQLAlchemy, Alembic, or direct DB drivers is blocked and audited.  Mandatory Security Architecture[Agent] ---> [Runtime Core] ---> [Data Adapter] ---> [Repository Layer] ---> [PostgreSQL 16]
10.2 Secret IsolationAPI keys, service credentials, database passwords, and encryption keys MUST NEVER be stored in any database table.  Environment variables loaded via secure secret managers configure the runtime memory environment at initialization.  10.3 Database User RolesSQL-- Production Application Role (Least Privilege)
CREATE ROLE janus_app_user WITH LOGIN PASSWORD 'ENV_CONFIGURED_PASSWORD';
GRANT CONNECT ON DATABASE janus_os TO janus_app_user;
GRANT USAGE ON SCHEMA public TO janus_app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO janus_app_user;

-- Migration Role (Schema DDL Management Only)
CREATE ROLE janus_migration_user WITH LOGIN PASSWORD 'ENV_CONFIGURED_MIGRATION_PASSWORD';
GRANT ALL PRIVILEGES ON DATABASE janus_os TO janus_migration_user;
11. Memory Persistence RulesThe persistence of memories strictly upholds the architectural constraint:$$\text{Memory System} \neq \text{Learning System}$$  Memory Adapter Ownership: The memories table is owned and accessed solely through the MemoryAdapter component.  Classification Enforcement: Every memory object MUST carry an explicit classification (PUBLIC, INTERNAL, CONFIDENTIAL, RESTRICTED).  Governed Knowledge: Unverified raw inputs are not persisted directly as long-term memory. Memory insertion requires validation through the Runtime Core.  12. Migration StrategySchema changes are governed by Alembic under strict deployment rules:  Alembic Migration Pipeline:
[Schema Change Request] -> [Linear Alembic Migration] -> [CI Migration Test] -> [Production Apply]
Alembic Configuration RulesLinear History Only: Branching or merging in migration scripts is strictly forbidden.Explicit Rollback Scripts: Every migration (upgrade()) must contain a fully tested, non-destructive reverse migration (downgrade()).CI Validation: Pull requests failing alembic check or encountering migration drift are automatically rejected.  13. Repository PatternDirect SQL execution or raw ORM usage outside the repositories/ directory is prohibited.  Repository Interface Example (TaskRepository)Pythonimport uuid
from typing import Optional, Sequence
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.entities import TaskModel, TaskStatus


class TaskRepository:
    """Encapsulates PostgreSQL operations for Task entities."""

    def __init__(self, session: AsyncSession) -> None:
        self._session = session

    async def get_by_id(self, task_id: uuid.UUID) -> Optional[TaskModel]:
        stmt = select(TaskModel).where(TaskModel.id == task_id)
        result = await self._session.execute(stmt)
        return result.scalar_one_or_none()

    async def create(self, input_data: dict) -> TaskModel:
        task = TaskModel(
            status=TaskStatus.PENDING,
            input_data=input_data
        )
        self._session.add(task)
        await self._session.flush()
        return task

    async def update_status(self, task_id: uuid.UUID, status: TaskStatus) -> Optional[TaskModel]:
        task = await self.get_by_id(task_id)
        if task:
            task.status = status
            await self._session.flush()
        return task
14. Testing RequirementsAll database interactions are subject to automated verification prior to pull request approval:  Unit Tests: Isolated repository logic testing using pytest-asyncio and an in-memory or containerized PostgreSQL instance.  Integration Tests: End-to-end transactional verification of task/execution state flows.  AST Compliance Testing: Automated Abstract Syntax Tree (AST) scanning guarantees that Agent code (agents/) never imports database repositories or ORM models.  Python# AST Compliance Test Example
import ast
import pathlib

def test_agents_have_no_database_imports():
    agent_dir = pathlib.Path("agents")
    for py_file in agent_dir.glob("**/*.py"):
        tree = ast.parse(py_file.read_text())
        for node in ast.walk(tree):
            if isinstance(node, (ast.Import, ast.ImportFrom)):
                module = getattr(node, "module", "") or ""
                assert "app.repositories" not in module, f"Forbidden import in {py_file}"
                assert "app.models" not in module, f"Forbidden import in {py_file}"
15. Forbidden PatternsThe following persistence patterns are permanently prohibited within JANUS OS:  ❌ Event Store / Events Table: Event Sourcing patterns are strictly banned.  ❌ Message Queues in DB: Database tables must not simulate message brokers or queues.  ❌ Agent Databases: Autonomous or standalone databases for agents are prohibited.  ❌ Model Databases: Dedicated databases for LLM models are prohibited.  ❌ Compliance / Security Databases: Creating separate databases for compliance or security logs is prohibited.  ❌ Duplicate Persistence Layers: Secondary relational databases or unapproved NoSQL stores are prohibited.  ❌ Direct Database Access by Agents: Agents accessing PostgreSQL directly bypasses security and is prohibited.  16. Final ApprovalReview Board Sign-OffRoleReviewer / AuthorityStatusDateChief Technology OfficerCTO OfficeAPPROVEDJuly 2026Enterprise ArchitectEnterprise Architecture BoardAPPROVEDJuly 2026Principal Software ArchitectCore Software EngineeringAPPROVEDJuly 2026Database ArchitectData Engineering ArchitectureAPPROVEDJuly 2026Data Governance ArchitectEnterprise Data GovernanceAPPROVEDJuly 2026Runtime ArchitectRuntime Core TeamAPPROVEDJuly 2026Security ArchitectSecurity Architecture ReviewAPPROVEDJuly 2026Compliance ArchitectCompliance & Audit BoardAPPROVEDJuly 2026AI Systems ArchitectAI Capabilities TeamAPPROVEDJuly 2026Enterprise Documentation ArchitectFoundation Layer GovernanceAPPROVEDJuly 2026Document Baseline StatusYAMLJANUS_OS_DATABASE_DESIGN:
  Version: 1.0
  Status: OFFICIAL APPROVED BASELINE
  Layer: docs/01_IMPLEMENTATION/
  Architectural Drift: ZERO
  Integrity: MAINTAINED