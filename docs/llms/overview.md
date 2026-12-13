# [Play.Earn SDKs](/docs/)

Connect a web or Unity game, verify gameplay events in Studio and show players what they earned.

Connect an existing game action to a Play.Earn account and verify an award in Studio. The SDK provides event delivery and hosted account approval. Your game owns its gameplay, sign-in placement and reward display.

## Start with your task

| I want to | Start here |
| --- | --- |
| Install the SDK and send my first captured event | [Web and Three.js](/docs/web/) · [Unity](/docs/unity/#add-the-package) · [Godot](/docs/godot/#install-the-addon) · [Roblox Studio](/docs/roblox/#install-the-model) |
| Run an example before touching my game code | [Browser example](/docs/web/example/) or [Unity scene example](/docs/unity/example/) |
| Add a sign-in button and link a player | [Link a player](/docs/integration/player-link/) |
| Turn an event into a quest and verify a reward | [Quest walkthrough](/docs/integration/quests/) |
| Look up a method, HTTP result or error | [SDK reference](/docs/reference/) or [Troubleshooting](/docs/integration/troubleshooting/) |
| Check my build before release | [Release checklist](/docs/integration/release-checklist/) |

Working with a coding agent? [Start with a Web or Unity prompt](/docs/agents/) or [install the Play.Earn skill](/docs/agents/skill/) for repeat sessions.

## Choose your SDK

Unity, Godot and Roblox Studio packages are available on GitHub under MIT. Ask your Play.Earn contact for a Web preview archive and your assigned API base URL.

| SDK | Install | Supported gameplay integration |
| --- | --- | --- |
| Web and Three.js | [Partner npm archive](/docs/web/) | Browser JavaScript or TypeScript, Test Capture and linked players |
| Unity | [Tagged Git URL or package archive](/docs/unity/#add-the-package) | Unity 2021.3 or later, Test Capture and linked players |
| Godot | [GDScript addon ZIP](/docs/godot/#install-the-addon) | Godot 4.7, Test Capture and linked players |
| Roblox Studio | [Studio model](/docs/roblox/#install-the-model) | Server-side Test Capture in Studio playtests |

For a Unity WebGL build, use the Unity SDK inside the game. Test the actual player on each target. The Unity minimum version does not certify every platform or scripting backend.

## What you need from Play.Earn

Install the SDK for your game platform and get your assigned API base URL and the publishable key for a Studio **Test** channel. Use a Points channel for the first reward check. If your game is invite-only, have the owner add the test player's verified email under **Players**. [Set up a game and channel](/docs/integration/)

## Choose a mode explicitly

The environment comes from the key. The mode controls what the SDK does in that environment. **Capture** isolates test events. **Linked** requires player approval for earning. Both modes keep credentials in memory only. Capture also keeps queued events in memory only.

In linked mode, Web, Unity and Godot can save queued events and restore them for the same player. Web keeps the queue in memory unless you supply a custom store.

Web and Unity default to **Legacy**, a guest flow for specially configured local fixtures. Godot defaults to **Linked**. Roblox Studio supports **Capture**.

See the [integration guide](/docs/integration/) for the shared flow and the [shared reference](/docs/reference/) for details across SDKs.
