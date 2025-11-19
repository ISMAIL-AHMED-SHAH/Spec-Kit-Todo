# Feature Specification: [FEATURE NAME]

**Feature Branch**: `[###-feature-name]`  
**Created**: [DATE]  
**Status**: Draft  
**Input**: User description: "$ARGUMENTS"

## Clarifications

### Session 2025-11-19

- Q: Where should goals be persisted? → A: localStorage only

## User Scenarios & Acceptance *(mandatory)*

<!--
  IMPORTANT: User stories should be PRIORITIZED as user journeys ordered by importance.
  Each user story/journey must include clear, manual acceptance criteria that can be verified
  without automated tests (automated tests are PROHIBITED by constitution).
  
  Assign priorities (P1, P2, P3, etc.) to each story, where P1 is the most critical.
  Think of each story as a standalone slice of functionality that can be:
  - Developed independently
  - Manually verified independently
  - Deployed independently
  - Demonstrated to users independently
-->

### User Story 1 - Add and view active goals (Priority: P1)

Users can add a new goal via the "Add Goal" button, supplying a Title and End Date. The new goal appears in the Left Column (Active Goals) showing title and days remaining. Goals within 3 days of the end date are highlighted.

**Why this priority**: Core application flow — adding and viewing goals is primary user value.

**Acceptance Criteria (manual verification)**:
- Open the app; click `Add Goal`; submit Title="Read 10 pages" and End Date tomorrow; Verify the goal appears in Active Goals with days left = 1 and is highlighted.
- Add a goal with End Date in 10 days; verify days left = 10 and not highlighted.

**Acceptance Scenarios**:

1. **Given** an empty app, **When** the user adds a goal, **Then** the goal appears in Active Goals with correct days-left calculation.
2. **Given** a goal with End Date within 3 days, **When** the page loads, **Then** the goal is visually highlighted for urgency.

---

### User Story 2 - Complete and delete goals (Priority: P2)

Users can mark an active goal as completed by checking its checkbox; the goal moves to the Right Column (Completed Goals). From the Completed Goals column users can permanently delete a goal.

**Why this priority**: Allows users to track progress and clean up completed items.

**Acceptance Criteria (manual verification)**:
- Mark an active goal as completed; verify it disappears from Active and appears in Completed.
- In Completed Goals, click Delete on an item; verify it is removed permanently.

**Acceptance Scenarios**:

1. **Given** an active goal, **When** the user checks its checkbox, **Then** it moves to Completed.
2. **Given** a completed goal, **When** the user deletes it, **Then** it is permanently removed from storage.

---

### User Story 3 - Responsive, accessible UI and pastel theme (Priority: P3)

Ensure the UI is responsive across mobile and desktop, follows semantic HTML, and uses the soft pastel visual palette specified in design tokens/Tailwind config.

**Why this priority**: Polished UX and accessibility ensure broad usability.

**Acceptance Criteria (manual verification)**:
- Resize the browser to mobile width and verify columns stack and controls remain usable.
- Use keyboard navigation to open the Add Goal modal and submit a goal; verify ARIA attributes present on modal.

**Acceptance Scenarios**:

1. **Given** desktop viewport, **When** the user resizes to mobile, **Then** Left and Right columns stack vertically and remain usable.

---

[Add more user stories as needed, each with an assigned priority]

### Edge Cases

<!--
  ACTION REQUIRED: The content in this section represents placeholders.
  Fill them out with the right edge cases.
-->

- What happens when [boundary condition]?
- How does system handle [error scenario]?

## Requirements *(mandatory)*

<!--
  ACTION REQUIRED: The content in this section represents placeholders.
  Fill them out with the right functional requirements.
  Note: All acceptance criteria must be manual; automated tests are prohibited unless constitution amended.
-->

### Functional Requirements

- **FR-001**: System MUST [specific capability, e.g., "allow users to create accounts"]
- **FR-002**: System MUST [specific capability, e.g., "validate email addresses"]  
- **FR-003**: Users MUST be able to [key interaction, e.g., "reset their password"]
- **FR-004**: System MUST [data requirement, e.g., "persist user preferences"]
- **FR-005**: System MUST [behavior, e.g., "log all security events"]

*Example of marking unclear requirements:*

- **FR-006**: System MUST authenticate users via [NEEDS CLARIFICATION: auth method not specified - email/password, SSO, OAuth?]
- **FR-007**: System MUST retain user data for [NEEDS CLARIFICATION: retention period not specified]

### Key Entities *(include if feature involves data)*

- **[Entity 1]**: [What it represents, key attributes without implementation]
- **[Entity 2]**: [What it represents, relationships to other entities]

## Success Criteria *(mandatory)*

<!--
  ACTION REQUIRED: Define measurable success criteria.
  These must be technology-agnostic and measurable.
-->

### Measurable Outcomes

- **SC-001**: [Measurable metric, e.g., "Users can complete account creation in under 2 minutes"]
- **SC-002**: [Measurable metric, e.g., "System handles 1000 concurrent users without degradation"]
- **SC-003**: [User satisfaction metric, e.g., "90% of users successfully complete primary task on first attempt"]
- **SC-004**: [Business metric, e.g., "Reduce support tickets related to [X] by 50%"]
