# [Troubleshooting](/docs/integration/troubleshooting/)

Find where an event stopped between the SDK, Studio, quest evaluation and withdrawal.

Use one known action and follow it from the device to Studio. Record the environment, channel, SDK version, UTC time, event ID and any `X-Trace-Id`. Omit keys, codes, authorization headers, tokens and personal data from support reports.

## No event leaves the game

- Set linked or capture mode explicitly. Wait for a player ID from the final sign-in poll or a successful capture pairing before tracking. Calls during a session change can be ignored.
- Check that tracking is enabled. Try `target.hit` with no properties, flush and inspect the result. Empty names, oversized payloads and values that cannot be serialized can be dropped locally.
- For browsers and Unity WebGL, inspect the `OPTIONS` request and the following SDK call. Check the HTTPS origin, certificate, path and your site's `connect-src` policy. Allow the [SDK headers](/docs/reference/http/) through your proxy. Use bearer authentication and omit cross-origin cookies.

## Pairing or sign-in fails

Follow [Link a player](/docs/integration/player-link/) to check the account, invitation policy and final poll. Keep ordinary gameplay available during recovery.

| Symptom | Next check |
| --- | --- |
| Capture returns 401 | Check the key, game, environment and channel. A pairing code works once. If used, stopped or expired, start a fresh run and pair with its new code. |
| Event rejected with `capture_full` | Stop the full capture in the SDK and Studio. Start a new run and pair again. Retrying the same run cannot add space. |
| `invalid_session_state` | Check the mode, wait for the current operation and call begin before polling. Use a fresh client to change modes. |
| `authorization_pending` | Keep the existing request. Wait at least `intervalSeconds` between checks. |
| `rate_limited` | Back off, honor `Retry-After` and keep only one polling loop. Stop at expiry. |
| Poll returns 401 | Stop using the expired or unavailable request. Offer a new code on demand. |
| Poll returns 403 | Stop polling. Respect a decline, check invitation eligibility or request fresh approval after a disconnect. |
| Game session refresh returns 401 | Offer [sign-in recovery](/docs/integration/player-link/#sign-out-disconnect-or-recover) for the same player and key. Explicit sign-out clears saved events. |
| `player_link_required` | Pause earning. Check for a disconnected link, a revoked key or a missing invitation under **Invite only**. Resolve access before retrying. Signing in again alone cannot restore a removed invitation. |
| `sdk_upgrade_required` | Stop sending and update to a supported SDK version. |

## Studio shows a different result

Check the selected environment and tab. A capture appears in **Test capture** only. Resume a paused stream and clear the name filter. For a linked session, inspect **Live** and each result in the batch. HTTP 202 can include rejections.

- If the event was **rejected**, check the exact [event constraints](/docs/reference/http/) and device clock. Correct the producer before repeating the gameplay action.
- For a **duplicate**, look up the original event. Keep its ID on retries and generate a new ID only for a new occurrence.
- If the event was **accepted with no credit**, allow time for evaluation. [Compare the event with the quest](/docs/integration/quests/), including the name, property types, threshold, minimum trust, caps and remaining budget. A server-only quest requires a trusted backend event.
- If a **spend timed out**, retry the same purchase with its original idempotency key. Use the debit ID to grant the item only once.

## Earned coins are missing from the wallet

Check the same account and environment in the portal. Pending coins may still need wallet linkage, a hold period or the next payout. Check the available amount, withdrawal minimum, any pause and existing withdrawal status. A submitted transaction can still be awaiting settlement. Read [how claims work](/docs/reference/contracts/) before comparing an SDK balance with a wallet balance.
