# ORBIT — Personal AI Operating System

**An AI-powered personal productivity system that transforms unstructured information into organised, actionable tasks.**

> ORBIT aims to help individuals organise their tasks, notes, deadlines and responsibilities through intelligent information extraction and AI-assisted planning.

**Project Status:** Early Development  
**Version:** 0.1.0

---

## 1. Overview

People manage their tasks, notes, deadlines and schedules across different platforms. Important information often gets buried in documents, notes and conversations, making it difficult to identify priorities and organise work effectively.

ORBIT aims to solve this problem by extracting actionable tasks from unstructured personal information, identifying deadlines, suggesting priorities and helping users organise their work.

The long-term vision is to develop a Personal AI Operating System powered by agentic workflows that can understand context, manage information and coordinate specialised AI agents.

## 2. Problem Statement

Managing multiple responsibilities requires constantly switching between different applications and manually extracting important information.

For example:
- Developers need to extract tasks, guidelines and submission requirements from project documents.
- Small-business owners need to track customer orders, dispatch deadlines and delivery dates.
- Students need to organise study topics, estimated study durations and examination deadlines.

ORBIT aims to provide a unified system for converting this information into structured and actionable tasks.

## 3. Target Users

ORBIT is initially designed for:

- **Developers:** Managing project tasks, technical documentation and deliverables.
- **Small-business owners:** Organising customer orders and dispatch schedules.
- **Students:** Managing study plans, assignments and examination preparation.

## 4. Core Features

### Initial MVP

| Feature | Description | Status |
|---|---|---|
| Note Ingestion | Accept user-provided text and notes | Planned |
| Task Extraction | Extract actionable tasks from unstructured information | Planned |
| Task Classification | Identify task categories and relevant information | Planned |
| Deadline Extraction | Identify explicitly mentioned deadlines | Planned |
| Priority Suggestions | Suggest task priorities based on context | Planned |
| Approval Workflow | Allow users to review, edit, approve or reject proposed tasks | Planned |
| Task Management | Create, retrieve, update and delete approved tasks | Planned |

### Future Features

- AI-powered personal assistant.
- Intelligent daily and weekly planning.
- Calendar integrations.
- Personal knowledge management and RAG.
- Long-term memory.
- Multi-agent orchestration.
- Autonomous task coordination with appropriate user permissions.

## 5. Example Use Cases

### Use Case 1: Developer Project Management

**Input:**

"Implement user authentication, create the database schema and follow the project guidelines. Submit the project by 20 January."

**Expected behaviour:**

ORBIT should identify the individual tasks, separate guidelines from actionable work and extract the submission deadline.

### Use Case 2: Small-Business Order Management

**Input:**

"Customer A's order must be delivered by 13 January. The order should be dispatched by 10 January."

**Expected behaviour:**

ORBIT should identify the dispatch task, preserve the delivery deadline separately and suggest an appropriate priority.

### Use Case 3: Student Examination Preparation

**Input:**

"Complete DBMS normalisation in 40 minutes and SQL joins in 30 minutes. My examination is on 20 January."

**Expected behaviour:**

ORBIT should extract the study topics, preserve estimated durations and use the examination date as a planning constraint.

## 6. Technical Stack

The following technologies are planned for the project:

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| FastAPI | Backend API development |
| PostgreSQL | Relational database |
| SQLModel | Database models and validation |
| Alembic | Database migrations |
| LangChain | LLM integration and tool calling |
| LangGraph | Stateful workflows and agent orchestration |
| Streamlit | Initial application interface |
| Pytest | Automated testing |
| Docker | Application containerisation |

## 7. Planned Architecture

The initial system will follow a modular application architecture.

```text
                 USER
                   |
                   v
             STREAMLIT UI
                   |
                   v
               FASTAPI
                   |
                   v
           INPUT VALIDATION
                   |
                   v
          EXTRACTION SERVICE
                   |
                   v
           TASK PROPOSALS
                   |
                   v
           USER APPROVAL
                   |
                   v
             TASK SERVICE
                   |
                   v
             POSTGRESQL
```

The initial extraction pipeline will be implemented independently of multi-agent orchestration.

LangChain and LangGraph will be introduced progressively as the application develops.

## 8. Engineering Principles

ORBIT follows these design principles:

- **Human-in-the-loop:** Users retain control over protected actions.
- **Data Integrity:** Rejected proposals must not modify existing tasks or source notes.
- **Explicit Information:** The system must distinguish explicitly provided deadlines from AI-generated suggestions.
- **No Fabricated Deadlines:** Missing information must remain unknown until clarified.
- **Security:** Users must only access information they are authorised to access.
- **Modularity:** API, business logic, database operations and agent logic should remain separated.
- **Reliability:** Invalid inputs and failed model responses must be handled safely.

## 9. Development Roadmap

| Phase | Focus |
|---|---|
| Phase 1 | Product definition and system architecture |
| Phase 2 | FastAPI backend and PostgreSQL integration |
| Phase 3 | Note ingestion and task extraction |
| Phase 4 | LangChain tools and single-agent implementation |
| Phase 5 | LangGraph workflows and persistence |
| Phase 6 | RAG and personal memory |
| Phase 7 | Multi-agent orchestration |
| Phase 8 | Testing, evaluation, security and deployment |

## 10. Current Development Status

ORBIT is currently in its initial product-design and architecture phase.

The immediate development priorities are:

1. Finalise product requirements.
2. Design the initial system architecture.
3. Create database models and relationships.
4. Implement the FastAPI backend.
5. Develop the note-to-task extraction workflow.

Features listed as planned or future features have not yet been implemented.

## 11. Project Goals

The long-term goal is to build a reliable, modular and context-aware personal AI productivity application that demonstrates practical agent engineering, stateful workflows, multi-agent coordination and production-level software development practices.

---

**ORBIT — Organise information. Prioritise what matters. Get things done.**