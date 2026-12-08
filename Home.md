# harbor-sdk wiki

The Python client for Harbor Financial's partner API. Start with **Getting started**, then the pages your integration needs.

## Getting started

1. Ask your Harbor partner manager for an API key (one per environment: sandbox and production).
2. `pip install harbor-sdk` (Python 3.9 or later).
3. Create a client: `Client(api_key=...)`. Sandbox keys start with `hk_test_`, production keys with `hk_live_`.

## Retrying a payment safely

`payments.create` can time out after 10 seconds without telling you whether the payment was taken. **Never call it again with a new request.** From version 1.2 the SDK sends an idempotency key with every payment; until then, look the payment up with `loans.get` before you retry. Harbor drops a repeated idempotency key for 30 days (Harbor ADR 0002).

## Rate limits

600 requests a minute per partner. A 429 answer carries `Retry-After` in seconds; the SDK waits and retries once.

## Support

partners@harborfinancial.example, answered within one working day. Sev 1 issues (payments taken wrongly): call the partner line on your contract.