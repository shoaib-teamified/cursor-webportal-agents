---
name: webportal-api-integration
description: >-
  Integrates Bluechain webportal API endpoints using the project's Swagger-generated
  axios client, handwritten wrappers, Redux thunks/custom hooks, errorHandler, and
  useSnack loading patterns. Use when adding or consuming an API endpoint, regenerating
  apiService, wiring Service calls, mapping DTOs, or handling API errors/loading —
  not React Query.
---

# Webportal API Integration

Integrate endpoints the way this repo already does: **generated `XxxService` + axios instance + `errorHandler` + `useSnack` + local/Redux loading**. Do **not** introduce React Query, SWR, RTK Query, or axios retry wrappers.

## Decision tree (pick one path)

```
Is the endpoint already in Swagger / apiService?
├─ YES → Path A: consume generated XxxService
└─ NO
   ├─ Can regenerate from swagger? → Path B: regenerate, then Path A
   └─ Not in swagger yet → Path C: handwritten wrapper in src/api/
```

## Path A — Consume generated service (default)

1. Find the method in `src/api/apiService/index.ts` (`BusinessService`, `PersonService`, `TransactionService`, etc.).
2. Import DTOs + service from `api/apiService`.
3. Call with the generated param object shape (named args, not raw URL).
4. Wire **loading**, **errors**, and **success** using project patterns below.
5. Prefer putting shared payload mapping in `src/api/*.ts` or feature utils — not inline in JSX when complex.

**Never hand-edit** `src/api/apiService/index.ts`.

## Path B — Regenerate client

```bash
npm run generate-api          # fetch swagger from dev + codegen + prettier
npm run generate-api-local    # use local ./swagger.json
```

After regen: diff `apiService`, update call sites for renamed/removed methods, keep handwritten wrappers untouched.

## Path C — Handwritten wrapper (endpoint not generated yet)

Create `src/api/<domain>.ts` using the shared axios instance:

- Import `Api` from `api` / `./index`
- Export request/response types
- Export async function that `Api.post` / `Api.get` with generics
- Normalize/validate inputs before the call
- Callers still use `errorHandler` + `useSnack` + loading

Canonical example: `src/api/eCard.ts` (`validateIIN`).

## What to generate (project equivalents)

| Concern | Do this | Do not |
|--------|---------|--------|
| Types | Generated DTOs; or `api/types.ts` Pick/Partial; or typed interfaces in handwritten wrapper | Duplicate DTOs that already exist in apiService |
| HTTP client | `XxxService.method({ ... })` or `Api.post` wrapper | New axios instances / fetch |
| Call site | Component `.then/.catch/.finally`, Redux thunk, or custom hook | React Query / useSWR |
| Errors | `errorHandler` → i18n key → snack | Raw `alert`, swallow errors |
| Loading | `useState(false)` or Redux `setLoading` | Global query cache flags |
| Retry | Manual user action / refetch after mutation | Automatic retry libraries |
| Cache | Redux feature state; refetch on success | Query-key caching |

## Wiring checklist

Copy and track:

```
API integration:
- [ ] Chose Path A / B / C
- [ ] Types from apiService or handwritten (no duplicates)
- [ ] Call uses shared Api / XxxService (Bearer via interceptor)
- [ ] Loading: true before call, false in finally
- [ ] Errors via errorHandler + useSnack (handleErrors or sendSnack + err.i18n)
- [ ] Success: update Redux / local state / reload; snack if user-facing
- [ ] i18n: add errors.api.<errorCode> if new backend codes
- [ ] Pre-login SMS paths stay token-free (already handled in api/index.ts)
```

## Call-site patterns

### 1. Component / dialog (most common)

```tsx
const { sendSnack, handleErrors } = useSnack()
const [loading, setLoading] = useState(false)

setLoading(true)
XxxService.someMethod({ ...params })
  .then((res) => {
    // dispatch / setState / reload
  })
  .catch((e) => {
    handleErrors(e) // or errorHandler(e).forEach(err => sendSnack({ text: err.i18n }))
  })
  .finally(() => setLoading(false))
```

### 2. Custom hook (domain workflows)

Follow `hooks/useRequestToPay.ts` / `hooks/usePaymentExecution.ts`:

- `useState` for `loading` (+ result ids if needed)
- `try/catch/finally` with `handleErrors`
- Return `{ actionFn, loading, ... }` — not a query object

### 3. Redux thunk / store helper

Follow feature `store.ts` or `src/api/onboard.ts`:

- Map UI/form → DTO
- Call `XxxService`
- Dispatch success actions; let UI catch failures

### 4. UI-shaped types

When generated DTOs are too strict/loose for the UI, extend in `src/api/types.ts` with `Pick` / `Partial` / unions (see `RequestToPay`, `ClientActivitySummary`). Do not fork types inside random view files when shared.

## Auth & axios facts

- Base URL: `REACT_APP_API_URL`
- Token: `setTokenForApiAccess` → request interceptor sets `Authorization: Bearer …`
- Pre-login SMS URLs skip Bearer (see `src/api/index.ts`)
- `serviceOptions.axios = Api` wires generated services
- Timeout 300000; session auto-logout timer refreshed on each request

## Error handling rules

Use `src/api/errorHandler.ts`:

- Maps Axios errors → `{ errorCode, errorMessage?, i18n }`
- 401 → `errors.api.tokenExpired`
- 403 → `errors.api.unauthorise`
- Array body → `errors.api.${errorCode}`
- Prefer `useSnack().handleErrors(e)` for standard UX
- Prefer `error.errorMessage || error.i18n` when backend sends a readable message
- Special-case known business codes (e.g. bank CreditSafe) in the caller when needed

Add matching keys under `src/i18n/locales/en-AU.json` (and GB/GH overrides if wording differs).

## Anti-patterns

- Editing generated `apiService/index.ts`
- Adding React Query / RTK Query / SWR for new endpoints
- Creating a second axios instance
- Calling APIs without loading + error snack for user-facing actions
- Hardcoding English error strings when an `errors.api.*` key should exist
- Putting large DTO assembly in JSX; use `api/` mapper or feature util

## More detail

- Templates and full examples: [examples.md](examples.md)
- File map and service list: [reference.md](reference.md)
