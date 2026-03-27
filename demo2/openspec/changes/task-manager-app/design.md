## Context

This is a greenfield project to build a task management application. There is no existing codebase. The application needs to support team-based task tracking with projects, priorities, statuses, and assignments.

## Goals / Non-Goals

**Goals:**
- Provide a functional full-stack task management application
- Support full CRUD operations on tasks and projects
- Enable filtering, sorting, and dashboard views for task visibility
- Use a simple, maintainable tech stack suitable for rapid development

**Non-Goals:**
- Real-time collaboration or live updates (WebSockets)
- User authentication and role-based access control (can be added later)
- Notifications (email, push, or in-app)
- File attachments on tasks
- Mobile-native applications

## Decisions

### 1. Tech Stack: React + Node.js/Express + SQLite

**Choice**: React frontend, Node.js with Express backend, SQLite database.

**Why**: This stack is lightweight, requires no external database server, and is well-suited for a self-contained demo or small-team tool. SQLite provides persistence without infrastructure overhead.

**Alternatives considered**:
- *PostgreSQL*: Better for production scale, but adds setup complexity unnecessary for this scope.
- *Next.js full-stack*: Viable, but separating frontend/backend gives clearer API boundaries and flexibility.

### 2. REST API Architecture

**Choice**: RESTful API with standard resource endpoints (`/api/projects`, `/api/tasks`).

**Why**: REST is simple, well-understood, and sufficient for CRUD-heavy operations. No need for GraphQL complexity at this scale.

**Alternatives considered**:
- *GraphQL*: More flexible querying, but overkill for a straightforward data model.
- *tRPC*: Type-safe but ties frontend/backend more tightly than needed.

### 3. Monorepo Structure

**Choice**: Single repository with `frontend/` and `backend/` directories.

**Why**: Simplifies development, deployment, and version management for a single application.

### 4. Task Status Model

**Choice**: Fixed status values: `todo`, `in-progress`, `done`.

**Why**: Keeps the model simple and predictable. Custom statuses add complexity without proportional value at this stage.

## Risks / Trade-offs

- **SQLite concurrency** → Acceptable for small teams; migrate to PostgreSQL if concurrent write load grows.
- **No authentication** → All users see all data. Mitigated by treating this as a single-team tool; auth is a clear follow-up.
- **Fixed status model** → Less flexible than custom workflows. Mitigated by keeping the status field easy to extend later.
