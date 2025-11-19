---
description: "Generated task list for 001-goal-tracker (GoalTracker)"
---

# Tasks: 001-goal-tracker (GoalTracker)

**Input**: `spec.md`, `plan.md`

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure for GoalTracker

- [ ] T001 Configure Tailwind theme tokens (pastel palette) in `styles/tailwind.config.js`
- [ ] T002 [P] Add global styles and Tailwind imports in `app/globals.css`
- [ ] T003 [P] Add dependencies `date-fns` and `shadcn` to `package.json`
- [ ] T004 [P] Create `lib/date.ts` for `date-fns` helper functions and days-left calculations

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core utilities and layout that all user stories depend on

- [ ] T005 [P] Implement `lib/storage.ts` — typed localStorage wrapper (`getGoals()`, `saveGoals()`, `addGoal()`, `completeGoal()`, `deleteGoal()`) (file: `lib/storage.ts`)
- [ ] T006 [P] Add TypeScript types for Goal in `lib/types.ts` (file: `lib/types.ts`)
- [ ] T007 [P] Create application shell `app/layout.tsx` with base HTML, providers, and basic two-column container (file: `app/layout.tsx`)
- [ ] T008 [P] Add `components/ThemeProvider.tsx` or theme helper if needed (file: `components/ThemeProvider.tsx`)

Checkpoint: Foundational tasks complete — user stories can be implemented

---

## Phase 3: User Story 1 - Add and view active goals (Priority: P1) 🎯 MVP

**Goal**: Allow users to create goals (Title + End Date) and view active goals with days-left and urgency highlight.

**Independent Test (manual)**: Add a goal with tomorrow's date; verify it appears in Active Goals with days-left = 1 and highlighted. Add another with 10 days; verify days-left = 10 and not highlighted.

### Manual QA (MANDATORY)

- [ ] T009 [US1] Create manual QA checklist for US1 in `specs/001-goal-tracker/manual-qas/us1.md`
- [ ] T010 [US1] Perform exploratory verification steps documented in `specs/001-goal-tracker/manual-qas/us1.md`

### Implementation

- [ ] T011 [P] [US1] Implement `components/AddGoalModal.tsx` (shadcn Modal) with Title + End Date fields and validation (file: `components/AddGoalModal.tsx`)
- [ ] T012 [P] [US1] Implement `components/GoalCard.tsx` showing title and days-left (uses `lib/date.ts`) (file: `components/GoalCard.tsx`)
- [ ] T013 [US1] Implement add-goal wiring in `app/page.tsx` to open modal, call `lib/storage.addGoal()`, and re-render Active Goals (file: `app/page.tsx`)
- [ ] T014 [US1] Add persistence integration in `lib/storage.ts` to store new goals under `goaltracker:v1` (file: `lib/storage.ts`)

Checkpoint: US1 should be fully functional and manually verifiable

---

## Phase 4: User Story 2 - Complete and delete goals (Priority: P2)

**Goal**: Allow users to mark goals completed (move to Completed column) and permanently delete completed goals.

**Independent Test (manual)**: Mark an active goal completed; verify it moves to Completed column. Delete a completed goal; verify it is removed.

### Manual QA (MANDATORY)

- [ ] T015 [US2] Create manual QA checklist for US2 in `specs/001-goal-tracker/manual-qas/us2.md`
- [ ] T016 [US2] Perform exploratory verification steps documented in `specs/001-goal-tracker/manual-qas/us2.md`

### Implementation

- [ ] T017 [US2] Implement `lib/storage.completeGoal()` logic and update `lib/storage.ts` to set `completedAt` (file: `lib/storage.ts`)
- [ ] T018 [P] [US2] Implement `components/CompletedGoal.tsx` representing a completed goal with Delete action (file: `components/CompletedGoal.tsx`)
- [ ] T019 [US2] Implement delete action wiring in `app/page.tsx` calling `lib/storage.deleteGoal()` (file: `app/page.tsx`)

Checkpoint: US2 should be manually verifiable independently

---

## Phase 5: User Story 3 - Responsive, accessible UI and pastel theme (Priority: P3)

**Goal**: Ensure UI is responsive and accessible, and apply the pastel theme consistently.

**Independent Test (manual)**: Resize to mobile and verify columns stack; use keyboard to open modal and submit; verify ARIA attributes.

### Manual QA (MANDATORY)

- [ ] T020 [US3] Create manual QA checklist for US3 in `specs/001-goal-tracker/manual-qas/us3.md`
- [ ] T021 [US3] Perform exploratory verification steps documented in `specs/001-goal-tracker/manual-qas/us3.md`

### Implementation

- [ ] T022 [US3] Apply responsive layout utilities and ensure columns stack in `app/page.tsx` (file: `app/page.tsx`)
- [ ] T023 [P] [US3] Add modal accessibility (focus trap, ARIA) and keyboard handlers in `components/AddGoalModal.tsx` (file: `components/AddGoalModal.tsx`)
- [ ] T024 [US3] Implement pastel theme tokens in `styles/tailwind.config.js` and document them in `styles/README.md` (files: `styles/tailwind.config.js`, `styles/README.md`)

Checkpoint: US3 should be manually verifiable independently

---

## Phase 6: Polish & Cross-Cutting Concerns

- [ ] T025 [P] Update `README.md` with usage instructions and manual QA runbook (file: `README.md`)
- [ ] T026 [P] Add lint/format scripts to `package.json` and ensure code style (file: `package.json`)
- [ ] T027 Create release notes in `specs/001-goal-tracker/release-notes.md` summarizing changes (file: `specs/001-goal-tracker/release-notes.md`)

---

## Dependencies & Execution Order

- **Setup (Phase 1)**: T001-T004 — no dependencies; can start immediately.
- **Foundational (Phase 2)**: T005-T008 — BLOCKS user stories; must finish before story implementation.
- **User Stories (Phase 3-5)**: All depend on Foundational completion. Within a story: Manual QA tasks (T009/T015/T020) should be created before implementation tasks, but implementation can proceed in parallel where marked [P].

### Story Order
- **US1 (P1)** → Implement first for MVP
- **US2 (P2)** → Can run after foundation; independent of US1 but may reuse components
- **US3 (P3)** → Runs after foundation; focuses on accessibility and theme

### Parallel Opportunities
- Tasks marked `[P]` can run in parallel (different files, no blocking dependencies). Examples: T002/T003/T004, T011/T012, T018/T023, T025/T026

---

## Parallel Execution Example: User Story 1

Run: `Create AddGoalModal`, `Create GoalCard`, `Create date helpers` in parallel (T011, T012, T014). These touch different files and will integrate via `app/page.tsx` wiring.

---

## Implementation Strategy

- MVP: Complete Phase 1 + Foundational Phase + User Story 1 (T001-T014). Stop and validate manually using `specs/001-goal-tracker/manual-qas/us1.md`.
- Incremental: Add US2, then US3; polish and release.

---

## Notes

- Automated tests are prohibited by project constitution; do not add unit, integration, or e2e tests. Use manual QA checklists provided in `specs/001-goal-tracker/manual-qas/`.

*** Format validation: All tasks follow the required checklist format with Task IDs, optional [P], Story labels for story tasks, and exact file paths.
