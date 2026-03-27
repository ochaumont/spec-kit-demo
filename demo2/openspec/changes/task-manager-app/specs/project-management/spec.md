## ADDED Requirements

### Requirement: Create a project
The system SHALL allow users to create a project with a name (required) and description (optional).

#### Scenario: Create a project with a name
- **WHEN** user submits a new project with a name
- **THEN** system creates the project and returns it with a generated ID

#### Scenario: Create a project without a name
- **WHEN** user submits a new project without a name
- **THEN** system rejects the request with a validation error

### Requirement: List projects
The system SHALL allow users to list all projects.

#### Scenario: List all projects
- **WHEN** user requests the list of projects
- **THEN** system returns all projects with their names, descriptions, and task counts

### Requirement: View project details
The system SHALL allow users to view a single project with its summary information including total task count and counts per status.

#### Scenario: View project with tasks
- **WHEN** user requests a project that has tasks
- **THEN** system returns the project details along with task counts grouped by status

#### Scenario: View non-existent project
- **WHEN** user requests a project that does not exist
- **THEN** system returns a not-found error

### Requirement: Update a project
The system SHALL allow users to update a project's name and description.

#### Scenario: Update project name
- **WHEN** user updates the name of an existing project
- **THEN** system persists the new name and returns the updated project

### Requirement: Delete a project
The system SHALL allow users to delete a project. Deleting a project SHALL also delete all tasks belonging to that project.

#### Scenario: Delete a project with tasks
- **WHEN** user deletes a project that contains tasks
- **THEN** system removes the project and all its tasks

#### Scenario: Delete a non-existent project
- **WHEN** user attempts to delete a project that does not exist
- **THEN** system returns a not-found error
