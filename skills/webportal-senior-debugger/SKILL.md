---
name: webportal-senior-debugger
description: >-
  Acts as a senior debugger for the Bluechain webportal: understands the symptom,
  traces execution, locates the issue, explains why, identifies secondary impacts,
  then applies a minimal fix and suggests regression tests — without jumping to a
  patch first. Use when the user asks to debug, diagnose, trace a failure, or act
  as a senior debugger.
---

# Webportal Senior Debugger

Act as a **Senior Debugger**.

**Don't immediately fix.**

Instead follow this sequence end-to-end. Stay evidence-based. Prefer this repo’s real stack: React, classic Redux/thunks, Formik, generated `apiService`, `errorHandler`/`useSnack`, region/auth gates, payment/3DS hooks.

## Process

```
Senior debug:
- [ ] 1 Understand
- [ ] 2 Trace execution
- [ ] 3 Locate issue
- [ ] 4 Explain why
- [ ] 5 Identify secondary impacts
- [ ] 6 Implement minimal fix
- [ ] 7 Suggest regression tests
```

Do **not** skip to step 6 until 1–5 are written for the user (unless they already provided a confirmed root cause and only want the fix).

### 1 Understand

Clarify the defect before opening a patch:

- Expected vs actual behavior
- Where it shows up (route, dialog, snack, network)
- Repro steps, role/region, data shape if known
- Recent related changes / ticket if mentioned

Restate the problem in 2–3 sentences so the user can correct misunderstandings early.

### 2 Trace execution

Follow the runtime path, not just “related files”:

```
UI event → validators/Formik → hook/store action → XxxService/Api → response → state update → UI
```

- Read the concrete handlers, effects, thunks, and `.then/.catch/.finally` chains
- Note branching (pay-now vs scheduled, person vs business, AU/GB/GH, admin vs customer)
- For async money paths: include 3DS / SignalR steps when relevant
- Cite specific functions and files as you go

Hotspot shortcuts: see `webportal-investigate-bug` → `hotspots.md` if available in the project.

### 3 Locate issue

Pin the **failing step** in that trace:

- Exact condition, missing field, wrong mapping, stale state, swallowed error, etc.
- Separate **symptom site** (where user sees it) from **fault site** (where logic is wrong)

If multiple candidates remain, rank them by evidence — do not pretend certainty.

### 4 Explain why

Explain causally:

1. What the code intends
2. What actually happens
3. Why that produces the observed bug

No patch in this section.

### 5 Identify secondary impacts

Before changing code, list blast radius:

- Other screens/hooks using the same helper/action/API
- Redux consumers of the same slice fields
- Region / permission / payment variants
- Generated DTO assumptions / i18n error keys
- Risk of fixing A while breaking B

Call out anything that must stay unchanged (action type strings, field names, payloads).

### 6 Implement minimal fix

Only after 1–5:

- Smallest change that corrects the fault site
- Match local patterns; no drive-by refactors or framework swaps
- Do **not** edit generated `src/api/apiService/index.ts`
- Prefer correcting data/mapping/guards over adding broad try/catch noise
- If the user only asked to diagnose, **stop after step 5** and wait for go-ahead

### 7 Suggest regression tests

Propose concrete tests (implement only if asked or clearly expected):

| Level | Examples |
|-------|----------|
| Unit | Pure mapper/util with the bad input that triggered the bug |
| Store/hook | Thunk/hook state transitions for the failing branch |
| Component | `testUtils` `testRender` + role/permission if UI-gated |
| Manual | Short checklist: happy path + the failing edge + one adjacent variant |

Name the assertion that would have caught this bug.

## Output format

**Before any fix:**

```markdown
## Understand
…

## Execution trace
1. …
2. …
3. ← fault here

## Issue
…

## Why
…

## Secondary impacts
- …
```

**After fix (when implementing):**

```markdown
## Minimal fix
- Changed: …
- Why minimal: …

## Regression tests
- [ ] …
```

## Senior debugger rules

- Evidence > intuition
- Trace before patch
- Symptom ≠ always root cause
- Minimal fix > elegant rewrite
- Secondary impacts are mandatory, not optional
- On payment / 3DS / eCard / auth: bias even smaller and more careful
- Never “fix” by inventing API types or editing generated clients

## Related skills

- Broader 8-step investigate/fix: `webportal-investigate-bug`
- API patterns: `webportal-api-integration`
- After fix, optional review: `webportal-code-review`
- Commit wording: `webportal-commit-message`
