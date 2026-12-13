# [Unity SDK guide](/docs/unity/)

Install the Unity SDK, verify an event in Play Mode and link a player from your own UI.

[Run the single-scene Unity example](/docs/unity/example/) to try linked sign-in and event tracking with one repeatable action.

## Add the package

Use Unity 2021.3 or later.

1. Open **Window → Package Manager** and select **+**.
2. Choose **Add package from git URL** and enter the pinned URL below. This uses Git on your machine. To install from a file, choose **Add package from tarball** and select the downloaded `.tgz`.
3. Check that **Play.Earn SDK** appears. The package declares the built-in UnityWebRequest module. If your scripts use an assembly definition, reference both `PlayEarn.Core` and `PlayEarn.Unity`.

```text
https://github.com/piksi-world/playearn-unity-sdk.git#v0.3.0
```

[Download Unity SDK 0.3.0](https://github.com/piksi-world/playearn-unity-sdk/releases/download/v0.3.0/com.playearn.sdk-0.3.0.tgz) · [Release notes and SHA-256 checksum](https://github.com/piksi-world/playearn-unity-sdk/releases/tag/v0.3.0)

To update, choose a new version from the [release list](https://github.com/piksi-world/playearn-unity-sdk/releases). Change the tag in `Packages/manifest.json` and commit the updated manifest and `Packages/packages-lock.json`.

Use the public API base URL supplied for your build. Use HTTPS on devices and for WebGL. For WebGL, confirm the API allows your game's origin and test in the target browser.

### Optional build from source

If you have a Play.Earn checkout, run this command from its root.

```bash
mise run pack:unity
```

In step 2 above, select `packages/sdk-unity/dist~/com.playearn.sdk.tgz` from the checkout.

## Capture a hit in Play Mode

In Studio, select **Test** and copy the channel's publishable key from **Keys**. Under **Events → Test capture**, select that same channel and choose **Start capture**.

Create `TargetPreview.cs` and attach it to one active GameObject in your first scene. Enter the publishable key and API URL in the Inspector. Leave **Capture** checked. Enter Play Mode, then enter the one-use code in the on-screen field. Keep this control in a test scene only.

```csharp
using System.Collections.Generic;
using PlayEarnSdk;
using UnityEngine;

public sealed class TargetPreview : MonoBehaviour
{
    [SerializeField] string publishableKey = "";
    [SerializeField] string apiUrl = "";
    [SerializeField] bool capture = true;
    string code = "";
    string status = "";
    bool busy;

    void Start()
    {
        PlayEarn.Init(publishableKey, new PlayEarnOptions
        {
            ApiUrl = apiUrl,
            Mode = capture ? PlayEarnMode.Capture : PlayEarnMode.Linked
        });
    }

    void OnGUI()
    {
        if (!capture) return;
        GUILayout.Label(status);
        if (busy) return;
        code = GUILayout.TextField(code);
        if (GUILayout.Button("Capture hit")) CaptureHit();
    }

    async void CaptureHit()
    {
        busy = true;
        status = await PlayEarn.StartTestCapture(code);
        if (status == null)
        {
            var id = PlayEarn.Track("target.hit", new Dictionary<string, object>
            {
                ["zone"] = "bullseye",
                ["hits"] = 1
            });
            status = id == null ? "Event skipped" : await PlayEarn.Flush();
            if (status == null) status = "Accepted hits: " + PlayEarn.Stats.Accepted;
            PlayEarn.StopTestCapture();
        }
        code = "";
        busy = false;
    }
}
```

Choose **Capture hit** once. On a fresh run, expect **Accepted hits: 1**. Expand `target.hit` in Studio and check **Accepted · Test**, `zone` and `hits`. Choose **Stop capture** in Studio. The sample ends local capture after the attempt, dropping any remaining queue. For another attempt, create a new run and code.

## Link a player

Exit Play Mode, uncheck **Capture** and start again. A second `Init` cannot change an active client's mode. Keep the initialization in your game's startup scene and replace the test controls with your own UI.

Save this helper as `PlayerLink.cs`. After initialization, call `await PlayerLink.Connect(show)` from an async button handler. Supply an `Action<string, string>` named `show` that displays the code and verification URL. Let the player open the URL from a button or visit it on another device. They enter the code, verify the game and account, then approve. Allow only one sign-in attempt at a time.

```csharp
using System;
using System.Threading.Tasks;
using PlayEarnSdk;
using UnityEngine;

public static class PlayerLink
{
    public static async Task<string> Connect(Action<string, string> show)
    {
        var request = await PlayEarn.BeginSignIn();
        if (request.Error != null) return request.Error;
        show(request.Code, request.VerificationUrl);
        var expiry = DateTimeOffset.Parse(request.ExpiresAt);
        var delay = (float)request.IntervalSeconds;
        while (DateTimeOffset.UtcNow < expiry)
        {
            var next = Time.realtimeSinceStartup + delay;
            while (Time.realtimeSinceStartup < next) await Task.Yield();
            if (DateTimeOffset.UtcNow >= expiry) break;
            var error = await PlayEarn.CompleteSignIn();
            if (error == null) return null;
            if (error == "rate_limited") delay *= 2;
            else if (error != "authorization_pending") return error;
        }
        return "expired";
    }
}
```

Run this helper on the Unity main thread and keep the UI alive during polling. Hide the code when it finishes. A null result means `PlayEarn.PlayerId` is ready. On decline or expiry, let the player continue without earning and offer another attempt. The SDK skips pre-approval hits.

## Send gameplay events and spend points

Use the same event name and property types in your real hit callback. Save these helpers as `TargetRewards.cs` and call them after linking.

```csharp
using System.Collections.Generic;
using System.Threading.Tasks;
using PlayEarnSdk;

public static class TargetRewards
{
    public static string OnHit(string zone, int hits)
    {
        return PlayEarn.Track("target.hit", new Dictionary<string, object>
        {
            ["zone"] = zone,
            ["hits"] = hits
        });
    }

    public static async Task<string> BuySkin(string orderId)
    {
        var rewards = await PlayEarn.GetRewards();
        if (rewards.Error != null) return rewards.Error;
        if (rewards.Mode != "points") return "points_only";
        var purchase = await PlayEarn.SpendPoints("50", "shop.skin", orderId);
        return purchase.Error;
    }
}
```

At round end, await `PlayEarn.Flush()`. Check **Events → Live** in the selected environment for your hit and its quest outcome. Read `PlayEarn.GetRewards()` again after processing. Check `Error` first, then show `Points` for points or `Claimable` with `Decimals` for tokens.

`BuySkin` returns null on success. `points_only` is a local UI result. Persist a unique order ID before each purchase and reuse it for retries. Deliver each order once, including when a previous response was lost.

## Finish a session

Flush while the game is still running. Resolve outstanding retries before calling `await PlayEarn.SignOut()` for explicit logout. Check its returned error code.

On focus loss, pause and quit, the runner tries to save linked events to `PlayerPrefs` before flushing. After a restart, the same player must approve sign-in again to [recover saved events](/docs/unity/reference/#storage-and-recovery). Signing out while linked discards them. There is no public `Shutdown` call.

See the [Unity API](/docs/unity/reference/), [integration guide](/docs/integration/) and [shared reference](/docs/reference/).
