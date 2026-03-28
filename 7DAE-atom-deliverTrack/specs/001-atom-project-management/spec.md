# Feature Specification: ATOM Project Management

**Feature Branch**: `001-atom-project-management`
**Created**: 2026-03-28
**Status**: Draft
**Input**: User description: "Complete ATOM project management application for macro-level tracking of software/hardware development projects in the Airbus context"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Product Owner Manages Products and Releases (Priority: P1)

A Product Owner (PO) logs in and is directed to the Products page. They create new products (software or hardware), define releases with versions and target delivery dates, and organize deliverables within each release. They track delivery progress through status transitions and ensure all deliverables are completed before marking a release as delivered.

**Why this priority**: Products and releases form the core delivery pipeline. Without product and release management, the application has no primary value proposition for POs.

**Independent Test**: Can be fully tested by creating a product, adding releases with deliverables, transitioning statuses, and verifying the delivery completion rule. Delivers standalone value for product delivery tracking.

**Acceptance Scenarios**:

1. **Given** a logged-in PO, **When** they create a product with name, type, and responsible person, **Then** the product appears in the products list with correct details.
2. **Given** a product exists, **When** the PO creates a release with version, dates, and description, **Then** the release appears under that product with status "Planned".
3. **Given** a release with deliverables, **When** the PO attempts to mark the release as "Delivered", **Then** the system blocks the transition unless all deliverables are either "Completed" or "Cancelled" (RG-07).
4. **Given** the products list, **When** the PO searches, sorts, or exports to Excel, **Then** the filtered/sorted data is displayed or exported correctly.

---

### User Story 2 - Project Manager Manages Projects, Milestones, and Phases (Priority: P1)

A Project Manager (CP) logs in and is directed to the Projects page. They create projects and work packages in a hierarchical structure. They define milestones (including standard gate milestones G2/G5/G7/G9), organize project phases, and link deliverables to phases. They monitor progress through the synthesis dashboard with KPIs and timeline visualizations.

**Why this priority**: Project management with milestones and phases is an equally critical core function, enabling CPs to plan and track project execution.

**Independent Test**: Can be fully tested by creating a project hierarchy, adding milestones and phases, linking deliverables, and verifying the synthesis view displays correct KPIs and alerts.

**Acceptance Scenarios**:

1. **Given** a logged-in CP, **When** they create a project with name, type, dates, and team leads, **Then** the project appears in the hierarchical project list.
2. **Given** a project, **When** the CP creates a work package with the project as parent, **Then** the work package appears as a child in the tree view.
3. **Given** a project with milestones, **When** a milestone's planned date passes without completion, **Then** the system automatically flags it as late (RG-04) and displays an alert.
4. **Given** standard gate milestones (G2, G5, G7, G9), **When** they are not in chronological order, **Then** the system displays a warning banner (RG-06).
5. **Given** a project with phases, **When** deliverables are linked to a phase, **Then** the phase progress is calculated as the weighted average of linked deliverable progress.

---

### User Story 3 - Resource Allocation and Capacity Planning (Priority: P2)

A manager or CP assigns resources to deliverables with percentage allocations. They view resource capacity charts showing monthly availability (accounting for work regime and leave periods). They ensure no deliverable exceeds 100% total allocation across all assigned resources.

**Why this priority**: Resource management supports the core delivery and project workflows. It enables realistic planning but is secondary to the primary product/project tracking.

**Independent Test**: Can be fully tested by creating resources, assigning them to deliverables with percentages, adding leave periods, and verifying capacity calculations.

**Acceptance Scenarios**:

1. **Given** a deliverable, **When** the user assigns multiple resources with allocation percentages, **Then** the total allocation must not exceed 100% (RG-02).
2. **Given** a resource with full-time regime and leave periods, **When** viewing the capacity chart, **Then** monthly capacity equals working days multiplied by work percentage minus leave days (RG-03).
3. **Given** a resource with leave periods spanning multiple months, **When** viewing capacity, **Then** leave days are correctly distributed across the relevant months.

---

### User Story 4 - Risk Management (Priority: P2)

A CP identifies, tracks, and mitigates risks for their projects. Risks are categorized by probability and impact on a 3x3 risk matrix. Each risk follows a lifecycle from identification through mitigation to resolution or acceptance.

**Why this priority**: Risk management is important for project governance but can function as an overlay on top of the core project management features.

**Independent Test**: Can be fully tested by creating risks, assigning probability/impact, transitioning through statuses, and verifying the risk matrix visualization.

**Acceptance Scenarios**:

