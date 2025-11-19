<!--
Sync Impact Report

- Version change: none -> 1.0.0
-- Modified principles: template placeholders -> Clean Code; Next.js Best Practices; Simple UX; Responsive Design; Minimal Dependencies; No Testing (NEW, supersedes others)
- Added sections: Runtime Stack Requirements
- Removed sections: none (template placeholders resolved)
- Templates requiring updates: ✅ .specify/templates/plan-template.md
						   ✅ .specify/templates/spec-template.md
						   ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: RATIFICATION_DATE is unknown and marked TODO(RATIFICATION_DATE)
-->

# todo Constitution

## Core Principles

### Clean Code
All code in this repository MUST be written with clarity, readability, and maintainability as primary goals. Files, functions, and components MUST have a single clear responsibility. Naming MUST be explicit. Comments are allowed only to explain *why* (not *what*). Refactoring to reduce complexity is REQUIRED when code becomes hard to follow.

Rationale: Clean code reduces cognitive load, speeds onboarding, and lowers technical debt.

### Next.js Best Practices
The project MUST follow Next.js idioms and performance best practices for the version declared in `package.json` (see Runtime Stack Requirements). Server and client boundaries MUST be explicit: data fetching SHOULD use Next.js data fetching patterns; pages and routing MUST follow the framework conventions; avoid frameworks or patterns that fight Next.js defaults.

Rationale: Using framework conventions improves performance, DX, and reduces surprising behavior.

### Simple UX
User interactions MUST be simple and predictable. UI components SHOULD prefer clarity over cleverness. Interactions MUST be accessible (semantic HTML, ARIA where necessary) and prioritize keyboard and screen-reader users.

Rationale: Simple, accessible UX reduces user errors and support overhead.

### Responsive Design
All public UI MUST be responsive and usable on a range of viewports (mobile → desktop). Layouts MUST adapt gracefully; breakpoints and fluid spacing MUST be documented in design tokens or Tailwind config.

Rationale: Users access the app from varied devices; responsive design is required for broad usability.

### Minimal Dependencies
Dependencies MUST be minimized. Add a dependency only when the functionality cannot be implemented simply and safely in-house. New dependencies MUST be audited for maintenance activity, size, and security surface.

Rationale: Fewer dependencies reduce maintenance burden, bundle size, and supply-chain risk.

### No Testing (NON-NEGOTIABLE)
Automated tests are PROHIBITED for this project unless the constitution is explicitly amended. This includes unit tests, integration tests, end-to-end (E2E) tests, and automated contract tests. All verification MUST be manual, documented acceptance criteria, and/or exploratory QA steps.

Rationale: The project prioritizes minimal infra and execution speed; this rule supersedes any conflicting guidance in templates or workflows.

## Runtime Stack Requirements
The repository MUST use the versions declared in `package.json`:
- Next.js: `16.0.3`
- React: `19.2.0`
- Tailwind CSS: `^4` (see `devDependencies.tailwindcss`)

Any change to these packages MUST be accompanied by an explicit constitution amendment (MINOR version bump) explaining compatibility testing and migration steps.

## Development Workflow
- Code reviews are REQUIRED for all changes; reviewers MUST verify principle compliance (Clean Code, Minimal Dependencies, No Testing, etc.).
- Linting and formatting SHOULD be enforced via CI/lint scripts, but test-run gates MUST NOT introduce automated test execution since tests are prohibited.
- Releases and versioning MUST follow semantic versioning for code; constitution changes follow the Governance section below.

## Governance
Amendments to this constitution MUST be documented in a PR that includes:
- Rationale for the change
- Impact analysis and migration plan
- Version bump recommendation (MAJOR/MINOR/PATCH) with reasoning

Approval: A constitution amendment requires approval from the project maintainers (listed in repository metadata) or a majority vote among active maintainers.

Versioning policy for constitution file:
- MAJOR for breaking governance changes (removing or redefining non-negotiable principles)
- MINOR for adding new principles or materially expanding guidance
- PATCH for wording/clarity fixes

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): provide original adoption date | **Last Amended**: 2025-11-19
