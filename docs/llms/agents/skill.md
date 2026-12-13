# [Install the SDK skill](/docs/agents/skill/)

Give your agent the Web and Unity integration steps for Test Capture, player sign-in and account linking.

The [Play.Earn SDK skill](/docs/skills/playearn-sdk/SKILL.md) guides your agent through Test Capture and verified player sign-in in an existing Web or Unity game. Install the [Web preview](/docs/web/) or [Unity SDK](/docs/unity/) and get your assigned API URL.

## Install in one project

Download [SKILL.md](/docs/skills/playearn-sdk/SKILL.md) from this site or copy `packages/playearn-sdk/SKILL.md` from a local Play.Earn checkout. Save it as plain text in your Downloads folder and review it. Check that the file starts with `---` and includes `name: playearn-sdk`. Keep the header intact.

Open a shell in the **game project root**. Pick one command block for your agent. These examples assume the file is in your Downloads folder. Adjust the source path if needed. If prompted to overwrite a copy, compare your local edits first.

### Codex

Use the [Codex project skills directory](https://developers.openai.com/codex/skills/).

```bash
mkdir -p .agents/skills/playearn-sdk
cp -i "$HOME/Downloads/SKILL.md" .agents/skills/playearn-sdk/SKILL.md
```

### Claude Code

Use the [Claude Code project skills directory](https://code.claude.com/docs/en/skills).

```bash
mkdir -p .claude/skills/playearn-sdk
cp -i "$HOME/Downloads/SKILL.md" .claude/skills/playearn-sdk/SKILL.md
```

### Optional install from a local checkout

If you already have a Play.Earn checkout, the [Skills CLI](https://github.com/vercel-labs/skills) can read the skill directory directly. Run this from the Play.Earn checkout root to list the available skill without installing it.

```bash
npx skills add ./packages/playearn-sdk --list
```

Expect one skill named `playearn-sdk`. To install into a separate game, switch to the game root and replace `/path/to/play-earn` with the absolute path to that checkout. Choose your agent and project scope if prompted.

```bash
npx skills add "/path/to/play-earn/packages/playearn-sdk"
```

## Check the installation

Start a fresh session in the game root. Give the agent the URL of this docs site or attach the [full Markdown context](/docs/llms-full.txt). Try this read-only check.

```text
Load playearn-sdk and read the supplied Play.Earn SDK docs.
Without editing files, identify the game runtime, the SDK package
it needs and one existing gameplay callback we could verify in Test.
Tell me which skill file you read. Do not print configuration values.
```

Check that the agent names the expected file and a callback that exists in your game. Continue with the [Web or Unity integration prompt](/docs/agents/).

## Add player sign-in and account linking

Put **Connect Play.Earn** wherever it fits your game, such as Settings or the first reward screen. Keep your existing game login. Play.Earn hosts email verification and account approval. The game displays the code and verification URL returned by the SDK, then checks for approval. The same flow works across hosts without a game-specific callback URL.

Start with a **Test** publishable key for your channel and the assigned API base URL. Follow the [Web sign-in example](/docs/web/#connect-a-player) or the [Unity sign-in example](/docs/unity/#link-a-player). In Studio, use **Players** to configure invite-only access if needed and inspect linked players. Use **Events → Live** in the Test environment to verify the linked player's gameplay event and quest result.

Give your agent a request like this after installing the preview package.

```text
Use playearn-sdk to add Connect Play.Earn to my game's Settings.
Keep the existing game login and allow regular play while disconnected.
Show the code and link for hosted approval. Handle pending, declined,
and expired requests, then offer a retry or sign-out in my game UI.
In Studio Test, verify one existing gameplay action after linking:
show the linked player, the accepted event, and any quest reward.
```

## Use the skill without installing

Attach [SKILL.md](/docs/skills/playearn-sdk/SKILL.md) and [llms-full.txt](/docs/llms-full.txt) directly to the conversation or paste their public text. For agents that can follow links, copy the full address of the [Markdown index](/docs/llms.txt) and the skill instead. Keep one-use codes, credentials and private project settings out of both files and chat.