1. **Given** a project, **When** the CP creates a risk with title, probability, impact, and mitigation plan, **Then** the risk appears in the project's risk tab and is correctly positioned on the 3x3 matrix.
2. **Given** a risk with status "Identified", **When** the CP updates it to "Mitigation in Progress" then "Resolved", **Then** the status transitions are recorded correctly.

---

### User Story 5 - Cross-Project Dashboards and Planning Alerts (Priority: P2)

A Manager logs in and sees cross-project dashboards with global KPIs. They access a planning alerts page that detects scheduling incompatibilities where a milestone's planned date falls before the expected delivery date of an associated release.

**Why this priority**: Dashboards provide management visibility but depend on underlying project and product data being in place first.

**Independent Test**: Can be fully tested by setting up projects with milestones linked to release deliverables where dates conflict, then verifying alerts are generated.

**Acceptance Scenarios**:

1. **Given** multiple projects with milestones and associated release deliverables, **When** a milestone's planned date is earlier than the associated release's expected delivery date, **Then** a planning alert is generated (RG-05).
2. **Given** the same milestone-release pair appears via multiple deliverables, **When** viewing alerts, **Then** the alert is deduplicated (shown once per unique milestone-release pair).

---

### User Story 6 - Team Management for Projects and Products (Priority: P3)

Users manage team composition for both projects and products. They add resources as team members with specific roles (configurable user roles). Roles can be created and managed through application settings.

**Why this priority**: Team management enriches the organizational context but is not essential for core tracking functionality.

**Independent Test**: Can be fully tested by adding team members to a project/product, assigning roles, editing roles, and removing members.

**Acceptance Scenarios**:

1. **Given** a project, **When** a user adds a resource as a team member with selected roles, **Then** the team member appears with their assigned roles.
2. **Given** application settings, **When** an admin creates a new user role, **Then** the role becomes available for assignment in project and product teams.

---

### User Story 7 - Gantt Visualizations and Roadmaps (Priority: P3)

Users view interactive Gantt charts for releases (roadmap) and milestones. They can drag to move or resize release bars, switch between time views (month, quarter, year), and navigate through time periods. Tooltips provide details on hover.

**Why this priority**: Visual timeline representations enhance usability but are presentation-layer features that depend on underlying data.

**Independent Test**: Can be fully tested by creating releases/milestones with dates and verifying the Gantt bars render correctly with interaction capabilities.

**Acceptance Scenarios**:

1. **Given** a product with releases that have start and end dates, **When** viewing the roadmap, **Then** releases are displayed as horizontal bars positioned correctly on a timeline.
2. **Given** the Gantt view, **When** a user drags a release bar to new dates, **Then** the release dates are updated accordingly.
3. **Given** the Gantt view, **When** switching between month/quarter/year views, **Then** the timeline scale adjusts appropriately.

---

### User Story 8 - Import from External Repositories (Priority: P3)

Users import products and resources from an external referential system. The import modal shows only items not yet imported. Imported items retain their original identifiers and are marked with an "Imported" origin.

**Why this priority**: Integration with external systems is valuable but is an enhancement over manual data entry.

**Independent Test**: Can be fully tested by fetching external items, selecting some for import, and verifying they appear with "Imported" origin and preserved identifiers.

**Acceptance Scenarios**:

1. **Given** the products list, **When** a user opens the import modal, **Then** only products not yet imported are shown.
2. **Given** selected external products, **When** the user confirms import, **Then** products are created with "Imported" origin and their original identifiers preserved.

---

### User Story 9 - Internationalization (Priority: P3)

The application supports English, French, and German languages. Users select their preferred language from the navigation bar, and all interface elements are displayed in the chosen language. The preference persists across sessions.

**Why this priority**: Multi-language support is important for the Airbus multinational context but is a cross-cutting concern layered on top of core features.

**Independent Test**: Can be fully tested by switching language and verifying all UI elements update to the selected language, then reloading to confirm persistence.

**Acceptance Scenarios**:

1. **Given** any page, **When** the user selects a different language, **Then** all visible text updates to the selected language immediately.
2. **Given** a selected language, **When** the user closes and reopens the application, **Then** the previously selected language is restored.

---

### Edge Cases

- What happens when a user tries to delete a project that has child work packages? The system must block deletion and inform the user.
- How does the system handle a release status transition to "Delivered" when some deliverables are still "In Progress"? The system must display a blocking modal listing incomplete deliverables.
- What happens when resource allocation on a deliverable would exceed 100%? The system must prevent the allocation and display a warning.
- How does the system handle hierarchical cycle detection in project/work-package relationships? The system must reject the operation.
- What happens when a leave period spans multiple months for capacity calculation? Leave days must be correctly prorated across each month.
- How does the system handle concurrent edits to the same entity? Standard optimistic concurrency with user-friendly error messages.
- What happens when an imported product/resource already exists? The import list must filter out already-imported items.

