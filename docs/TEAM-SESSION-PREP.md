# Team Session Prep — Cursor Agents @ Bluechain Webportal

**Presenter:** you  
**Audience:** webportal engineers (mix of Cursor users + curious)  
**Core docs:** [`CURSOR-AGENT-PLAYBOOK.md`](./CURSOR-AGENT-PLAYBOOK.md)  
**Suggested length:** 45–60 min (+ optional 15 min hands-on)

Use this file to **run the session**. The playbook is the deep reference; this is the teaching plan.

---

## 1. Session goals

By the end, everyone should be able to:

1. Explain the **four pillars** in plain language (harness, guardrails, loops, multi-agent).
2. Know the difference between **multi-agent** and **sub-agent** (and that they’re not rivals).
3. Pick the right **webportal skill / playbook** for a bug vs a feature vs a PR.
4. Run one **quality loop** before shipping (implement → review → fix).
5. Know where to look: playbook, payment AI guide, `.cursor/rules`.

**Not a goal:** teach all 18 skills in depth, install GSD for the team, or replace human PR review.

---

## 2. One-sentence pitch (open with this)

> We already have structured agent workflows for webportal — skills, rules, and playbooks. This session is how to use them so Cursor stops being “a smart autocomplete chat” and starts being “a junior teammate with a process.”

---

## 3. Timed agendas

### Option A — 45 minutes (default)

| Min | Block | You do |
|-----|--------|--------|
| 0–3 | Why this matters | Pain: one-shot prompts, inconsistent PRs, payment regressions |
| 3–12 | Four pillars | Whiteboard / 1 slide each + our concrete form |
| 12–18 | Multi-agent vs sub-agent | Analogy + our examples |
| 18–30 | **Live demo** | Bug playbook (or feature Phase 1 only) |
| 30–38 | What we have + decision tree | Skills map + “which skill when” |
| 38–43 | Guardrails tour | `.cursor/rules` + payment AI guide |
| 43–45 | Call to action + Q&A start | Share playbook link; 1 experiment for next sprint |

### Option B — 60 minutes (recommended)

Same as A, plus:

| Min | Block |
|-----|--------|
| 45–55 | Hands-on: each person runs **Playbook A or C** on a tiny task / sample prompt |
| 55–60 | Collect “what confused you?” → backlog for next session |

### Option C — 90 minutes (workshop)

Add:

- Second demo: **feature-builder Phase 1 only** (no code)
- Pair exercise: one person implements, partner runs `webportal-code-review` prompt
- Agree team norms (when to use which playbook)

---

## 4. Slide outline + talking points

Keep slides light. Prefer **demo > slides**. ~10–12 slides max.

### Slide 1 — Title

**Cursor Agents for Webportal**  
Subtitle: Harnesses, guardrails, loops, multi-agent — using what we already have

### Slide 2 — The problem

Talking points:

- Freeform “fix this” → inconsistent architecture, missed payment rules, big PRs
- Agent that plans + codes + “reviews itself” in one breath → rubber-stamp quality
- We don’t need more prompts — we need **process**

Ask room: *Who has had Cursor invent a pattern we don’t use?*

### Slide 3 — The stack (four pillars)

```text
Harness → Guardrails → Loops → Multi-agent
```

One line each:

| Pillar | Say this |
|--------|----------|
| Harness | Fixed steps and exit criteria, not vibes |
| Guardrails | Our architecture/standards hard to violate |
| Loops | Review → fix → re-check until good enough |
| Multi-agent | Specialist roles, not one mega-brain |

### Slide 4 — Harness (example)

Show: `webportal-feature-builder` phases or `investigate-bug` 8 steps.

**Line:** “A skill is a harness — numbered steps + when to stop.”

Demo cue: open `~/.cursor/skills/webportal-feature-builder/SKILL.md` briefly (phases list only).

### Slide 5 — Guardrails (example)

Show:

- `.cursor/rules/ui-styling.mdc`
- `.cursor/rules/payment-flow-state.mdc`
- `docs/payment-flow/AI-SESSION-GUIDE.md`

**Line:** “Rules auto-apply by file glob. Payment work = read the AI session guide.”

### Slide 6 — Loops (example)

Default ship loop:

```text
Implement → webportal-code-review → fix Critical/High → commit → PR → Slack
```

**Line:** “One-shot code is a draft. The loop is the product.”

### Slide 7 — Multi-agent vs sub-agent

| Multi-agent | Sub-agent |
|-------------|-----------|
| Design: specialized roles | Mechanism: child agent under a parent |
| Our 18 `webportal-*` skills | Cursor Task / Bugbot / GSD checkers |

