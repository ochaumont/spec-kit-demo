## Why

Teams need a centralized way to create, assign, track, and organize project tasks. Without a dedicated tool, work items get lost across emails, spreadsheets, and chat threads—leading to missed deadlines, duplicated effort, and lack of visibility into project progress.

## What Changes

- Introduce a full-stack task management application with a web-based UI
- Support creating, reading, updating, and deleting tasks with fields like title, description, status, priority, assignee, and due date
- Organize tasks into projects for grouping related work
- Filter and sort tasks by status, priority, assignee, and due date
- Provide a dashboard view showing project progress and task summaries

## Capabilities

### New Capabilities
- `task-crud`: Core task lifecycle—create, read, update, delete tasks with title, description, status, priority, assignee, and due date
- `project-management`: Group tasks into projects, view project-level progress and summaries
- `task-filtering`: Filter and sort task lists by status, priority, assignee, and due date
- `dashboard`: Overview dashboard showing task counts by status, overdue items, and per-project progress

### Modified Capabilities
<!-- No existing capabilities to modify — this is a greenfield project -->

## Impact

- **New codebase**: Full-stack application (frontend + backend + database)
- **Dependencies**: Web framework, database, UI component library
- **APIs**: RESTful API for task and project CRUD operations
- **Infrastructure**: Requires a web server and persistent database