## Requirements *(mandatory)*

### Functional Requirements

**Authentication & Navigation**

- **FR-001**: System MUST provide a login mechanism where users select their identity and are authenticated.
- **FR-002**: System MUST redirect authenticated users to their role-specific landing page (PO to Products, CP to Projects, Manager/Admin to Dashboard).
- **FR-003**: System MUST display a navigation bar with links to Dashboard, Projects, Products, Resources, language selector, settings, user info, notifications placeholder, and logout.
- **FR-004**: System MUST display contextual breadcrumbs that automatically reflect the current navigation path.

**Product Management**

- **FR-005**: System MUST allow CRUD operations on products with attributes: name, description, type (Software/Hardware), responsible person, product manager, architect, and external reference.
- **FR-006**: System MUST display products in a sortable, searchable, paginated table with configurable column visibility and ordering.
- **FR-007**: System MUST allow importing products from an external referential, showing only not-yet-imported items.

**Release Management**

- **FR-008**: System MUST allow CRUD operations on releases within a product, with attributes: name, version, description, start date, expected delivery date, actual delivery date, and status.
- **FR-009**: System MUST enforce release status lifecycle: Planned -> In Progress -> Delivered or Cancelled.
- **FR-010**: System MUST block transition to "Delivered" status unless all deliverables in the release are "Completed" or "Cancelled" (RG-07).

**Deliverable Management**

- **FR-011**: System MUST allow CRUD operations on deliverables with attributes: name, description, status, priority, type (Event/Activity), dates, effort estimate, and progress percentage.
- **FR-012**: System MUST support deliverables owned either by a release or by a project (mutually exclusive).
- **FR-013**: System MUST allow drag-and-drop of deliverables between releases within a product.
- **FR-014**: System MUST support associating existing release deliverables to projects via a many-to-many relationship.

**Project Management**

- **FR-015**: System MUST allow CRUD operations on projects with attributes: name, description, type (Project/Work Package), status, dates, and team leads.
- **FR-016**: System MUST display projects in a hierarchical tree table with expand/collapse for work packages.
- **FR-017**: System MUST enforce that a Project cannot have a parent and a Work Package must have a parent.
- **FR-018**: System MUST detect and prevent cycles in the project/work-package hierarchy.
- **FR-019**: System MUST block deletion of a project that has child work packages.

**Milestone Management**

- **FR-020**: System MUST allow CRUD operations on milestones with attributes: name, description, comment, type (G2/G5/G7/G9/Custom), status, planned date, and actual date.
- **FR-021**: System MUST automatically detect late milestones where the planned date has passed and status is not "Done" (RG-04).
- **FR-022**: System MUST display a warning when standard gate milestones (G2, G5, G7, G9) are not in chronological order (RG-06).
- **FR-023**: System MUST support linking milestones to project phases via a many-to-many relationship.

**Phase Management**

- **FR-024**: System MUST allow CRUD operations on project phases with attributes: name, description, status, start/end dates, and display order.
- **FR-025**: System MUST support linking deliverables to phases and calculating phase progress as the weighted average of linked deliverable progress.

**Resource Management**

- **FR-026**: System MUST allow CRUD operations on resources with attributes: name, first name, email, team, work regime (full-time/part-time), and work percentage.
- **FR-027**: System MUST allow importing resources from an external referential.
- **FR-028**: System MUST allow CRUD operations on leave periods with attributes: start date, end date, and type (paid leave, RTT, sick leave, other).
- **FR-029**: System MUST calculate monthly resource capacity as: working days x work percentage minus leave days (RG-03).

**Resource Allocation**

- **FR-030**: System MUST allow assigning resources to deliverables with allocation percentages.
- **FR-031**: System MUST enforce that total allocation on a deliverable does not exceed 100% (RG-02).
- **FR-032**: System MUST support automatic redistribution of allocation percentages when resources are added or removed.

**Risk Management**

- **FR-033**: System MUST allow CRUD operations on risks with attributes: title, description, probability, impact, status, mitigation plan, identification date, and responsible person.
- **FR-034**: System MUST display risks on a 3x3 matrix (probability x impact) with color-coded criticality.
- **FR-035**: System MUST enforce risk status lifecycle: Identified -> Mitigation in Progress -> Resolved or Accepted.

**Team Management**

- **FR-036**: System MUST allow managing team members for both projects and products, including assigning multiple configurable roles.
- **FR-037**: System MUST allow CRUD operations on user roles through application settings.

**Dashboards & Alerts**

