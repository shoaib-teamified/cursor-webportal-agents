---
name: webportal-investigate-bug
description: >-
  Investigates and fixes bugs in the Bluechain webportal using an 8-step process:
  read related files, find and explain root cause, list affected components,
  suggest fixes, choose the safest solution, implement, and explain regression
  risk. Use when debugging, fixing defects, diagnosing unexpected UI/API/Redux
  behavior, payment/3DS/form failures, or when the user asks to investigate a bug.
---

# Webportal Investigate Bug

Follow this process **in order**. Do not skip ahead to implementation. Do not invent a root cause without reading code. Prefer evidence from this repo’s real patterns (Redux thunks, Formik/Yup, generated `apiService`, `errorHandler`/`useSnack`, region logic).

## Process

Copy and track:

```
Investigate bug:
- [ ] 1 Read related files
- [ ] 2 Find root cause
- [ ] 3 Explain root cause
- [ ] 4 Show affected components
- [ ] 5 Suggest fixes
- [ ] 6 Choose safest solution
- [ ] 7 Implement
- [ ] 8 Explain regression risk
```

### 1 Read related files

Gather a minimal but sufficient set of files before theorizing.

- Start from the symptom (screen, error snack, wrong field, failed payment, wrong region).
- Trace: **UI → hook/store → API wrapper/`XxxService` → DTO/types → i18n/region utils**.
- Search callers of the suspicious function/action/route before editing.
- For API errors, read `src/api/errorHandler.ts` and the call site’s `useSnack` / `.catch`.
- For payments/cards/3DS, always open the feature store + related hooks (see [hotspots.md](hotspots.md)).
- Do **not** hand-edit `src/api/apiService/index.ts` while investigating.

Report briefly what you opened and what each file’s role is.

### 2 Find root cause

Identify the **single primary cause** (or ordered chain) with evidence.

- Quote or cite the exact condition/branch that fails.
- Distinguish: UI bug vs validation vs mapping vs Redux state vs API contract vs region/permission.
- Check for common webportal failure modes:
  - Stale Redux state / missing reset after navigation
  - Form metadata vs Yup schema mismatch
  - Generated DTO field renamed / wrong enum
  - Loading cleared too early / never cleared
  - Error swallowed or wrong `errors.api.*` key
  - AU/GB/GH branch missing or hardcoded country check
  - Route reachable but sidebar/permission blocks (or opposite)
  - Mixed `connect` vs hooks reading different store slices

If evidence is insufficient, say what is unknown and what to verify next — do not guess a “likely” fix as fact.

### 3 Explain root cause

Explain in plain language:

1. What the user sees
2. What the code does instead
3. Why that happens (the defect)
4. Why it started / when it triggers (if known)

Keep this short. No patch yet.

### 4 Show affected components

List concrete paths and symbols:

- Screens / dialogs / form files
- Hooks (`src/hooks/…`)
- Feature `store.ts` actions/reducers
- API wrappers / services
- Shared utils (`views/Home/utils/…`, `utils/regions.ts`, etc.)
- Tests that should cover this (or note missing coverage)

Call out blast radius: single screen vs payment money-path vs global auth.

### 5 Suggest fixes

Propose **2–3 options** when possible:

| Option | Approach | Pros | Cons / risk |
|--------|----------|------|-------------|
| A | … | … | … |
| B | … | … | … |
| C | … | … | … |

Stay within project conventions (Formik/`BaseForm`, classic Redux, `errorHandler`, SCSS modules). Do not propose React Query or rewriting large stores unless the bug requires it.

### 6 Choose safest solution

Pick the option that:

1. Fixes the root cause (not only the symptom)
2. Touches the fewest files
3. Matches nearby existing patterns
4. Avoids drive-by refactors
5. Is safest on money-sensitive paths (payment, 3DS, eCard, disbursement)

State the choice in one sentence and why.

If the user has not asked to fix yet, stop after step 6 and wait for confirmation before step 7. If they already asked to fix/investigate-and-fix, proceed.

### 7 Implement

- Implement **only** the chosen solution.
- No unrelated cleanup, renames, or “while we’re here” refactors.
- Preserve local conventions (`connect` vs hooks in that feature).
- Add/adjust a focused test when there is an existing harness pattern nearby (`testUtils`, feature `__tests__`).
- For API issues, follow `.cursor/skills/webportal-api-integration` conventions.

### 8 Explain regression risk

After the change, report:

- What could break (flows, regions, roles)
- How to manually verify (steps)
- Whether automated tests exist / were added
- Residual risk if any

## Output format (use while working)

Before implement (steps 1–6):

```markdown
## Root cause
…

## Affected components
- `path` — …

## Fix options
1. …
2. …

## Recommended (safest)
… — why
```

After implement (steps 7–8):

```markdown
## Change made
…

## Regression risk
…

## Verify
1. …
```

## Rules

- Evidence before patches
- One root cause narrative (not a laundry list of maybes presented as facts)
- Safest fix ≠ largest rewrite
- Payment / 3DS / eCard bugs: bias to minimal, well-scoped changes; expand reads via [hotspots.md](hotspots.md)
- Never “fix” by editing generated `apiService`

## Related skills

- API wiring: `.cursor/skills/webportal-api-integration`
