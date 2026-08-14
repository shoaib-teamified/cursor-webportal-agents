---
name: webportal-code-health
description: >-
  Runs a weekly Bluechain webportal code-health review aligned with CodeScene
  (hotspots × smells, Green/Yellow/Red health) and SonarQube Clean Code
  (Reliability / Security / Maintainability, cognitive complexity, duplication,
  debt ratio). Finds dead code, complexity, DRY violations, large files, unused
  packages, architecture drift, and tech debt — then produces a prioritized
  report. Use when the user asks for a code health review, repo health check,
  tech-debt scan, CodeScene/Sonar-style audit, or weekly engineering hygiene report.
---

# Webportal Weekly Code Health Review

Review the **repository** (or a stated subtree) for maintainability and delivery risk using **CodeScene-style behavioral prioritization** and **SonarQube Clean Code** quality gates. Produce a **prioritized report** — do not start a large cleanup unless the user asks to act on items.

Be evidence-based. Prefer commands + code search + git history over vibes. Label confidence: **Confirmed** vs **Suspected**.

**Stack context:** React 18, classic Redux + thunks, Formik/Yup/`BaseForm`, MUI, SCSS modules, generated `apiService`, `errorHandler`/`useSnack`. Do not recommend React Query as the cure-all.

## Standards model (CodeScene + SonarQube)

### CodeScene Code Health bands

Score each reviewed file (approximate 1–10 from smell density; do not invent precision you cannot measure):

| Band | Score | Meaning |
|------|-------|---------|
| **Green** (Healthy) | ≥ 9 | Easy to change; few/no critical smells |
| **Yellow** (Warning) | 4–8 | Maintenance friction; elevated defect risk |
| **Red** (Alert) | < 4 | Severe technical debt; hard to evolve safely |

Primary KPI (CodeScene): **Hotspot Code Health** — low health in frequently changed files matters more than low health in cold code.

### SonarQube software qualities

Classify every finding under one primary quality:

| Quality | Maps to | Examples |
|---------|---------|----------|
| **Reliability** | Bugs / likely-wrong behavior | Unreachable money-path branches, missing error handling that swallows failures, racey effects |
| **Security** | Vulnerabilities / hotspots | XSS (`dangerouslySetInnerHTML`), secrets in client, open redirects, over-exposed PII |
| **Maintainability** | Code smells / debt | Cognitive complexity, duplication, Brain Classes, dead code, naming, architecture drift |

### Thresholds (defaults — treat as quality-gate style)

Use these **method/file-level** thresholds (SonarS3776 + CodeScene-style compounds). Flag when exceeded; cite evidence.

| Metric | Threshold | Source |
|--------|-----------|--------|
| Cognitive complexity (per function) | **≤ 15** | SonarQube S3776 (TS/JS default) |
| Cyclomatic complexity (per function) | **≤ 10** warn; **≥ 15** severe | CodeScene Complex Method / industry gate |
| Nesting depth | **≤ 3** warn; **≥ 4** severe | CodeScene Nested Complexity |
| Function length (LoC, excl. blanks/comments approx.) | **≤ 50** prefer; **≥ 70** Large Method | CodeScene Large Method |
| Function parameters | **≤ 7** warn; **≥ 8** smell | Excess arguments / Primitive Obsession proxy |
| File size (human-written `.ts`/`.tsx`) | **≤ 400** healthy; **400–800** Yellow; **> 800** Brain Class candidate | CodeScene Lines of Code / Brain Class |
| Duplicated block | ≥ **10 lines** / ~**100 tokens** of near-identical logic across files | SonarQube duplication (non-Java) |
| Duplication density (scope sampled) | **≤ 3%** on focused new/hot areas | Sonar way quality gate |
| Debt markers | `TODO`/`FIXME`/`HACK`/`XXX` | Track count + hotspot co-location |
| Test coverage on money / auth paths | Prefer **≥ 80%** of critical branches covered or explicitly tested | Sonar way new-code coverage target |

**Brain Class (God Class)** — flag when a file is large **and** has many exports/functions **and** at least one Brain Method (high LoC + high cyclomatic/cognitive complexity + nested logic + central to the module).

**Brain Method (God Function)** — flag compound: large + complex + nested + central (not merely “long”).

## Find (smell catalog)

Scan using CodeScene smell groups + Sonar maintainability/reliability/security lenses. Keep webportal-specific checks.

### Module smells (file / folder)

| Smell | What to find |
|-------|----------------|
| **Brain Class / God Class** | Oversized `store.ts`, screens, utils; many responsibilities + ≥1 Brain Method |
| **Low cohesion** | Unrelated helpers dumped in one module; mixed UI + API + domain in one file |
| **Lines of Code** | Files over thresholds above (exclude generated `apiService` from “fix”; report size only) |
| **Developer congestion** *(proxy)* | Same file changed by many authors recently (git shortlog) — coordination risk |
| **Architecture drift** | Nested `utils/` under Home/Root, hand-edited generated API, mixed patterns vs `docs/phase-2/TARGET-LAYOUT.md`, new ad-hoc HTTP clients |

