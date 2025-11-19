````markdown
# Implementation Plan: 001-goal-tracker

**Branch**: `001-goal-tracker` | **Date**: 2025-11-19 | **Spec**: `spec.md`
**Input**: Feature specification from `/specs/001-goal-tracker/spec.md`

## Summary

Build a lightweight, single-feature Next.js (app dir) web application called GoalTracker that stores goals in `localStorage`, uses Tailwind CSS theme tokens for a soft pastel palette (Tailwind `@theme` usage), composes UI from `shadcn` components, and uses `date-fns` for date calculations/formatting. Automated tests are explicitly PROHIBITED by the repository constitution; verification will use manual QA checklists.

## Technical Context

**Language/Version**: JavaScript/TypeScript + Next.js `16.0.3` (see constitution)  
**Primary Dependencies**: Next.js, React, Tailwind CSS, `shadcn/ui` components, `date-fns`  
**Storage**: Browser `localStorage` only (device-local persistence)  
**Testing**: PROHIBITED by project constitution — manual QA checklists required.  
**Target Platform**: Web (Next.js app)  
**Project Type**: Frontend-only single-web app (no backend)  

**Performance Goals / Constraints**
- Small bundle size: avoid heavy dependencies beyond `shadcn` and `date-fns`.
- Offline resilience for basic UX (since data is `localStorage`).

## Constitution Check

GATE: Must pass before Phase 0 research. This plan follows the repository constitution: pinned runtime versions (Next.js `16.0.3`, React `19.2.0`, Tailwind `^4`), minimal dependencies, accessibility, responsive design, and NO automated tests.

## Project Structure (selected)

``text
frontend/ (root app)
├── app/
│   ├── layout.tsx
│   ├── page.tsx            # main GoalTracker page (two-column layout)
│   └── globals.css         # Tailwind imports
├── components/
│   ├── GoalCard.tsx        # active goal UI
│   ├── CompletedGoal.tsx   # completed goal entry
│   ├── AddGoalModal.tsx    # shadcn-based modal form
│   └── ThemeProvider.tsx   # theme helper (if needed)
├── lib/
│   ├── storage.ts          # localStorage wrapper + migration helpers
│   └── date.ts             # date-fns helper functions
├── styles/
│   └── tailwind.config.js  # theme tokens (pastel palette)
└── manual-qas/
    └── goaltracker-qa.md   # manual QA checklists
```

Notes: This repository already uses Next.js app folder; integrate there. No backend or API routes required.

## Data Model (lightweight)

- Goal
  - id: string (UUID or timestamp-based)  
  - title: string  
  - endDate: ISO date string  
  - completedAt: ISO date string | null  
  - createdAt: ISO date string  

Storage format (in `localStorage`): `goaltracker:v1` → JSON array of Goal objects. Provide migration path in `storage.ts` for future versions.

## Implementation Tasks (Phase 1 → Phase 3)

Phase 1 — Foundation

- [ ] T001 Configure Tailwind v4 with theme tokens (soft pastel palette) using the `theme` section. Export a small set of design tokens: `--color-bg`, `--color-card`, `--color-accent`, `--color-urgent`, spacing tokens.  (files: `tailwind.config.js`, `globals.css`)
- [ ] T002 Add `date-fns` and document usage for days-left calculation and formatting (files: `lib/date.ts`).
- [ ] T003 Add `shadcn/ui` package and minimal setup for using the Modal, Button and Checkbox components (files: `components/AddGoalModal.tsx`, `components/GoalCard.tsx`).
- [ ] T004 Create `lib/storage.ts` with a small typed wrapper around `localStorage` and migration helpers. Export functions: `getGoals()`, `saveGoals()`, `addGoal()`, `completeGoal()`, `deleteGoal()`.

Phase 2 — Core UX

- [ ] T005 Implement two-column layout in `app/page.tsx` using responsive utilities (Left: Active Goals, Right: Completed Goals). Ensure stacking on narrow viewports.
- [ ] T006 Implement `AddGoalModal` (shadcn modal) with fields Title (string) + End Date (date input). Validate Title non-empty and End Date is a valid future date. On submit, persist via `lib/storage`.
- [ ] T007 Implement `GoalCard` showing title, days-left (using `date-fns`), and an urgency highlight when days-left <= 3. Include a checkbox to mark completed (calls `completeGoal`).
- [ ] T008 Implement `CompletedGoal` with a Delete action to permanently remove from `localStorage`.

Phase 3 — Polish & Accessibility

- [ ] T009 Add keyboard accessibility for modal (focus trap, ARIA attributes) and ensure semantic HTML.
- [ ] T010 Create `manual-qas/goaltracker-qa.md` listing manual acceptance steps for each user story and device sizes.
- [ ] T011 Document design tokens and how to change theme colors (small README in `styles/`).

Phase 4 — Release

- [ ] T012 Perform manual QA per `manual-qas/goaltracker-qa.md` and mark checklist items done.
- [ ] T013 Final code review: confirm compliance with constitution principles (no added tests, minimal dependencies, responsive, accessible).

## Edge Cases & Failure Handling

- End Date in the past: show as 0 days left and mark as urgent. Prevent creation of goals with end date in the past via validation UI but allow import/migration handling.
- localStorage quota exceeded: show graceful error message and offer deletion UI for old completed goals.
- Clock skew / timezone: store dates in ISO format and compute days-left using local timezone; document behavior.

## Manual QA / Acceptance

- Provide step-by-step manual checks in `manual-qas/goaltracker-qa.md`: add goal, urgent highlight, complete goal move, delete completed goal, mobile stacking, keyboard modal control, color contrast checks.

## Dependencies to Add (developer action)

- `date-fns` (lightweight, tree-shakeable)  
- `@/shadcn/ui` (or the shadcn packages used by project style)  
- No testing frameworks to be added.

Install example (developer-run):

```powershell
# from repository root
pnpm install date-fns @shadcn/ui
```

Note: use existing package manager in the repo (check `package.json`). If adding `shadcn` requires additional peer deps, review before installing to preserve minimal-deps principle.

## Rollout & Migration Notes

- Data stored under `goaltracker:v1` — include migration function in `lib/storage` to upgrade older formats.
- If future requirement demands server sync, amend constitution (per governance) before adding backend/auth.

## Success Criteria

- SC-001: Users can add a goal and immediately see it in Active Goals (manual verification).  
- SC-002: Goals within 3 days are visually highlighted on page load (manual verification).  
- SC-003: Users can complete a goal and see it in Completed Goals (manual verification).  
- SC-004: Completed goals can be permanently deleted (manual verification).  
- SC-005: UI is responsive (manual verification on mobile and desktop).  

````
