## ADDED Requirements

### Requirement: Create a task
The system SHALL allow users to create a task with a title (required), description (optional), status (default: `todo`), priority (`low`, `medium`, `high`; default: `medium`), assignee (optional), and due date (optional). The task SHALL be associated with a project.

#### Scenario: Create a task with required fields only
- **WHEN** user submits a new task with only a title and a project
- **THEN** system creates the task with status `todo`, priority `medium`, and empty optional fields

#### Scenario: Create a task with all fields
- **WHEN** user submits a new task with title, description, status, priority, assignee, and due date
- **THEN** system creates the task with all provided values

#### Scenario: Create a task without a title
- **WHEN** user submits a new task without a title
- **THEN** system rejects the request with a validation error

### Requirement: Read tasks
The system SHALL allow users to retrieve a single task by ID or list all tasks for a project.

#### Scenario: Get a task by ID
- **WHEN** user requests a task by its ID
- **THEN** system returns the full task details

#### Scenario: Get a non-existent task
- **WHEN** user requests a task with an ID that does not exist
- **THEN** system returns a not-found error

#### Scenario: List tasks for a project
- **WHEN** user requests all tasks for a project
- **THEN** system returns all tasks belonging to that project

### Requirement: Update a task
The system SHALL allow users to update any field of an existing task.

#### Scenario: Update task title
- **WHEN** user updates the title of an existing task
- **THEN** system persists the new title and returns the updated task

#### Scenario: Update task status
- **WHEN** user changes the status of a task from `todo` to `in-progress`
- **THEN** system persists the new status

#### Scenario: Update a non-existent task
- **WHEN** user attempts to update a task that does not exist
- **THEN** system returns a not-found error

### Requirement: Delete a task
The system SHALL allow users to delete a task by ID.

#### Scenario: Delete an existing task
- **WHEN** user deletes a task by ID
- **THEN** system removes the task and it no longer appears in task listings

#### Scenario: Delete a non-existent task
- **WHEN** user attempts to delete a task that does not exist
- **THEN** system returns a not-found error
