# [Godot quickstart](/docs/godot/)

Install the GDScript addon, capture a gameplay event and connect a player.

The Godot 4.7 SDK uses GDScript and Godot's built-in HTTP networking. Get your assigned API origin and a Studio **Test** publishable key from Play.Earn.

## Install the addon

[Download Godot SDK 0.1.0](https://github.com/piksi-world/playearn-godot-sdk/releases/download/v0.1.0/playearn-godot-0.1.0.zip) · [Release and checksum](https://github.com/piksi-world/playearn-godot-sdk/releases/tag/v0.1.0)

1. Extract the ZIP and copy `addons/playearn/` into your Godot project.
2. In **Project > Project Settings > Globals > Autoload**, add `res://addons/playearn/playearn.gd` with the name `PlayEarn`.

To update, replace `addons/playearn/` with the folder from the new release and test your game. [All Godot releases](https://github.com/piksi-world/playearn-godot-sdk/releases)

## Verify a gameplay event

Start a Test Capture in the Play.Earn dashboard for your key's channel. Pass its one-use pairing code to your game's development setup.

```gdscript
func pair_playearn(code: String) -> Dictionary:
	var started := await PlayEarn.start({
		"api_base_url": "https://api.example.com",
		"publishable_key": "pe_pk_test_REPLACE_ME",
		"mode": "capture",
	})
	if not started.ok:
		return started
	return await PlayEarn.start_test_capture(code)

func on_target_hit() -> void:
	PlayEarn.track("target.hit", {"zone": "bullseye"})
```

Play the action and call `await PlayEarn.flush()`. Check the capture in the dashboard for the event and its properties. Close the local pairing with `PlayEarn.stop_test_capture()`. Captured events cannot earn rewards.

## Turn on linked Points

Start a fresh client with `mode: "linked"` and a Points channel key. Call `await PlayEarn.begin_sign_in()` and show the returned `value.code` and `value.verificationUrl`. Once the prompt is visible, call `await PlayEarn.complete_sign_in()` to wait for approval. Call `PlayEarn.cancel_sign_in()` to close a pending attempt.

After the player approves, track the game action. Read rewards with `await PlayEarn.rewards()`. The Godot methods `spend_points(amount, idempotency_key, reason)`, `portal_link()` and `sign_out()` use the linked session. Test on the exported platform you intend to ship. Enable the `INTERNET` permission in Android exports.

See [the HTTP reference](/docs/reference/http/) for the event envelope, reward values and trusted Coin event requirements.