- **FR-038**: System MUST provide a cross-project dashboard with global KPIs for managers.
- **FR-039**: System MUST provide a resource dashboard with global workload visibility.
- **FR-040**: System MUST detect and display planning alerts when a milestone's planned date is earlier than the associated release's expected delivery date (RG-05).
- **FR-041**: System MUST deduplicate alerts for the same milestone-release pair.

**Visualizations**

- **FR-042**: System MUST provide an interactive Gantt chart for releases (roadmap) with drag-to-move, drag-to-resize, and multiple time scales.
- **FR-043**: System MUST provide a milestone timeline visualization with phase progression bars and export capability (image formats).
- **FR-044**: System MUST provide a milestone Gantt chart for project-level timeline views.
- **FR-045**: System MUST provide a work package hierarchy visualization as an org-chart diagram.

**Data Export**

- **FR-046**: System MUST allow exporting any data table to Excel format with filtered/visible data and visible columns only.

**Internationalization**

- **FR-047**: System MUST support English, French, and German languages for all interface elements.
- **FR-048**: System MUST persist the user's language preference across sessions.

**Table Configuration**

- **FR-049**: System MUST allow users to configure table column visibility, column order (via drag-and-drop), and rows per page.
- **FR-050**: System MUST persist table configuration preferences across sessions.

### Key Entities

- **Product**: Represents a software or hardware product under management. Has a type, responsible person, and optional external reference. Contains releases.
- **Release**: A versioned delivery milestone within a product. Tracks planned and actual delivery dates. Contains deliverables. Follows a lifecycle: Planned -> In Progress -> Delivered/Cancelled.
- **Deliverable**: A unit of work (event or activity) with status, priority, progress, and effort estimate. Belongs to either a release or a project. Can be associated with projects and linked to phases.
- **Project**: A macro-level initiative that can contain work packages (child projects). Tracks milestones, phases, risks, team, and deliverables.
- **Work Package**: A sub-project within a project, forming a tree hierarchy. Same attributes as a project but must have a parent.
- **Milestone**: A key date marker within a project (standard gates G2/G5/G7/G9 or custom). Linked to phases. Tracked for on-time compliance.
- **Phase**: A time-bounded stage within a project. Linked to milestones and deliverables. Progress derived from linked deliverables.
- **Risk**: A potential threat to project success, categorized by probability and impact. Follows a mitigation lifecycle.
- **Resource**: A person who can be assigned to deliverables and added to project/product teams. Has work regime, capacity, and leave periods.
- **Leave Period**: A time-off period for a resource, affecting capacity calculations.
- **Team Member**: An association of a resource to a project or product, with assigned roles.
- **User Role**: A configurable role that can be assigned to team members.
- **Allocation**: An assignment of a resource to a deliverable with a percentage, constrained to total 100% per deliverable.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can create a product and add a release with deliverables in under 5 minutes.
- **SC-002**: Users can navigate from login to any detail page in 3 clicks or fewer.
- **SC-003**: Late milestones are automatically flagged within the same session where the date passes, with zero manual intervention required.
- **SC-004**: Planning incompatibility alerts are generated with 100% accuracy for milestone-release date conflicts, with no false negatives.
- **SC-005**: Resource capacity calculations are accurate to within 1 day when compared to manual calculation for any given month.
- **SC-006**: 100% of interface labels, buttons, messages, and status indicators are available in all three supported languages (EN, FR, DE).
- **SC-007**: All data tables support search, sort, column configuration, and Excel export with zero data loss between screen and export.
- **SC-008**: Users can identify the top risks across all their projects within 30 seconds using the risk matrix visualization.
- **SC-009**: Project hierarchy (work packages) displays correctly up to 5 levels deep without performance degradation.
- **SC-010**: 95% of users can complete their primary workflow (product delivery tracking or project milestone management) without requiring help documentation.

## Assumptions

- The application targets internal Airbus users on desktop browsers with stable network connectivity. Mobile/tablet optimization is out of scope.
- Authentication is simplified for demo/internal purposes (user selection without real password verification). Production-grade security is not in scope.
- The external referential system for importing products and resources is available and returns data in a compatible format.
- Notifications (badge in navbar) are a visual placeholder only; real-time push notifications are not in scope.
- The application supports a moderate number of concurrent users (typical internal team usage, not public-facing scale).
- Leave types are fixed (Paid Leave, RTT, Sick Leave, Other) and not user-configurable.
- Working days are calculated as Monday through Friday, without public holiday calendars.
- All dates use ISO format and the application does not handle timezone conversions (single-timezone deployment assumed).
- The user role system for team members is separate from the application authentication roles (Admin, PO, CP, Manager).
