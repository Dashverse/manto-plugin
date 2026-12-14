<h1 align="center">
  <a href="https://manto.ai"><img src="assets/cover.jpg" alt="Manto: if you can describe it, your agent can make it. You ask for a 30-second coffee ad shot like a heist film; Manto plans the shots, voiceover and score." width="100%"></a>
</h1>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=manto&config=eyJ1cmwiOiJodHRwczovL21jcC5tYW50by5haS9tY3AifQ%3D%3D"><img src="https://img.shields.io/badge/Cursor-Add%20Manto-000000?style=flat-square" alt="Add Manto to Cursor"></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=manto&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.manto.ai%2Fmcp%22%7D"><img src="https://img.shields.io/badge/VS%20Code-Add%20Manto-0098FF?style=flat-square" alt="Add Manto to VS Code"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=ai.manto/manto"><img src="https://img.shields.io/badge/MCP%20Registry-ai.manto%2Fmanto-423BE5?style=flat-square" alt="Manto in the MCP Registry"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat-square" alt="MIT license"></a>
</p>

Manto turns an idea, a script or your own photos and footage into finished work, whatever you can describe: a short film, an ad, a music video, a product shot. Your assistant plans it with you, generates each shot with the latest models, such as Seedance 2.5, HappyWan, Wan 3.0, GPT Image and Seedream 5.5, keeps characters and products consistent from shot to shot, adds voice, music and sound, and cuts it all together. Everything is saved to your Manto workspace.

## Quick start

**Server URL:** `https://mcp.manto.ai/mcp`. It's a remote MCP server: nothing to install and no API key, you sign in with your Manto account.

Let your coding agent set it up. Paste this into Claude Code, Codex, Cursor or any other agent:

```text
Set up Manto by following https://raw.githubusercontent.com/Dashverse/manto-plugin/main/SETUP.md
```

Or follow the steps for your app below. Manto's skills load from the server, so in any app the server alone is enough: no clone, no local runtime.

## Install

<details>
<summary><b>ChatGPT</b></summary>

[Open Manto in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6afdbb99297c8191a0d4dcb6a4f303ec), click **Install** and sign in. Then type `@Manto` in any chat and say what you want to make.

Or [start a chat that installs it](https://chatgpt.com/?q=Install%20Manto%20so%20I%20can%20make%20videos%20and%20images.%20Call%20suggest_plugins%20with%20plugin_ids%20%5B%22plugin_asdk_app_6afdbb99297c8191a0d4dcb6a4f303ec%22%5D.%20If%20that%20doesn%27t%20work%2C%20give%20me%20this%20link%20to%20install%20it%3A%20https%3A%2F%2Fchatgpt.com%2Fplugins%2Fplugin_asdk_app_6afdbb99297c8191a0d4dcb6a4f303ec%0AOnce%20it%27s%20connected%2C%20call%20Manto%27s%20get_skill%28%22get-started%22%29%20and%20follow%20it.): ChatGPT shows the **Connect** card right in the conversation.

</details>

<details>
<summary><b>Claude</b> (web, desktop, mobile)</summary>

1. **Settings → Connectors → Add custom connector**.
2. Name it `Manto` and paste the server URL.
3. Click **Connect** and sign in.

On Team and Enterprise plans, an owner adds the connector for the organisation first.

</details>

<details>
<summary><b>Claude Code</b></summary>

The plugin adds the server and Manto's skills:

```bash
claude plugin marketplace add Dashverse/manto-plugin
claude plugin install manto@manto
```

Or add just the server:

```bash
claude mcp add --transport http manto https://mcp.manto.ai/mcp
```

Then run `/mcp`, choose `manto` and sign in.

</details>

<details>
<summary><b>Codex</b></summary>

The plugin adds the server and Manto's skills:

```bash
codex plugin marketplace add Dashverse/manto-plugin
codex plugin add manto@manto
```

Or add just the server:

```bash
codex mcp add manto --url https://mcp.manto.ai/mcp
codex mcp login manto
```

</details>

<details>
<summary><b>Cursor</b></summary>

Click **Add Manto** at the top of this page, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "manto": { "url": "https://mcp.manto.ai/mcp" }
  }
}
```

Then open **Settings → MCP** and click **Connect** next to `manto`.

</details>

<details>
<summary><b>VS Code</b></summary>

Click **Add Manto** at the top of this page, or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "manto": { "type": "http", "url": "https://mcp.manto.ai/mcp" }
  }
}
```

Click **Start** above the entry, sign in, and use Manto from Copilot Chat in Agent mode.

</details>

<details>
<summary><b>Gemini CLI</b></summary>

```bash
gemini extensions install https://github.com/Dashverse/manto-plugin
```

Restart Gemini CLI and run `/mcp auth manto` to sign in.

