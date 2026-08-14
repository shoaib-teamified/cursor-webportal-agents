---
name: webportal-slack-pr-review
description: >-
  Posts a PR review request for the current Bluechain webportal branch to the
  Slack #dev-team channel, including the Jira story title and link, asks who to
  CC, and tags them on a final //cc line. Uses Slack MCP when available, webhook
  fallback, or a copy-paste draft. Use when the user asks to share a PR on
  Slack, ping the team for review, or post a review request.
disable-model-invocation: true
---

# Webportal Slack PR Review

Ask the **#dev-team** Slack channel to review the pull request for the current branch.

## Process

```
Slack PR review:
- [ ] 1 Resolve the PR
- [ ] 2 Resolve the Jira story
- [ ] 3 Ask who to CC
- [ ] 4 Build the message
- [ ] 5 Pick a delivery method (MCP → webhook → draft)
- [ ] 6 Post and return confirmation
```

### 1 Resolve the PR

Find the PR for the current branch:

```bash
gh pr view --json number,url,title,isDraft,state
```

If that fails, fall back to:

```bash
git rev-parse --abbrev-ref HEAD
gh pr list --head "$(git rev-parse --abbrev-ref HEAD)" --json number,url,title,isDraft,state
```

**Stop and ask** if:

- No PR exists for the branch → offer to create one with `/webportal-create-pr`
- The PR is a **draft** → confirm before pinging the team
- The PR is closed or already merged

Never invent a PR URL, title, or ticket id.

### 2 Resolve the Jira story

Extract the ticket key (e.g. `PAY-16018`) from the PR title first, then the branch name (`sk/PAY-16018-…`), then branch commits. Keys match `^[A-Z][A-Z0-9_]+-\d+$`.

Fetch it from the Jira MCP server `user-bluechain-jira` (status must be `ready`):

```text
CallMcpTool server=user-bluechain-jira toolName=jira_get_issue
arguments: { "issue_key": "PAY-16018", "fields": "summary,status,issuetype" }
```

From the response use:

- `key` → e.g. `PAY-16018`
- `summary` → the story title
- `browse_url` → the story link (e.g. `https://jira.corp.bluechain.com/browse/PAY-16018`)

Rules:

- Confirm the schema with `GetMcpTools` on `user-bluechain-jira` if the call shape looks different
- If auth fails, call `mcp_auth` on that server once, then retry
- If no ticket key can be found, or Jira is unavailable / the issue lookup fails: **do not invent a link**. Tell the user and post the message **without** the story lines
- Never construct a Jira URL by hand — always use `browse_url` from the response

### 3 Ask who to CC

**Always stop and ask** before posting. Prefer the structured **AskQuestion** UI when available; otherwise present the same four choices conversationally and wait for a reply.

#### CC prompt (required options)

Question: **Who should I CC on this review request?**

| Option | Label | Mentions |
|--------|-------|----------|
| 1 | Kushal Jain (`U071DQH3ATZ`) | `<@U071DQH3ATZ>` |
| 2 | stephen.bedggood (`U02HSQ32U0G`) | `<@U02HSQ32U0G>` |
| 3 | Both (Kushal + Stephen) | `<@U071DQH3ATZ> <@U02HSQ32U0G>` |
| 4 | Other… | from free-text member IDs |

**AskQuestion shape** (when the tool exists):

- Single-select for options 1–4
- When option **4 (Other…)** is selected (or as a companion free-text field), include a **text input** for Slack member ID(s)
- Placeholder / hint for the text field: `Paste Slack member ID(s), e.g. U071DQH3ATZ U02HSQ32U0G`

Allow “none” / skip as a way to omit CC entirely (omit the `//cc` line).

#### Resolve the choice

- **Option 1** → `//cc <@U071DQH3ATZ>`
- **Option 2** → `//cc <@U02HSQ32U0G>`
- **Option 3** → `//cc <@U071DQH3ATZ> <@U02HSQ32U0G>`
- **Option 4 (Other…)**:
  1. Require the pasted member ID text (one or more IDs, space/comma-separated).
  2. Normalize each token: strip `@`, `<`, `>`, and whitespace; keep only IDs matching `^U[A-Z0-9]+$`.
  3. If any token is invalid, ask again — do **not** invent or “fix” IDs.
  4. Optionally verify each ID with `slack_read_user_profile` (`user_id`) and show the display name before posting.
  5. Build `//cc <@ID1> <@ID2> …` from the validated IDs.
- **None / skip** → no `//cc` line

Known defaults above are fixed IDs — do **not** re-search them unless verifying. For option 4 only, resolve/validate from the pasted IDs.

Do **not** invent user IDs. Do **not** post until the CC choice is answered (including “none”).
### 4 Build the message

**Full format** (Jira story found, CC chosen):

```text
Hey Team,
:eyes: PR ready for review
**PAY-16018: Release 130 - Bugs & Observations**
https://github.com/BluechainPayments/webportal/pull/35

Story: [PAY-16018: Release 130 - Bugs & Observations](https://jira.corp.bluechain.com/browse/PAY-16018)
//cc <@U123> <@U456>
```

**Without CC** (user said none) — drop the last line.

**Without a Jira story** (no key found or lookup failed) — drop the blank line + `Story:` line, and fall back line 3 to the GitHub PR title from `gh pr view` (still wrapped in `**bold**`).

Rules:

