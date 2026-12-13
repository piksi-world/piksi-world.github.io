# [Turn a game event into a quest](/docs/integration/quests/)

Capture a bullseye, preview a Points quest in Studio and verify that a linked player earns 10 points exactly once.

The SDK reports what happened in your game. You define the reward rule in Studio. This walkthrough uses the [preview SDK setup](/docs/integration/) with a **Points** channel in **test**.

## Choose one gameplay action

Send `target.hit` once when the game resolves a hit and knows the zone. A tap can miss, and a collision can span several frames. Track from the callback that records the hit in the score.

Keep the name stable and put changing values in flat properties. Use the same keys and types across builds. For example, `zone` is a string such as `bullseye` or `outer`, and `hits` is the numeric hit count for the round. Other games might send `level.completed` with `levelId` and `stars`, or `match.finished` with a boolean `won`.

In the [Web callback](/docs/web/#track-real-hits-and-show-rewards), call `await sdk.track("target.hit", { zone, hits })`. In [Unity](/docs/unity/#send-gameplay-events-and-spend-points), call `PlayEarn.Track` with the same name and properties.

## Capture one bullseye

1. In **Events → Test capture**, select the Points channel and choose **Start capture**. Pair the build in capture mode with that channel's test publishable key and the one-use code. Wait for **Paired**.
2. Start a fresh round, hit the bullseye once and flush the SDK. Expand `target.hit`. Expect one **Accepted · Test** row with `{"zone":"bullseye","hits":1}`. If you see two rows, check for repeated callbacks before continuing.
3. Choose **Stop capture**. Keep the run for preview. **Pause stream** only pauses the display.

## Preview and publish in test

Open **Quests → New quest**. Enter the event name directly even if it has no catalog suggestion. Leave any Coin fields blank.

| Field | Value | Meaning |
| --- | --- | --- |
| Name | First bullseye | Identifies the quest in event results |
| Event | `target.hit` | Exact event name |
| Add condition | `zone` **equals** `bullseye` | Enter the value without quotes |
| Lowest trust level | **Game (publishable key)** | Accepts SDK events at level 1 |
| Points reward | `10` | Points per paid completion |
| Points budget | `100` | Total across players, enough for ten awards |
| Limit per player | `1` | One paid completion per player |

Every condition must match on the same event. A missing property fails even **is not**. Use **is present** to check for a key alone. **equals** and **is not** compare numerically when both values parse as numbers and otherwise compare their text. **greater than**, **at least**, **less than** and **at most** require numeric values. For example, adding `hits` **at least** `3` would exclude the first hit.

Below the form, choose the existing capture by channel and time. Select **Preview draft**. Expect **1 match · 1 simulated completion · 10 points**. Preview uses the configured budget and limit for that run. It spends nothing and credits nobody.

Select **Publish quest**. To recheck the published version, select the run and quest in **Events → Test capture** and choose **Preview quest**. To change a rule, use **Edit → Publish new version**. The version active when the server received an event governs that event. Prior spending and player credits still count toward the quest's limits.

## Verify a linked award

Start a fresh SDK instance in linked mode with the same test key. [Link a player](/docs/integration/player-link/) who has never earned this quest. For a clear balance check, use a game with no other rewards for these actions. Read the starting points with `sdk.player.rewards()` on Web or `PlayEarn.GetRewards()` in Unity.

Keep Studio in **test** and open **Events → Live**. The Live tab shows the selected environment. Perform each action in order and flush after each one. **accepted** means the server queued evaluation. Wait for **Checking...** to clear in **Quests**, then read the balance again.

| Action | Quest result | Change from starting balance |
| --- | --- | --- |
| Miss the bullseye but hit `outer` | conditions not met | 0 |
| Hit `bullseye` | credited 10 points | +10 |
| Hit `bullseye` again | player limit reached | +10 |

A new hit gets a new event ID, even with identical properties. Retrying the same ID in the same game and environment returns `duplicate` without another evaluation. Let the SDK retry delivery. Calling track again records another action.

## Before going live

Check the live key, channel, quests and budgets separately. **Live Coin rewards require trust level 2**, even when Studio is set to level 1. A linked client event can be accepted and still show **trust too low**. Have your game backend verify the action and send a [trusted server event](/docs/reference/http/#game-backend-only) for the linked player. Keep secret keys on the server. Only the publishable key belongs in the game build.
