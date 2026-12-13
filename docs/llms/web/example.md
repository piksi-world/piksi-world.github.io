# [Run a browser example](/docs/web/example/)

Connect a test player and send a level-completion event from a plain browser page.

Build a page that signs a player in, sends one event and reads their points balance. The page uses browser controls and TypeScript, so the handler also works in a three.js or other browser game.

## Before you run it

- [Install the Web preview](/docs/web/#install-the-preview) in a TypeScript project that bundles browser modules.
- In Studio, choose a **Points** channel in **Test**. Copy its publishable key and use the API base URL supplied by Play.Earn. If the game is invite-only, the owner adds your verified email under **Players**.
- For a reward check, create a Test quest for `level.completed`. Set `levelId` to equal `tutorial`, accept game events, award 10 points, and limit it to one award per player. Give the quest a budget of at least 10 points. Use a player who has yet to earn this quest. [Quest setup and verification](/docs/integration/quests/)

## Add the page

Replace both configuration placeholders in the TypeScript file before starting your development server.

`index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Play.Earn level example</title>
  </head>
  <body>
    <main>
      <h1>Level example</h1>
      <p id="status" role="status"></p>
      <p id="approval" hidden>
        Code <strong id="code"></strong>
        <a id="verify" target="_blank" rel="noopener">Approve in Play.Earn</a>
      </p>
      <button id="connect" disabled>Connect Play.Earn</button>
      <button id="finish" disabled>Complete the tutorial</button>
      <button id="balance" disabled>Refresh points</button>
      <button id="sign-out" disabled>Sign out</button>
    </main>
    <script type="module" src="/src/main.ts"></script>
  </body>
</html>
```

`src/main.ts`

```ts
import { PlayEarn, PlayEarnError } from "@playearn/web"

const status = document.querySelector<HTMLElement>("#status")!
const approval = document.querySelector<HTMLElement>("#approval")!
const code = document.querySelector<HTMLElement>("#code")!
const verify = document.querySelector<HTMLAnchorElement>("#verify")!
const connect = document.querySelector<HTMLButtonElement>("#connect")!
const finish = document.querySelector<HTMLButtonElement>("#finish")!
const balance = document.querySelector<HTMLButtonElement>("#balance")!
const signOut = document.querySelector<HTMLButtonElement>("#sign-out")!

async function main() {
  const sdk = await PlayEarn.start({
    publishableKey: "pe_pk_test_REPLACE_ME",
    apiBaseUrl: "https://api.example.com",
    mode: "linked",
  })

  function syncButtons() {
    const linked = Boolean(sdk.playerId)
    connect.disabled = linked
    finish.disabled = false
    balance.disabled = !linked
    signOut.disabled = !linked
  }

  async function perform(work: () => Promise<void>) {
    connect.disabled = finish.disabled = balance.disabled = signOut.disabled = true
    try {
      await work()
    } catch (error) {
      status.textContent = error instanceof PlayEarnError
        ? `Play.Earn: ${error.code}`
        : "Play.Earn is unavailable. Try again."
    } finally {
      syncButtons()
    }
  }

  connect.onclick = () => void perform(async () => {
    finish.disabled = false
    const request = await sdk.beginSignIn()
    code.textContent = request.code
    verify.href = request.verificationUrl
    approval.hidden = false
    status.textContent = "Approve this game in Play.Earn."
    let delay = request.intervalSeconds * 1000
    const deadline = Date.parse(request.expiresAt)

    try {
      while (Date.now() < deadline) {
        await new Promise<void>((resolve) => setTimeout(resolve, delay))
        if (Date.now() >= deadline) break
        try {
          await sdk.completeSignIn()
          status.textContent = "Play.Earn connected."
          return
        } catch (error) {
          if (!(error instanceof PlayEarnError)) throw error
          if (error.code === "rate_limited") delay *= 2
          else if (error.code !== "authorization_pending") throw error
        }
      }
      status.textContent = "The code expired. Connect again for a new code."
    } finally {
      approval.hidden = true
      code.textContent = ""
      verify.removeAttribute("href")
    }
  })

  finish.onclick = () => {
    if (!sdk.playerId) {
      status.textContent = "Tutorial completed without rewards."
      return
    }
    void perform(async () => {
      await sdk.track("level.completed", { levelId: "tutorial", stars: 3 })
      const results = await sdk.flush()
      status.textContent = results.length
        ? results.map(({ status, reason }) => reason ? status + " (" + reason + ")" : status).join(", ")
        : "Check the event in Studio."
    })
  }

  balance.onclick = () => void perform(async () => {
    const rewards = await sdk.player.rewards()
    status.textContent = rewards.mode === "points"
      ? `${rewards.points} points`
      : "Select a Points channel for this example."
  })

  signOut.onclick = () => void perform(async () => {
    await sdk.signOut()
    status.textContent = "Signed out of Play.Earn."
  })

  status.textContent = "Play locally or connect to earn."
  syncButtons()
}

void main().catch(() => {
  status.textContent = "Check the Play.Earn publishable key and API URL."
})
```

## Verify the result

1. Choose **Complete the tutorial** before signing in. The page reports a local completion. In Studio's **Test** environment, **Events → Live** receives no event from that click.
2. Choose **Connect Play.Earn**, follow the link and approve the displayed code with your test account. Wait for **Play.Earn connected**. Choose **Refresh points** to read your starting balance.
3. Complete the tutorial once. In **Events → Live**, find `level.completed` with `levelId: "tutorial"` and numeric `stars: 3`. Wait for the quest to credit 10 points, then refresh the balance. Complete the tutorial again. The event can be accepted again while the per-player quest limit keeps the balance at starting points plus 10.
4. Sign out and complete the tutorial again. The action still works in the page. A different account must complete its own approval to earn.

In your game, replace the tutorial button with the callback that records a completed level. Keep a single SDK client for the session. Stop callbacks and flush while the page is active before teardown. See [browser lifecycle and delivery](/docs/web/reference/#events-and-lifecycle) and [sign-in recovery](/docs/integration/player-link/#sign-out-disconnect-or-recover).
