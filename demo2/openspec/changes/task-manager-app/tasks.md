## 1. Project Setup

- [ ] 1.1 Initialize monorepo with `backend/` and `frontend/` directories
- [ ] 1.2 Set up Node.js/Express backend with TypeScript and install dependencies (express, better-sqlite3, cors)
- [ ] 1.3 Set up React frontend with Vite and install dependencies (react-router, axios)
- [ ] 1.4 Configure SQLite database connection and initialization script

## 2. Database Schema

- [ ] 2.1 Create `projects` table (id, name, description, created_at)
- [ ] 2.2 Create `tasks` table (id, project_id, title, description, status, priority, assignee, due_date, created_at) with foreign key to projects and cascade delete

## 3. Project Management API

- [ ] 3.1 Implement POST /api/projects — create a project with name validation
- [ ] 3.2 Implement GET /api/projects — list all projects with task counts
- [ ] 3.3 Implement GET /api/projects/:id — get project details with task counts by status
- [ ] 3.4 Implement PUT /api/projects/:id — update project name and description
- [ ] 3.5 Implement DELETE /api/projects/:id — delete project and cascade-delete tasks

## 4. Task CRUD API

- [ ] 4.1 Implement POST /api/projects/:projectId/tasks — create a task with title validation, defaults for status and priority
- [ ] 4.2 Implement GET /api/projects/:projectId/tasks — list tasks for a project
- [ ] 4.3 Implement GET /api/tasks/:id — get a single task by ID
- [ ] 4.4 Implement PUT /api/tasks/:id — update any task fields
- [ ] 4.5 Implement DELETE /api/tasks/:id — delete a task

## 5. Task Filtering and Sorting API

- [ ] 5.1 Add query parameter support to GET /api/projects/:projectId/tasks for filtering by status, priority, and assignee
- [ ] 5.2 Add query parameter support for sorting by due_date, priority, or status with ascending/descending order
- [ ] 5.3 Support combining multiple filters with a sort parameter in a single request

## 6. Dashboard API

- [ ] 6.1 Implement GET /api/dashboard — return total task counts grouped by status
- [ ] 6.2 Add overdue tasks list to dashboard response (due_date < today and status != done)
- [ ] 6.3 Add per-project progress to dashboard response (completion percentage and status breakdown)

## 7. Frontend — Layout and Navigation

- [ ] 7.1 Create app shell with header and sidebar navigation
- [ ] 7.2 Set up React Router with routes for dashboard, project list, and project detail

## 8. Frontend — Project Pages

- [ ] 8.1 Build project list page showing all projects with task counts
- [ ] 8.2 Build create/edit project form with name validation
- [ ] 8.3 Build project detail page showing tasks and project summary

## 9. Frontend — Task Management

- [ ] 9.1 Build task list component with status, priority, assignee, and due date columns
- [ ] 9.2 Build create/edit task form with all fields
- [ ] 9.3 Add inline status toggle (quick-change status from the task list)
- [ ] 9.4 Add task delete with confirmation

## 10. Frontend — Filtering, Sorting, and Dashboard

- [ ] 10.1 Build filter bar component with dropdowns for status, priority, and assignee
- [ ] 10.2 Build sort controls for due date, priority, and status
- [ ] 10.3 Build dashboard page with status summary cards, overdue task list, and per-project progress bars