**Analogy:** Multi-agent = the football team positions. Sub-agent = substituting a specialist mid-game.

**Line:** “We mostly chain skills (multi-agent). Sub-agents when we need isolation or a critic.”

### Slide 8 — What we have today

Keep visual simple:

- **18 webportal skills** (bug, feature, review, ship, …)
- **3 project rules** (UI + payment)
- **Playbook** in `docs/ai-agents/`
- **Jira MCP** available
- GSD installed personally / optionally — **not required for team daily work yet**

Avoid dumping all 57 GSD skills — mention only if asked.

### Slide 9 — Decision tree (most important practical slide)

```text
Large epic?     → feature-builder
Bug?            → investigate-bug / senior-debugger
API wiring?     → api-integration
Need structure? → architecture / pair-programmer
About to ship?  → code-review → commit → create-pr → slack
```

### Slide 10 — Live demo agenda

State what you’ll show (pick one primary):

1. **Bug path** (best for most of the team), or  
2. **Feature Phase 1 only** (best if many senior/devs doing epics)

### Slide 11 — Team norms (propose, don’t dictate)

Propose for discussion:

1. Non-trivial PR: run **code-review skill** before asking humans.
2. Payment paths: AI-SESSION-GUIDE + payment rules — non-negotiable.
3. Name the skill in the first message (“Use webportal-…”).
4. One harness per task — don’t mix feature-builder + ad-hoc “just code it all.”
5. Human review still owns merge.

### Slide 12 — Call to action

For next 2 weeks, everyone tries **one** of:

- Bug playbook once  
- Code-review on their own PR once  
- Feature-builder Phase 1 on a real ticket (no code in that session)

Point to: `docs/ai-agents/CURSOR-AGENT-PLAYBOOK.md`

---

## 5. Live demo scripts

Rehearse once. Prefer a **throwaway branch** or read-only review of an existing small diff.

### Demo 1 — Bug playbook (20–25 min) ★ primary

**Setup before session**

- [ ] Cursor open on `webportal`
- [ ] A small real or sample bug description ready (or Jira ticket via MCP)
- [ ] Playbook § Playbook A open in a second pane
- [ ] Terminal clean; don’t commit unless you intend to

**Script**

1. **Bad way (60 sec):** type “fix the fee bug” — show how vague it is. Stop. Don’t run it.
2. **Good way:** paste:

   ```text
   Use webportal-investigate-bug.
   Ticket: <TICKET or short symptom>
   Follow payment rules if touching Payment/**.
   Explain root cause before coding.
   ```

3. Narrate: harness = steps; guardrails = payment rules may auto-attach.
4. When it proposes a fix: **pause** — ask room “what would you check?”
5. Second message:

   ```text
   Use webportal-code-review on the diff. Do not implement fixes yet.
   ```

6. Show ranked Critical/High — **this is the loop**.
7. Optional: show decision tree slide again (“ship chain is next, not more features”).

**Failure backup:** If agent is slow/wrong, switch to **walkthrough of playbook Playbook A** and open `webportal-code-review` checklist in the skill file.

### Demo 2 — Feature Phase 1 only (10–12 min)

```text
Use webportal-feature-builder for <TICKET>.
Phase 1 only — requirements. Do not code. Stop for confirmation.
```

Narrate gates: “This is the harness forcing us not to jump to code.”

### Demo 3 — Guardrails (3–5 min)

Open:

1. `.cursor/rules/payment-flow-state.mdc` — `usePaymentFlow` only  
2. `docs/payment-flow/AI-SESSION-GUIDE.md` — non-negotiables  

Say: “If Cursor reintroduces `usePayables`, that’s a failed harness — reject the diff.”

### Demo 4 — Multi-agent vs sub-agent (2 min, verbal)

- Multi-agent: you chain investigate → code-review → create-pr  
- Sub-agent: “Bugbot / security review subagent” or GSD plan-checker — child returns findings  

No need to run GSD live unless you’re confident.

---

## 6. Hands-on (optional 10–15 min)

**Exercise — Review loop**

Pairs or solo:

1. Take any open branch or a small intentional messy snippet.
2. Prompt:

   ```text
   Use webportal-code-review on my current diff.
   Rank findings. Do not fix yet.
   ```

3. Share one Critical/High in chat / room.

**Success:** people see ranked findings + regression steps, not a rewrite.

---

## 7. Anticipated questions (FAQ)

