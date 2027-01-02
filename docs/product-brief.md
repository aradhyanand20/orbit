# ORBIT — Personal AI Operating System

## 1. Problem Statement

People manage their tasks, notes, deadlines and schedules
across different platforms.

They struggle to extract actionable tasks from unstructured
information and identify what needs their attention first.

ORBIT aims to solve this by converting personal information
into structured, prioritised and actionable tasks.

## 2. Target Users

- Students managing assignments and deadlines.
- Professionals managing multiple responsibilities.
- Individuals looking to organise personal tasks and notes.

## 3. Core Features

- Note ingestion.
- AI-powered task extraction.
- Task classification and prioritisation.
- Task management.
- User approval workflow.
- Personal AI assistant.

## 4. Functional Requirements

FR-01: Users can submit text notes.

FR-02: ORBIT can extract task titles and descriptions.

FR-03: ORBIT can identify deadlines explicitly
present in the source.

FR-04: ORBIT can suggest task priorities.

FR-05: ORBIT must distinguish confirmed deadlines
from AI-suggested deadlines.

FR-06: Users can review, edit, approve or reject
extracted tasks.

FR-07: Approved tasks are saved to the database.

FR-08: Users can retrieve and manage their saved tasks.

FR-09: ORBIT must preserve the original user-submitted
note independently of extracted task proposals.

FR-10: Users can reject an extracted task without
modifying the original note or existing tasks.

## 5. Non-Functional Requirements

NFR-01: Users cannot access another user's data.

NFR-02: Personal information must be protected.

NFR-03: Invalid model outputs must be handled safely.

NFR-04: Database operations must be reliable.

NFR-05: Application components should be modular
and maintainable.

## 6. Safety Boundaries

- No unauthorised access to user information.
- No task deletion without confirmation.
- No overwriting existing task information without
  appropriate confirmation.
- No financial transactions without explicit
  authorisation.
- Agents must only access permitted tools and data.

## 7. MVP Scope

- FastAPI backend.
- PostgreSQL database.
- SQLModel data models.
- Note submission.
- Single AI agent.
- Structured task extraction.
- User approval before saving extracted tasks.
- Task retrieval and management.

## 8. Out of Scope

- Multi-agent orchestration.
- External calendar integrations.
- Autonomous financial transactions.
- Model fine-tuning.
- Music playback.
- Mobile application.

## 9. Success Criteria

- System extracts task information from submitted notes.
- Extracted information follows a validated schema.
- Missing deadlines are not fabricated.
- Users can review and approve extracted tasks.
- Approved tasks persist after application restart.
- Users cannot access unauthorised records.