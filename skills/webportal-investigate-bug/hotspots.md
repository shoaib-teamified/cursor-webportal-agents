# Webportal bug hotspots

Use these entry points when the symptom points at a domain. Still follow the 8-step process; this only speeds step 1.

## Payments & payables

| Area | Start here |
|------|------------|
| Payables state / stepper | `src/views/Home/views/Payment/store.ts` |
| Execute pay | `src/hooks/usePaymentExecution.ts` |
| 3DS | `src/hooks/useThreeDSFlow.ts`, `Payment/Confirmation/ThreeDSiFrame.tsx` |
| Add card / bank | `Payment/How/AddPaymentMethodDialog.tsx`, `AddPaymentMethodForm.tsx` |
| Card brand / IIN | `Payment/How/cardBrandDetect.ts`, `src/api/eCard.ts` |
| Confirmation / bank async | `Payment/Confirmation/`, SignalR usage in payment store |

Failure modes: wrong `EnumPaymentDateType` / part-pay mapping, missing `transactionId`, 3DS loading never cleared, snack hides real `errorCode`.

## Request-to-pay / Pay flows

| Area | Start here |
|------|------------|
| Pay store | `src/views/Home/views/Pay/store.ts` |
| RTP hook | `src/hooks/useRequestToPay.ts` |
| ABA / CSV import | `Pay/Payroll/`, `Pay/Multiple/`, `views/Home/utils/payAbaHelpers.ts`, `addCsvValidations.ts` |

## Auth / session / API

| Area | Start here |
|------|------------|
| Axios + Bearer | `src/api/index.ts` |
| Errors → snack | `src/api/errorHandler.ts`, `src/hooks/useSnack.tsx` |
| Login / token | `src/utils/login.ts`, `views/Root/Login/`, `views/Root/store.ts` |
| Roles / gates | `src/utils/roles.ts`, `components/AuthRoute/` |

Failure modes: pre-login SMS still sending token, 401 mapped only to snack (not logout), permission vs sidebar mismatch.

## Forms / validation

| Area | Start here |
|------|------------|
| Metadata form engine | `src/components/BaseForm/` |
| Typical trio | `*Form.tsx` + `FormData.tsx` / `*FormData.tsx` + `schema.ts` |

Failure modes: field `name` mismatch, conditional `show` vs Yup `required`, region-specific fields still validated when hidden.

## Profile / search / admin

| Area | Start here |
|------|------------|
| Global profile actions | `src/store/actions.ts` |
| Search feature | `src/views/Home/views/Search/store.ts` |
| Transaction detail ops | `src/views/Home/components/TransactionDetailsPage/` |

## Region / i18n

| Area | Start here |
|------|------------|
| Region helpers | `src/utils/regions.ts` |
| Locales | `src/i18n/locales/en-AU.json` (+ GB/GH overlays) |

Failure modes: hardcoded `AU` checks, missing overlay key falling back oddly, currency/phone formatting from wrong global slice.

## Layout / conventions (misplaced “bugs”)

If the issue is “file in wrong place” or import confusion, check `docs/phase-2/TARGET-LAYOUT.md` before treating it as a runtime defect.

## Suggested verification matrix (step 8)

For payment-related fixes, at least consider:

- Single invoice pay-now
- Part pay
- Scheduled / pay later
- Bulk selection (if touched)
- Card vs bank method (if How/ touched)
- One non-AU region if region utils touched
- Support/admin vs customer role if permissions touched