| Question | Short answer |
|----------|--------------|
| Do skills work for everyone? | Skills live under `~/.cursor/skills` today — **share/install** needed for teammates. Playbook + rules in repo help everyone. |
| Are project rules shared? | Yes — `.cursor/rules` in the repo. |
| Does this replace PR review? | No. Agent review reduces noise; humans still merge. |
| Multi-agent or sub-agent — which is better? | Multi-agent design first; sub-agents when you need isolation/critique. |
| Should we all use GSD? | Not required for daily webportal. Skills + playbook first; GSD is optional milestone harness. |
| Will agents follow payment rules? | Usually when files match globs / you cite the guide. Still verify diffs. |
| How do I invoke a skill? | Name it: “Use webportal-code-review…”. Most reliable. |
| What if the skill isn’t in my Cursor? | Use the playbook prompts as process anyway; ask for skill pack sync (follow-up action). |
| Is this slowing us down? | Small bugs: light playbook. Epics: feature-builder saves thrash. Always: review before big PR. |

---

## 8. One-page handout (paste into Slack / Confluence)

```text
CURSOR AGENTS — CHEAT SHEET (Webportal)

Four pillars
  Harness     = fixed workflow (skills with steps)
  Guardrails  = rules + payment AI guide + CI
  Loops       = implement → review → fix → re-check
  Multi-agent = specialist skills (not one mega-prompt)

Multi-agent vs sub-agent
  Multi-agent = roles (architecture, bug, review, ship)
  Sub-agent   = child agent under a parent (Bugbot, GSD checkers)

Which skill?
  Epic     → webportal-feature-builder
  Bug      → webportal-investigate-bug
  Hard bug → webportal-senior-debugger
  API      → webportal-api-integration
  Review   → webportal-code-review
  Ship     → commit-message → create-pr → slack-pr-review

Default quality loop
  Implement → code-review → fix Critical/High → PR

Payment work
  Read docs/payment-flow/AI-SESSION-GUIDE.md
  usePaymentFlow only — never revive usePayables / bridge

Deep reference
  docs/ai-agents/CURSOR-AGENT-PLAYBOOK.md
```

---

## 9. Presenter checklist (day before)

### Content

- [ ] Skim playbook §§1, 5, 6, 10
- [ ] Pick primary demo (Bug ★ or Feature Phase 1)
- [ ] Prepare 1 real ticket or safe sample scenario
- [ ] Confirm `.cursor/rules` and playbook path on the branch you’ll show
- [ ] Decide team CTA (one experiment for 2 weeks)

### Logistics

- [ ] 45 vs 60 vs 90 min booked
- [ ] Screen share: IDE font large enough
- [ ] Slack/Confluence: handout + playbook link ready to paste at start
- [ ] Optional: record session
- [ ] Parking lot doc for “skill pack for everyone?” / GSD later

### Risks

| Risk | Mitigation |
|------|------------|
| Live agent flaky | Backup: walk playbook + skill markdown |
| Audience skill pack missing | Emphasize process + repo rules; offer sync follow-up |
| Too abstract | Spend ≥40% time on demo + decision tree |
| GSD rabbit hole | “Optional later — not today’s required path” |
| Payment experts dive deep | Point to AI-SESSION-GUIDE; park details |

---

## 10. Suggested spoken open / close

### Open (≈45 seconds)

> Today isn’t “AI magic.” It’s how we already structured Cursor for webportal — skills as workflows, rules as guardrails, and a review loop before we bother reviewers. You’ll leave knowing which playbook to use for a bug, a feature, and a PR — and where the doc lives.

### Close (≈30 seconds)

> Default from tomorrow: name the skill, respect payment/UI rules, and run code-review before you ask the team. Deep link is `docs/ai-agents/CURSOR-AGENT-PLAYBOOK.md`. Try one playbook this sprint and tell me what broke so we improve the harness.

---

## 11. After the session (follow-ups you may ask me to do later)

| Follow-up | Why |
|-----------|-----|
| Share / sync `webportal-*` skills for the team | Everyone gets the same harnesses |
| Add repo `AGENTS.md` pointing at playbook | Discoverability |
| Confluence page = handout + link | Non-git audience |
| Second session: payment-only agent rules deep dive | Specialists |
| Decide on GSD for milestones | Avoid two competing harnesses |

---

## 12. Room-readable whiteboard (if no slides)

```text
ONE-SHOT PROMPT          →  STRUCTURED AGENT WORK
─────────────────           ──────────────────────
"fix it"                  Harness (skill steps)
self-review in same chat   Loop (review skill after)
one agent does all         Multi-agent (roles)
hope it matches stack      Guardrails (rules + guides)

BUG:    investigate-bug → code-review → PR
EPIC:   feature-builder (gates) → review → PR
PAY:    AI-SESSION-GUIDE + payment rules ALWAYS
```

---

*Pair with `CURSOR-AGENT-PLAYBOOK.md` for demos and copy/paste prompts.*
