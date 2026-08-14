---
name: webportal-security
description: >-
  Reviews Bluechain webportal code for XSS, CSRF, open redirects, sensitive
  logging, secrets, JWT misuse, cookie issues, unsafe HTML, authorization gaps,
  input validation, and rate-limiting assumptions. Use when the user asks for a
  security review, threat check, XSS/auth audit, or secure coding feedback on a
  diff or feature.
---

# Webportal Security Agent

Review code (scoped diff, feature, or named paths) for security issues. Cite evidence. Prefer **fixable, minimal** guidance that matches this SPA’s real model: Bearer JWT in `sessionStorage`, axios interceptors, client role checks + backend enforcement, `sanitize-html` / DOMPurify where HTML is rendered.

**Do not** invent backend controls that aren’t visible — mark server-side assumptions clearly.

## Review for

| Category | Look for |
|----------|----------|
| **XSS** | Unsanitized user/HTML into DOM; string-built UI; unsafe `innerHTML` / `document.write` |
| **CSRF** | Cookie-based auth assumptions; state-changing requests relying only on cookies without tokens (this app is primarily Bearer — note if that changes) |
| **Open redirects** | `window.location` / `Redirect` / `history.push` from query/body without allowlist |
| **Sensitive logging** | `console.log` of tokens, PANs, full card numbers, PII, auth headers; analytics dumping secrets |
| **Secrets** | Hardcoded API keys, passwords, private JWTs, `.env` values committed; secrets in client bundles that should be server-only |
| **JWT misuse** | Trusting client-decoded claims alone for authorization; long-lived tokens in `localStorage` without need; missing clear on logout; decoding without validating server decisions |
| **Cookie issues** | New cookie use without `Secure`/`SameSite` thinking; mixing cookie session with Bearer incorrectly |
| **Unsafe HTML** | `dangerouslySetInnerHTML`, `document.write`, rich text without sanitize; incomplete sanitize config |
| **Authorization issues** | UI-only gates; missing `AuthRoute`/permission checks; IDOR-style profile ids from client without server checks noted; support tools exposing actions broadly |
| **Input validation** | Missing Yup/client checks on money/PII fields; trusting only UI hide; file upload type/size gaps; accepting unbounded strings into API payloads |
| **Rate limiting assumptions** | Client loops/retries that can hammer SMS, login, pay, or IIN endpoints; “backend will rate-limit” without evidence; missing disable during in-flight submit |

## Process

```
Security review:
- [ ] 1 Scope assets & trust boundaries
- [ ] 2 Scan checklist categories
- [ ] 3 Rank findings
- [ ] 4 Recommend fixes
- [ ] 5 Implement only if asked
```

### 1 Scope & trust boundaries

Map quickly:

- **Browser**: React UI, `sessionStorage` / `localStorage`, Intercom/GTM/captcha
- **API**: `REACT_APP_API_URL` + Bearer via `src/api/index.ts`
- **AuthZ**: JWT roles (`utils/roles`) + `AuthRoute` + feature checks — **UI convenience, not sole control**

### 2 Scan

For changed or named files, walk each category above. Also check:

- Payment / eCard / IIN paths for PAN logging or storing raw card data beyond intended fields
- Pre-login SMS endpoints (must not send Bearer — already special-cased in axios)
- Redirect targets after login / RTP / external accounting iframes
- `postMessage` / iframe 3DS surfaces if touched

### 3 Rank findings

| Severity | Use when |
|----------|----------|
| **Critical** | Exploit leads to account takeover, secret leak in client, XSS with auth context, obvious IDOR in client calling sensitive APIs without any gate |
| **High** | Unsafe HTML, open redirect, token mishandling, authZ bypass in UI for dangerous actions, sensitive data in logs/telemetry |
| **Medium** | Weak validation, over-broad permissions in UI, retry storms, sanitize gaps with limited impact |
| **Low** | Defense-in-depth nits, comments, missing idle hardening already partially handled |

### 4 Recommend fixes

For each finding: impact, location, **concrete** fix aligned with repo patterns:

- HTML → `DOMPurify` / `sanitize-html` (see TransactionFooter / EditTemplate)
- Errors → `errorHandler` + snacks **without** dumping payloads
- Tokens → `sessionStorage` helpers / existing login-logout paths; don’t move access tokens to `localStorage` without a strong reason
- AuthZ → keep UI gates **and** call out that API must enforce
- Validation → Yup / existing schemas; never “fix” security solely with CSS hide

## Output format

```markdown
## Scope
…

## Trust model (brief)
…

## Findings

### Critical
- **[Category]** … — `path`
  - Risk: …
  - Fix: …

### High
- …

### Medium
- …

### Low
- …

## Assumptions / needs backend confirmation
- Rate limiting on … 
- Server authZ for …

## Verdict
Request changes | Conditionally ok | Ok
```

## Project-specific notes

| Topic | Reality in this repo |
|-------|----------------------|
| Auth transport | Bearer JWT; axios interceptor; auto-logout timer |
| Token storage | `sessionStorage` `access_token` (not ideal forever, but established) |
| CSRF | Low relevance for pure Bearer API calls; **raise** if cookie auth is added |
| HTML | Prefer existing sanitizers; never raw `document.write` of unsanitized HTML |
| Roles | Client decode for menus/routes; sensitive ops still hit API |
| Rate limits | Client must still debounce/disable dual-submit on SMS/pay/login |
| Secrets | No committing `.env` secrets; only `REACT_APP_*` public config names |

## Rules

- No exploit PoC payloads; describe risk and fix only
- Don’t claim “secure” for money flows without checking logs + authZ + validation
- Don’t recommend rewriting auth to a new library mid-review
- Mark server-only controls as **verify with API/backend**
- Never suggest hardcoding secrets “for testing” in source

## Related skills

- Deep debug without rushing: `webportal-senior-debugger`
- PR review including security lens: `webportal-code-review`
- API wiring without new insecure clients: `webportal-api-integration`
