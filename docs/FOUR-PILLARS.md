# Four Pillars of Agentic Software Delivery

These four ideas are how you move from “chat with an AI” to **reliable agentic software delivery**.

They stack:

```text
Harness     = the workflow
Guardrails  = the constraints inside it
Loops       = improve until gates pass
Multi-agent = right specialist at each step
```

---

## 1. Agent Harnesses

A **harness** is the scaffolding around the model: fixed workflow, tools, context, and exit criteria — not a freeform prompt.

| One-off prompt | Harness |
|---|---|
| “Fix this bug” | Investigate → root cause → minimal fix → regression note |
| Agent invents steps | Steps are defined and enforced |
| Success = “looks good” | Success = checks / verification gate |

### What a harness usually includes

- **Entry contract** — required inputs (ticket, files, acceptance criteria)
- **Phases** — research → plan → implement → verify (ordered)
- **Tool policy** — what the agent may read/write/run
- **Stop conditions** — when to ask the human vs continue
- **Artifacts** — plan.md, diff, test report (not just chat)

**Why it matters:** same task, same structure → more repeatable outcomes and less “agent wandered.”

In Cursor terms: skills, rules, GSD-style phase flows, and PR/commit skills are harnesses.

---

## 2. Guardrails

**Guardrails** constrain *how* the agent works so output matches your architecture and standards — even when the model “wants” shortcuts.

### Layers

1. **Instructions** — rules, AGENTS.md, architecture docs (“use apiService, not raw axios”)
2. **Structure** — folder layout, naming, required patterns
3. **Automated checks** — lint, typecheck, tests, Sonar, a11y
4. **Human gates** — review before merge / prod

### Examples for a codebase like yours

- Prefer generated API client + thunks/hooks, not ad-hoc fetch
- No drive-by refactors outside the ticket
- Don’t commit secrets; don’t skip hooks
- Match existing Formik/Redux/component patterns

### Hard vs soft

- **Soft:** “prefer X” in a rule
- **Hard:** CI fails if lint/tests fail; skill refuses exploit/malware paths

Guardrails don’t make the agent smarter — they make bad output **harder to ship**.

---

## 3. Loop Engineering

**Loop engineering** is designing **review → refine → re-check** so quality improves without starting from scratch each time.

Classic loop:

```text
Draft → Critique (against checklist) → Patch → Re-verify → (repeat or stop)
```

### Good loops

- **Scoped** — one concern per pass (a11y, then security, then perf)
- **Evidence-based** — failures from tests/linters/CI, not vibes
- **Bounded** — max N iterations, then escalate to human
- **Stateful** — keep plan + prior findings so the next pass doesn’t forget

### Examples

- Write code → run tests → fix failures → re-run
- Plan phase → plan-checker agent → revise plan → execute
- Implement → code-review skill → address Critical/High → re-review

Without loops you get one-shot code. With loops you get **convergent** quality.

---

## 4. Multi-Agent Systems

Instead of one mega-prompt that plans, codes, reviews, tests, and docs, you **specialize**:

| Role | Job | Risk if merged into one agent |
|---|---|---|
| Planner | Scope, approach, tasks | Skips planning, jumps to code |
| Implementer | Small, focused changes | Over-scopes |
| Reviewer | Find defects / standards gaps | Rubber-stamps own work |
| Tester | Coverage, edge cases | “Tests pass” without real cases |
| Docs | README / flows for what shipped | Docs drift from reality |

### Why specialize

- Different goals (create vs criticize)
- Smaller context = fewer mistakes
- Parallelism (explore + implement in parallel)
- Clear handoffs (PLAN.md → code → VERIFICATION.md)

### Orchestration pattern

```text
Orchestrator
  ├─ Researcher
  ├─ Planner ──► Plan Checker (loop)
  ├─ Executor
  ├─ Reviewer / Security
  └─ Verifier / Docs
```

Your webportal skills (`investigate-bug`, `code-review`, `create-pr`, `architecture`, etc.) are basically **role packs** for a multi-agent setup.

---

## How they fit together

```text
Harness = the workflow
Guardrails = the constraints inside it
Loops = improve until gates pass
Multi-agent = right specialist at each step
```

### Practical maturity ladder

1. Better prompts
2. Rules + skills (guardrails + light harness)
3. Verify loops (tests/review in the loop)
4. Role-split agents with an orchestrator
