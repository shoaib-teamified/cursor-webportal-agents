---
name: webportal-architecture
description: >-
  Designs Bluechain webportal feature architecture: folder structure,
  responsibilities, hooks, components, types, API, state, caching, testing, and
  tradeoffs — aligned with Redux, Formik, generated apiService, and TARGET-LAYOUT.
  Asks whether to generate Mermaid visual diagrams and whether to write the
  architecture doc as MDX. Use when the user asks to design architecture, plan a
  feature structure, or propose how to organize a new module/screen.
---

# Webportal Architecture Agent

Design architecture for a feature or change **inside this codebase’s conventions**. Prefer extending existing patterns over greenfield stacks (no React Query, no new global state library, no hand-editing generated `apiService`).

## Provide

Always cover these sections unless the user narrows scope:

| Section | Content |
|---------|---------|
| **Folder structure** | Concrete paths under `src/` |
| **Responsibilities** | What each layer owns / must not own |
| **Hooks** | Custom hooks vs keep logic in components/store |
| **Components** | Screens, dialogs, presentational pieces, reuse of `components/` |
| **Types** | Generated DTOs vs `api/types` vs local types |
| **API** | `XxxService` vs handwritten `src/api/*` |
| **State** | Redux slice vs local `useState` vs URL |
| **Caching** | What is reused, refreshed, persisted |
| **Testing** | Unit / store / component / manual |
| **Tradeoffs** | Options considered and why the chosen shape wins |
| **Visual diagrams** | Mermaid before/after & ownership charts — **only if the user opts in** (always ask) |
| **MDX doc** | Persist architecture as `.mdx` under `docs/` — **only if the user opts in** (always ask) |

## Process

```
Architecture design:
- [ ] 1 Clarify problem & constraints (include diagram + MDX asks)
- [ ] 2 Map onto existing layers
- [ ] 3 Propose structure + responsibilities
- [ ] 4 Define API / state / cache / tests
- [ ] 5 Call out tradeoffs & risks
- [ ] 6 Offer / generate visual diagrams if user wants them
- [ ] 7 Offer / write MDX architecture doc if user wants it
- [ ] 8 Write other docs/files only if asked
```

### 1 Clarify problem & constraints

Capture:

- User goal and ticket id if any
- AuthZ / region sensitivity
- Touches payment, 3DS, or profile switching?
- Must stay compatible with classic Redux + Formik + MUI + SCSS modules
- **Visual diagrams:** Ask whether they want Mermaid architecture diagrams (see § Visual diagrams). Do not dump a large diagram set unless they say yes or already asked.
- **MDX doc:** Ask whether they also want the architecture written as an MDX file (see § MDX doc). Do not create `.mdx` files unless they say yes or already asked.

### 2 Map onto existing layers

Default layering:

```text
views/<Root|Home>/views/<Feature>/   UI screens & feature store
views/Home/components/               shared authenticated UI
components/                          app-wide primitives (Dialog, BaseForm, Table)
hooks/                               cross-feature process hooks
api/apiService                       generated clients (read-only)
api/*.ts                             handwritten wrappers / mappers
api/types.ts                         UI-shaped types from DTOs
store/                               root reducers / global actions
views/Home/utils/                    flat domain-prefixed helpers (TARGET-LAYOUT)
```

### 3 Folder structure & responsibilities

Propose a tree like:

```text
src/views/Home/views/<Feature>/
  index.tsx                 route entry
  store.ts                  state, actions, thunks (if needed)
  components/               feature-only UI
  <Feature>Form.tsx
  FormData.tsx / schema.ts  Formik metadata + Yup
  __tests__/
src/views/Home/utils/<area><Kind>.ts   shared pure helpers (if hoisted)
src/hooks/use<Feature>.ts              only if reused or complex async workflow
src/api/<domain>.ts                    only if endpoint not in swagger yet
```

**Responsibilities (enforce in the design):**

| Layer | Owns | Does not own |
|-------|------|--------------|
| Component | Rendering, local UI state, wiring | Raw axios, DTO assembly sprawl |
| Hook | Reusable async workflow + loading | Cross-feature Redux shape |
| Feature `store.ts` | Feature state + thunks | Generated client edits |
| `api/` wrapper | HTTP + input normalize + mapping | Snacks / routing |
| Utils | Pure helpers, schemas, columns | React components (unless existing pattern) |

Follow `docs/phase-2/TARGET-LAYOUT.md`: **no new nested** `Home/**/utils` or `Root/**/utils`.

### 4 Hooks / Components / Types

- **Hooks**: propose when logic is reused or multi-step (see `usePaymentExecution`, `useRequestToPay`); otherwise keep in component/store
- **Components**: prefer existing `Dialog`, `BaseForm`, `Table`, `Button`; SCSS modules colocated
- **Types**:
  - Prefer generated DTOs from `api/apiService`
  - Shared UI adaptations → `api/types.ts` (`Pick`/`Partial`)
  - Narrow local props types stay next to the component

### 5 API / State / Caching

**API**

- Default: `XxxService.method({ ... })`
- Missing swagger: handwritten `src/api/<domain>.ts` using shared `Api`
- Errors: `errorHandler` + `useSnack`
- Point to `webportal-api-integration` for wiring details

