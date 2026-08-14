---
name: webportal-refactor
description: >-
  Refactors Bluechain webportal code to reduce complexity, remove duplication,
  and improve readability while maintaining functionality and avoiding breaking
  changes. Use when the user asks to refactor, clean up, simplify, deduplicate,
  extract helpers, or improve structure without changing behavior.
---

# Webportal Refactor

Refactor existing code to be simpler and clearer. **Behavior must stay the same.** Prefer small, reviewable steps over large rewrites.

## Goals

Hold every change against these goals:

| Goal | Meaning |
|------|---------|
| **Reduce complexity** | Fewer branches, shallower nesting, smaller functions/components, clearer control flow |
| **Remove duplication** | One shared helper/component/hook instead of copy-paste |
| **Improve readability** | Names that match intent, obvious data flow, less noise |
| **Maintain functionality** | Same inputs → same outputs, same UX, same API contracts |
| **Don't introduce breaking changes** | No public API/prop/route/Redux action renames unless user explicitly allows; no behavior shifts |

If a change helps readability but risks behavior (payment, 3DS, auth, region), **do not take it** — suggest it separately.

## Process

```
Refactor:
- [ ] 1 Scope & baseline
- [ ] 2 Identify targets
- [ ] 3 Plan safe steps
- [ ] 4 Refactor incrementally
- [ ] 5 Verify behavior preserved
- [ ] 6 Summarize
```

### 1 Scope & baseline

- Limit to files/paths the user named (or the active feature).
- Note current behavior: user flows, Redux actions dispatched, API payloads, validation rules.
- Skim callers before moving/renaming exports.
- Do **not** edit generated `src/api/apiService/index.ts`.

### 2 Identify targets

Look for high-value, low-risk opportunities:

- Duplicated mappers, column defs, Yup snippets, snack/error `.catch` blocks
- Oversized components that mix UI + API mapping + Redux
- Deep `if/else` that can be early-return or small pure helpers
- Inline magic strings/numbers that already have constants nearby
- Nested `utils` / generic `helpers.ts` that should be flat domain-prefixed files (`views/Home/utils/…`)

Skip cosmetic churn (reordering imports-only PRs, mass renames, “modernize entire file”).

### 3 Plan safe steps

Propose a short ordered plan before large edits. Prefer:

1. Extract pure helpers (no React) first
2. Deduplicate identical blocks into one util/hook
3. Simplify control flow in place
4. Only then split components if still needed

State what you will **not** change (action type strings, route paths, DTO shapes, Formik field names, i18n keys) unless asked.

### 4 Refactor incrementally

| Do | Don't |
|----|-------|
| Extract shared logic next to existing patterns | Introduce React Query / new state libraries |
| Keep `errorHandler` + `useSnack` patterns | Invent a new error framework |
| Match local style (`connect` vs hooks in that feature) | Convert whole feature to hooks “while refactoring” |
| Preserve prop names and Redux action constants | Rename public APIs for taste |
| Move utils to domain-prefixed flat files | Create nested `**/utils/` under Home/Root views |
| Small commits/steps when user wants | Mix refactor with unrelated feature work |

Preserve:

- Form field `name`s and Yup shapes (unless user asked to change validation)
- Generated service call signatures
- Route enums / URLs / permission checks
- Payment amount/date/method mapping semantics

### 5 Verify behavior preserved

Before finishing:

- Trace the main path: UI → store/hook → API — same as before
- Confirm loading/error/success still fire
- For payments/cards/3DS: call out manual checks (pay-now, part-pay, scheduled if touched)
- Run or note nearby tests if present; do not delete tests to make refactor “pass”

### 6 Summarize

Report:

- What complexity/duplication was reduced
- Files touched
- What was intentionally left alone
- Residual risk (should be low); how to smoke-test

## Output format

Before large edits:

```markdown
## Refactor plan
- Goal focus: complexity | duplication | readability
- Steps: …
- Won't change: …
- Risk: Low | Medium — why
```

After:

```markdown
## Done
- …

## Preserved behavior
- …

## Smoke-test
1. …
```

## Safe extraction patterns (this repo)

- **Pure mapper**: form/DTO mapping → `src/api/<domain>.ts` or `views/Home/utils/<area><Kind>.ts`
- **Shared columns/formatters**: table column modules under existing utils naming
- **Repeated async call UX**: thin helper or existing hook style (`useSnack`, local `loading`) — not a new data library
- **Conditional UI**: keep Formik/`BaseForm` metadata patterns; don't replace with a new form system

## Stop conditions (ask user first)

- Renaming Redux action type strings or persisted state keys
- Changing route paths or permission gates
- Altering payment / 3DS / eCard request payloads
- Wide MUI / Router / CRA upgrades framed as “refactor”
- Behavior change requested implicitly (“make it better” on money paths) — clarify vs pure refactor

## Related skills

- Bugs: `webportal-investigate-bug` (if behavior is already wrong — fix first, then refactor)
- API shape: `webportal-api-integration`
- Review after refactor: `webportal-code-review`
