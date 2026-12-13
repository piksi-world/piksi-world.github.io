# [HTTP API](/docs/reference/http/)

Request and response details for linked sessions, test capture, gameplay events, rewards and trusted game servers.

This protocol is used by the [Web preview](/docs/web/), [Unity SDK](/docs/unity/) and [Godot SDK](/docs/godot/). The [Roblox Studio SDK](/docs/roblox/) uses its Test Capture routes. Use the supplied HTTPS API origin plus each path below. Send JSON bodies with `Content-Type: application/json`. Times use RFC 3339.

## Authentication and transport

| Credential | Where to send it |
| --- | --- |
| Channel publishable key | `PlayEarn-Key` for sign-in and pairing |
| Poll token | `Authorization: Bearer <pollToken>` for one sign-in request's polls |
| Game access token | `Authorization: Bearer <accessToken>` for linked player calls |
| Refresh token | JSON body only for refresh and sign-out |
| Capture access token | Bearer only for capture events |
| Game server secret | Bearer only on the two game backend routes |

Keep all tokens private. The publishable key identifies a build's scope. The server takes the player identity from the approved session. A player ID alone cannot authenticate a game client.

SDK paths under `/v1/sdk/` allow cross-origin GET, POST and OPTIONS with wildcard origin. Send no cross-origin cookies. Preflight returns 204. The API allows the authentication and JSON headers above plus the following SDK headers, `tracestate` and `baggage`. Browsers can read `X-Trace-Id` and `Retry-After`.

| SDK header | Value |
| --- | --- |
| `PlayEarn-Client` | SDK, version and platform, for example `web/0.1.0; platform=web` |
| `PlayEarn-Request-Id` | Random ID, stable across retries of the same batch. Keep it within 64 characters for capture. |
| `PlayEarn-Attempt` | Start at 1 and increment on each attempt |
| `PlayEarn-Sent-At` | Device time of this attempt |
| `traceparent` | Fresh W3C trace context per request |

## Linked sign-in

Use the hosted approval flow for earning. Guest creation and guest email upgrades are legacy local fixtures. The game chooses where to offer sign-in.

| Method and path | Credential and request | Success |
| --- | --- | --- |
| `POST /v1/sdk/sign-in` | Publishable key, no body | 200 with `code`, `verificationUrl`, `pollToken`, `expiresAt`, `intervalSeconds` |
| `POST /v1/sdk/sign-in/poll` | Poll bearer, no body | 200 with `playerId`, `isGuest: false` and `tokens` |
| `POST /v1/sdk/sessions/refresh` | JSON object with `refreshToken` | 200 with `playerId` and replacement `tokens` |
| `POST /v1/sdk/sign-out` | JSON object with `refreshToken` | 204, no body |

Show the 10-character code and verification URL. The player enters the code on Play.Earn and confirms the game and account. The preview gives the player five minutes and specifies a three-second polling interval. Use the returned timing values. On 409 `authorization_pending`, wait and poll again. Stop on success, decline or expiry. Each approval issues one game session.

The `tokens` object contains `accessToken`, `accessExpiresAt`, `refreshToken` and `refreshExpiresAt`. Serialize refresh calls and replace the pair together. A used refresh token cannot be reused. On a game access 401, refresh once and retry with the new access token. On a refresh 401, discard the session and prompt for sign-in again.

## Test capture

| Method and path | Credential and request | Success |
| --- | --- | --- |
| `POST /v1/sdk/capture/pair` | Matching publishable key and JSON object with `code`, the 16-digit hexadecimal pairing code from Studio | 200 with `runId`, `accessToken` and `expiresAt` |
| `POST /v1/sdk/capture/events` | Capture bearer and event batch | 202 with `results` |

The code works once. A capture token cannot read rewards or spend points. The server isolates events by run and never submits them for earning. For run limits and preview steps, see [Set up your game](/docs/integration/).

## Gameplay events

`POST /v1/sdk/events` uses the game access bearer and records client events at trust level 1. Send 1 to 50 events per request. Capture uses the same body.

```json
{
  "events": [
    {
      "id": "0193b4f0-7c1a-7d2e-9f00-5a1b2c3d4e5f",
      "name": "target.hit",
      "schemaVersion": 1,
      "properties": { "zone": "bullseye", "hits": 1 }
    }
  ]
}
```

- Generate a fresh UUIDv7 `id` when the action occurs. Reuse it on retries. Normal delivery deduplicates by game, environment and event ID.
- Use 1 to 100 ASCII letters, digits, underscores, periods, colons or hyphens for `name`. Match the quest spelling and case exactly.
- Optional `properties` must be a JSON object up to 8,192 bytes when serialized. Keep property types consistent. Optional `schemaVersion` defaults to 1.
- Optional `timestamp` records device time. The server rejects times over 30 days old or more than 24 hours ahead. Reward timing uses server receipt time.

