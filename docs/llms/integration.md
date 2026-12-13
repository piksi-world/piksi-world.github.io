# [Set up your game](/docs/integration/)

Verify one gameplay event in Studio, then check that a linked player earns the expected reward.

Start with one action you can repeat on demand, such as hitting a target. First inspect the event in **Test capture**. Then run the same action with a linked player in **test** and check the balance.

These instructions cover the Web preview and the Unity SDK. Confirm that your Studio and API support sign-in and capture before integrating.

## Choose a channel in Studio

1. Create or select your game in Studio and select **test**.
2. Open **Keys**. Choose a channel for this build or use **Add channel**. Select **Points** for an in-game balance or **Coin** for token rewards.
3. Copy the publishable key from that channel's row. Configure the SDK with the key and the HTTPS API origin supplied for your environment. Follow the [Web guide](/docs/web/) or [Unity guide](/docs/unity/).
4. In **Players**, check whether the game requires an invitation. Invite the email address you will use for the linked test if needed.

The publishable key selects the game, environment and channel. The SDK mode selects how the build sends events. Set it explicitly. Both SDKs default to a legacy guest mode reserved for local fixtures.

| Run | Web mode | Unity mode | Effect |
| --- | --- | --- | --- |
| Inspect events | `"capture"` | `PlayEarnMode.Capture` | Separate test stream, no credits |
| Verify earning | `"linked"` | `PlayEarnMode.Linked` | Test key, test balances and quest budgets |
| Release where enabled | `"linked"` | `PlayEarnMode.Linked` | Live key, live balances and quest budgets |

Keep the test and live build settings separate. Only the publishable key (`pe_pk_test_` or `pe_pk_live_` prefix) belongs in client configuration. If you need trusted events, create a secret key in **Keys** and store it on your game server. Studio shows it once. Never bundle a secret key, session credential or pairing code.

## Inspect one event

1. Open **Events → Test capture**, choose the same channel and select **Start capture**.
2. Start the SDK in capture mode. Pass the one-use pairing code to `startTestCapture` on Web or `StartTestCapture` on Unity. Wait for pairing to succeed.
3. Fire `target.hit` once from the gameplay callback with properties like `{"zone":"bullseye","hits":1}`. Flush the SDK. Check that Studio shows one event with the expected name, values and types.
4. If you have a matching quest, select it and choose **Preview quest**. This estimates matches and payouts from the capture without crediting players or consuming a budget.
5. Flush before stopping the SDK capture. Select **Stop capture** in Studio to end the run. **Pause stream** only pauses the view.

Each run lasts up to 30 minutes and stores up to 1,000 events. Studio can inspect it for seven days after expiry. Keep names stable and put changing values in properties. Leave email addresses, credentials and other personal data out of events.

## Verify the reward

On a Points channel, [preview and publish a bullseye quest](/docs/integration/quests/) using the capture above. It awards 10 points once per player for `target.hit` with `zone` equal to `bullseye`. Follow [player linking](/docs/integration/player-link/) to connect your test account.

1. Start a fresh linked SDK instance. Put the sign-in control where it fits your game. Show the returned code and let the player open the verification URL, confirm the game and approve with the intended Play.Earn account.
2. Call the completion method at the returned interval until approved or expired. Wait for a player ID before tracking. The SDK keeps the poll credential private. Signing in to your game alone does not link a Play.Earn account.
3. Read the starting balance. Hit the bullseye once, flush and check **Events → Live** in the selected **test** environment. The Live tab shows incoming events for the selected environment. **Catalog** shows the names and property types Studio has seen.
4. Check the quest evaluation, then read rewards again. With one qualifying completion, the balance should increase by 10. Evaluation runs asynchronously after acceptance.
5. Sign out before switching accounts. Start a new sign-in if the session can no longer refresh. Keep queued actions with their original player.

For a Coin channel, check **Coin** and the quest's coin budget first. Verify `earned` before testing withdrawal. The player needs a linked wallet and an eligible payout in the portal. The SDK never needs a wallet key.

Before using live settings, confirm the live channel, access policy, quests and budgets separately. Remove capture controls from release builds. See [Troubleshooting](/docs/integration/troubleshooting/) or the [SDK reference](/docs/reference/) for delivery and accounting details.
