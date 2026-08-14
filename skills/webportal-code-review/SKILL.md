---
name: webportal-code-review
description: >-
  Reviews changed files in the Bluechain webportal for performance, accessibility,
  security, memory leaks, duplicate code, unused imports, naming, architecture,
  and readability; suggests improvements ranked Critical/High/Medium/Low with
  affected files and possible solutions; then provides manual regression steps for
  Critical/High/Medium breaking or behavioral risks (and asks before generating
  Low-level steps). Use when the user asks for a code review, PR review, review of
  changed files, or feedback on a diff before merge.
---

# Webportal Code Review

Review **changed files** only (git diff / staged / PR scope the user names). Do not rewrite the feature unless asked. Cite file paths and line-adjacent context. Ground feedback in this stack: React 18, classic Redux + thunks, Formik/Yup/`BaseForm`, MUI, SCSS modules, generated `apiService`, `errorHandler`/`useSnack`.

## Process

```
Code review:
- [ ] 1 Scope changed files
- [ ] 2 Review against checklist
- [ ] 3 Suggest improvements (affected files + possible solution)
- [ ] 4 Rank every issue
- [ ] 5 Summarize verdict
- [ ] 6 Regression steps (Critical / High / Medium; ask for Low)
```

### 1 Scope changed files

- Prefer `git diff` / PR files the user specified.
- Skip generated noise unless the change is the generation itself: `src/api/apiService/index.ts`.
- Flag accidental edits to generated API code as **Critical**.

### 2 Look for

Review every changed file against:

| Category | What to check |
|----------|----------------|
| **Performance** | Unnecessary re-renders, heavy work in render, missing keys, large lists without virtualization/pagination where already used nearby, sync work on payment/hot paths, redundant API calls |
| **Accessibility** | Interactive elements keyboard-reachable, labels/`htmlFor`, dialog focus, icon-only buttons need accessible names, color-only status, form errors announced |
| **Security** | XSS (`dangerouslySetInnerHTML` / unsanitized HTML), secrets in client, token handling, open redirects, over-exposed PII in logs/snacks, trusting client-only role checks for sensitive actions |
| **Memory leaks** | `useEffect` missing cleanup (SignalR, timers, listeners, intervals), subscriptions after unmount, blob/object URLs not revoked |
| **Duplicate code** | Copy-pasted mappers/columns/validation that should share an existing util/hook/component |
| **Unused imports** | Dead imports, unused vars/exports introduced by the change |
| **Naming** | Misleading names; utils should be domain-prefixed flat helpers (`views/Home/utils/…`), not generic `helpers.ts` / nested `utils/` |
| **Architecture** | Wrong layer (API mapping in JSX, hand-edited `apiService`, new HTTP client, React Query); Redux vs local state mismatch; route/sidebar/permission not updated together; breaks TARGET-LAYOUT conventions |
| **Readability** | Deep nesting, unclear control flow, magic values, comments that contradict code, oversized functions/components without need |

### 3 Suggest improvements

Every finding **must** include all of the following:

1. **What is wrong** (1–2 sentences) — grounded in the diff
2. **Affected files** — list **every** changed (or directly implicated) file/path the finding applies to; include symbol or nearby lines when useful. Prefer a bullet list when more than one file.
3. **Possible solution** — concrete, minimal fix that matches nearby project patterns (enough that a developer could apply it without guessing). Prefer a short code sketch or call-shape when clearer than prose alone.
4. Do **not** implement unless the user asks

Do not emit a finding with only a vague “suggestion: …” and a single path if multiple call sites / files share the bug — enumerate them under **Affected files**.

### 4 Rank issues

Every issue **must** have one severity:

| Rank | Use when |
|------|----------|
| **Critical** | Security hole, data loss, broken auth, payment/money-path correctness bug, editing generated `apiService`, likely production incident |
| **High** | Clear functional bug, memory leak on mounted flows, a11y blocker for primary task, major architecture violation that will spread |
| **Medium** | Perf concern on common paths, maintainability/duplication, naming that will confuse, missing error/loading handling on user actions |
| **Low** | Nits, unused imports, minor readability, optional cleanups |

