## ADDED Requirements

### Requirement: Filter tasks by status
The system SHALL allow users to filter a project's task list by one or more status values.

#### Scenario: Filter by single status
- **WHEN** user filters tasks with status `todo`
- **THEN** system returns only tasks with status `todo`

#### Scenario: Filter by multiple statuses
- **WHEN** user filters tasks with statuses `todo` and `in-progress`
- **THEN** system returns tasks matching either status

### Requirement: Filter tasks by priority
The system SHALL allow users to filter a project's task list by priority level.

#### Scenario: Filter by high priority
- **WHEN** user filters tasks with priority `high`
- **THEN** system returns only tasks with priority `high`

### Requirement: Filter tasks by assignee
The system SHALL allow users to filter a project's task list by assignee name.

#### Scenario: Filter by assignee
- **WHEN** user filters tasks assigned to "Alice"
- **THEN** system returns only tasks assigned to "Alice"

#### Scenario: Filter for unassigned tasks
- **WHEN** user filters tasks with no assignee
- **THEN** system returns only tasks with a null or empty assignee

### Requirement: Sort tasks
The system SHALL allow users to sort task lists by due date, priority, or status in ascending or descending order.

#### Scenario: Sort by due date ascending
- **WHEN** user sorts tasks by due date ascending
- **THEN** system returns tasks ordered by due date from earliest to latest, with null due dates last

#### Scenario: Sort by priority descending
- **WHEN** user sorts tasks by priority descending
- **THEN** system returns tasks ordered high, medium, low

### Requirement: Combine filters and sorting
The system SHALL allow users to apply multiple filters and a sort simultaneously.

#### Scenario: Filter by status and sort by due date
- **WHEN** user filters tasks with status `todo` and sorts by due date ascending
- **THEN** system returns only `todo` tasks ordered by due date
