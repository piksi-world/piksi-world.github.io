# [Roblox Studio quickstart](/docs/roblox/)

Capture verified server gameplay from a Roblox Studio playtest.

The Roblox SDK supports **Test Capture** during Studio playtests. Use it to inspect server gameplay events and preview quests in the Play.Earn dashboard.

## Install the model

[Download Roblox SDK 0.1.0](https://github.com/piksi-world/playearn-roblox-sdk/releases/download/v0.1.0/PlayEarn-0.1.0.rbxmx) · [Release and checksum](https://github.com/piksi-world/playearn-roblox-sdk/releases/tag/v0.1.0)

1. In Explorer, right-click **ServerScriptService**, choose **Insert from File**, and select the model.
2. Check that the `PlayEarn` ModuleScript is under `ServerScriptService`. Enable **Allow HTTP Requests** under **File > Experience Settings > Security**.
3. Get your assigned API origin and a Studio **Test** publishable key from Play.Earn.

To update, replace the installed `PlayEarn` ModuleScript and its children with the new model, then run a Studio playtest. [All Roblox releases](https://github.com/piksi-world/playearn-roblox-sdk/releases)

## Verify a gameplay event

Start a Test Capture in the dashboard for the same channel as your publishable key. In a server Script, pair with its one-use code.

```luau
local PlayEarn = require(game:GetService("ServerScriptService").PlayEarn)
local capture, err = PlayEarn.new({
	apiBaseUrl = "https://api.example.com",
	publishableKey = "pe_pk_test_REPLACE_ME",
})
if not capture then
	warn(err)
	return
end

local paired = capture:startTestCapture("REPLACE_WITH_PAIRING_CODE")
if not paired.ok then
	warn(paired.code)
	return
end

capture:track("target.hit", { zone = "bullseye" })
local sent = capture:flush()
if not sent.ok then
	warn(sent.code)
end
```

Verify the event and its properties under Test Capture. Then move `track` into the server gameplay callback that confirms the action. `stopTestCapture()` clears the local pairing and queue.

The Studio preview stops at capture and quest inspection. Player-facing approval and rewards are unavailable in Roblox.
