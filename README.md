# Cursor Webportal Agents

Shared **Cursor agent playbooks** and **`webportal-*` skills** for the Bluechain webportal team.

Use this repo to align how we run AI agents: harnesses, guardrails, review loops, and specialist skills — instead of one-off prompts.

## What’s inside

```text
docs/
  CURSOR-AGENT-PLAYBOOK.md   # How to use the setup day-to-day
  TEAM-SESSION-PREP.md       # Facilitator pack for teaching the team
skills/
  webportal-*/SKILL.md       # 18 specialist Cursor Agent Skills
rules/
  *.mdc                      # Shared user-level Cursor rules (globs for webportal src)
```

## Docs

| Doc | Purpose |
|-----|---------|
| [docs/CURSOR-AGENT-PLAYBOOK.md](docs/CURSOR-AGENT-PLAYBOOK.md) | Inventory, four pillars, playbooks, decision tree |
| [docs/TEAM-SESSION-PREP.md](docs/TEAM-SESSION-PREP.md) | Agenda, demos, handout for a team session |

## Install skills (Cursor)

Cursor loads personal skills from `~/.cursor/skills/<skill-name>/`.

```bash
git clone git@github.com:shoaib-teamified/cursor-webportal-agents.git
cd cursor-webportal-agents

# Symlink (updates when you pull) — recommended
for d in skills/webportal-*; do
  ln -sfn "$(pwd)/$d" "$HOME/.cursor/skills/$(basename "$d")"
done

# Or copy once
# cp -R skills/webportal-* ~/.cursor/skills/
```

Restart Cursor or start a new agent chat after installing.

## Install shared rules (Cursor)

User-level rules live in `~/.cursor/rules/*.mdc`. These apply across projects when file globs match (webportal `src/`).

```bash
# From this repo root — symlink (updates when you pull)
mkdir -p "$HOME/.cursor/rules"
for f in rules/*.mdc; do
  ln -sfn "$(pwd)/$f" "$HOME/.cursor/rules/$(basename "$f")"
done

# Or copy once
# cp rules/*.mdc ~/.cursor/rules/
```

| Rule | Applies when |
|------|----------------|
| `api-integration.mdc` | `src/api/**`, hooks, feature `store.ts`, Redux |
| `formik-baseform.mdc` | Form / FormData / Schema / BaseForm files |
| `target-layout.mdc` | `src/views/**` |

Payment/UI **project** rules still live in the `webportal` repo under `.cursor/rules/`. Do not replace those with this set.

## Skills included

| Skill | Role |
|-------|------|
| `webportal-feature-builder` | Large features in gated phases |
| `webportal-architecture` | Feature architecture |
| `webportal-api-integration` | API client / thunks / hooks |
| `webportal-investigate-bug` | Bug investigation harness |
| `webportal-senior-debugger` | Hard debugging |
| `webportal-code-review` | Ranked PR / diff review |
| `webportal-security` | Security review |
| `webportal-accessibility` | A11y audit |
| `webportal-performance` | Performance review |
| `webportal-code-health` | Hotspots / health review |
| `webportal-refactor` | Safe cleanup |
| `webportal-pair-programmer` | Think-first pairing |
| `webportal-documentation` | Feature docs |
| `webportal-learning` | Mentoring lens |
| `webportal-code-provenance` | Blame / why / risk |
| `webportal-commit-message` | Conventional commits + ticket |
| `webportal-create-pr` | GitHub PR from template |
| `webportal-slack-pr-review` | Ask `#dev-team` for review |

## Quick start after install

Name the skill in chat, for example:

```text
Use webportal-investigate-bug for PAY-12345.
```

```text
Use webportal-code-review on my current diff. Do not implement fixes yet.
```

Default quality loop:

```text
Implement → webportal-code-review → fix Critical/High → commit → create-pr → slack
```

## Maintained by

[shoaib-teamified](https://github.com/shoaib-teamified)
