---
name: webportal-create-pr
description: >-
  Creates a GitHub pull request for the current Bluechain webportal branch using
  a lean body from .github/pull_request_template.md (ticked items only; omit
  Automated tests, Deployment/config, merge checklist). Title format is
  `TICKET: summary` (not Conventional Commit). If there are no branch commits
  but uncommitted files exist, ask to run /webportal-commit-message first.
  Use when the user asks to create a PR, open a pull request, or draft a PR
  from the current branch.
---

# Webportal Create PR

Create a pull request for the **current branch** using the repo template at `.github/pull_request_template.md`. Use `gh` for all GitHub operations. Return the PR URL when done.

## Process

```
Create PR:
- [ ] 1 Gather branch state (+ commit gate)
- [ ] 2 Read PR template
- [ ] 3 Analyze full branch diff + commits
- [ ] 4 Draft title + filled template body
- [ ] 5 Push if needed
- [ ] 6 Create PR with gh
- [ ] 7 Return PR URL
```

### 1 Gather branch state

Run in parallel:

```bash
git status
git diff
git branch -vv
git log --oneline -15
git rev-parse --abbrev-ref HEAD
git rev-parse --abbrev-ref @{upstream} 2>/dev/null || true
```

Determine the base branch (usually `develop`, `main`, or `master` — check remote default / team convention if unsure):

```bash
git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null || true
git log --oneline origin/develop...HEAD 2>/dev/null || git log --oneline origin/main...HEAD 2>/dev/null || git log --oneline origin/master...HEAD
git diff origin/develop...HEAD 2>/dev/null || git diff origin/main...HEAD 2>/dev/null || git diff origin/master...HEAD
```

#### Commit gate (uncommitted work)

If **there are no commits ahead of the base branch** and the working tree has **uncommitted** files (unstaged and/or staged):

1. **Stop** — do not push or create a PR yet.
2. Ask the user clearly, e.g.:

   > There are uncommitted changes and nothing new to open a PR with yet.
   > Commit them with `/webportal-commit-message` first?
   > Reply **yes** to commit then create the PR.

3. If the user says **yes** / confirms:
   - Follow the **`webportal-commit-message`** skill (stage only if that skill / user allows; otherwise stage what’s needed for the logical change, then commit with that skill’s message format).
   - After a successful commit, **continue** this Create PR flow from step 2.
4. If the user declines, stop and leave the tree as-is.

If there **are** commits ahead of base **and** also uncommitted changes, still **stop and ask** whether to include them via `/webportal-commit-message` before opening the PR (same yes → commit → continue).

**Also stop and ask** if:

- Current branch is `main` / `master` / `develop` (no feature branch)
- There are no commits ahead of the base branch **and** no uncommitted files (nothing to PR)

Do **not** commit unless the user confirms (via this gate or an explicit commit ask).

### 2 Read PR template

Always read:

```text
.github/pull_request_template.md
```

Use it as the **source of section wording**, then produce a **lean PR body** (see Body rules below). Do not paste the full template with every unchecked box and unused section.

### 3 Analyze the change

From **all** commits on the branch (not only the latest) and the full `base...HEAD` diff:

- Infer ticket id from branch name / commits (e.g. `PAY-15991`) — never invent one
- Classify type of change (bug fix, feature, breaking, refactor, docs, chore)
- List main areas/files affected (concise)
- Note UI vs non-UI (screenshots section)
- Note if pay / add-bill / payment flow is touched (payment checklist)
- Draft how-to-test steps a reviewer can run locally

### 4 Draft title and body

#### Title

**Required format** (story/ticket first — **do not** use `fix:`, `feat:`, `fix(TICKET):`, etc.):

```text
TICKET: short summary of the changes
```

Examples:

```text
PAY-16018: fix add-bill fee loaders, pay-later leak, and status i18n
PAY-15991: restore default card after payment flow reset
PAY-15689: integrate IIN lookup on add payment method
```

Rules:

