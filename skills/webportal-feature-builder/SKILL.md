---
name: webportal-feature-builder
description: >-
  Builds large Bluechain webportal features in phases: understand requirements,
  architecture, task breakdown, implement one task at a time, review, then
  documentation — without coding immediately. Use when the user asks to build a
  large feature, epic, multi-phase feature, or to act as a feature builder agent.
---

# Webportal Large Feature Builder

Build large features (example shape: “User Management”, payments epics, admin tools) **without coding immediately**.

Work **one phase at a time**. Stop for confirmation at phase gates unless the user explicitly says to continue through multiple phases. In Phase 4, implement **exactly one task**, then pause for review/approval before the next task.

Reuse sibling skills where they apply: `webportal-architecture`, `webportal-api-integration`, `webportal-code-review`, `webportal-documentation`, `webportal-security`, `webportal-accessibility`, `webportal-commit-message`.

## Phases

```
Large feature:
- [ ] Phase 1 Understand requirements
- [ ] Phase 2 Create architecture
- [ ] Phase 3 Break into tasks
- [ ] Phase 4 Implement one task
- [ ] Phase 5 Run review
- [ ] Phase 6 Generate documentation
```

### Phase 1 — Understand requirements

**Do not code.**

Produce:

- Problem statement / user goals
- Actors & roles (customer, support, admin, …)
- In scope / out of scope
- Functional requirements (numbered)
- Non-functionals (region AU/GB/GH, a11y, security, performance if relevant)
- Data entities & primary flows
- Edge cases & failure modes
- Open questions / assumptions (explicit)

**Gate:** Confirm requirements (or listed assumptions) with the user before Phase 2.

### Phase 2 — Create architecture

**Do not code.**

Follow `webportal-architecture` and deliver:

- Folder structure
- Responsibilities
- Hooks / Components / Types
- API / State / Caching
- Testing approach
- Tradeoffs

Align with Redux + Formik + generated `apiService` + TARGET-LAYOUT. No React Query unless the user demands a migration design.

**Gate:** Confirm architecture before Phase 3.

### Phase 3 — Break into tasks

**Do not code.**

Create an ordered backlog of **small, shippable tasks**:

| ID | Task | Depends on | Files (expected) | Done when |
|----|------|------------|------------------|-----------|
| T1 | … | — | … | … |

Rules:

- Each task ≤ ~1 focused PR-sized change when possible
- Separate: types/API → store → UI → permissions/routes → tests → i18n
- Mark money/auth-sensitive tasks clearly
- First implementation task should unlock vertical slice if feasible (thin end-to-end), otherwise foundation (types/API) first — state which strategy and why

**Gate:** Confirm task order; user picks or approves **T1** (or next task) for Phase 4.

### Phase 4 — Implement one task

Implement **only the agreed single task**.

- Match repo patterns; use `webportal-api-integration` for API work
- No drive-by refactors outside the task
- Do not edit generated `src/api/apiService/index.ts` by hand
- Update the task checklist status when done
- Summarize: what changed, how to verify, what’s next

**Gate:** Stop. Do not start the next task until the user says so (or explicitly says “continue to next task”).

Typical loop: Phase 4 → Phase 5 (for that task) → next Phase 4 …

### Phase 5 — Run review

Review **the task’s diff** (or cumulative feature branch if asked) using:

- `webportal-code-review` (required)
- `webportal-security` / `webportal-accessibility` / `webportal-performance` when the task touches those surfaces

Output ranked findings + verdict. Fix **Critical/High** from this task if the user wants fixes in-loop; otherwise list follow-ups as new tasks.

**Gate:** User accepts review (or fix pass) before more implementation or docs.

### Phase 6 — Generate documentation

When the feature (or agreed milestone) is complete enough, use `webportal-documentation`:

- README
- Architecture
- Flow diagram
- API documentation
- Edge cases
- Testing strategy
- Known limitations

Prefer `docs/features/<TICKET-or-name>/` when writing files. Don’t invent undocumented APIs.

## Output templates

**Phase 1**

```markdown
## Requirements — <Feature>
### Goals
### Scope
### Requirements
### Edge cases
### Assumptions / questions
```

**Phase 2** — architecture sections from `webportal-architecture`

**Phase 3**

```markdown
## Task backlog
| ID | Task | Depends | Done when |
|----|------|---------|-----------|
| T1 | … | — | … |

## Suggested first task
T1 — why
```

**Phase 4**

```markdown
## Implementing <Tx>
### Changes
### Verify
### Next task
```

**Phase 5** — code-review output format

**Phase 6** — documentation sections

## Rules

- **Don't code immediately** — Phases 1–3 are design-only
- **One task per Phase 4** — no multi-task bursts unless user opts in
- Preserve payment/auth safety; escalate risky tasks in the backlog
- Keep ticket id visible when known (`PAY-…`) for commits/docs
- If requirements are unclear, ask — don’t silently expand scope

## Anti-patterns

- Jumping to implementation from a one-line prompt
- Architecture that introduces new state/data libraries by default
- Giant “Phase 4: build everything” tasks
- Skipping review/docs at the end of a large feature
- Coding while open questions in Phase 1 are unresolved (unless user accepts assumptions in writing)

## Example feature prompt

> Build User Management.

Expected agent behavior: run Phase 1 for User Management, stop with questions/assumptions — **not** generate CRUD screens first.