### Function / implementation smells

| Smell | What to find |
|-------|----------------|
| **Brain Method** | Central complex function (payment submit, fee calc, mapping) |
| **Complex Method** | High cyclomatic / many branches |
| **Nested Complexity** | Deep `if`/`for`/`&&` nesting |
| **Bumpy Road** | Multiple logical chunks in one function that should be extracted |
| **Complex Conditional** | Multi-`&&`/`\|\|` expressions inside branches |
| **Large Method** | Excess LoC without abstraction |
| **Primitive Obsession** | Long arg lists of raw `string`/`number` where a typed domain object exists nearby |
| **DRY violations** | Near-duplicate dialogs, tables, form sections, column defs, snack/error handlers, mappers changed together |

### Dead code, deps, debt (Sonar maintainability + reliability)

| Area | What to find |
|------|----------------|
| **Dead code** | Unreferenced exports, orphaned components, unused routes, unreachable feature flags, commented-out blocks, stale mocks |
| **Unused packages** | `package.json` deps with no import/usage (dev vs runtime; check config/scripts) |
| **Performance smells** | Heavy eager imports, render hotspots, leak patterns, refetch churn (defer deep dive to `webportal-performance`) |
| **Technical debt** | TODOs/FIXMEs, typo’d filenames, sparse tests on money paths, React 17 types vs 18 runtime, CRA/Router v5 constraints, i18n literals |
| **Reliability / Security slices** | Sample only; escalate deep work to `webportal-security` / investigate skills |

## Process

```
Weekly code health (CodeScene × Sonar):
- [ ] 1 Set scope & baselines
- [ ] 2 Discover hotspots (change frequency)
- [ ] 3 Gather static smells (thresholds + search)
- [ ] 4 Score health & classify findings
- [ ] 5 Prioritize by Hotspot × Low Health × Software quality
- [ ] 6 Write report (quality-gate style)
- [ ] 7 Optional: propose next-week plan
```

### 1 Scope & baselines

- Default scope: `src/`, `package.json`, `docs/phase-2/TARGET-LAYOUT.md`
- Note branch / date / analysis window (e.g. last 90 days of git) in the report header
- Exclude noise: `node_modules`, build output, generated `src/api/apiService/index.ts` (list size only; don’t “fix” by hand)

### 2 Discover hotspots (CodeScene behavioral layer)

Hotspots = files with **high change frequency** in the analysis window. Prioritize smelling those first.

```bash
# Change-frequency hotspots (last ~90 days; adjust window as needed)
git log --since='90 days ago' --pretty=format: --name-only -- 'src/**/*.ts' 'src/**/*.tsx' \
  | sed '/^$/d' | grep -v 'src/api/apiService/' \
  | sort | uniq -c | sort -rn | head -40

# Author congestion on a hotspot (optional)
git shortlog -sn --since='90 days ago' -- path/to/hotspot.tsx
```

Also bias toward known product hotspots when present: `Payment/store.ts`, Pay/Search stores, SignalR cleanup, route+sidebar+permission drift.

### 3 Gather static smells

Run or approximate (adjust if tools missing):

```bash
# Large files (human-written) — Brain Class / LoC candidates
find src -type f \( -name '*.ts' -o -name '*.tsx' \) ! -path 'src/api/apiService/*' -exec wc -l {} + | sort -rn | head -30

# Debt markers
rg -n 'TODO|FIXME|HACK|XXX' src --glob '*.{ts,tsx}' | head -80

# Nested utils anti-pattern (architecture)
rg -l --glob '**/views/Home/**/utils/**' --glob '**/views/Root/**/utils/**' . || true

# Complex conditionals / deep nesting proxies (sample)
rg -n '&&.*&&| \|\|.*\|\|' src --glob '*.{ts,tsx}' | head -40

# Possible dead exports / orphans — sample by searching symbol references for suspects
```

Also sample:

- Duplicate UI: similar dialog/table/form names across features (≥10-line near-copies)
- `package.json` deps → spot-check odd/heavy packages for imports
- Test density: count `*.test.*` / `__tests__` vs `src` size; call out money-path gaps vs Sonar 80% aspiration
- Cognitive complexity: for hotspot functions, estimate branch/nesting cost (Sonar model: +1 per break in linear flow, +nesting increment) — flag when clearly **> 15**

### 4 Score health & classify findings

For each item record:

| Field | Required |
|-------|----------|
| **ID** | e.g. `CH-01` |
| **Smell** | CodeScene name (Brain Method, DRY, Nested Complexity, …) or Sonar category |
| **Software quality** | Reliability \| Security \| Maintainability |
| **File health band** | Green / Yellow / Red (approx.) |
| **Hotspot?** | Yes/No + change-frequency rank if known |
| **Evidence** | Path, symbol, LoC, complexity proxy, search hit, git count |
| **Impact** | Dev speed, defect risk, UX, money-path |
| **Remediation** | Remove, split, extract, dedupe, lazy-load, document, accept-with-reason |
| **Effort** | S / M / L (Sonar-style remediation sizing) |
| **Confidence** | Confirmed / Suspected |