- Start with the story/bug number, then `: `, then a concise summary of what changed
- No Conventional Commit type prefix (`fix` / `feat` / `refactor` / …)
- If ticket unknown → ask for it; do not invent one. Temporary draft: `TICKET: …` only until known

#### Body — lean template (required)

**Keep the PR short.** Only include sections that add signal. Prefer ticked / filled content only.

**Include (when applicable):**

| Section | How to fill |
|---------|-------------|
| **Summary** | What + why. Set `Fixes #` / `Fixes PAY-…` when known |
| **Type of change** | Include **only the one selected line** as `- [x] …`. Omit all other type options |
| **What changed** | Concise bullets of main changes / areas |
| **How to test** | Concrete steps in the table; note env (`npm run start`); only check routes that apply |
| **Test cases** | Include **only ticked** Functional / UI / Payment-flow items that apply. Omit unchecked items. Omit the whole subsection if nothing is ticked |
| **Screenshots** | Only if UI changed and images/links exist; otherwise omit the section (or a single N/A note if UI-relevant) |
| **Documentation** | Include **only the one accurate ticked option**; omit other doc checkboxes |
| **Additional notes** | Risks / review focus only — omit if empty |

**Never include these sections in the PR body:**

- Automated tests
- Deployment / config notes
- Checklist before merge

**Checkbox rule:** In every checklist section, output **only `[x]` lines**. Do not list unchecked `- [ ]` options.

Example Type of change block:

```markdown
## Type of change

- [x] Bug fix (non-breaking change that fixes an issue)
```

Pass the body via HEREDOC to preserve markdown.

### 5 Push if needed

If the branch has no upstream or is ahead on unpushed commits:

```bash
git push -u origin HEAD
```

Never force-push. Never update git config.

### 6 Create the PR

```bash
gh pr create --title "PAY-12345: short summary of the changes" --body "$(cat <<'EOF'
## Summary

…

EOF
)"
```

Optional: `--base develop` (or `main` / `master`) when the default base is wrong.

If `gh` is not authenticated, tell the user to run `gh auth login` (or set `GH_TOKEN`) and stop.

### 7 Output

Return:

1. PR URL
2. Title used
3. Short note only if something material is missing (e.g. no ticket id, UI screenshots still needed)

## Rules

- PR title format is always `TICKET: summary` — never `fix:` / `feat:` / `type(TICKET):`
- Uncommitted work with nothing (or incomplete work) to PR → ask to run `/webportal-commit-message`; on yes, commit then create the PR
- Read `.github/pull_request_template.md` for wording, but emit a **lean** body (ticked items only; omit unused sections)
- Never include: Automated tests, Deployment / config notes, Checklist before merge
- Type of change / Documentation / Test cases: **only** `[x]` lines — no unchecked options
- Use `gh` for PR create / view / checks — not the GitHub web UI alone
- Include **all** branch commits in the summary, not just the tip commit
- Never invent ticket IDs or fake test evidence
- Do not push or create a PR unless the user asked to create/open a PR (or confirmed the commit→PR path)
- Do not use `TodoWrite` or Task tools for this workflow
- No secrets in the PR body (tokens, `.env` values)
- Prefer pushing with required permissions when the sandbox blocks `git push` / `gh`

## Example lean body

```text
PAY-15991: restore default card after payment flow reset
```

```markdown
## Summary

Restores card as the default payment method after a full payment-flow reset so Pay Now does not keep a stale method.

Fixes PAY-15991

---

## Type of change

- [x] Bug fix (non-breaking change that fixes an issue)

---

## What changed

- Full payment-flow reset restores `paymentMethodType` to card (`0`)

---

## How to test

**Environment:** `npm run start`

| Step | Action | Expected result |
|------|--------|-----------------|
| 1 | Complete a pay flow, then start Pay Now again | Card is the default method |

**Routes / entry points (if applicable):**

- [x] `/home/pay`

---

## Test cases

### Payment flow

- [x] Uses `usePaymentFlow()` — no Redux form state reintroduced
- [x] Full reset restores card as default payment method (`paymentMethodType === 0`)

---

## Documentation

- [x] No documentation changes needed
```
