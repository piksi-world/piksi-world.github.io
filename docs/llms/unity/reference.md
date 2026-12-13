# [Unity API reference](/docs/unity/reference/)

Initialization, asynchronous results, counters and errors in the Unity SDK.

Use `using PlayEarnSdk;` and the static `PlayEarn` class. Call it on the Unity main thread in Play Mode or a player. See the [Unity guide](/docs/unity/) for scripts you can add to a scene.

## Initialization

`PlayEarn.Init(string apiKey, PlayEarnOptions options)` returns void. Pass the channel's publishable key without spaces. A successful initialization creates a runner that persists across scenes. Subsequent calls are ignored while that client exists. Invalid input leaves the SDK uninitialized, so you can correct it and retry. Pairing or sign-in verifies the key with the service.

| PlayEarnOptions field | Default | Meaning |
| --- | --- | --- |
| `ApiUrl` | Required | Absolute HTTP or HTTPS API base URL. Use HTTPS for hosted builds. |
| `Mode` | `PlayEarnMode.Legacy` | Use `PlayEarnMode.Linked` to earn or `PlayEarnMode.Capture` for Studio test runs. Legacy is for local guest fixtures only. |
| `FlushAt` | 20 | Send threshold and maximum batch size, clamped to 1 through 50. |
| `FlushIntervalMs` | 5000 | Delay from the first queued event, minimum 0. |
| `RetryBaseMs` | 1000 | Base retry delay, minimum 1 millisecond. |
| `Debug` | false | Logs SDK diagnostics to the Unity console. |

Use `PlayEarn.SdkVersion` when reporting issues.

## Storage and recovery

- **Linked** keeps credentials in memory. On pause, focus loss or quit, the runner tries to save pending and waiting events to `PlayerPrefs` before flushing. After approval, `CompleteSignIn()` restores only events saved for the same publishable key and player ID.
- **Capture** keeps both the session and queue in memory. Restarting loses both.
- **Legacy** can restore both the session and queue from `PlayerPrefs` at startup.

Queue saves keep the newest events that fit in 262,144 UTF-16 code units of serialized data. A crash before the next save can lose events.

If a linked session refresh returns 401, the SDK tries to save unsent events before clearing the session and active queue. Offer sign-in again when `PlayEarn.PlayerId` becomes null. Calling `SignOut()` at this point removes the last verified player's saved queue.

## Sign-in and capture

Await each operation before starting another. The following calls use the `PlayEarn.` prefix. For `Task<string>` calls in this table, null means success and any string is an error code.

| Call | Return type | Behavior |
| --- | --- | --- |
| `BeginSignIn()` | `Task<PlayEarnSignIn>` | Check `Error` first. Show `Code` and `VerificationUrl`. Use `ExpiresAt` and `IntervalSeconds` to schedule polling. |
| `CompleteSignIn()` | `Task<string>` | Checks once. On success, read `PlayEarn.PlayerId`. |
| `SignOut()` | `Task<string>` | Cancels pending sign-in and clears the active and saved queues for the current or last verified player. Requests revocation when a session is available. |
| `StartTestCapture(string code)` | `Task<string>` | Pairs a capture build with a Studio run. Success returns null. |
| `StopTestCapture()` | `void` | Drops the local capture session and queue. Stop the run separately in Studio. |

Poll only until expiry. Wait at least the returned interval on `authorization_pending`. Increase the delay on `rate_limited`. Stop on decline or other errors. The SDK keeps the private polling credential. `PlayerId` is null before linking and during capture.

## Tracking and delivery

`PlayEarn.Track(string eventName, IDictionary<string, object> properties = null)` returns an event ID string when queued or null when skipped. Finish linking or pairing first. Use 1 to 100 ASCII letters, digits or `_ . : -`. Use strings, finite numbers, booleans or null for values. Keep properties within 8192 UTF-8 JSON bytes.

| Member | What to check |
| --- | --- |
| `PlayEarn.Queued` | Waiting events plus the pending batch. At 1000 waiting events, a new event displaces the oldest waiting event. |
| `PlayEarn.Flush()` | Returns `Task<string>`. Joins an existing flush. A null result can include rejected events. Check counters and Studio. |
| `PlayEarn.Stats` | Snapshot of cumulative `Accepted`, `Duplicate`, `Rejected` and `Retry` counts. Retry counts each request to resend an event. |
| `PlayEarn.SetEnabled(false)` | Clears queued work and suppresses sending. In-flight requests may finish. Pass true to resume new events. |

Event delivery allows eight attempts per batch per flush, with backoff for network errors, 408, 429 and 5xx. A request times out after 30 seconds. A retryable batch can remain pending for another flush. Avoid creating another event for the same action. Flush before quitting or signing out. Pause, focus loss and quit trigger best-effort sends.

## Player results

Use these calls after linking. Await the task and check the result's `Error` string for null before reading data.

| Call | Result |
| --- | --- |
| `PlayEarn.GetRewards()` | `PlayEarnRewards` with `Mode` and `IsGuest`. For `"points"`, use `Points`. For `"token"`, use `Earned`, `Pending`, `Claimable`, `Withdrawn`, `Decimals` and, when present, `NextPayoutAt` and `PortalUrl`. Amounts are base-unit strings. |
| `PlayEarn.GetPortalLink()` | `PlayEarnPortalLink` with `Url` and `ExpiresAt`. Linked players get the portal route and may need browser sign-in. |
| `PlayEarn.SpendPoints(string amount, string reason, string idempotencyKey)` | `PlayEarnSpend` with `Balance` and `Duplicate`. Use positive whole digits, a reason up to 100 characters or null, and a unique key of 1 to 100 characters per purchase. Retry with that same key. |

`PlayEarn.OpenPortal()` returns void and opens the URL after fetching it. For WebGL, fetch the link in advance and open it on a player click to avoid popup blocking.

## Error codes

| Code | Action |
| --- | --- |
| `not_started` | Check Play Mode, key and URL, then initialize. |
| `invalid_session_state`, `player_link_required` | Check the mode, pending operations, approval and player access. |
| `invalid_input` | Check the pairing code or spend arguments. |
| `disabled` | Check opt-out and earlier errors before enabling sending. |
| `network_error`, `retry` | Check connectivity and the queue before flushing again. |
| `insufficient_points` | Refresh the balance and leave the purchase unfulfilled. |
| `sdk_upgrade_required` | Update the SDK and restart the game. |
| `invalid_answer`, `invalid_session_answer`, `internal_error`, `http_<status>` | Record the SDK version, operation and error code for support. Exclude credentials and player data. |

Other service codes can pass through unchanged. See the [integration guide](/docs/integration/) and [shared reference](/docs/reference/).
