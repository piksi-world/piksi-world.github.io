# [Test your integration before release](/docs/integration/release-checklist/)

Verify sign-in, delivery and quest results in a Test build before switching to Live credentials.

Run these checks on every target you ship. Use a Test build with the same event callbacks as your release build. Keep Test and Live keys in separate build settings.

## Test one event and one reward

Use the [browser example](/docs/web/example/) or [Unity scene example](/docs/unity/example/) to check the SDK on its own. Then repeat the checks using a real action in your game.

| Check | What you should observe |
| --- | --- |
| Pair a capture, perform the action once and flush | One **Accepted · Test** row with the expected event name and property types. The capture leaves quest progress and balances unchanged. |
| Perform the action before linking | Local gameplay continues and the action earns nothing. After linking, perform it again to send a fresh event. |
| Approve from a Test account, then try a decline or let a code expire | Approval gives the game a verified player ID after polling. Decline and expiry leave earning unavailable and allow a fresh attempt. In invite-only mode, check an invited and an uninvited email. |
| Trigger the action with a linked player | Studio shows the event in **Events → Live** with **Test** selected. Inspect quest evaluation and refresh the player's balance after processing. |
| Repeat the action and reconnect after a brief network outage | A new action can be evaluated against the configured cap. Let the SDK retry an unsent batch with its original event IDs. Keep a record of the expected award and compare the balance. |
| Sign out and approve a different account | The next tracked action belongs to the newly verified player. Queued events from the earlier account cannot be delivered under the new one. |

If any result differs, follow [Troubleshooting](/docs/integration/troubleshooting/) before changing your build settings.

## Review the Live configuration

- Confirm the Live publishable key belongs to this game and channel. Use the assigned HTTPS API base URL. Check invitation settings under **Players**.
- Review each enabled quest's event name, property types, player limit, reward and total budget. Live Coin rewards require trusted events from your game backend. Keep the secret key on that backend. [Trusted event API](/docs/reference/http/#game-backend-only)
- Remove the test pairing UI and turn off payload logging. Keep the sign-in control wherever it fits your game. For hosted browser games and Unity WebGL, test from the actual game origin and check the browser's network and content security policy.
- Confirm that the UI distinguishes earned coins from claimable coins. If the game spends points, verify that a purchase retry uses the original idempotency key. [Reward and spending reference](/docs/reference/)
