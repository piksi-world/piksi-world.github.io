# [Build with an agent](/docs/agents/)

Give your agent one gameplay action to instrument, then verify one event together in Studio.

Start in **Test capture**. Your agent connects the SDK to an existing gameplay callback. You pair the game and check what reached Studio. Capture never credits a player.

## Prepare the game

1. **Get the SDK.** Follow the install steps in the [Web guide](/docs/web/) or [Unity guide](/docs/unity/). Ask your Play.Earn contact for your assigned HTTPS API base URL and the Web preview archive if applicable.
2. **Choose the channel.** In Studio, open your game, select **Test**, then open **Keys**. Put the channel's publishable key (`pe_pk_test_...`) and assigned URL in local client settings. Tell the agent where to read those two settings. Keep passwords, secret keys, session tokens and whole environment files out of chat.
3. **Pick one action.** Choose something you can trigger once, such as a bullseye. Agree on the event name and property types. For example, `target.hit` carries `zone` as text and `hits` as a number.

Before adapting the examples to a real callback, your agent can run the [browser example](/docs/web/example/) or [Unity scene example](/docs/unity/example/) against the Test channel.

## Give the agent a task

Open the game project in your coding agent. [Install the skill](/docs/agents/skill/) or attach [SKILL.md](/docs/skills/playearn-sdk/SKILL.md) and the [full Markdown context](/docs/llms-full.txt). For a smaller context, use the [page index](/docs/llms.txt) to select the relevant guide and API reference. Copy one prompt and adapt the example action to your game.

### Web prompt

```text
Connect one real gameplay action to Play.Earn Test capture in this Web game.
Read /docs/skills/playearn-sdk/SKILL.md and the Web Markdown in /docs/llms-full.txt
from the supplied docs or attachments. Follow project instructions.
Check git status and the current diff. Preserve unrelated work.
Find the package manager, startup code and actual hit callback.
Use the supplied @playearn/web archive or build it from the provided
checkout. Check for capture support. Use only the assigned apiBaseUrl
and Test publishableKey from local settings.

Start one PlayEarn client with mode "capture". Add a test-only field
where I can enter the one-use code. Clear the field after use. Await sdk.startTestCapture(code).
On one real hit, await sdk.track("target.hit", { zone, hits: 1 })
with the actual zone string. Await sdk.flush() and show the result.
Keep gameplay working if pairing fails. Check Studio before any retry.

Run the project checks and exercise the game in a browser if available.
Tell me when to pair locally and how to trigger one hit. Report changed
files, checks, observed results and any pending Studio verification.
Ask only for real blockers. Never request or paste secrets, log codes,
use Live settings, commit, publish or deploy.
```

### Unity prompt

```text
Connect one gameplay action to Play.Earn Test capture in this Unity game.
Read /docs/skills/playearn-sdk/SKILL.md and the Unity Markdown in /docs/llms-full.txt
from the supplied docs or attachments. Follow project instructions.
Check git status and the diff. Preserve unrelated scripts and scene edits.
Find the startup scene, assembly references and actual hit callback.
Install com.playearn.sdk from the tagged Git URL in the Unity guide or
use its release archive. Check for capture support. Edit only outside Play Mode.

Call PlayEarn.Init once with the Test publishable key, assigned ApiUrl
and Mode = PlayEarnMode.Capture. Give me a test-only runtime code field.
Await PlayEarn.StartTestCapture(code), clear the field and proceed
only on null.
On one real hit call PlayEarn.Track("target.hit", properties) with the
actual zone string and numeric hits of 1. Check for a non-null event ID.
Await PlayEarn.Flush(), check its error and compare PlayEarn.Stats.Accepted
before and after the hit. Keep gameplay working if pairing fails.

Check compilation and run in Play Mode if available. Tell me when to
pair locally and how to trigger one hit. Report changed files, checks,
observed results and any pending Studio verification. Ask only for real
blockers. Never request or paste secrets, log codes, use Live settings,
commit, publish or deploy.
```

## Verify one capture

1. When the game is ready, open **Events → Test capture** in Studio. Select the same Test channel and choose **Start capture**. Enter the one-use code directly in the running game. Keep it out of the prompt and project files.
2. Wait for pairing. Hit the bullseye once. Look for `accepted` on Web or an increase of one in Unity's accepted count.
3. Expand the single `target.hit` row in Studio. Check **Accepted · Test**, `"zone": "bullseye"` and `"hits": 1`. A quoted `"1"` would be a string. Share only the result with your agent.
4. After flushing and checking the row, end local capture and choose **Stop capture** in Studio. Stopping local capture discards queued events.

## Resume a partial run

Give the next session the changed paths, last successful step, SDK version and redacted error, if any. Have it inspect the current diff before continuing.

- **No pairing.** Check the assigned URL, Test channel and capture mode. For an expired or used code, start a fresh run and enter the new code in the game.
- **Empty flush or missing row.** Resume the Studio stream and clear filters. An automatic Web flush may have sent the event already. Check the run before triggering another hit.
- **Two rows for one hit.** Check for duplicate callback subscriptions or clients. Retest once in a clean run.

Use [Troubleshooting](/docs/integration/troubleshooting/) to follow a rejection or a connection failure.

## Optional linked test

To check earning, use a fresh session in linked mode with the same **Test** key. Choose a test quest that accepts SDK events. The player approves sign-in directly on Play.Earn. Read the starting balance, repeat the action after approval and flush. Under **Events → Live**, keep **Test** selected. Check the quest result and refresh rewards after processing. [Verify the reward](/docs/integration/#verify-the-reward) walks through a points example.

Stop at Test. Review the diff and exclude pairing controls and debug output from release builds. The game owner handles launch approval, channel settings, budgets and deployment separately.
