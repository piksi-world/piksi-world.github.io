# [Run a Unity scene example](/docs/unity/example/)

Approve a test player, track a level completion and read points from a single MonoBehaviour.

Use one scene and one component to verify account linking and event delivery. The example uses Unity's built-in controls. You can move its handlers to your own menu or UI after the test.

## Before you run it

- [Install the Unity SDK](/docs/unity/#add-the-package) in Unity 2021.3 or later. If you use an assembly definition, reference `PlayEarn.Core` and `PlayEarn.Unity`.
- Use a **Points** channel in Studio's **Test** environment. Copy its publishable key and use the assigned API base URL. If the game is invite-only, have the owner add your verified email under **Players**.
- For a reward check, set up a Test quest for `level.completed` with `levelId` equal to `tutorial`, minimum game trust, 10 points, and one award per player. Set the budget to at least 10 points. [Quest setup and verification](/docs/integration/quests/)

## Add one component

Save this as `PlayEarnLevelExample.cs`. Add it to an active GameObject in an empty scene and fill in **Publishable Key** and **API URL** in the Inspector. This should be the scene's only Play.Earn initialization. Enter Play Mode.

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using PlayEarnSdk;
using UnityEngine;

public sealed class PlayEarnLevelExample : MonoBehaviour
{
    [SerializeField] private string publishableKey = "";
    [SerializeField] private string apiUrl = "";
    private string status = "Play locally or connect to earn.";
    private PlayEarnSignIn approval;
    private bool busy;

    private void Start()
    {
        PlayEarn.Init(publishableKey, new PlayEarnOptions
        {
            ApiUrl = apiUrl,
            Mode = PlayEarnMode.Linked
        });
    }

    private void OnGUI()
    {
        GUILayout.Label(status);
        if (approval != null)
        {
            GUILayout.Label("Code " + approval.Code);
            if (GUILayout.Button("Approve in Play.Earn"))
                Application.OpenURL(approval.VerificationUrl);
        }

        if ((!busy || PlayEarn.PlayerId == null) && GUILayout.Button("Complete the tutorial"))
            CompleteTutorial();
        if (busy) return;
        if (PlayEarn.PlayerId == null && GUILayout.Button("Connect Play.Earn"))
            Connect();
        if (PlayEarn.PlayerId != null && GUILayout.Button("Refresh points"))
            RefreshPoints();
        if (PlayEarn.PlayerId != null && GUILayout.Button("Sign out"))
            SignOut();
    }

    private async void Connect()
    {
        busy = true;
        try
        {
            var request = await PlayEarn.BeginSignIn();
            if (this == null) return;
            if (request.Error != null)
            {
                status = request.Error;
                return;
            }

            approval = request;
            status = "Approve this game in Play.Earn.";
            var deadline = DateTimeOffset.Parse(request.ExpiresAt);
            float delay = request.IntervalSeconds;
            while (this != null && DateTimeOffset.UtcNow < deadline)
            {
                float next = Time.realtimeSinceStartup + delay;
                while (this != null && Time.realtimeSinceStartup < next &&
                       DateTimeOffset.UtcNow < deadline)
                    await Task.Yield();

                if (this == null || DateTimeOffset.UtcNow >= deadline) break;
                string error = await PlayEarn.CompleteSignIn();
                if (error == null)
                {
                    status = "Play.Earn connected.";
                    return;
                }
                if (error == "rate_limited") delay *= 2;
                else if (error != "authorization_pending")
                {
                    status = error;
                    return;
                }
            }

            status = "The code expired. Connect again for a new code.";
        }
        finally
        {
            approval = null;
            busy = false;
        }
    }

    private async void CompleteTutorial()
    {
        if (PlayEarn.PlayerId == null)
        {
            status = "Tutorial completed without rewards.";
            return;
        }

        busy = true;
        try
        {
            string id = PlayEarn.Track("level.completed", new Dictionary<string, object>
            {
                ["levelId"] = "tutorial",
                ["stars"] = 3
            });
            status = id == null ? "Event skipped." : (await PlayEarn.Flush() ?? "Check the event in Studio.");
        }
        finally { busy = false; }
    }

    private async void RefreshPoints()
    {
        busy = true;
        try
        {
            var rewards = await PlayEarn.GetRewards();
            status = rewards.Error ?? (rewards.Mode == "points"
                ? rewards.Points + " points"
                : "Select a Points channel for this example.");
        }
        finally { busy = false; }
    }

    private async void SignOut()
    {
        busy = true;
        try { status = await PlayEarn.SignOut() ?? "Signed out of Play.Earn."; }
        finally { busy = false; }
    }
}
```

## Verify the result

1. Complete the tutorial while signed out. The component reports a local completion. Studio's **Test → Events → Live** receives no event from that click.
2. Choose **Connect Play.Earn** and use the displayed code on the approval page. Keep the scene running. When the component shows **Play.Earn connected**, choose **Refresh points** to read your starting balance.
3. Complete the tutorial once. In **Events → Live**, check `level.completed`, `levelId: "tutorial"` and numeric `stars: 3`. Wait for quest evaluation and refresh the balance. It should increase by 10. A second completion can arrive as another accepted event while the quest's per-player limit keeps the balance at starting points plus 10.
4. Sign out and complete the tutorial again. Local gameplay remains available. Sign in again before testing earning with another account.

In your game, call `Track` from the code that confirms a level was completed. Keep initialization in the startup scene and use your own UI to display approval and failure states. For WebGL, test that the browser opens the approval link from the button click. [Unity API and lifecycle](/docs/unity/reference/)