**State**

| Prefer | When |
|--------|------|
| Local `useState` | Dialog-only, ephemeral UI |
| Feature Redux `store.ts` | Shared across steps/screens in the feature |
| Root/global store | Profile, auth, cross-app concerns already there |
| URL/query | Shareable navigation state already used nearby |

**Caching** (this app’s meaning)

- Redux as source of truth for fetched feature data
- Refetch after mutations (explicit), not query-key caches
- `sessionStorage` / `localStorage` only for established cases (token, defaults) — call out persistence risks
- No React Query cache layers in the design

### 6 Testing

Propose a minimal pyramid:

| Level | What |
|-------|------|
| Unit | Utils/mappers/schemas |
| Store | Reducer/thunk happy + fail |
| Component | `testUtils` `testRender` + roles if gated |
| Manual | Critical path checklist (region/role variants if relevant) |

Name files (`__tests__/`, `*.test.ts(x)`) consistent with neighbors.

### 7 Tradeoffs

Always include at least two options for the main structural choice (e.g. “logic in store vs hook”), with:

- Pros / cons
- Risk (esp. payment/auth)
- Recommendation

### 8 Visual diagrams (ask first)

**Always ask** (unless the user already requested diagrams / “architecture diagram” / before-vs-after visuals):

> Do you want visual architecture diagrams (Mermaid) — e.g. before vs after, state ownership, runtime wiring?

| User answer | Action |
|-------------|--------|
| Yes / diagrams / before-after | After the written architecture sections, add a **## Visual diagrams** section with Mermaid |
| No / skip | Omit diagrams; one-line note that they can ask later |
| Unclear / no reply yet | Deliver the written design first, then ask once at the end — do not block the design on the answer |

When generating diagrams, prefer **Mermaid in markdown** (no new deps, no image files unless the user asks). Typical set (pick what fits; for refactors prefer before/after):

1. **Before vs after** — high-level data/UI flow (required for refactors / branch reviews)
2. **State ownership** — Redux vs Context vs local vs URL
3. **Runtime wiring** — Provider placement, hooks, screens, route cleanup
4. **Component / folder structure** — feature tree or “god component → split” when relevant
5. **Reset / lifecycle** or **API/fees path** — only when those are core to the design

Keep diagrams readable: short node labels, one concern per chart. Pair with a small before/after summary table when useful.

### 9 MDX doc (ask first)

**Always ask** (unless the user already requested an MDX / `.mdx` architecture doc):

> Do you also want this architecture generated as an MDX doc under `docs/`?

| User answer | Action |
|-------------|--------|
| Yes / MDX / write the file | Write an `.mdx` file with the architecture sections (+ diagrams if they also opted in) |
| No / chat only | Keep the design in the reply only; do not create files |
| Unclear / no reply yet | Deliver the written design first, then ask once at the end with the diagram ask — do not block on the answer |

**Defaults when writing MDX:**

- Path: `docs/<feature-or-area>/architecture.mdx` (e.g. `docs/payment-flow/architecture.mdx`), or a path the user specifies
- Content: same sections as the chat output format; include Mermaid fenced blocks when diagrams were opted in
- Frontmatter (minimal):

```mdx
---
title: <Feature> architecture
ticket: <TICKET-or-empty>
updated: <YYYY-MM-DD>
---
```

- Prefer MDX that stays valid as markdown (Mermaid in fenced `mermaid` blocks). Do not add React/JSX components unless the repo already has an MDX component pattern for docs.
- Do not overwrite an existing doc without confirming if the file already exists.
- For broader README / API / edge-case docs, point to or use `webportal-documentation` — this ask is specifically for the architecture artifact as MDX.

Ask diagrams and MDX together at the end when neither was requested up front:

> Want (1) Mermaid visual diagrams and/or (2) an MDX architecture doc under `docs/`?

## Output format

```markdown
## Goal
…

## Folder structure
\`\`\`text
…
\`\`\`

## Responsibilities
| Layer | Owns | Does not own |
|-------|------|--------------|

## Hooks
…

## Components
…

## Types
…

## API
…

## State
…

## Caching
…

## Testing
…

## Tradeoffs
| Option | Pros | Cons | Choose? |
|--------|------|------|---------|

## Risks / open questions
…

<!-- Ask unless already requested: -->
Want (1) Mermaid visual diagrams and/or (2) an MDX architecture doc under `docs/`?

## Visual diagrams
<!-- Only if user said yes or already asked -->
### Before vs after
\`\`\`mermaid
…
\`\`\`
…
```

When MDX is opted in, also write the file (path confirmed or default above) and link it in the reply.

## Anti-patterns to reject in designs

- New data libraries (React Query, Zustand, Redux Toolkit migration) unless user explicitly requests a migration design
- Editing `src/api/apiService/index.ts` by hand
- Nested feature `utils/` folders under Home/Root views
- God-components that own API + Redux + form schema + table columns with no extraction plan
- Duplicating DTOs instead of importing/adapting generated types

## Related skills

- API wiring: `webportal-api-integration`
- Docs output: `webportal-documentation`
- After build review: `webportal-code-review`
- Safe cleanup later: `webportal-refactor`
