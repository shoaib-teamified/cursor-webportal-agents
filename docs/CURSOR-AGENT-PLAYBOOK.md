# Cursor Agent Playbook — Bluechain Webportal

**Purpose:** Understand and use your existing Cursor agent setup (skills, rules, hooks, MCP, GSD) so everyday work is structured, consistent, and easy to invoke.

**Audience:** You (and anyone pair-programming with Cursor on this repo).

**Status:** Inventory + utilization plan. Action items (wiring GSD, more rules, etc.) are listed at the end for later — do not treat this doc as “already fully automated.”

**Teaching the team?** Use [`TEAM-SESSION-PREP.md`](./TEAM-SESSION-PREP.md) (agenda, slides, demos, handout).

---

## Table of contents

1. [Mental model — four pillars](#1-mental-model--four-pillars)
2. [What you have today (inventory)](#2-what-you-have-today-inventory)
3. [How your setup maps to the pillars](#3-how-your-setup-maps-to-the-pillars)
4. [How to invoke things](#4-how-to-invoke-things)
5. [Playbooks — copy/paste workflows](#5-playbooks--copypaste-workflows)
6. [Decision guide — which skill when](#6-decision-guide--which-skill-when)
7. [Guardrails cheat sheet](#7-guardrails-cheat-sheet)
8. [Recommended skill chains](#8-recommended-skill-chains)
9. [Gaps and later actions](#9-gaps-and-later-actions)
10. [Quick reference cards](#10-quick-reference-cards)

---

## 1. Mental model — four pillars

These are not separate products. They stack:

```text
┌─────────────────────────────────────────────────────────┐
│  HARNESS     Fixed workflow, phases, exit criteria      │
│  (how work is structured)                               │
├─────────────────────────────────────────────────────────┤
│  GUARDRAILS  Rules + skill checklists + CI expectations │
│  (what “good” means in this repo)                       │
├─────────────────────────────────────────────────────────┤
│  LOOPS       Draft → review → fix → re-verify           │
│  (quality converges instead of one-shot)                │
├─────────────────────────────────────────────────────────┤
│  MULTI-AGENT Specialized skills / subagents per role    │
│  (planner ≠ implementer ≠ reviewer)                     │
└─────────────────────────────────────────────────────────┘
```

| Pillar | One-line meaning | Your concrete form |
|--------|------------------|--------------------|
| **Agent harness** | Structured workflow instead of a freeform prompt | Skills with numbered steps + gates (`feature-builder`, bug skills, GSD phases) |
| **Guardrails** | Output must match architecture & standards | `.cursor/rules/*`, user rules, skill checklists, payment AI guide |
| **Loop engineering** | Iterate with feedback until gates pass | Review → fix → re-review; GSD plan-check; babysit PR |
| **Multi-agent** | Right specialist per job | 18 `webportal-*` skills + GSD subagents + Bugbot/security |

**Rule of thumb:** Pick a **harness** (playbook below) → let **guardrails** constrain it → run a **loop** before shipping → use **specialist skills** for review/security/a11y instead of one mega-prompt.

---

## 2. What you have today (inventory)

### 2.1 Locations

| Thing | Path |
|-------|------|
| Custom webportal skills | `~/.cursor/skills/webportal-*/SKILL.md` |
| GSD skills | `~/.cursor/skills/gsd-*/SKILL.md` |
| Cursor-managed skills | `~/.cursor/skills-cursor/*/SKILL.md` |
| Project rules | `webportal/.cursor/rules/*.mdc` |
| Shared user rules (this repo) | `rules/*.mdc` → `~/.cursor/rules/` |
| Payment AI guide | `docs/payment-flow/AI-SESSION-GUIDE.md` |
| This playbook | `docs/ai-agents/CURSOR-AGENT-PLAYBOOK.md` |
| GSD hooks (scripts) | `~/.cursor/hooks/gsd-*.js` |
| Hook wiring | `~/.cursor/settings.json` |
| MCP config | `~/.cursor/mcp.json` |

### 2.2 Custom webportal skills (18)

#### Delivery / design

| Skill | When to use | Harness shape |
|-------|-------------|---------------|
| `webportal-feature-builder` | Large feature / epic | Phases 1–6 with gates; **no coding until Phase 4** |
| `webportal-architecture` | Design folder/hooks/API/state | Architecture artifact before code |
| `webportal-api-integration` | New/changed API endpoint | Generated client + wrappers + thunks/hooks |
| `webportal-pair-programmer` | Need tradeoffs before coding | Think → challenge → recommend → then implement |
| `webportal-refactor` | Cleanup without behavior change | Safe structural improvement |

#### Debug

| Skill | When to use | Harness shape |
|-------|-------------|---------------|
| `webportal-investigate-bug` | Known defect / ticket bug | 8-step investigate → fix |
| `webportal-senior-debugger` | Hard / unclear failure | Symptom → trace → minimal fix |
| `webportal-code-provenance` | “Who/why is this line here?” | History + risk of change |

Companion files:

- `webportal-api-integration`: `examples.md`, `reference.md`
- `webportal-investigate-bug`: `hotspots.md`

#### Quality specialists (review lenses)

| Skill | Lens |
|-------|------|
| `webportal-code-review` | Broad PR review + ranked findings + regression steps |
| `webportal-security` | XSS, auth, secrets, redirects, etc. |
| `webportal-accessibility` | ARIA, keyboard, forms, dialogs |
| `webportal-performance` | Re-renders, bundle, caching, leaks |
| `webportal-code-health` | Hotspots / complexity / debt-style review |

#### Ship / collaborate

| Skill | When to use |
|-------|-------------|
| `webportal-commit-message` | Commit with `type: (TICKET) - …` |
| `webportal-create-pr` | Open PR from template (`TICKET: summary`) |
| `webportal-slack-pr-review` | Ask `#dev-team` for review (manual invoke) |
| `webportal-documentation` | Feature/module docs after ship |
| `webportal-learning` | Mentoring / “what would Staff do?” |

### 2.3 GSD (57 skills) — installed, not initialized here

GSD is a full milestone harness (`discuss → plan → execute → verify → ship`) with built-in checker/verifier loops and subagents.

**Important for this repo:** there is **no** `webportal/.planning/` directory yet. Skills exist on disk; the project has **not** been started as a GSD project. Until you initialize it, treat GSD as optional / future.

Core GSD loop (when you enable it later):

```text
/gsd-new-project or /gsd-new-milestone
    → /gsd-discuss-phase
    → /gsd-plan-phase      (includes plan verification loop)
    → /gsd-execute-phase
    → /gsd-verify-work
    → /gsd-ship
```

Useful “escape hatches”: `/gsd-fast`, `/gsd-quick`, `/gsd-do`, `/gsd-progress`, `/gsd-debug`.

### 2.4 Cursor-managed skills (meta)

| Skill | Use |
|-------|-----|
| `create-skill` / `create-rule` / `create-hook` / `create-subagent` | Extend your setup |
| `loop` | Re-run a prompt/skill on an interval |
| `babysit` | Keep a PR merge-ready (comments/conflicts/CI) |
| `review` / `review-bugbot` / `review-security` | Built-in review subagents |
| `split-to-prs` | Split large work into reviewable PRs |
| `automate` / `canvas` / `sdk` | Automations, canvases, Cursor SDK |

### 2.5 Project rules (guardrails)

| Rule file | Scope (globs) | Enforces |
|-----------|---------------|----------|
| `ui-styling.mdc` | `src/**/*.{tsx,scss,module.scss}` | Design tokens, theme SCSS, MUI theme — no random hex/Tailwind |
| `payment-flow-state.mdc` | Payment/Pay views + payment hooks | `usePaymentFlow` only; Redux vs Context ownership |
| `payment-flow-resets.mdc` | Payment/Pay + AuthRoute | Reset scopes; bank vs part-pay rules |

Always read when touching payment:

- `docs/payment-flow/AI-SESSION-GUIDE.md`

### 2.6 User rules (always on)

Already configured in Cursor (not files in the repo):

- Git safety (no force push, no amend surprises, commit only when asked)
- PR creation protocol via `gh`
- Frontend composition constraints (for greenfield UI)
- Concise communication preferences

### 2.7 Hooks

| Hook script | Wired? | Role |
|-------------|--------|------|
| `gsd-check-update.js` | Yes (SessionStart) | GSD update check |
| `gsd-statusline.js` | Yes (statusLine) | CLI status line |
| `gsd-workflow-guard.js` | No | Soft warn if editing outside GSD workflow |
| `gsd-prompt-guard.js` | No | Soft warn on prompt-injection patterns in `.planning/` |
| `gsd-context-monitor.js` | No | Context monitoring |

Config: `~/.cursor/settings.json`.

### 2.8 MCP / integrations

| Server | Typical use |
|--------|-------------|
| `bluechain-jira` | Fetch ticket details, transitions, boards |
| `sketch` | Design context |
| Slack / Figma / Atlassian (plugins) | Available depending on auth |

### 2.9 What you do *not* have (yet)

- Repo-root `AGENTS.md`
- `.planning/` for GSD on webportal
- Always-on (non-glob) rules for API/Redux/Formik outside payment
- Automatic “every PR gets review skill” orchestration (you choose skills manually)

---

## 3. How your setup maps to the pillars

### 3.1 Harnesses you already own

| Harness | Skill / system | Exit criteria |
|---------|----------------|---------------|
| Large feature | `webportal-feature-builder` | Each phase confirmed; one task at a time in Phase 4 |
| Bug fix | `webportal-investigate-bug` | Root cause + minimal fix + affected list |
| Hard debug | `webportal-senior-debugger` | Locates issue, minimal fix, regression notes |
| API work | `webportal-api-integration` | Follows generated client + project loading/error patterns |
| Ship | `commit-message` → `create-pr` → `slack-pr-review` | PR open, team notified |
| Milestone (future) | GSD phase machine | PLAN + verification + UAT artifacts |

### 3.2 Guardrails — soft vs hard

| Soft (instructions) | Harder (scoped rules) | Hardest (outside agent) |
|---------------------|------------------------|-------------------------|
| Skill checklists | `.cursor/rules/*.mdc` | Lint / CI / PR review |
| User rules | Payment AI session guide | Sonar / CodeScene (via `code-health`) |
| “Prefer TARGET-LAYOUT” in architecture skill | UI styling tokens | — |

Agents follow soft guardrails when the skill/rule is loaded. They cannot replace CI.

### 3.3 Loops — patterns to use deliberately

| Loop | How to run it with your tools |
|------|-------------------------------|
| **Implement → review → fix** | Code → `webportal-code-review` → apply Critical/High → re-review |
| **Security pass** | After review → `webportal-security` on money/auth paths |
| **A11y pass** | Forms/dialogs/modals → `webportal-accessibility` |
| **Perf pass** | Hot paths / lists → `webportal-performance` |
| **PR babysit** | After PR open → `babysit` until green |
| **GSD plan loop** | (Later) `gsd-plan-phase` includes plan checker |
| **Timed re-check** | `loop` skill for recurring checks |

**Default quality loop for any non-trivial PR:**

```text
Implement
  → webportal-code-review
  → fix Critical + High
  → (optional) security / a11y / perf specialists
  → commit-message
  → create-pr
  → slack-pr-review
  → babysit (optional)
```

### 3.4 Multi-agent — roles vs skills

Do **not** ask one chat to “build + review + secure + document” in one breath. Assign roles:

| Role | Prefer this skill |
|------|-------------------|
| Product/requirements | `feature-builder` Phase 1, or paste Jira via MCP |
| Architect | `webportal-architecture` |
| Pair / decide approach | `webportal-pair-programmer` |
| Implementer | Normal Agent mode after plan, or feature-builder Phase 4 |
| Bug hunter | `investigate-bug` / `senior-debugger` |
| Reviewer | `webportal-code-review` |
| Security | `webportal-security` |
| A11y | `webportal-accessibility` |
| Perf | `webportal-performance` |
| Docs | `webportal-documentation` |
| Teacher | `webportal-learning` |
| Shipper | `commit-message`, `create-pr`, `slack-pr-review` |

`feature-builder` already tells the agent to **reuse sibling skills** at the right phase — that is multi-agent composition inside one harness.

---

## 4. How to invoke things

### 4.1 Skills

Skills are triggered when:

1. You **name them** (“use webportal-code-review on my diff”), or  
2. Your request **matches the skill description** (agent auto-selects), or  
3. You use a **slash-style** request if your Cursor build exposes the skill that way.

**Most reliable:** name the skill explicitly at the start of the message.

Examples:

```text
Use webportal-investigate-bug for PAY-12345: fees wrong after bank tab switch.

Use webportal-feature-builder for PAY-16015 related payment methods. Start Phase 1 only.

Use webportal-code-review on uncommitted changes. Do not implement fixes yet.

Use webportal-create-pr.
```

### 4.2 Rules

Project rules apply **automatically** when edited files match their globs. You do not need to “turn them on” for payment/UI files.

For payment work, still say:

```text
Read docs/payment-flow/AI-SESSION-GUIDE.md first. Follow payment-flow rules.
```

### 4.3 MCP (Jira)

When starting from a ticket:

```text
Pull Jira PAY-12345 via bluechain-jira MCP, then run webportal-investigate-bug.
```

### 4.4 Modes (Cursor)

| Mode | Use for |
|------|---------|
| **Agent** | Implementing after a plan exists |
| **Plan** | Architecture / multi-file approach before code |
| **Ask** | Read-only exploration |
| **Debug** | Runtime-evidence troubleshooting |

Pair with skills: e.g. Plan mode + `webportal-architecture`, then Agent + implement.

---

## 5. Playbooks — copy/paste workflows

Use these as message templates. Adjust ticket IDs and scope.

### Playbook A — Bug fix (standard)

**Goal:** Root cause + minimal fix + review before PR.

```text
1) Pull Jira <TICKET> (MCP).
2) Use webportal-investigate-bug.
3) After fix, use webportal-code-review on the diff (no drive-by refactors).
4) Fix Critical/High only.
5) When I ask: webportal-commit-message, then webportal-create-pr,
   then webportal-slack-pr-review.
```

**If payment-related, add:** Follow `.cursor/rules` payment rules + `AI-SESSION-GUIDE.md`.

### Playbook B — Hard / unclear bug

```text
Use webportal-senior-debugger.
Symptom: <what you see>
Expected: <what should happen>
Repro: <steps>
Do not patch until you explain root cause and secondary impacts.
```

### Playbook C — Small change (known file, clear ask)

```text
In <files>, <change>.
Stay minimal. Match existing patterns.
Then run webportal-code-review on the diff.
```

No need for feature-builder.

### Playbook D — Large feature / epic

```text
Use webportal-feature-builder for <TICKET / feature name>.
Start at Phase 1 only. Stop at each gate for my confirmation.
Reuse webportal-architecture, webportal-api-integration, webportal-code-review,
webportal-security, webportal-accessibility, webportal-documentation as phases require.
```

Phase map:

| Phase | Output | You confirm before next? |
|-------|--------|---------------------------|
| 1 Requirements | Scope, actors, FRs, edge cases | Yes |
| 2 Architecture | Structure, hooks, API, state | Yes |
| 3 Task breakdown | Ordered backlog table | Yes |
| 4 Implement **one** task | Diff for that task only | Yes (per task) |
| 5 Review | Ranked findings | Fix then continue |
| 6 Documentation | Feature docs | Optional |

### Playbook E — New API endpoint

```text
Use webportal-api-integration for <endpoint / swagger op>.
Follow generated apiService; no raw axios.
Wire Service + thunk/hook + errorHandler/useSnack like nearby features.
Show DTO mapping. Do not hand-edit generated apiService unless regenerating.
```

### Playbook F — Architecture only (no code)

```text
Use webportal-architecture for <feature>.
Align with Redux + Formik + apiService + docs/phase-2/TARGET-LAYOUT.md.
Ask whether to generate Mermaid diagrams and whether to write the doc to disk.
Do not implement.
```

### Playbook G — Ship sequence

```text
1) webportal-commit-message  (only when I say to commit)
2) webportal-create-pr
3) webportal-slack-pr-review  (ask who to CC)
4) Optional: babysit the PR until CI/comments are clear
```

### Playbook H — Pre-merge quality gauntlet

```text
On current branch diff:
1) webportal-code-review
2) webportal-security   (if auth/payments/PII)
3) webportal-accessibility (if forms/dialogs/new UI)
4) webportal-performance (if lists/hot paths/payment stepper)
Summarize remaining Critical/High. Do not expand scope.
```

### Playbook I — Learn from a change (no ship)

```text
Use webportal-learning on <files or diff>.
Teach what a Staff engineer would change, then bridge advice back to this repo’s constraints.
Do not rewrite unless I ask.
```

### Playbook J — Provenance / “can we delete this?”

```text
Use webportal-code-provenance on <file:line or symbol>.
Explain who/why/when, removal risk, and related story/branch if findable.
```

### Playbook K — GSD milestone (later — after `.planning/` exists)

```text
/gsd-new-milestone   # or new-project once
/gsd-discuss-phase
/gsd-plan-phase
/gsd-execute-phase
/gsd-verify-work
/gsd-ship
```

Until initialized, prefer Playbooks D–H with webportal skills.

---

## 6. Decision guide — which skill when

```text
Is it a large feature / multi-PR epic?
  YES → webportal-feature-builder
  NO  ↓

Is it a bug?
  Unclear / scary → webportal-senior-debugger
  Clear ticket bug → webportal-investigate-bug

Is it “how should we structure this?”
  YES → webportal-architecture or pair-programmer (no code yet)

Is it API wiring?
  YES → webportal-api-integration

Is it cleanup only?
  YES → webportal-refactor

Is it “review my diff / PR”?
  YES → webportal-code-review (+ specialists as needed)

Is it ship?
  commit-message → create-pr → slack-pr-review

Is it “explain / teach”?
  learning or code-provenance
```

### Avoid these anti-patterns

| Anti-pattern | Do this instead |
|--------------|-----------------|
| “Build the whole epic in one go” | `feature-builder`, one phase / one task |
| “Fix and also refactor nearby” | Minimal fix; refactor skill separately |
| “Review your own implement in the same breath with no gate” | Finish implement → new message with `code-review` |
| Hand-edit `apiService` | Regenerate / follow api-integration skill |
| Reintroduce `usePayables` / bridge | Payment rules + AI-SESSION-GUIDE |
| Initialize GSD mid-hotfix | Use bug playbook; GSD for milestones |

---

## 7. Guardrails cheat sheet

### Always (user rules)

- Commit / push / PR only when you ask
- Prefer `gh` for GitHub
- Don’t skip hooks; don’t force-push main

### UI (auto when editing styled files)

- Colors/spacing from theme tokens (`colors.module.scss`, `_theme.scss`, `muiTheme.ts`)
- No new CSS frameworks or random hex

### Payment (auto in payment paths)

- Single hook: `usePaymentFlow()`
- Redux = server/API; Context = wizard UI
- Use documented reset scopes only
- Bank and part-pay must not coexist

### Stack conventions (enforced mainly via skills)

| Do | Don’t |
|----|-------|
| Generated `apiService` + wrappers | Raw axios / new HTTP client |
| Redux thunks + existing hooks | React Query (unless explicitly migrating) |
| Formik / Yup / `BaseForm` | One-off form libraries |
| `errorHandler` + `useSnack` | Silent failures / alert spam |
| TARGET-LAYOUT folder patterns | Random new top-level structures |

Deep payment context: `docs/payment-flow/AI-SESSION-GUIDE.md`  
Layout target: `docs/phase-2/TARGET-LAYOUT.md`

---

## 8. Recommended skill chains

### Chain 1 — Feature (happy path)

```text
feature-builder (P1–P3)
  → architecture (inside P2)
  → api-integration (as tasks need it)
  → implement one task (P4)
  → code-review (P5)
  → security / a11y if relevant
  → commit-message → create-pr → slack-pr-review
  → documentation (P6)
```

### Chain 2 — Bug

```text
jira MCP → investigate-bug → code-review → commit → create-pr → slack
```

### Chain 3 — Risky payment change

```text
pair-programmer OR architecture (if structural)
  → implement (Agent)
  → code-review
  → security
  → (manual test notes from review skill)
  → ship chain
```

### Chain 4 — Weekly health (optional)

```text
webportal-code-health on <area>
  → optional refactor tasks from findings (separate PRs)
```

### Chain 5 — Mentoring day

```text
After a PR merges (or on a branch):
  webportal-learning on the diff
```

---

## 9. Gaps and later actions

Use this section when you say “do some actions.” Nothing below is required to start using the playbooks above.

### 9.1 High leverage (recommended order)

| # | Action | Why |
|---|--------|-----|
| 1 | Keep using playbooks A–H as the default | Immediate value; no setup |
| 2 | Add `AGENTS.md` at repo root pointing to this playbook + payment guide | Agents discover the harness faster |
| 3 | Add 1–2 more scoped rules: API client conventions, Formik/BaseForm | Guardrails beyond payment/UI |
| 4 | Decide: initialize GSD (`.planning/`) for a milestone **or** stay on webportal skills | Avoid half-using two harnesses |
| 5 | Optionally enable GSD workflow/prompt guards in `settings.json` | Only if you adopt GSD |

### 9.2 Medium

| Action | Why |
|--------|-----|
| Thin “orchestrator” skill: `webportal-ship` that always runs review→commit→PR→slack | Fewer forgotten steps |
| Rule or skill note: never edit generated `apiService` by hand | Harder guardrail |
| Document TEAM conventions for when to ping Slack vs draft PR only | Social process |

### 9.3 Low / later

| Action | Why |
|--------|-----|
| Automations (`automate` skill) for recurring code-health | Hands-off loops |
| Custom subagents for payment-only reviewer | Stronger multi-agent split |
| Sync selected skills into repo `.cursor/skills` for teammates | Share harnesses |

### 9.4 Do not do yet (unless you intend it)

- Running `/gsd-new-project` on webportal without agreeing GSD is the source of truth
- Turning on all GSD hooks while still working only with webportal skills (noise)
- Duplicating GSD and `feature-builder` for the same epic (pick one harness)

---

## 10. Quick reference cards

### Card — Daily bug

```text
Jira → investigate-bug → code-review → (ask) commit → create-pr → slack
```

### Card — Daily feature slice

```text
feature-builder current phase only → stop at gate → code-review before PR
```

### Card — Payment touch

```text
AI-SESSION-GUIDE + payment rules → minimal change → code-review + security
```

### Card — Before you merge

```text
code-review Critical/High = 0 → create-pr checks green → slack if needed
```

### Card — Skill names (copy)

```text
webportal-accessibility
webportal-api-integration
webportal-architecture
webportal-code-health
webportal-code-provenance
webportal-code-review
webportal-commit-message
webportal-create-pr
webportal-documentation
webportal-feature-builder
webportal-investigate-bug
webportal-learning
webportal-pair-programmer
webportal-performance
webportal-refactor
webportal-security
webportal-senior-debugger
webportal-slack-pr-review
```

---

## Appendix A — Feature-builder phase checklist

Paste into chat when resuming a large feature:

```text
Large feature status:
- [ ] Phase 1 Understand requirements
- [ ] Phase 2 Create architecture
- [ ] Phase 3 Break into tasks
- [ ] Phase 4 Implement one task  (current task id: ___)
- [ ] Phase 5 Run review
- [ ] Phase 6 Generate documentation

Continue from phase ___. Do not skip gates.
```

## Appendix B — Related docs in this repo

| Doc | Role |
|-----|------|
| `docs/ai-agents/CURSOR-AGENT-PLAYBOOK.md` | This playbook |
| `docs/payment-flow/AI-SESSION-GUIDE.md` | Payment agent constraints |
| `docs/payment-flow/README.md` | Payment area overview |
| `docs/phase-2/TARGET-LAYOUT.md` | Target folder layout |
| `docs/features/*/SPEC.md` | Feature specs (examples of artifacts) |

## Appendix C — Maturity snapshot

| Pillar | Today | Next step (when you ask) |
|--------|-------|---------------------------|
| Harnesses | Strong skill workflows; GSD unused | Adopt playbooks; optionally init GSD |
| Guardrails | Strong for payment/UI; thin elsewhere | `AGENTS.md` + API/Formik rules |
| Loops | Manual review chains | Make review→fix default in every ship |
| Multi-agent | 18 specialists; manual orchestration | Optional ship orchestrator skill |

---

*Generated as a utilization plan for the current Cursor setup. Update this file when you add skills, rules, or adopt GSD on webportal.*