If nothing in a category, omit it — do not pad.

### 5 Summarize verdict

End with:

- **Blockers**: Critical + High count (merge advice)
- **Worth fixing before merge**: Medium
- **Optional**: Low
- One-line overall: approve / approve with nits / request changes

### 6 Regression steps for breaking / behavioral risks

After the verdict, identify findings that are **breaking changes** or **behavioral risks** (wrong money/state, UI desync, wiped fields, removed enums/APIs, changed validation, remount/reset side effects, region/permission regressions).

#### Always include (do not wait to be asked)

If there is **at least one Critical, High, or Medium** finding that can break or change user-visible / money-path behavior, append a **Regression checklist** section in the **same review response**.

For each such finding:

1. Short title tied to the finding (severity + ID or path)
2. **Files under test** — the same affected files from the finding (so QA knows what changed)
3. Goal (what to prove)
4. Numbered manual steps (concrete screens, actions, data)
5. **Fail if** / **Pass if** criteria
6. Optional one-line matrix row for quick scanning

Group steps by severity: Critical → High → Medium.

Keep steps executable by a human QA/dev without debugger jargon unless state fields are the clearest signal (`scheduledType`, `billAmount`, etc.).

If there are Critical/High/Medium findings but **none** are regressable behavioral risks (e.g. pure naming with no runtime effect), say so briefly and skip empty checklists.

#### Low — ask first

Do **not** auto-generate regression steps for **Low** findings.

After the verdict (and after Critical/High/Medium regression steps if any), ask:

> Want me to generate regression steps for the Low findings as well?

Only generate Low-level steps if the user says yes (or explicitly asks for Low steps).

## Output format

```markdown
## Scope
Files reviewed: …

## Findings

### Critical
- **[Category]** <what is wrong>
  - **Affected files:**
    - `path/to/FileA.tsx` — `symbolOrNearby` (optional line hint)
    - `path/to/FileB.ts` — …
  - **Possible solution:** <concrete fix / short sketch>

### High
- **[Category]** …
  - **Affected files:**
    - `…`
  - **Possible solution:** …

### Medium
- …

### Low
- …

## Verdict
Request changes | Approve with nits | Approve
Blockers: N Critical, N High

## Regression checklist
### Critical
#### C1 — …
**Files:** `path/A`, `path/B`
**Goal:** …
1. …
**Fail if:** …
**Pass if:** …

### High
#### H1 — …
**Files:** …
…

### Medium
#### M1 — …
**Files:** …
…

Want me to generate regression steps for the Low findings as well?
```

Omit empty severity subsections under Findings or Regression checklist. Omit the Low question if there are no Low findings.

For a single-file finding, still use the **Affected files** / **Possible solution** structure (one bullet is fine). Do not collapse back to a one-line `path — suggestion:` format.

## Project-specific red flags

- Introducing React Query / SWR / a second axios instance
- Swallowing API errors without `errorHandler` / `useSnack`
- Payment / 3DS / eCard changes without clear loading + failure paths
- Region logic hardcoded to one country when `utils/regions` / i18n should apply
- New nested `Home/**/utils` or `Root/**/utils` folders (use flat domain-prefixed files)
- `eslint --fix` style drive-by edits mixed into unrelated PR files
- Calling fee/amount helpers with a React context object **immediately after** `setX(...)` without passing the new values (stale snapshot vs old Redux `store.getState()`)

## Rules

- Evidence from the diff — no speculative “might be slow” without a reason
- Prefer fewer, sharper findings over exhaustive nits
- Rank honestly; do not inflate Low to High
- Review only — no drive-by refactors in the report as if required
- Every finding lists **Affected files** and a **Possible solution**
- Always attach Critical/High/Medium regression steps when those severities include behavioral/breaking risk; include **Files** on each regression item
- Never auto-emit Low regression steps — ask first