</details>

<details>
<summary><b>Antigravity</b></summary>

```bash
git clone https://github.com/Dashverse/manto-plugin.git
agy plugin install ./manto-plugin
```

Open **Plugins → Installed → Manto**, sign in under **Accounts**, then start a new conversation.

</details>

<details>
<summary><b>OpenCode</b></summary>

Add this to `~/.config/opencode/opencode.json`:

```json
{
  "mcp": {
    "manto": { "type": "remote", "url": "https://mcp.manto.ai/mcp", "enabled": true }
  }
}
```

Then run `opencode mcp auth manto` to sign in.

</details>

<details>
<summary><b>Pi, Hermes and OpenClaw</b></summary>

- **Pi:** add `{ "mcpServers": { "manto": { "type": "http", "url": "https://mcp.manto.ai/mcp" } } }` to `~/.pi/agent/mcp.json`, then run `pi mcp login manto`.
- **Hermes:** under `mcp_servers` in `~/.hermes/config.yaml`, add `manto` with `url: https://mcp.manto.ai/mcp` and `auth: oauth`, then run `hermes mcp login manto`.
- **OpenClaw:** add `{ "mcp": { "servers": { "manto": { "url": "https://mcp.manto.ai/mcp", "transport": "streamable-http", "auth": "oauth" } } } }` to `~/.openclaw/openclaw.json`, then sign in under **Settings → MCP**.

</details>

<details>
<summary><b>Gemini and Grok</b></summary>

- **Gemini:** Settings → Connected apps → Add a custom app, then paste the server URL.
- **Grok:** Connectors → New connector → Custom, then paste the server URL.

</details>

<details>
<summary><b>Any other MCP client</b></summary>

Manto works in any client that supports remote MCP servers over Streamable HTTP with OAuth, such as Lovable, Replit, Windsurf and Perplexity:

```json
{
  "mcpServers": {
    "manto": { "type": "http", "url": "https://mcp.manto.ai/mcp" }
  }
}
```

</details>

## What you can make

Anything you can describe. Ask for a film, an ad, a music video, a single image or a voiceover, and your assistant plans it with you and makes it: images, video clips, speech, music, sound effects, lip-sync, upscaling and editing, all in one place.

For common jobs, Manto has **skills**: tested workflows that take a job from brief to final cut. Your assistant picks one when it fits, or you can name it. Here are the ones built in:

**Ads and marketing**

| Skill | What it makes |
|---|---|
| [Quick ad](skills/quick-ad/SKILL.md) | A finished commercial with actors playing out your script |
| [UGC video](skills/ugc-video/SKILL.md) | A creator-style product ad: review, unboxing, try-on or how-to |
| [Static ad](skills/static-ad/SKILL.md) | An on-brand ad poster with a headline and call to action |
| [Ad variations](skills/ad-variations/SKILL.md) | Test versions of one ad video, swapping people or products |
| [Reference remix](skills/reference-remix/SKILL.md) | Your product or story in the style of an edit you like |
| [Clay explainer](skills/clay-explainer/SKILL.md) | A 70-second claymation explainer ad with two characters |
| [Brand story explainer](skills/brand-story-explainer/SKILL.md) | A prompt pack for a narrated 2D animated brand story ad |
| [Social Content Director](skills/social-content-director/SKILL.md) | A plan of Reels, Shorts and TikToks for your social account |

**Stories and films**

| Skill | What it makes |
|---|---|
| [Script to video](skills/script-to-video/SKILL.md) | A script made into a film with a consistent, speaking cast |
| [Short drama screenwriter](skills/short-drama-screenwriter/SKILL.md) | A 1–3 minute short-drama episode, hook to cliffhanger |
| [Faceless story video](skills/faceless-story-video/SKILL.md) | A narrated story or explainer with visuals, voice and music |
| [Voiceover to video](skills/voiceover-to-video/SKILL.md) | A story video built scene by scene from your voiceover |
| [Talking presenter](skills/talking-presenter/SKILL.md) | A presenter on camera delivering your script, lip-synced |

**Your photos and footage**

| Skill | What it makes |
|---|---|
| [Photo Animate](skills/photo-animate/SKILL.md) | Your photo brought to life as a short video, every face kept |
| [Put Me Anywhere](skills/put-me-anywhere/SKILL.md) | You, your family or pets placed inside any film or world |
| [Viral effect video](skills/viral-effect-video/SKILL.md) | Your photo turned into a trend effect or a scene video |
| [Subtitles and cut](skills/subtitles-and-cut/SKILL.md) | Trim, resize, join and caption footage you already have |
| [Reframe a video](skills/aspect-reframe/SKILL.md) | Switch a video between 9:16 and 16:9 without cropping it |
| [Multi-camera edit](skills/multi-cam-edit/SKILL.md) | Turn a single-angle clip into a multi-camera edit |
| [Recast a video](skills/video-recast/SKILL.md) | Swap people, products or places in your video, same motion |
| [Dub a video](skills/video-dub/SKILL.md) | Your video in another language, with lips in sync |

