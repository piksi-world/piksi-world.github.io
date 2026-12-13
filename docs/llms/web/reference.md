# [Web API reference](/docs/web/reference/)

Options, session methods, delivery results and player calls in the unpublished Web 0.1.0 development build.

Import `PlayEarn` and `PlayEarnError` from `@playearn/web`. The examples below use `sdk` for the instance returned by `await PlayEarn.start(options)`. See the [Web guide](/docs/web/) for complete handlers.

## PlayEarnOptions

| Option | Default | Meaning |
| --- | --- | --- |
| `publishableKey` | Required | Game, environment and channel key beginning with `pe_pk_`. |
| `apiBaseUrl` | `DEFAULT_API_BASE_URL` | Placeholder. Always supply the assigned API base URL. |
| `mode` | `"legacy"` | Choose `"linked"` for earning or `"capture"` for isolated test events. |
| `flushAt` | 20 | Send threshold and batch size, clamped to 1 through 50. |
| `flushIntervalMs` | 5000 | Periodic queue check in milliseconds. |
| `maxQueue` | 500 | Waiting event limit. Overflow drops the oldest. |
| `retryBaseMs`, `retryCapMs`, `maxAttempts` | 500, 30000, 8 | Exponential backoff with jitter, ceiling and attempt limit. A server retry hint can extend the wait. |
| `platform`, `clientVersion` | `"web"`, `SDK_VERSION` | Client metadata. Keep the package version for normal use. |
| `debug` | false | Console diagnostics including event data. Leave off in public builds. |
| `fetch` | Global Fetch | Optional Fetch implementation. |
| `storage` | Depends on mode | A `TokenStore` with synchronous `get`, `set` and `remove` methods. |

Starting a linked or capture client checks the key prefix locally. Pairing or sign-in checks the key with the service.

## Storage and recovery

- **Linked** keeps credentials in memory. The event queue defaults to a per-client `MemoryStore`. Pass a persistent `storage` adapter to retain unsent events across reloads. After approval, `completeSignIn()` restores only events saved for the same publishable key and player ID.
- **Capture** ignores `storage`. Reloading loses the capture session and queue.
- **Legacy** uses `storage` for both session and queue. It defaults to `localStorage` with a memory fallback.

The SDK schedules a save after tracking and saves before attempting to flush when the page hides. Saves are best effort and include any batch in flight. The SDK keeps the newest events that fit in 262,144 UTF-16 code units of serialized data.

If a linked session refresh returns 401, the SDK tries to save unsent events and clears the active session and queue. Offer sign-in again on the same client to recover events from the default memory store. Calling `signOut()` at this point removes that saved queue.

## Session methods

| Call | Result after awaiting |
| --- | --- |
| `sdk.beginSignIn()` | `SignInRequest` with `code`, `verificationUrl`, `expiresAt` and `intervalSeconds`. The SDK holds the private polling credential. |
| `sdk.completeSignIn()` | One poll. Returns the player ID string on approval. |
| `sdk.signOut()` | Cancels pending sign-in, clears local linked state and removes the current saved queue before requesting revocation of an existing session. |
| `sdk.startTestCapture(code)` | Pairs the capture client and returns a run ID string. |
| `sdk.stopTestCapture()` | Synchronous. Clears the local capture credential and queue. Close the run separately in Studio. |

Serialize session changes. Poll at the supplied interval until approval or expiry. Continue on `authorization_pending`, slow down on `rate_limited` and stop on other failures. A code expires after five minutes. Begin again only on player request.

## Events and lifecycle

- `sdk.track(name, properties?)` returns `Promise<void>`. Resolution alone gives no delivery information. A missing session, session change, disabled client or invalid payload can skip the event. Use a 1 to 100 character event name and a flat `EventProperties` object of strings, numbers, booleans or null within 8192 UTF-8 JSON bytes. Leave the object unchanged after tracking.
- `sdk.queued` counts waiting events, excluding a batch in flight. The SDK also attempts a flush when the page hides or connectivity returns.
- `await sdk.flush()` returns `EventResult[]` for that drain. Each has `id`, `status` and optional `reason`. `accepted` confirms ingestion, `duplicate` means already received, `rejected` is final and `retry` stays queued. Avoid tracking a second copy.
- `sdk.setEnabled(false)` drops the queue and suppresses tracking. A request in flight can finish. `sdk.setEnabled(true)` resumes new events. This switch does not sign out the player.
- `await sdk.shutdown()` removes listeners, stops the timer and tries a final flush. It swallows flush errors. Explicitly flush first when delivery matters.

## Player methods

Use `sdk.playerId` to check for a session. It returns `undefined` when signed out. Read `sdk.player.id` and `sdk.player.isGuest` only with a player session. Capture has no player. Keep session credentials out of logs and UI.

| Awaited call | Return value |
| --- | --- |
| `sdk.player.rewards()` | `Rewards` with `isGuest` and `mode`. For `"points"`, read `points`. For `"token"`, read `earned`, `pending`, `claimable`, `withdrawn`, `decimals` and optional `nextPayoutAt`, `portalUrl`. Amounts are base-unit strings. |
| `sdk.player.portalLink()` | `PortalLink` with `url` and `expiresAt`. Linked players get the portal route. The browser may ask for sign-in. |
| `sdk.player.spendPoints(amount, options)` | `SpendResult` with `balance`, `debitId` and `duplicate`. Pass a positive whole amount as a string, bigint or safe integer. Supply `idempotencyKey` (1 to 100 characters) and optional `reason` (up to 100). |

Only explicitly configured local guest fixtures use `sdk.player.startEmailUpgrade(email)` followed by `sdk.player.verifyEmailCode(code)`. Use hosted sign-in for partner builds.

## Errors

Catch `PlayEarnError` and inspect `code`, HTTP `status` and optional `traceId`. Status 0 covers local errors and network failures. Check the prefix for `invalid_key`, and mode and session timing for `invalid_session_state` or `no_session`.

Requests time out after 30 seconds per attempt. Network failures, 408, 429 and 5xx can retry. Authenticated calls try a session refresh on 401. If the linked session is lost, prompt for sign-in again. A capture batch returning 401 ends local capture. On `sdk_upgrade_required` (426), update the preview package before restarting. For `insufficient_points`, refresh the balance and leave the purchase unfulfilled.

See [integration](/docs/integration/) and the [shared reference](/docs/reference/).