HTTP 202 returns one result per event in input order. An example response is

```json
{
  "results": [
    { "id": "0193b4f0-7c1a-7d2e-9f00-5a1b2c3d4e5f", "status": "accepted" }
  ]
}
```

| Status | Handling |
| --- | --- |
| `accepted` | Remove from the queue. Linked events await quest evaluation. |
| `duplicate` | Remove from the queue. The ID was already recorded. |
| `rejected` | Remove and inspect `reason`, such as `invalid_event_id`, `invalid_name`, `properties_too_large`, `timestamp_in_future`, `timestamp_too_old` or `capture_full`. |
| `retry` | Requeue only affected events with unchanged IDs. A temporary storage failure can return `server_busy`. |

## Rewards and points

All three calls use the game access bearer.

| Method and path | Request | Success |
| --- | --- | --- |
| `GET /v1/sdk/players/me/rewards` | No body | 200 with `mode`, `isGuest`, `decimals` and balance fields |
| `POST /v1/sdk/players/handoff` | No body | 200 with `url`. Linked players get the portal's `/play` page. |
| `POST /v1/sdk/points/spend` | Purchase object below | 200 with `balance`, `debitId` and `duplicate` |

The linked handoff is a regular browser destination. The portal may require sign-in. Ignore the placeholder `expiresAt` for this flow. Only offer links where the channel allows them.

For `mode: "points"`, use `points` directly as a whole-number string. The current API also returns `decimals` in this mode. Apply that scale only to token amounts. To spend four points, send

```json
{ "amount": "4", "reason": "shop.shield", "idempotencyKey": "order-81" }
```

For `POST /v1/sdk/points/spend`, send `amount` as a positive integer string. The required `idempotencyKey` must be 1 to 100 characters long. The optional `reason` can be up to 100 characters long.

On both spend routes, use a unique key for each purchase and reuse it when retrying after a timeout. Repeating a key for the same player, game and environment returns the existing debit ID, current balance and `duplicate: true`.

For `mode: "token"`, read `earned`, `pending`, `claimable` and `withdrawn` as base-unit strings. Optional `nextPayoutAt` is a schedule estimate. The preview omits `portalUrl` on the `ios` channel. See [Reward contracts](/docs/reference/contracts/) for the difference between the available balance and the cumulative claim.

## Game backend only

Use a game secret key (`pe_sk_test_` or `pe_sk_live_` prefix) as the bearer on your own server. The key selects game and environment. [Live Coin quests](/docs/integration/quests/) require server-confirmed events at trust level 2 or higher. Verify gameplay on your server before sending events to `POST /v1/server/events`. An accepted SDK event has trust level 1 and cannot earn live Coins.

[Hosted Play.Earn sign-in](/docs/integration/player-link/) authorizes the game's SDK session. It does not sign the player into your backend. For both routes, authenticate the player in your game and look up their linked Play.Earn UUID using a verified account mapping on your server. The SDK's `playerId` helps correlate records, but a UUID sent by the client cannot prove account ownership. If you lack a verified mapping, confirm the backend integration with your Play.Earn contact before using either route.

| Method and path | JSON body | Success |
| --- | --- | --- |
| `POST /v1/server/events` | `playerId`, channel name in `channel`, and `events` as above | 202 with the same ordered results, at trust level 2 |
| `POST /v1/server/points/spend` | `playerId` (UUID), `amount` (positive integer string), `idempotencyKey` (nonempty string) and optional `reason` (string) | 200 with `balance`, `debitId` and `duplicate` |

The backend spend schema sets no maximum length for `idempotencyKey` or `reason`. The 100-character limits apply only to the SDK route.

## Errors and retries

API errors include `status`, `code`, `message` and, when available, `traceId`. Keep one event request in flight. Use bounded exponential backoff with full jitter for network failures, 408, 429 and 5xx. Honor `Retry-After` in seconds. Avoid stacking HTTP library retries on SDK retries.

| HTTP | Examples | Action |
| --- | --- | --- |
| 400 or 422 | `invalid_request` | Correct headers, types and batch size. |
| 400 | `unknown_channel`, `invalid_amount` | Check the backend channel or positive spend amount. |
| 401 | `unauthorized` | Check the credential for this route. Refresh only a game session. |
| 403 | `forbidden`, `player_link_required` | Check approval, invitation and active player link. |
| 409 | `insufficient_points` | Read the balance before offering another purchase. |
| 426 | `sdk_upgrade_required` | Stop sending until the SDK is updated. |
| 429 | `rate_limited` | Wait at least the indicated delay and respect the poll interval. |
| 500 | `internal` | Back off and retain the trace ID if failures persist. |
