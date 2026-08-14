# Webportal API Reference Map

## Key files

| Path | Role |
|------|------|
| `src/api/index.ts` | Shared axios instance, Bearer interceptor, auto-logout timer, injects into `serviceOptions` |
| `src/api/apiService/index.ts` | **Generated** services + DTOs — do not edit |
| `src/api/errorHandler.ts` | Axios → `{ errorCode, i18n, errorMessage? }[]` |
| `src/api/types.ts` | UI-facing types derived from generated DTOs |
| `src/api/eCard.ts` | Handwritten endpoint wrapper example |
| `src/api/onboard.ts` | Form → DTO mapper + `OnboardService` call |
| `hooks/useSnack.tsx` | `sendSnack` + `handleErrors` (notistack + i18n) |
| `generateApi.js` | Swagger fetch + `swagger-axios-codegen` |
| `swagger.json` | Local swagger snapshot for `generate-api-local` |

## npm scripts

| Script | Behavior |
|--------|----------|
| `npm run generate-api` | Fetch `https://webapi.dev.bluechain.com/swagger/v1/swagger.json`, fix allOf, codegen, prettier |
| `npm run generate-api-local` | Codegen from `./swagger.json`, prettier |

## Generated services (common)

Import from `api/apiService`:

- `BlockedAccountService`
- `BusinessService`
- `CustomerAlertsService`
- `DisbursementService`
- `GlobalOperationsService`
- `HealthCheckService`
- `ImageService`
- `IntegrationService`
- `OAuth2Service`
- `OnboardService`
- `PersonService`
- `RequestToPayService`
- `SmsOnboardingService`
- `AuthSmsService`
- `ThreeDSecureService`
- `TransactionService`
- `BankTransactionService`

Generated methods use **static** calls and named params, e.g.:

```ts
BusinessService.get({ bcProfileIdentifier })
PersonService.getMe()
TransactionService.payables({ /* PayablesRequest */ })
```

Responses resolve to **response data** (interceptor/`axios()` helper already unwraps `.data`).

Handwritten `Api.post` returns the full axios response — use `const { data } = await Api.post<T>(...)`.

## Loading state locations

| Style | Where | When |
|-------|-------|------|
| Local `useState(false)` | Component / custom hook | Default for dialogs and feature hooks |
| Redux `setLoading` | `views/Root/store` | Shared root/signup-style flows |
| Feature flags in slice | Feature `store.ts` | When many screens share the same busy flag |

## Cache / freshness (what this app actually does)

- **Source of truth**: Redux slices + component state
- **After mutation**: explicit reload (`refresh`, `getPayables`, `fetchCurrentProfile`, `reload?.()`)
- **Async payment / 3DS**: SignalR hubs + dedicated hooks (`useThreeDSFlow`), not HTTP polling libraries
- **No** staleTime / query keys / automatic background refetch

## Retry (what this app actually does)

- No axios-retry / exponential backoff layer for general APIs
- User re-triggers action, or UI calls refresh after failure recovery
- Payment/3DS have their own multi-step recovery — do not genericize into a retry wrapper

## Auth edge cases

Pre-login SMS must not send Bearer (interceptor already excludes):

- `/v1/authentication/sms/*`
- `/v1/sendCode`
- `/v1/verifyCode`

## Error i18n convention

`errorHandler` produces `i18n: 'errors.api.<errorCode>'`.

Ensure keys exist under locale files (AU base, GB/GH overlays). `useSnack` translates via `t(text)` and strips a leftover `errors.api.` prefix for display.

## Where to put new code

| New artifact | Location |
|--------------|----------|
| Regenerated client | `src/api/apiService/index.ts` only via script |
| Handwritten HTTP wrapper | `src/api/<domain>.ts` |
| Shared UI DTO shaping | `src/api/types.ts` |
| Complex form → API mapping | `src/api/<domain>.ts` or domain-prefixed util under `views/Home/utils/` |
| Feature-only call + state | Feature `store.ts` or colocated hook under `src/hooks/` |
| One-off UI call | Component/dialog with `useSnack` + loading |

## Related everyday skills (future)

Pair this skill with (when created):

- Redux feature store skill — persist API results in slices
- Payment safety skill — Transaction / 3DS / SignalR flows
- Region i18n skill — error string coverage AU/GB/GH
