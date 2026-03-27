## ADDED Requirements

### Requirement: Display task summary counts
The dashboard SHALL display total task counts grouped by status (todo, in-progress, done) across all projects.

#### Scenario: Dashboard with tasks in multiple statuses
- **WHEN** user views the dashboard and tasks exist in various statuses
- **THEN** system displays the count of tasks for each status

#### Scenario: Dashboard with no tasks
- **WHEN** user views the dashboard and no tasks exist
- **THEN** system displays zero counts for all statuses

### Requirement: Display overdue tasks
The dashboard SHALL display a list of tasks whose due date is in the past and whose status is not `done`.

#### Scenario: Overdue tasks exist
- **WHEN** user views the dashboard and there are tasks past their due date that are not done
- **THEN** system displays those tasks in an overdue section

#### Scenario: No overdue tasks
- **WHEN** user views the dashboard and all tasks are either done or not past their due date
- **THEN** system displays an empty overdue section

### Requirement: Display per-project progress
The dashboard SHALL display each project with a progress summary showing the percentage of tasks completed and task counts by status.

#### Scenario: Project with mixed task statuses
- **WHEN** user views the dashboard and a project has 2 done tasks out of 5 total
- **THEN** system shows that project at 40% completion with status breakdown

#### Scenario: Project with no tasks
- **WHEN** user views the dashboard and a project has no tasks
- **THEN** system shows that project at 0% completion
