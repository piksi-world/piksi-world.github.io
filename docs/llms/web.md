# [Web SDK guide](/docs/web/)

Install the Web preview, send a target hit and add a player-controlled sign-in flow.

[Run the plain browser example](/docs/web/example/) to try linked sign-in and event tracking with one repeatable action.

## Install the preview

Use the unpublished `@playearn/web` 0.1.0 archive with linked and capture support. Save the supplied archive as `vendor/playearn-web.tgz` in your game project. From the directory containing your game's `package.json`, run

```bash
npm install ./vendor/playearn-web.tgz
```

Use an ES module bundler and a browser with `fetch`, `AbortController`, `TextEncoder` and `crypto.getRandomValues`. The examples use TypeScript with DOM types. Serve the game over HTTPS and confirm the API allows your game's origin. Use the supplied API base URL without a version path. The SDK default is a placeholder.

### Three.js projects

Use the same `@playearn/web` package in your Three.js game. Install the preview archive from the folder that holds your game's `package.json`, then import `PlayEarn` from the browser code that initializes your game. Run your usual development and build commands in Node.js. The bundled game runs the SDK in the player's browser.

To upgrade, install the new versioned preview archive and commit the updated `package.json` and lockfile. Rebuild your game and run [Test capture](#capture-your-first-event) before deploying it.

### Optional build from source

If you have a Play.Earn checkout with workspace dependencies installed, run these commands from its root.

```bash
mkdir -p .temp/scratch
mise exec -- bun run --cwd=packages/sdk-web build
(cd packages/sdk-web && mise exec -- bun pm pack --destination ../../.temp/scratch)
```

Copy `.temp/scratch/playearn-web-0.1.0.tgz` into your game's `vendor/` directory, rename it to `playearn-web.tgz` and run the install command above from your game project.

## Capture your first event

In Studio, select **Test**, copy the publishable key from **Keys**, then start a run under **Events → Test capture** for that channel. Put this function in a test module. Call it once from your pairing form with the key, API URL and code. Keep the code out of the build.

```ts
import { PlayEarn } from "@playearn/web"

export async function captureHit(publishableKey: string, apiBaseUrl: string, code: string) {
  const sdk = await PlayEarn.start({ publishableKey, apiBaseUrl, mode: "capture" })
  try {
    const runId = await sdk.startTestCapture(code)
    await sdk.track("target.hit", { zone: "bullseye", hits: 1 })
    const results = await sdk.flush()
    console.table(results)
    return runId
  } finally {
    await sdk.shutdown()
    sdk.stopTestCapture()
  }
}
```

Look for `accepted` and expand `target.hit` in the selected Studio run. Expect **Accepted · Test**, `zone` equal to `bullseye` and numeric `hits`. If another flush sent the event first, the array can be empty. Check Studio before repeating the action. Choose **Stop capture** there to close the run. This one-shot test discards anything still queued at teardown.

## Connect a player

Start a fresh client with `mode: "linked"`. Keep it for the game session. Call the following function from your sign-in button. Pass a visible text element and an anchor that opens in a separate tab so the game stays loaded. The player follows the link, enters the displayed code, checks the game and approves. Keep the button disabled while waiting.

```ts
import { PlayEarn, PlayEarnError } from "@playearn/web"

export async function connect(sdk: PlayEarn, label: HTMLElement, link: HTMLAnchorElement) {
  const request = await sdk.beginSignIn()
  label.textContent = request.code
  link.href = request.verificationUrl
  link.textContent = "Open Play.Earn"
  link.target = "_blank"
  link.rel = "noopener"
  const expires = Date.parse(request.expiresAt)
  let delay = request.intervalSeconds * 1000
  while (Date.now() + delay < expires) {
    await new Promise<void>((resolve) => setTimeout(resolve, delay))
    if (Date.now() >= expires) break
    try {
      return await sdk.completeSignIn()
    } catch (error) {
      if (!(error instanceof PlayEarnError)) throw error
      if (error.code === "rate_limited") delay *= 2
      else if (error.code !== "authorization_pending") throw error
    }
  }
  throw new Error("Sign-in expired")
}
```

On success, the function returns the player ID. Hide the code and link when the flow ends. Catch failures at the UI boundary and let the player choose whether to retry. Allow ordinary gameplay while disconnected. The SDK ignores events before linking.

## Track real hits and show rewards

Create your linked client once with `await PlayEarn.start({ publishableKey, apiBaseUrl, mode: "linked" })` inside your async startup function. Pass that same client to `connect` and to these handlers after approval.

```ts
import type { PlayEarn } from "@playearn/web"

export function onTargetHit(sdk: PlayEarn, zone: string, hits: number) {
  return sdk.track("target.hit", { zone, hits })
}

export async function finishRound(sdk: PlayEarn) {
  const results = await sdk.flush()
  const rewards = await sdk.player.rewards()
  return { results, amount: rewards.mode === "points" ? rewards.points : rewards.claimable }
}

export async function buySkin(sdk: PlayEarn, orderId: string) {
  return sdk.player.spendPoints("50", { reason: "shop.skin", idempotencyKey: orderId })
}
```

Check **Events → Live** for the hit and quest result. Rewards can lag behind ingestion. Refresh the balance when the player opens the shop. Offer `buySkin` only on points channels. Save one order ID per purchase, reuse it across retries and fulfill that order once even if the response says `duplicate`.

## End the session

Stop gameplay callbacks and await `sdk.flush()` while the page is active. Handle retries before discarding the client. For explicit logout, await `sdk.signOut()` after polling ends. Use `await sdk.shutdown()` in teardown to remove listeners and the timer.

A reload requires fresh approval and loses unsent events by default. To recover them after the same player signs in again, supply a persistent [storage adapter](/docs/web/reference/#storage-and-recovery). Explicit logout discards the saved queue.

See the [Web API](/docs/web/reference/), [shared integration guide](/docs/integration/) and [shared reference](/docs/reference/).