- Line 1 is always `Hey Team,`
- Line 2 is always `:eyes: PR ready for review`
- Line 3 is `**<KEY>: <Jira summary>**` — key + summary verbatim from Jira (`jira_get_issue`). Do **not** use the GitHub PR title when Jira is available
- Line 4 is the PR URL, bare (no markdown link syntax — Slack unfurls it)
- Then a blank line, then (optional) `Story: [<KEY>: <Jira summary>](<browse_url>)` — summary verbatim from Jira, link from `browse_url`
- Last line (optional) is exactly `//cc` then a space-separated list of `<@USER_ID>` mentions
- No `@channel` / `@here` / usergroup mentions unless the user explicitly asks
- No extra commentary, checklists, or emoji beyond `:eyes:`

Use **standard markdown** (`**bold**`, `[text](url)`) — the Slack MCP `slack_send_message` tool expects that. Mentions must still use `<@USER_ID>`.

### 5 Pick a delivery method

Try in this order, and stop at the first that works.

#### a. Slack MCP (preferred)

Expected server: `plugin-slack-slack` (status must be `ready`).

1. Confirm tools/schemas with `GetMcpTools` on `plugin-slack-slack` for `slack_search_channels`, `slack_search_users`, and `slack_send_message`.
2. Resolve channel ID:

```text
CallMcpTool server=plugin-slack-slack toolName=slack_search_channels
arguments: { "query": "dev-team", "channel_types": "public_channel,private_channel", "limit": 5 }
```

Use the exact `#dev-team` match’s `channel_id`. If not found, stop and ask the user.

3. Post the message (include the `Story:` and `//cc` lines when applicable):

```text
CallMcpTool server=plugin-slack-slack toolName=slack_send_message
arguments: {
  "channel_id": "<dev-team channel_id>",
  "message": "Hey Team,\n:eyes: PR ready for review\n**<KEY>: <Jira summary>**\n<PR url>\n\nStory: [<KEY>: <Jira summary>](<browse_url>)\n//cc <@U…>",
  "unfurl_app_links": true
}
```

4. If auth fails, call `mcp_auth` on `plugin-slack-slack` once, then retry.
5. Return the Slack message link from the tool response.

Do not guess tool names or argument shapes — always read the schema first if anything looks different.

#### b. Incoming webhook (fallback)

If Slack MCP is unavailable but `SLACK_PR_WEBHOOK_URL` is set:

- Still ask who to CC
- Without MCP user search, use the names/handles the user typed after `//cc` (e.g. `//cc @alice @bob`) and warn that webhook posts may not create real Slack mention notifications

```bash
curl -sS -X POST -H 'Content-type: application/json' \
  --data "$(cat <<'EOF'
{"text": "Hey Team,\n:eyes: PR ready for review\n*PAY-16018: Jira summary*\nhttps://github.com/BluechainPayments/webportal/pull/35\n\nStory: <https://jira.corp.bluechain.com/browse/PAY-16018|PAY-16018: Jira summary>\n//cc @alice @bob"}
EOF
)" "$SLACK_PR_WEBHOOK_URL"
```

(Webhook links use Slack link syntax `<url|text>`, not markdown.)

(Webhook payloads use Slack `mrkdwn` with single `*` for bold.)

Never print, echo, or commit the webhook URL — reference it only as `$SLACK_PR_WEBHOOK_URL`.

#### c. Draft only (last resort)

If neither is available, output the message (with `//cc` line if requested) in a code block for the user to paste into #dev-team, and note that Slack MCP (`plugin-slack-slack`) should be connected for real mentions.

### 6 Output

Report:

1. Whether it was posted (and via MCP or webhook) or drafted for manual paste
2. The exact message sent (including `Story:` and `//cc` lines if any)
3. Channel: `#dev-team`
4. Who was CC’d (display names), or that CC was skipped
5. A note if the Jira story could not be resolved

## Rules

- Channel is always `#dev-team` unless the user names another
- Message always starts with `Hey Team,` then `:eyes: PR ready for review`
- Bold title line is always `**<KEY>: <Jira summary>**` from `jira_get_issue` when Jira resolves; only fall back to the GitHub PR title if Jira is unavailable
- Include the Jira story title + `browse_url` from `user-bluechain-jira` when a ticket key exists; omit the blank line + `Story:` line (and say so) if it can't be resolved
- Never hand-build a Jira URL or paraphrase the story summary
- Always ask who to CC before posting, using the four options (Kushal / Stephen / Both / Other + member-ID text input), and allow “none”
- When CC’d: final line is `//cc <@id> …` — no other trailing lines
- Options 1–3 use fixed IDs `U071DQH3ATZ` and `U02HSQ32U0G`; option 4 uses only pasted, validated member IDs
- Never invent user IDs
- PR URL comes from `gh`, never invented; bold title comes from Jira summary (not the PR title) when available
- Do not create, push, or modify a PR here — use `/webportal-create-pr` for that
- Confirm before posting a draft PR
- No secrets (webhook URLs, tokens) in output, message text, or committed files
- Post once; if asked to re-share, confirm first to avoid duplicate pings

## Example

```text
Hey Team,
:eyes: PR ready for review
**PAY-16018: Release 130 - Bugs & Observations**
https://github.com/BluechainPayments/webportal/pull/35

Story: [PAY-16018: Release 130 - Bugs & Observations](https://jira.corp.bluechain.com/browse/PAY-16018)
//cc <@U071DQH3ATZ> <@U02HSQ32U0G>
```
