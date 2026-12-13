# [SDK reference](/docs/reference/)

Follow a gameplay action from a client or game server to a player balance and an optional coin withdrawal.

This reference describes the APIs used by the [Web preview](/docs/web/) and [Unity SDK](/docs/unity/). For a first integration, [set up a test channel](/docs/integration/).

| Question | Where to look |
| --- | --- |
| What methods, options and results does my SDK expose? | [Web API](/docs/web/reference/) · [Unity API](/docs/unity/reference/) |
| How does a custom client sign in, pair a capture or send a trusted event? | [HTTP API](/docs/reference/http/) |
| What does a wallet receive when a player withdraws? | [Reward contracts](/docs/reference/contracts/) |
| Why did a successful request leave the balance unchanged? | [Troubleshooting](/docs/integration/troubleshooting/) |

## Which value should the game show?

Read rewards for the linked player and branch on `mode`. Amounts travel as decimal strings. Keep integer precision when parsing or comparing them.

- In `points` mode, show `points` as a whole number. Spending 4 from 10 leaves 6. Points stay in the game ledger.
- In `token` mode, show `earned` for progress and `claimable` for the currently withdrawable amount. Use `decimals` for display. With 18 decimals, `"1500000000000000000"` represents 1.5 coins.

A quest can credit a player before a payout includes their wallet. The portal handles withdrawal. A game that only displays rewards needs no contract connection.
