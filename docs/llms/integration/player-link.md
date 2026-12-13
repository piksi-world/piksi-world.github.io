# [Link a player](/docs/integration/player-link/)

Set access in Studio, let players approve their account, verify the first reward and recover a lost session.

Offer Play.Earn sign-in when a player wants to earn. Keep ordinary gameplay available while they decide, while the network is down and after they decline. The preview Web and Unity SDKs skip events before linking. Start tracking for rewards only when the SDK returns a player ID.

## Set access in Studio

The game's organization owner opens **Players** in Studio. **The access policy and invitation list apply to the whole game**, across channels and both **test** and **live**. Check the effect on existing players before changing either.

- **Any verified account** allows any player with a verified Play.Earn account to approve. To restrict access, choose **Require an invitation**.
- **Invite only** requires the verified account email to be on the list. Enter it in **Player email** and choose **Add invitation**. Look for **Invitation added.** Share the game instructions separately. Adding the address sends no email and creates no link.
- **Remove invitation** takes the address off the list. While **Invite only** is active, this blocks new approvals and protected calls such as sending events, even for a previously linked player. The connection remains on record. Choose **Allow any verified account** to reopen access for everyone.

## Add a sign-in button

Use the [channel's publishable key](/docs/integration/) for **test** and the matching HTTPS API origin. Start in linked mode. Keep test and live settings separate. Test capture uses its own pairing code and cannot link a player.

Follow the [Web example](/docs/web/#connect-a-player) or [Unity example](/docs/unity/#link-a-player). For a custom client, see [linked sign-in over HTTP](/docs/reference/http/#linked-sign-in).

1. On a player click, call `sdk.beginSignIn()` or `PlayEarn.BeginSignIn()`. Disable repeat clicks. Keep one request and one polling loop per client. Starting again can replace the credential for the first request.
2. Show the 10-character game code and a button for the returned verification URL. Keep the game running while the player visits the page in another tab or on another device. The SDK keeps `pollToken` private. A custom client sends it only as the bearer for polling. Never put it in a link or show it to the player.
3. Wait at least `intervalSeconds` before each `sdk.completeSignIn()` or `PlayEarn.CompleteSignIn()`. Await each call before scheduling another. Use `expiresAt` as the deadline, including after resuming the game. The preview currently allows five minutes and requests three seconds between checks.

Keep server secrets out of the build. Keep codes, tokens, authorization headers and account emails out of logs, analytics, support screenshots and gameplay events.

## What the player approves

1. Open the verification URL. If prompted, sign in to Play.Earn with the six-digit email code. Enter that code only on Play.Earn.
2. On **Connect a game**, check the email. Use **Switch account** if necessary. Enter the game's 10-character code in **Code shown in your game** and choose **Check code**.
3. Compare the game, channel, environment and code with the game you opened. Choose **Decline** if anything differs. Otherwise choose **Approve sign-in**. When you see **Approved. Return to your game.**, go back to the game.

## Finish or retry

Browser approval still needs a successful poll before the game has a session.

| Poll result | Game behavior |
| --- | --- |
| 409 `authorization_pending` | Keep the code visible and check the same request after the interval. |
| 429 `rate_limited` | Increase the delay. Respect both the interval and any `Retry-After` in seconds. Starting new requests is rate limited too. |
| Expiry or poll 401 | Stop polling, hide the code and offer a new attempt. An expired or consumed request cannot issue another session. |
| Poll 403 | Stop polling. Respect a decline. For an invitation error, check the account with the owner. After a disconnect, start fresh if the player wants to reconnect. |
| Success | Stop polling and hide the code. Web returns the player ID. Unity returns a null error and sets `PlayEarn.PlayerId`. Enable earning for that player. |

On cancellation or a network failure, let the player return to gameplay. End the loop and wait for any outstanding call to settle before offering another attempt. Clear stale codes and re-enable the button when there is no active session.

## Check the connection in Studio

Use a fresh test player and select the same game and **test** environment. Refresh **Players** after each step.

1. Check **Sign-in attempts in the last 30 days** and **Approved attempts in the last 30 days**. If approval appears without a link, check the final poll.
2. Find the SDK's **Player ID** and check **Linked**. The activity table shows the 100 most recent links. **Linked players** includes disconnected records, so check the row for **Disconnected**.
3. Perform a [qualifying quest action](/docs/integration/quests/) and flush. Check **Events → Live** for the channel, accepted event and quest result. **Live** shows traffic for the selected environment.
4. Return to **Players**. Check **First event** and, after evaluation credits the player, **First reward**. Compare the reward balance before and after. A first event with a **Pending** reward is a reason to inspect quest evaluation.

## Sign out, disconnect or recover

**Switching players in the game.** Stop tracking, finish polling, flush and resolve retries before calling `sdk.signOut()` or `PlayEarn.SignOut()`. This clears local state and the selected player's saved queue before requesting revocation of this game session. Check for errors before reporting successful revocation. Other sessions and the portal connection remain. Clear the old player's reward display before linking another account.

**Disconnecting in the player portal.** Under **Connected games**, choose **Disconnect** beside the game and environment. This revokes the account's link and all its game sessions there, across devices and channels. Other games and environments remain connected. To reconnect, start a new request and approve it again.

**Recovering a lost session.** On an access 401, let the SDK refresh. If refresh also returns 401, the SDK tries to save unsent events and clears the active session. When `sdk.playerId` is undefined or `PlayEarn.PlayerId` is null, pause earning and offer sign-in again. **Skip explicit sign-out during recovery** because it erases the saved queue.

Both SDKs keep linked credentials in memory. Only a successful sign-in with the same publishable key and player ID restores available saved events. Reuse the same Web client with its default memory store. [Web storage](/docs/web/reference/) can persist events across reloads, and [Unity storage](/docs/unity/reference/#storage-and-recovery) uses `PlayerPrefs`. Saves are best effort. Never replay one player's actions for another player or move events between environments.
