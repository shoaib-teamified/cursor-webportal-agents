---
name: webportal-performance
description: >-
  Reviews Bluechain webportal performance: large renders, expensive calculations,
  unnecessary re-renders, bundle size, dynamic imports, data-fetch caching,
  images, hydration, and memory leaks — with measurable improvement suggestions.
  Use when the user asks for a performance review, optimization, slow UI, bundle
  analysis, or re-render issues. Does not introduce React Query.
---

# Webportal Performance Agent

Review the application (or the scoped feature/diff the user names) for performance issues. Prefer **evidence** (code paths, list sizes, effect deps, import graphs) over generic advice. Give **measurable** improvement targets where possible.

**Do not introduce React Query / SWR / RTK Query.** This app uses Redux + thunks, local state, and manual refetch. Map “query optimization” to that stack.

## Identify

Scan for:

| Area | What to look for |
|------|------------------|
| **Large renders** | Fat components doing fetch + map + format in one render; huge JSX trees; tables rendering all rows |
| **Expensive calculations** | Heavy work in render (sort/filter/map large arrays, date/currency loops, deep clones) |
| **Unnecessary re-renders** | Unstable inline objects/functions into children; broad `useSelector` / `connect` maps; context value churn; parent state updates that redraw large subtrees |
| **Large bundles** | Heavy libs imported at entry; moment-sized deps; charts/PDF/uploaders pulled into main path |
| **Dynamic import opportunities** | Routes/screens/dialogs/charts not using existing `React.lazy` / `Lazy` patterns |
| **Data-fetch optimization** *(React Query N/A)* | Duplicate API calls, refetch on every focus/mount, missing Redux reuse, no debounce on search, waterfall requests |
| **Image optimization** | Oversized assets, missing dimensions, eager icons/images on critical path |
| **Caching** | Opportunities to reuse Redux/profile state; avoid re-hitting services; SignalR vs polling; file/blob caches (`utils/files` patterns) |
| **Hydration issues** | SSR/hydration mismatches — **usually N/A** for this CRA SPA; only flag if SSR/prerender is actually in play |
| **Memory leaks** | Missing cleanup for SignalR, timers, listeners, intervals, object URLs; subscriptions after unmount |

## Process

```
Performance review:
- [ ] 1 Scope (app / route / diff)
- [ ] 2 Profile candidates from code
- [ ] 3 Rank by user impact
- [ ] 4 Propose measurable improvements
- [ ] 5 Implement only if asked
```

### 1 Scope

- Whole app, a route (`Payment`, `Search`, …), or changed files
- Note device assumption (desktop portal) but still call out mobile-heavy screens if `useMobile` paths exist

### 2 Profile candidates from code

For each hotspot, record:

- File + symbol
- Why it’s costly (mechanism)
- When it runs (every render / mount / keystroke / pay click)

Use the codebase’s existing tools when helpful:

- `npm run analyze` / source-map explorer **if** present and dependencies allow
- Route-level `React.lazy` + `Lazy` already used in Home/Root — prefer extending that over new systems
- Tables: pagination / existing table patterns before inventing virtualization mid-refactor

### 3 Rank by user impact

| Priority | Prefer |
|----------|--------|
| **P0** | Blocks interaction, payment path jank, leak on always-mounted shell |
| **P1** | Common screens (Payables, Search, Dashboard) noticeable delay |
| **P2** | Admin-only / rare flows, micro-optimizations |

Avoid recommending `useMemo`/`useCallback` everywhere — only where props/selector churn is proven or clearly likely.

### 4 Measurable improvements

Every recommendation must include **how to measure** and a **target**:

| Improvement | Metric | Example target |
|-------------|--------|----------------|
| Cut re-renders | React Profiler commit count for action X | “≤2 commits on filter change” |
| Shrink main bundle | Bundle analyzer chunk size | “Move ApexCharts off main; −150KB+ gzip if imported at root” |
| Faster table | Time to interactive / rows painted | “Paginate or window; don’t mount 1k `TableRow`s” |
| Fewer API calls | Network panel count | “1 payables fetch per profile switch, not per child mount” |
| Fix leak | Heap / listener count after navigate away | “SignalR stop on unmount; 0 leftover hubs” |
| Lazy route | Initial JS for first paint | “Lazy-load Reports/Marketplace like other Home routes” |

If you cannot measure precisely without running the app, give **proxy metrics** (import weight, O(n) in render, effect firing on each keystroke) and label them as estimates.

### 5 Implement

Only when asked. Keep changes minimal and behavior-preserving. Pair with `webportal-refactor` rules on money paths.

## Output format

```markdown
## Scope
…

## Findings

### P0
- **[Category]** … — `path`
  - Mechanism: …
  - Measurable improvement: … (metric → target)

### P1
- …

### P2
- …

## Data-fetch / cache (Redux — not React Query)
- …

## Quick wins vs larger efforts
| Quick win | Larger effort |
|-----------|---------------|
| … | … |

## Suggested verification
1. …
```

## Project-specific guidance

**Do**

- Prefer lazy routes/dialogs consistent with existing `Lazy` / `React.lazy`
- Keep payables/search results in Redux; refetch intentionally after mutations
- Clean up SignalR / timeouts in payment & bank confirmation flows
- Debounce typeahead/search where handlers fire per keypress
- Colocate heavy libs (charts, PDF, uploader) with the screens that need them

**Don't**

- Add React Query “for performance”
- Memoize every component “just in case”
- Virtualize tables as a first step when pagination already exists and isn’t used
- Claim hydration wins on a client-only CRA app without evidence of SSR
- Optimize generated `apiService` by hand-editing it

## React Query section (explicit)

User checklists may say “React Query optimization.” In this repo:

> **Not applicable.** Translate to: reduce duplicate fetches, stabilize selectors, cache in Redux/feature state, batch with existing patterns, and avoid mount-time waterfalls.

## Related skills

- Memory leaks in debug depth: `webportal-senior-debugger`
- Safe structural cleanup: `webportal-refactor`
- PR pass after changes: `webportal-code-review`
