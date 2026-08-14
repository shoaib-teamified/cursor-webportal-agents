---
name: webportal-commit-message
description: >-
  Analyzes staged git changes, drafts a commit with type and story/bug number
  (e.g. fix: (PAY-12345) - …), and creates the commit. Use when the user asks for
  a commit message, conventional commit, or to commit staged/diff changes.
---

# Webportal Commit Message

Analyze **staged** changes, draft a commit message with **type** and **story/bug number**, then **create the commit**. When nothing is staged, ask before staging; on yes, stage, commit, and push.

## Process

```
Commit:
- [ ] 1 Read staged diff (+ recent log style)
- [ ] 1b If nothing staged → ask via AskQuestion tool (stop until user answers)
- [ ] 2 Detect type + ticket
- [ ] 3 Draft commit message
- [ ] 4 Create the commit (HEREDOC); if user approved stage-and-push flow → also push
- [ ] 5 Verify with git status
```

### 1 Analyze staged changes

Run in parallel (or equivalent):

```bash
git status
git diff --cached
git log -8 --oneline
```

Also check the current branch name (for ticket detection).

#### Nothing staged

If nothing is staged:

1. Summarize **unstaged** / untracked changes that belong to this commit (label clearly: not staged).
2. Draft the suggested commit message (type + ticket + summary) from those changes.
3. **You MUST ask via the `AskQuestion` tool** — never as plain prose at the end of a message. Prose questions are easy to miss and do not render as a decision point.

   Ask one question with these options (include the drafted message in the prompt):

   | Option | Meaning |
   |--------|---------|
   | Stage, commit, and push (Recommended) | `git add` the listed files → commit → push |
   | Stage and commit only | `git add` → commit, no push |
   | Message only | Show the message, change nothing |
   | Cancel | Do nothing |

4. **Stop and wait** for the answer. Do **not** stage, commit, or push before it arrives.

Then act on the selection:

- **Stage, commit, and push** → `git add` only the files in this logical change (never secrets) → commit (step 4) → `git push` (or `git push -u origin HEAD` if no upstream) → verify with `git status` and report the message + that it was pushed.
- **Stage and commit only** → same, minus the push.
- **Message only** / **Cancel** → do not stage, commit, or push.

If something is already staged, proceed with commit as usual. Do **not** push unless the user explicitly asks to push (or they confirmed the stage + commit + push ask above).

Focus on **why** the change exists, not a file laundry list.

### 2 Detect type + ticket

#### Type (required)

Pick **one** primary type from:

| Type | Use when |
|------|----------|
| `feat` | New user-facing capability |
| `fix` | Bug fix |
| `refactor` | Internal restructure, same behavior |
| `perf` | Performance improvement |
| `test` | Tests only |
| `docs` | Documentation only |
| `style` | Formatting / lint / SCSS with no behavior change |
| `build` | Build, tooling, CI, dependencies, webpack/CRA config |

If mixed (e.g. feat + tests), prefer the **dominant user intent** (`feat` / `fix`) — don’t use `test` unless tests are the only change.

#### Story or bug number (required when known)

Examples of ticket shapes in this repo: `PAY-15991`, `PAY-15689`, `DOP-…`.

Resolution order:

1. User-provided ticket in the request
2. Branch name (`sk/PAY-15689-…`, `fix/PAY-15991-…`)
3. Recent related commits / PR title
4. If unknown → ask for the ticket; draft with `type: (TICKET) - …` placeholder, do **not** invent a number, and do **not** commit until the ticket is known

### 3 Draft commit message

**Required format:**

```text
type: (TICKET) - commit message
```

Examples:

```text
fix: (PAY-16018) - reset pay-later state before starting bill payment
feat: (PAY-15689) - integrate IIN lookup on add payment method
```

**Summary rules:**

- Imperative, lowercase start for the message part (unless proper noun)
- Keep the full subject line reasonable length (~72–100 chars)
- No trailing period
- Focus on intent (“add IIN lookup on blur”), not “update files”

**Body** (optional, use when needed):

- What / why, not every file
- Breaking changes only if true — and call them out clearly

### 4 Create the commit

Unless the user asks for **message only** / **suggest only**, create the commit immediately after drafting (when changes are already staged, or after the user confirmed the nothing-staged ask).

Use HEREDOC (never `-i` / interactive git):

```bash
git commit -m "$(cat <<'EOF'
fix: (PAY-12345) - short imperative summary

EOF
)"
```

Then run `git status` to confirm success.

If this commit followed a user **yes** to the stage + commit + **push** ask:

```bash
git push
# or, if no upstream:
git push -u origin HEAD
```

Then confirm with `git status` that the branch is up to date with remote.

**Do not:**

- Update git config
- Skip hooks (`--no-verify`, etc.) unless the user explicitly asks
- Amend unless the user explicitly asks and amend safety rules are met
- Push unless the user explicitly asks **or** confirmed the stage + commit + push prompt
- Force push (`--force`, `--force-with-lease`) unless the user explicitly requests it
- Commit secrets (`.env`, credentials, tokens)
- Invent a ticket id

If the commit fails due to a pre-commit hook, fix the issue and create a **new** commit (do not amend a failed/rejected commit). Do not push a failed commit.

If staged (or proposed) changes mix unrelated concerns, stop and suggest splitting commits instead of committing everything.

### 5 Output

After a successful commit, briefly report:

```markdown
## Committed

\`\`\`
feat: (PAY-12345) - add IIN validation on card number blur
\`\`\`

## Why this type
…
```

If pushed, also note that the branch was pushed (and the remote/branch if useful).

If the user asked for suggestion only, show the message and optional alternates **without** running `git commit` or `git push`.

## Examples

```text
feat: (PAY-15689) - integrate IIN lookup on add payment method

fix: (PAY-15991) - correct supplier invoice status filters

refactor: (PAY-16001) - extract payables table column helpers

perf: (PAY-16010) - avoid refetching payables on tab focus

test: (PAY-15963) - cover default pay profile restore

docs: (PAY-15963) - add default pay profile feature README

style: (PAY-15826) - fix responsive spacing on payables header

build: (DOP-xxxx) - enable feature-branch deploy workflow
```

Do **not** use `type(TICKET): …` or `TICKET | Description` unless the user explicitly asks for another style.

## Rules

- Staged diff is source of truth when present; if empty, ask before staging
- Message format is always `type: (TICKET) - message`
- Default action is **commit** when staged (opt out with “message only” / “suggest only”)
- Nothing staged → ask with the `AskQuestion` tool (not prose); on confirm → stage, commit, push
- Never invent a ticket id — ask first, then commit
- Never put secrets (tokens, `.env` values) in the message or commit
- One logical change → one commit; if staged mix is unrelated, suggest splitting
- Follow repo git safety: no force push, no hook skip, no amend unless explicitly allowed
