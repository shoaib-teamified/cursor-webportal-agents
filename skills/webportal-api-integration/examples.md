# Webportal API Integration Examples

Concrete patterns copied from this repo. Prefer matching the nearest existing call site in the same feature.

---

## Example A — Generated service in a dialog

Source shape: `AddPaymentMethodDialog` / payment How flows.

```tsx
import { BusinessService, ECardCreateRequest } from 'api/apiService'
import errorHandler, { APIError } from 'api/errorHandler'
import useSnack from 'hooks/useSnack'
import { useState } from 'react'
import { createUUID } from 'utils/uuid'

const { sendSnack } = useSnack()
const [loading, setLoading] = useState(false)

const createRequest: ECardCreateRequest = {
  requestKey: createUUID(),
  createOnBehalf: false,
  setAsDefault: true,
  setAsPaymentDefault: true,
  skipVerification: false,
  eCard: values
}

setLoading(true)
BusinessService.createECard({ bcProfileIdentifier, createRequest })
  .then((res) => {
    // success UX + reload
  })
  .catch((error) => {
    errorHandler(error as APIError).forEach((err) => {
      sendSnack({ text: err.i18n })
    })
  })
  .finally(() => setLoading(false))
```

---

## Example B — Custom hook with loading + handleErrors

Source shape: `hooks/useRequestToPay.ts`.

```tsx
import { RequestToPayService, RequestToPayResponse } from 'api/apiService'
import { APIError } from 'api/errorHandler'
import useSnack from 'hooks/useSnack'
import { useCallback, useState } from 'react'

export function useCreateSomething() {
  const { handleErrors, sendSnack } = useSnack()
  const [loading, setLoading] = useState(false)

  const createSomething = useCallback(async (): Promise<RequestToPayResponse> => {
    setLoading(true)
    try {
      const res = await RequestToPayService.create({ /* typed request */ })
      sendSnack({ text: 'Created successfully', variant: 'success' })
      return res
    } catch (err) {
      handleErrors(err as APIError)
      throw err
    } finally {
      setLoading(false)
    }
  }, [handleErrors, sendSnack])

  return { createSomething, loading }
}
```

---

## Example C — Handwritten wrapper (not in swagger yet)

Source shape: `src/api/eCard.ts`.

```ts
import Api from './index'

export interface ValidateIINRequest {
  iin: string
}

export interface ValidateIINResponse {
  iin: string
  type: 'debit' | 'credit' | 'prepaid' | 'charge' | 'unknown'
  scheme?: string
}

export async function validateIIN(iin: string): Promise<ValidateIINResponse> {
  const normalizedIin = iin.replace(/\D/g, '').slice(0, 8)
  if (normalizedIin.length !== 8) {
    throw new Error('IIN must be 8 digits')
  }

  const { data } = await Api.post<ValidateIINResponse>('/v1/eCard/validateIIN', {
    iin: normalizedIin
  } satisfies ValidateIINRequest)

  return data
}
```

Caller still owns loading/snacks:

```tsx
try {
  setLoading(true)
  const result = await validateIIN(iin)
  // use result
} catch (e) {
  handleErrors(e as APIError) // or local validation message if thrown before HTTP
} finally {
  setLoading(false)
}
```

---

## Example D — Form → DTO mapper + service

Source shape: `src/api/onboard.ts`.

```ts
import { OnboardService, OnboardRequestSingle, CustomerOnboardResponse } from 'api/apiService'

export function onboardWith(form: CustomerForm) {
  return function (_dispatch, getState): Promise<CustomerOnboardResponse> {
    const request: Partial<OnboardRequestSingle> = {
      // map form fields → Person / Business DTOs
      requestKey: createUUID()
    }

    return OnboardService.onboardCustomer({
      onboardingRequest: request as OnboardRequestSingle
    })
  }
}
```

---

## Example E — UI types derived from generated DTOs

Source shape: `src/api/types.ts`.

```ts
import { RequestToPayRequest, ActivitySummary } from './apiService'

type OptionalRTPFields = Pick<
  RequestToPayRequest,
  'completionURL' | 'invoiceLines' | 'payer' | 'seller'
>

export type RequestToPay = Pick<
  RequestToPayRequest,
  Exclude<keyof RequestToPayRequest, keyof OptionalRTPFields>
> &
  Partial<OptionalRTPFields>
```

Use when the UI needs optional fields that the generated contract marks required (or vice versa).

---

## Example F — Redux-held data + manual refresh (cache strategy)

There is no query cache. Pattern:

1. Fetch → dispatch into feature slice / local state
2. Mutate → on success call the same fetch again (or `fetchCurrentProfile`)
3. Show loading during both fetch and mutate

```tsx
const refresh = () => {
  setLoading(true)
  getPayables(selectedProfile)
    .catch((error) => errorHandler(error).forEach((err) => sendSnack({ text: err.i18n })))
    .finally(() => setLoading(false))
}

// after mutation:
.someMutate()
  .then(() => sendSnack({ text: 'Done', variant: 'success' }))
  .catch((e) => handleErrors(e))
  .finally(() => refresh())
```

---

## Example G — Regenerate after backend ships swagger

```bash
# remote swagger (dev)
npm run generate-api

# or after downloading swagger.json locally
npm run generate-api-local
```

Then:

1. Search for old method names that disappeared
2. Update thunks/hooks/components
3. Leave `src/api/eCard.ts`, `src/api/onboard.ts`, `src/api/errorHandler.ts` alone unless behavior must change
