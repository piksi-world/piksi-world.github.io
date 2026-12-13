---
name: playearn-sdk
description: Integrate, review or troubleshoot the Play.Earn partner preview in browser games (@playearn/web) or Unity games (com.playearn.sdk, including WebGL). Use for Studio test capture, linked player sign-in, missing gameplay events and reward checks.
---

# Play.Earn SDK

For a new integration, get one real gameplay action into Studio Test capture. Add linked earning only when requested. For a repair, trace the existing action to the first failed step and keep working behavior intact.

## Find the right build

1. Read `/docs/llms.txt` first on the supplied public docs origin or the origin of the original `/docs/skills/playearn-sdk/SKILL.md` download. Follow the chosen platform's guide and API reference below, plus `/docs/integration/` and `/docs/integration/troubleshooting/`. Use `/docs/llms-full.txt` if individual pages are unavailable. Without an origin, check a local Play.Earn docs export or `apps/docs/content/docs/` for the corresponding pages. Otherwise ask for the public docs URL or text. Never infer the docs host from the API or game.
2. Read workspace instructions, manifests, lockfiles and existing startup, gameplay, UI and teardown code. Identify the actual game target, package manager, configuration pattern and build and test commands. Preserve unrelated edits. In a mixed workspace, instrument the action once in the runtime that owns it.
3. Inspect the installed package or supplied archive's manifest, version and public declarations or C# runtime. Confirm capture and sign-in methods exist. Preview builds can share a version and differ in API. Follow the installed signatures and flag mismatches. Ask the partner contact for a matching artifact if needed. Do not guess registry versions, repositories or endpoints.

| Game | Read | Install the SDK |
| --- | --- | --- |
| Browser JavaScript or TypeScript | `/docs/web/`, `/docs/web/reference/` | Add the supplied `@playearn/web` tarball to the game with its package manager. Import `PlayEarn` in browser code. |
| Unity C#, including Unity WebGL | `/docs/unity/`, `/docs/unity/reference/` | Use the tagged Git URL in the Unity guide or add the `com.playearn.sdk` release tarball through Unity Package Manager. Use `PlayEarnSdk` and reference `PlayEarn.Core` and `PlayEarn.Unity` from game assembly definitions. |

If building from an available Play.Earn checkout, follow the guide from its root. For Web run `mise exec -- bun run --cwd=packages/sdk-web build`, then `(cd packages/sdk-web && mise exec -- bun pm pack --destination ../../.temp/scratch)` after creating that directory. For Unity run `mise run pack:unity` and use `packages/sdk-unity/dist~/com.playearn.sdk.tgz`. Keep these steps out of unrelated game workspaces.

## Capture one event

1. Have the creator select the game and **Test** in Studio. Confirm the channel, its **Keys** publishable key (`pe_pk_test_...`) and assigned public API base URL without a version suffix. Use HTTPS for hosted builds. Only these public settings belong in client configuration. Keep secret keys on the server. Never embed pairing codes or log credentials. If missing, leave configuration unset and gameplay functional. Never fall back to Legacy, a guessed URL or a live key.
2. Pick one existing callback such as a confirmed target hit. Agree on a stable event name and flat properties, for example `target.hit` with `{"zone":"bullseye","hits":1}`. Use 1 to 100 ASCII letters, digits or `_.:-` for the name and at most 8192 UTF-8 JSON bytes of strings, finite numbers, booleans or null for properties. Exclude personal data. Avoid frame loops and duplicate listeners. Keep gameplay independent of pairing, network delays and SDK failures.
3. Have the creator choose **Events → Test capture → Start capture** on that channel and enter the one-use code directly into a test-only runtime control. Clear the input after use. Serialize session changes and wait for pairing before tracking. Use one client for the run.

| Step | Web | Unity on the main thread |
| --- | --- | --- |
| Start | `const sdk = await PlayEarn.start({ publishableKey, apiBaseUrl, mode: "capture" })` | `PlayEarn.Init(publishableKey, new PlayEarnOptions { ApiUrl = apiBaseUrl, Mode = PlayEarnMode.Capture })` once in Play Mode or a player |
| Pair | `await sdk.startTestCapture(code)` returns a run ID. Catch `PlayEarnError` and inspect `code`. | `await PlayEarn.StartTestCapture(code)` returns null on success or an error string. |
| Trigger once | `await sdk.track(name, properties)` resolves without a receipt. | `PlayEarn.Track(name, properties)` takes a dictionary and returns a queued ID or null if skipped. |
| Check delivery | Inspect each result of `await sdk.flush()`. An earlier automatic flush can leave an empty array. | Compare `PlayEarn.Stats` before the action and after `await PlayEarn.Flush()`. A null flush error can still include rejections. Check changes in `Accepted`, `Duplicate`, `Rejected` and `Retry`. |