### 5 Prioritize (Hotspot × Low Health)

Do **not** rank solely by smell severity in cold code. Use CodeScene prioritized-debt logic:

| Priority | Meaning |
|----------|---------|
| **P0** | **Red/Yellow hotspot** on money/auth/payment path; Reliability/Security issue; clear broken architecture rule that will spread; Brain Method in top-churn file |
| **P1** | High-churn Yellow files; real DRY clusters; unused heavy deps; cognitive complexity ≫ 15 on common screens |
| **P2** | Medium debt in warm code; scheduleable cleanup; Yellow non-hotspots |
| **P3** | Cold-code nits, cosmetic, low-confidence suspects, Green-file polish |

Cap the report: top **10–15** actionable items, plus an appendix of suspects if needed.

**Quality-gate summary** (Sonar way spirit — approximate for the scoped review):

| Gate | Pass heuristic |
|------|----------------|
| No new Reliability/Security P0 left untracked | Pass / Fail |
| Hotspot files not declining further this week | Pass / Watch / Fail |
| Duplication in sampled hot areas ≤ 3% intent | Pass / Fail |
| Critical money-path tests present or explicitly waived | Pass / Fail |

### 6 Generate prioritized report

Use this template:

```markdown
# Weekly code health — webportal
Date: …
Branch: …
Scope: …
Analysis window: … (e.g. git last 90 days)
Standards: CodeScene Code Health + SonarQube Clean Code

## Executive summary
- Overall health: Green | Yellow | Red
- Hotspot Code Health (qualitative): …
- Maintainability posture (Sonar-like A–E guess): … (debt friction, not a formal SQALE calc)
- Top themes: …
- Quality gate: Pass | Watch | Fail
- Recommended focus this week: …

## Hotspots (change frequency × health)

| Rank | File | Churn (commits/touches) | Health band | Top smell |
|------|------|-------------------------|-------------|-----------|
| 1 | … | … | Red/Yellow/Green | … |

## Prioritized findings

### P0
| ID | Smell | Quality | Hotspot | Finding | Evidence | Effort | Action |
|----|-------|---------|---------|---------|----------|--------|--------|

### P1
| …

### P2
| …

### P3
| …

## Metrics snapshot
| Metric | Value | Threshold / note |
|--------|-------|------------------|
| Largest non-generated TS/TSX | … | >800 Brain Class watch |
| Files >400 LoC (count) | … | Yellow candidates |
| TODO/FIXME hits (sample) | … | … |
| Test file count (approx) | … | money-path gaps? |
| Nested Home/Root utils | … | TARGET-LAYOUT |
| Hotspot files in Yellow/Red | … | CodeScene KPI proxy |
| Sampled duplication clusters | … | ≤3% intent on hot areas |

## Smell breakdown (CodeScene catalog)
| Smell | Count (confirmed) | Worst file |
|-------|-------------------|------------|
| Brain Class | … | … |
| Brain Method | … | … |
| Nested Complexity | … | … |
| DRY / duplication | … | … |
| Complex Method / Cognitive >15 | … | … |
| Dead code / unused exports | … | … |

## Duplicate / consolidation candidates
- …

## Unused or questionable packages
| Package | Why flagged | Confidence | Action |
|---------|-------------|------------|--------|

## Architecture & debt themes
- …

## Out of scope / accepted debt
- Generated `apiService` size — regenerate only
- CRA / RR v5 / classic Redux — migrate only as deliberate epics
- Cold Red files with zero churn — document, don’t prioritize over hotspots

## Suggested next-week plan
1. … (prefer: improve health of #1 hotspot)
2. …
3. …
```

### 7 Optional follow-through

Only if asked:

- Open tasks / tickets from P0–P1
- Implement a **single** cleanup (prefer pair with `webportal-refactor` / `webportal-feature-builder`)
- Do not mass-delete “unused” code without reference checks
- Prefer refactoring that **raises Code Health on a hotspot** over drive-by nits in cold files

## Rules

- No mass refactors in the health run itself
- Don’t flag generated API size as “delete dead code”
- Don’t recommend React Query as the cure-all
- Distinguish **unused export** (safe delete candidate) from **dynamic/lazy** usage
- For unused packages: confirm zero imports (including config/scripts) before “remove”
- **Prioritize hotspots**: a Yellow smell in a top-churn payment file outranks a Red smell in an untouched archive util
- Enforce thresholds at **function/file** level — do not fail the whole repo on summed cognitive complexity (Sonar guidance)
- Keep cognitive complexity / nesting estimates honest; mark **Suspected** when not measured by tooling
- Keep the tone actionable for a weekly eng ritual
- Deep perf → `webportal-performance`; deep security → `webportal-security`; PR diffs → `webportal-code-review`

## Related skills

- Deep perf: `webportal-performance`
- Security slice: `webportal-security`
- Targeted cleanup: `webportal-refactor`
- PR-level review: `webportal-code-review`
- Architecture realignment: `webportal-architecture`
