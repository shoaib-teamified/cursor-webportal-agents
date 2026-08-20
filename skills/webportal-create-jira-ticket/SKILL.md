---
name: webportal-create-jira-ticket
description: >-
  Creates a Bluechain PAY Jira Bug or Story on the user's behalf from
  webportal-code-review, webportal-investigate-bug, or similar findings. Asks
  bug vs story, current sprint vs backlog, assignee (with suggestions), and
  Backend vs Frontend (BE:/FE: title prefix). Description includes all findings,
  affected files, and regression steps. Use when the user asks to create a Jira
  ticket, file a bug or story, or turn review/bug findings into a Jira issue.
---

# Webportal Create Jira Ticket

Create **one PAY ticket** from findings already in this conversation (code review, bug investigation, a11y/perf/security, etc.). Ask the four questions **in order**, then create the issue. Do not invent findings.

Default project: **PAY**. Browse host: `https://jira.corp.bluechain.com`.

## Process

```
Create Jira ticket:
- [ ] 0 Gather findings (stop if none)
- [ ] 1 Ask: Bug or Story?
- [ ] 2 Ask: Current sprint or Backlog?
- [ ] 3 Ask: Assignee (with live suggestions)
- [ ] 4 Ask: Backend or Frontend?
- [ ] 5 Draft title + full description
- [ ] 6 Confirm, then create
- [ ] 7 Return key + URL (+ sprint note)
```

Skip a question only when the user already answered it in this turn (e.g. “file a FE bug on the backlog assigned to me”).

Prefer the structured **AskQuestion** UI when it exists; otherwise ask conversationally. **Stop and wait** after each unanswered question.

## 0 Gather findings

Use the latest output from, in order:

1. This conversation: `/webportal-code-review`, `/webportal-investigate-bug`, `/webportal-code-health`, `/webportal-performance`, `/webportal-security`, `/webportal-accessibility`
2. User-pasted notes / screenshots described in chat
3. If still empty: **stop** and ask which to run first (code-review vs investigate-bug). Do not create a hollow ticket.

Keep **every** finding: severity, category, what is wrong, possible solution, **all affected files**, and **regression steps** (goal, numbered steps, files under test, fail/pass). Do not collapse to a one-line summary.

**Split only when asked**, or when findings clearly need both a BE ticket and an FE ticket — then create two after the same questions (layer can differ per ticket).

## 1 Bug or Story?

Question: **Is this a Bug or a Story?**

| Option | `issue_type` | Use when |
|--------|----------------|----------|
| Bug | `Bug` | Defect, wrong behavior, regression, investigation of broken UI/API |
| Story | `Story` | New work, improvement, follow-up from review that is not a defect |

Do not use Improvement/Task unless the user names that type.

## 2 Current sprint or Backlog?

Resolve sprints **live** (do not hardcode names):

1. `GetMcpTools` on `user-bluechain-jira` if schemas are unknown
2. `jira_get_sprints_from_board` `board_id=66` (UK Releases) `state=active`, then `state=future`
3. Fallback boards: `48` (Bluechain), `11` (Bluechain with Swimlanes)

**Current sprint** = the active sprint if one exists; otherwise the first **future** sprint (names look like `Sprint Release 131`).

Question: **Add to the current sprint or leave on the Backlog?**

Show the resolved sprint name in the prompt (e.g. `Current sprint: Sprint Release 131`).

GitKraken **cannot** set Jira sprint (`customfield_10000`). If they pick current sprint: still create the ticket, then tell them to drop it onto that sprint on the UK Releases board.

## 3 Assignee (with suggestions)

Build options **live**, then ask.

1. **Me** — `jira_search` JQL `assignee = currentUser() AND project = PAY ORDER BY updated DESC` `limit=1`. Use that issue’s assignee `display_name` + `name`.
2. **Recent PAY people** — `jira_search` `project = PAY AND assignee is not EMPTY ORDER BY updated DESC` `limit=15`. Deduplicate; take 3–5 names excluding Me. Typical webportal names if search fails: Shoaib Khan (`shoaib.khan`), Kushal Jain (`kushal.jain`), Stephen Bedggood (`Stephen.Bedggood`), Nishant Soni (`nishant.soni`), Balaram Sahu (`balaram.sahu`).
3. **Unassigned**
4. **Other…** — user types a name; resolve with `jira_search_assignable_users` (`query`, `project_key=PAY`). If several matches, list them and wait.

Question: **Who should be the assignee?**

Pass GitKraken `assignees` as the Jira **`name`** (username), e.g. `shoaib.khan` — not display name, not `key` when it differs (`kushal.jain` not `kasha.jain`). Omit `assignees` when Unassigned.

Never invent usernames.

## 4 Backend or Frontend?

Question: **Is this a Backend ticket or Frontend (FE)?**

| Option | Title prefix |
|--------|----------------|
| Backend | `BE: ` |
| Frontend | `FE: ` |

Prefix is **exactly** `BE: ` or `FE: ` (space after colon). Do not use `BACKEND:` / `PORTAL:` unless the user asks for that older PAY wording.

Infer a **recommendation** from paths (`src/` → FE; API-only / server contract with no UI → BE) and say it in the question. Still wait for the answer.

## 5 Draft

### Title

```text
BE: short imperative summary
FE: short imperative summary
```

- Prefix from step 4 + concise what-is-wrong / what-to-build
- No ticket key in the title
- Examples: `FE: Supplier invoices table remounts and loses filters` / `BE: Deleted Discover cards still error on bulk pay`

### Description

Jira Server wiki markup. Include **all** gathered findings. Follow [description-template.md](description-template.md). Never drop affected files or regression steps to save space.

## 6 Confirm, then create

Show a short preview (title, type, sprint or Backlog, assignee, first lines of description). Wait for yes.

Create with GitKraken (confirm schema via `GetMcpTools` first):

```text
CallMcpTool server=user-eamodio.gitlens-extension-GitKraken toolName=issues_create
arguments:
  provider: jira
  repository_name: PAY
  issue_type: Bug | Story
  title: "FE: …"
  body: "<wiki description>"
  assignees: ["shoaib.khan"]   # omit if Unassigned
```

`user-bluechain-jira` is **read-only** (search, sprints, assignable users). Do not call a non-existent `jira_create_issue`. If GitKraken fails: return the draft + say to paste it in PAY; do not pretend the ticket exists.

If Jira/GitKraken auth fails: `mcp_auth` once on that server, retry.

## 7 Output

Return:

1. Key + browse URL (`https://jira.corp.bluechain.com/browse/PAY-xxxxx`) — from the create response, never invented
2. Type, title, assignee
3. If current sprint was chosen: sprint **name** + “GitKraken cannot assign sprint — add it on the UK Releases board”
4. If backlog: say it was left on the backlog

## Rules

- Ask the four questions in order; stop until each unanswered one is answered
- Create only after confirmation
- Description must include all findings: affected files, solutions, regression steps
- Title prefix `BE: ` or `FE: ` from step 4
- Project PAY; issue type only Bug or Story unless the user names another
- Never invent ticket keys, sprint names, or assignee usernames
- One ticket unless split was requested or BE+FE both need their own