Expand the event in the selected Studio run. Check for exactly one accepted test event with the expected name, values and types. HTTP 202 alone is inconclusive. Look up duplicates, fix rejected payloads and let the SDK retry queued events without tracking them again. For browsers and WebGL, check HTTPS, origin permissions and the actual browser request. For expired or full captures, use a fresh run and code.

Capture and **Preview quest** award nothing. Stop callbacks, flush while active and resolve outstanding retries before `sdk.stopTestCapture()` or `PlayEarn.StopTestCapture()`. Both discard local capture credentials and queued work. Close the run separately with **Stop capture** in Studio.

## Link a player when requested

Use the assigned Test key and API base URL for the game's channel. The game owner decides where **Connect Play.Earn** appears, such as Settings, a login screen, or the first earning action. Keep existing game login and local saves independent. The publishable key identifies the Play.Earn game and channel. Account approval runs on Play.Earn and requires no host callback or redirect registration.

| Step | Web | Unity on the main thread |
| --- | --- | --- |
| Initialize once | `const sdk = await PlayEarn.start({ publishableKey, apiBaseUrl, mode: "linked" })` | `PlayEarn.Init(publishableKey, new PlayEarnOptions { ApiUrl = apiBaseUrl, Mode = PlayEarnMode.Linked })` |
| Start from the game's button | `await sdk.beginSignIn()` returns `code`, `verificationUrl`, `intervalSeconds` and `expiresAt`. | `await PlayEarn.BeginSignIn()` returns `Code`, `VerificationUrl`, `IntervalSeconds` and `ExpiresAt`. Check `Error` first. |
| Poll once | `await sdk.completeSignIn()` returns the verified player ID on success and throws `PlayEarnError` on failure. Read the active ID with `sdk.playerId`. | `await PlayEarn.CompleteSignIn()` returns a null error on success. Read the active ID with `PlayEarn.PlayerId`. |
| Sign out or switch accounts | `await sdk.signOut()`, then offer Connect again. | `await PlayEarn.SignOut()`, check the returned error, then offer Connect again. |

1. Show the short code in the game and link to the returned verification URL. Open it in a separate browser tab, system browser, or let the player visit it on another device. The player enters the code, checks the game and selected account, and approves on Play.Earn. They can switch accounts there before approving. Keep account credentials on the hosted page.
2. Run only one approval attempt at a time. Wait at least the returned interval before each poll. Continue on `authorization_pending`, increase the delay on `rate_limited`, and stop on expiry, decline, cancellation, teardown, or other errors. Hide the code when the attempt ends. Offer a fresh attempt from the game's UI. Before changing modes, create a fresh Web client or restart Unity Play Mode or the player.
3. Gate Play.Earn progress and rewards on a verified player ID. Ordinary gameplay can continue while disconnected. The SDK skips pre-approval events, so trigger a fresh action after approval. Read a baseline reward, trigger one existing gameplay callback, flush, then check **Events → Live** in Studio's **Test** environment. Use **Players** to confirm the linked player and their first event and reward. For an invite-only game, the creator adds the player's verified email in **Players**. A player can revoke a connection under **Connected games** in their portal.
4. Acceptance proves ingestion only. Check asynchronous quest evaluation, property types, minimum trust, caps and budget before refreshing rewards. For `points`, compare `points` / `Points`. For Coin (`token`), compare `earned` / `Earned` separately from `claimable` / `Claimable`. Preserve base-unit strings and use the returned decimals for display. Live Coin quests require server-confirmed events. For points purchases, persist one idempotency key per order, reuse it on retries and fulfill once.

## Protect the session

Leave polling, capture and session credentials inside the SDK. They stay in memory. Capture queues are transient. Linked queues can restore after the same player approves again. Web uses memory by default and can use supplied queue storage. Unity can save linked events in PlayerPrefs. Check the actual build before promising recovery.

Stop polling and flush before explicit logout or account changes. Await `sdk.signOut()` or `PlayEarn.SignOut()` and handle errors. Local state and queued events clear before remote revocation completes. On Web, await `sdk.shutdown()` at teardown to remove timers and listeners. Unity has no public shutdown method. Page close, focus loss, pause and quit offer no delivery guarantee.

## Verify and report

Run the game's existing build and test entry points. Exercise the target browser or Unity player, including disconnected play. When testing SDK source in a configured local checkout, use `mise run test:sdk-web` or `mise run test:sdk-unity` against the local stack as applicable. Keep external tests within authorized Test access.

Return the changed files, package source and version, configuration locations, event schema and trigger, commands and results. Separate local checks, Studio receipt and reward evidence. Mark anything unobserved as unverified and give the creator the exact remaining check.

For support, provide a sanitized reproduction with platform, build, Test channel, UTC time, operation, error code and available event or trace IDs. Omit keys, codes, headers, tokens and player data. Never request account credentials or wallet keys. Leave account approval, access changes, quest budgets and payouts to their owners. Do not publish, deploy, perform live operations or send a support request.
