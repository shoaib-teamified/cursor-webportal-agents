---
name: webportal-code-provenance
description: >-
  Explains the provenance of a specific code change or line: who wrote it, why,
  what it does, removal/change risk, when it landed, story/branch, and commit.
  Use when the user asks who changed something, why code exists, git blame,
  history of a line/file, what will break if removed, or provenance of a change.
---

# Webportal Code Provenance

Answer **why this code is here** with evidence from git history, the surrounding code, and (when available) PR/story context. Do **not** invent authors, dates, or ticket numbers. Prefer evidence over speculation; mark unknowns clearly.

## When to use

User points at a file, function, line range, diff hunk, or says things like:

- “Who wrote this / who changed this?”
- “Why is this here / what’s the reason for this change?”
- “What does this do / what breaks if we remove it?”
- “When was this done / which story / branch / commit?”

## Process

Copy and track:

```
Code provenance:
- [ ] 1 Scope the target
- [ ] 2 Git archaeology (blame → introducing commit → follow-ups)
- [ ] 3 Story / branch / PR enrichment
- [ ] 4 Read code + callers (behavior + blast radius)
- [ ] 5 Report in the required format
```

### 1 Scope the target

Confirm exactly what to explain:

- File path
- Symbol (function/component/constant) **or** line range
- Optional: “current uncommitted change” vs “code already on the branch”

If the user pasted a snippet without a path, search the repo and confirm the match before blaming.

### 2 Git archaeology

Run these as needed (adapt paths/lines). Prefer the **introducing** commit for the logic, not only the last touch (formatting/rename can pollute blame).

**Blame (current lines):**

```bash
git blame -L <start>,<end> -- <file>
# or for a symbol vicinity:
git blame -w -C -C -- <file>
```

**History of a line range:**

```bash
git log -L <start>,<end>:<file> --pretty=fuller
```

**History of a file / symbol (pickups + renames):**

```bash
git log --follow --pretty=fuller -- <file>
git log -S'<distinctive_string>' --pretty=fuller -- <file>
git log -G'<regex>' --pretty=fuller -- <file>
```

**Single commit detail:**

```bash
git show <sha> --stat
git show <sha> -- <file>
git log -1 --format=fuller <sha>
```

**Branches / remotes that contain the commit:**

```bash
git branch -a --contains <sha>
git name-rev --name-only <sha>
```

Notes:

- Use `-w` (ignore whitespace) and `-C` (detect copies/moves) when blame looks like a reformat.
- If history was squashed/rebased, say so and use the squash/merge commit + PR body as the best available source.
- For **uncommitted** local edits: report author as the current user (`git config user.name` / working tree), mark commit/story as N/A unless the branch name encodes a ticket, and still explain intent from the diff + conversation.

### 3 Story / branch / PR enrichment

Bluechain commits often look like:

- `PAY-15689 | …`
- `fix(PAY-15991): … (#18)`
- Branch: `sk/PAY-15689-integrate-iin-lookup-frontend`

Extract ticket ids with a pattern like `PAY-\d+` (or other `PROJECT-\d+` if present).

Then enrich:

```bash
# From commit message / branch
git log -1 --format='%s%n%b' <sha>
git name-rev --name-only <sha>

# Linked PR (GitHub), when remote is GitHub
gh pr list --search "<sha>" --state all --limit 5
gh pr view <number> --json title,body,url,author,mergedAt,baseRefName,headRefName,labels
```

From PR/commit body, pull: problem statement, acceptance intent, linked issues, reviewers. Do not invent a “reason” if the message is empty — say **Reason unknown from history** and infer a **likely** reason only from code, labeled as inference.

### 4 Behavior + blast radius

Read the target and its callers/tests:

1. What the code does at runtime (inputs → outputs / side effects).
2. Who depends on it (imports, Redux actions, routes, feature flags, i18n keys, API contracts).
3. What breaks or regresses if removed or changed (user-visible + silent contract breaks).
4. Whether later commits partially superseded the original intent.

Search for callers/tests with Grep; skim related feature `store`, hooks, and dialogs when the symbol sits in Payment/Pay/Account flows.

### 5 Report format (required)

Lead with a one-line verdict, then fill **every** section. Use `Unknown` or `Not found in history` rather than skipping.

```markdown
## Code provenance: <symbol or file:lines>

**Verdict:** <one sentence: who / when / why in plain language>

### Who
- Author: <name> <<email>>
- Committer: <if different>
- PR author / merger: <if found>

### What is the reason
- Stated reason (commit/PR/story): <quote or paraphrase with source>
- Inferred reason (only if stated is missing): <clearly labeled inference>

### Why this particular change was done
- Problem it solved / constraint it addressed
- Alternatives considered: <only if evidenced in PR/commit; else Unknown>

### What that change is doing
- Behavior in plain language
- Key code location: `<path>` (`<symbol>` / lines `<start>–<end>`)

### What will break if we remove or change this
- User-facing impact
- Callers / dependents (paths)
- Tests / contracts at risk
- Risk level: Low | Medium | High | Critical
- Safer alternative to deletion (if any): flag, refactor, deprecate…

### When
- Author date: <ISO or git date>
- Commit date: <if different>
- Merged: <PR merge date if known>

### Story / branch
- Ticket: <PAY-xxxxx or Unknown>
- Branch: <name(s) containing commit, or head branch for local work>
- PR: <#n url or Unknown>

### Commit
- SHA: `<full or short>`
- Subject: <message subject>
- Link: <commit URL if available via gh/remote>

### Follow-up history (if any)
- Later commits that touched the same lines (SHA + one-line why)
- Still needed? Yes / Partially superseded / Likely obsolete — with evidence

### Confidence
- High | Medium | Low — and why (clean blame vs squash vs rename vs missing PR)
```

## Rules

- Evidence first: cite SHA, PR number, or file:line for factual claims.
- Never invent ticket numbers, authors, or merge dates.
- Distinguish **stated** (commit/PR) vs **inferred** (from code).
- Keep the report concise; expand only when the blast radius is large.
- Do not modify code unless the user also asks to change or remove it.
- Do not run destructive git commands; read-only archaeology only.

## Quick triggers → focus

| User asks… | Emphasize |
|------------|-----------|
| Who / when | Who, When, Commit |
| Why / reason | Reason, Why this change |
| What does it do | What that change is doing |
| Can I delete / remove | What will break + Risk level + Follow-up |
| Which story | Story / branch + PR |

## Extra signals worth including (when found)

- Feature flag / region gate wrapping the code
- Related tests (`*.test.*`, `*.spec.*`) added in the same commit
- Reverts or `fixup` commits referencing the same ticket
- Whether the change is local-only (unpushed) vs on remote
