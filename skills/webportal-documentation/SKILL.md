---
name: webportal-documentation
description: >-
  Generates Bluechain webportal documentation including README, architecture,
  flow diagrams, API docs, edge cases, testing strategy, and known limitations.
  Use when the user asks for docs, README, architecture write-up, flow diagrams,
  API documentation, or feature/module documentation.
---

# Webportal Documentation

Generate accurate docs from the **current codebase** (and related `docs/` if present). Prefer evidence over memory. Do not invent endpoints, props, or flows that are not in the code.

## Generate

Unless the user narrows scope, produce these sections (as one doc or split files):

| Section | Purpose |
|---------|---------|
| **README** | What it is, when to use it, quick start, key files |
| **Architecture** | Layers, ownership, data/state boundaries |
| **Flow Diagram** | Mermaid (or ASCII) for main user/system flows |
| **API documentation** | Services/methods, payloads, errors, auth notes |
| **Edge cases** | Region, roles, empty/error, payment/3DS, permissions |
| **Testing strategy** | What to test, how (`testUtils`, mocks), gaps |
| **Known limitations** | Debt, missing coverage, fragile areas, out of scope |

## Process

```
Documentation:
- [ ] 1 Scope the subject
- [ ] 2 Read code + existing docs
- [ ] 3 Draft required sections
- [ ] 4 Verify against code
- [ ] 5 Write files (if asked) or paste in chat
```

### 1 Scope the subject

Clarify (or infer from open files):

- Feature / screen / hook / API domain / whole app area
- Audience: new teammate, PR reviewer, or support
- Output location: chat only vs `docs/features/<id>/` vs module README

Default feature path when writing files:

`docs/features/<TICKET-or-name>/README.md` (and split files if large)

### 2 Read code + existing docs

Minimum reads:

- Entry UI + routes
- Feature `store.ts` / hooks
- API: `api/apiService` usage and any `src/api/*` wrappers
- `errorHandler` / `useSnack` call sites if user-facing
- Existing `docs/` for the same feature (do not contradict without noting)

For payments, also check Confirmation / 3DS / How as needed.

### 3 Draft required sections

#### README

```markdown
# <Name>

## Overview
…

## Who it's for / When it runs
…

## Quick start (dev)
- Key routes: …
- Feature flag / permission: … (if any)

## Key files
| Path | Role |
|------|------|

## Related docs
- Architecture, flows, API — below or linked
```

#### Architecture

Cover:

- UI components → hooks → Redux slice → `XxxService` / handwritten API
- Shared dependencies (`BaseForm`, `Table`, region/i18n)
- What must **not** be edited (e.g. generated `apiService`)

#### Flow Diagram

Use mermaid. Prefer sequence or flowchart for the primary happy path; add a second diagram only if a major alternate path exists (e.g. 3DS).

```mermaid
sequenceDiagram
  participant User
  participant UI
  participant Store
  participant API
  User->>UI: …
  UI->>Store: …
  Store->>API: …
  API-->>UI: …
```

#### API documentation

Table per operation actually used:

| Operation | Client | Request | Response | Errors / notes |
|-----------|--------|---------|----------|----------------|
| … | `BusinessService.foo` / `api/eCard` | … | … | `errorHandler` → snack |

Note auth: Bearer via `src/api/index.ts`; call out pre-login SMS exceptions if relevant.

#### Edge cases

Bullet list with trigger → expected behavior. Include when applicable:

- AU / GB / GH
- Customer vs support/admin roles
- Empty lists, partial failures, 401/403
- Loading / double-submit
- Payment: part-pay, scheduled, bulk, insufficient funds, 3DS fail/cancel

#### Testing strategy

- Unit: pure mappers/utils
- Store/thunk tests if pattern exists nearby
- Component: `src/testUtils` `testRender` + roles/permissions
- Manual QA checklist (steps)
- Explicit **gaps** (untested money paths, missing snapshots, etc.)

#### Known limitations

Honest constraints: sparse tests, large `store.ts`, mixed `connect`/hooks, i18n literals, SignalR dependency, etc. Only claim what you verified.

### 4 Verify against code

Before finishing:

- Every API method name exists in code
- Routes/permissions match `Routes` / `AuthRoute` / sidebar if documented
- Diagrams match actual dispatch/call order
- No React Query / fictional layers

### 5 Write vs chat

- If user said “generate docs” without a path → deliver in chat (or ask where to write)
- If they named a path / “add to docs/” → write markdown files there
- Do not update app README unless asked

## Output layout (default single file)

```markdown
# <Subject> Documentation

## README
…

## Architecture
…

## Flow Diagram
…

## API documentation
…

## Edge cases
…

## Testing strategy
…

## Known limitations
…
```

Split into `README.md`, `ARCHITECTURE.md`, `API.md`, etc. when the user wants multiple files or content is large.

## Style rules

- Concise; tables over long prose
- Absolute-from-`src/` paths in tables
- Mark unknowns as **Unknown — verify** instead of guessing
- Keep secrets out of docs (no tokens, env values beyond variable **names**)

## Related skills

- Accurate API wiring: `webportal-api-integration`
- After behavior change: update docs or note drift
- Review doc PRs: `webportal-code-review` (readability / accuracy)