**Music**

| Skill | What it makes |
|---|---|
| [Music video](skills/music-video/SKILL.md) | A music video with the artist singing or rapping on screen |
| [Lyrics video](skills/lyrics-video/SKILL.md) | Your song under your clips or animated visuals, with its lyrics |
| [Kids sing-along](skills/kids-singalong/SKILL.md) | A cartoon sing-along with a cast acting out your song |

**Explainers**

| Skill | What it makes |
|---|---|
| [Topic explainer](skills/topic-explainer/SKILL.md) | A motion-graphics explainer from a topic, document or notes |
| [Explainer documentary](skills/vox-documentary/SKILL.md) | A researched mini-documentary with kinetic type, maps and charts |

**Images and more**

| Skill | What it makes |
|---|---|
| [Image create and edit](skills/image-create-edit/SKILL.md) | A new picture or an edit of your photo, from one image to a set |
| [Enhance a location image](skills/location-enhance/SKILL.md) | A fake-looking location image turned into a real-looking place |
| [Make a skill](skills/make-skill/SKILL.md) | Your own way of working, saved as a skill your workspace reuses |
| [Get started](skills/get-started/SKILL.md) | A tour of what Manto makes and a plan for your first piece |

No skill for your idea? Just describe it, or ask your assistant to save the way you work as a new skill with **Make a skill**. Every tool is listed in the [server reference](https://mcp.manto.ai/docs).

## Try asking

- *"Make a 30-second vertical UGC ad for my skincare serum from these two product photos."*
- *"Turn this script into a two-minute short film with a consistent cast."*
- *"Make a narrated 45-second history short about the Silk Road, with captions."*
- *"Animate this photo of my dog and set it to upbeat music."*
- *"Dub this ad into Spanish with the lips in sync."*
- *"Reframe this landscape video to 9:16 for Reels without cropping anything."*

## FAQ

### What does it cost?

Connecting is free. Generations use your Manto workspace's credits, and your assistant can check a job's price before it starts. See [plans and credits](https://manto.ai/pricing).

### Which assistants work?

Any MCP client that supports remote Streamable HTTP servers with OAuth: ChatGPT, Claude, Gemini, Cursor, Claude Code, VS Code, Antigravity, Gemini CLI, OpenCode, Grok and more.

### Which models does it use?

The latest from every major lab, and new ones as they launch. Video: Seedance 2.5, HappyWan, Wan 3.0, MAGI-2, Kling 4, Gemini Omni, MiniMax H3, FLUX 3 and Grok Imagine. Images: GPT Image, Seedream 5.5, Nano Banana Pro, Nano Banana 3, FLUX 3.1, Kling Image 4.0 and Ideogram. Voice: ElevenLabs, Gemini and Seed TTS. Ask your assistant to run `list_models` for the current list.

### Where does my work go?

Into the project you're working on in your Manto workspace, where you can keep editing it in the [Manto app](https://manto.ai).

## About this repository

This repository holds the Manto plugin and setup files. The server itself is hosted by Manto.

| Path | What it is |
|---|---|
| [`SETUP.md`](SETUP.md) | Setup instructions for AI agents |
| [`skills/`](skills) | One entry per Manto skill; each loads its full workflow from the server |
| [`.claude-plugin/`](.claude-plugin), [`.mcp.json`](.mcp.json) | Claude Code plugin and marketplace |
| [`plugin.json`](plugin.json), [`mcp.json`](mcp.json) | [Agent Plugins](https://agent-plugins.org) manifest, read by Codex and ChatGPT |
| [`.cursor-plugin/`](.cursor-plugin) | Cursor plugin and its MCP config |
| [`.antigravity-plugin/`](.antigravity-plugin), [`mcp_config.json`](mcp_config.json) | Antigravity plugin |
| [`gemini-extension.json`](gemini-extension.json), [`GEMINI.md`](GEMINI.md) | Gemini CLI extension |
| [`server.json`](server.json) | [MCP Registry](https://registry.modelcontextprotocol.io) entry |

## Links

[Website](https://manto.ai) · [Setup page](https://manto.ai/mcp) · [Server reference](https://mcp.manto.ai/docs) · [User guide](https://manto.ai/user-guide) · [Support](https://manto.ai/support) · [Privacy](https://manto.ai/privacy-policy) · [Terms](https://manto.ai/terms-and-conditions)

The files in this repository are under the [MIT License](LICENSE). Use of Manto is governed by its [Terms and Conditions](https://manto.ai/terms-and-conditions).
