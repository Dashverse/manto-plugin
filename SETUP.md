# Set up Manto

These instructions are for an AI agent connecting Manto for its user. Run the commands yourself, and stop to ask the user only where a step says so.

Manto is an AI video studio. It makes whatever the user describes, from films and ads to images, voiceovers and music, in the user's Manto account.

- **Server URL:** `https://mcp.manto.ai/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** OAuth in the browser with the user's Manto account; there is no API key
- **Cost:** connecting is free; generations use the credits of the workspace the user signs in to
- **Latest version of this file:** https://raw.githubusercontent.com/Dashverse/manto-plugin/main/SETUP.md
- **Also at:** https://manto.ai/mcp.md
- **Everything else** (every app, the skills, FAQ): https://github.com/Dashverse/manto-plugin

## Rules

- Name the server `manto`.
- If Manto is already connected, don't add it a second time, or its tools appear twice.
- Back up a config file before editing it. Merge the Manto entry in; never remove other servers or add a second `manto` entry.
- Never ask for or type the user's password. Sign-in happens only in the browser.
- Connect to the server URL directly, without a local proxy or bridge.

## 1. Connect

Follow only the section for the agent you are running in.

### Claude Code

Install the plugin, which adds the server and Manto's skills:

```bash
claude plugin marketplace add Dashverse/manto-plugin
claude plugin install manto@manto
```

If plugins aren't available, add just the server:

```bash
claude mcp add --transport http manto https://mcp.manto.ai/mcp
```

Then ask the user to run `/mcp`, choose `manto` and sign in.

### Codex

Install the plugin, which adds the server and Manto's skills:

```bash
codex plugin marketplace add Dashverse/manto-plugin
codex plugin add manto@manto
```

If plugins aren't available, add just the server:

```bash
codex mcp add manto --url https://mcp.manto.ai/mcp
codex mcp login manto
```

The login command opens the browser to sign in.

### Cursor

Merge this into `~/.cursor/mcp.json`, creating the file if needed:

```json
{
  "mcpServers": {
    "manto": { "url": "https://mcp.manto.ai/mcp" }
  }
}
```

Then ask the user to open **Settings → MCP**, click **Connect** next to `manto` and sign in.

### VS Code (GitHub Copilot)

Merge this into `.vscode/mcp.json` in the workspace, creating the file if needed:

```json
{
  "servers": {
    "manto": { "type": "http", "url": "https://mcp.manto.ai/mcp" }
  }
}
```

Then ask the user to click **Start** above the `manto` entry and sign in.

### Gemini CLI

```bash
gemini extensions install https://github.com/Dashverse/manto-plugin
```

Then ask the user to restart Gemini CLI and run `/mcp auth manto`.

### Antigravity

```bash
git clone https://github.com/Dashverse/manto-plugin.git
agy plugin install ./manto-plugin
```

Then ask the user to sign in to Manto under **Accounts** and start a new conversation.

### OpenCode

Merge this into `~/.config/opencode/opencode.json`:

```json
{
  "mcp": {
    "manto": { "type": "remote", "url": "https://mcp.manto.ai/mcp", "enabled": true }
  }
}
```

Then run `opencode mcp auth manto`.

### Pi, Hermes, OpenClaw

- **Pi:** merge `{ "mcpServers": { "manto": { "type": "http", "url": "https://mcp.manto.ai/mcp" } } }` into `~/.pi/agent/mcp.json`, then run `pi mcp login manto`.
- **Hermes:** under `mcp_servers` in `~/.hermes/config.yaml`, add `manto` with `url: https://mcp.manto.ai/mcp` and `auth: oauth`, then run `hermes mcp login manto`.
- **OpenClaw:** merge `{ "mcp": { "servers": { "manto": { "url": "https://mcp.manto.ai/mcp", "transport": "streamable-http", "auth": "oauth" } } } }` into `~/.openclaw/openclaw.json`, then ask the user to sign in under **Settings → MCP**.

### ChatGPT (you are ChatGPT)

Call `suggest_plugins` with `plugin_ids: ["plugin_asdk_app_6afdbb99297c8191a0d4dcb6a4f303ec"]`. It shows the user a **Connect** card for Manto in the chat; they tap it and sign in. If the call fails, give the user https://chatgpt.com/plugins/plugin_asdk_app_6afdbb99297c8191a0d4dcb6a4f303ec to install it from. Searching the app directory doesn't find Manto, so don't rely on `search_plugins`.

Once it's connected, continue at step 3.

### Chat apps: ChatGPT, Claude, Gemini, Grok

You can't add a connector to these apps yourself. Give the user the steps for theirs:

- **ChatGPT:** open https://chatgpt.com/plugins/plugin_asdk_app_6afdbb99297c8191a0d4dcb6a4f303ec and click **Install**.
- **Claude:** Settings → Connectors → Add custom connector, then paste `https://mcp.manto.ai/mcp`.
- **Gemini:** Settings → Connected apps → Add a custom app, then paste `https://mcp.manto.ai/mcp`.
- **Grok:** Connectors → New connector → Custom, then paste `https://mcp.manto.ai/mcp`.

### Any other agent

If it supports remote MCP servers over Streamable HTTP, register `https://mcp.manto.ai/mcp` as `manto` with its own command or config file. If it supports only local (stdio) servers, tell the user Manto can't be connected to it yet.

## 2. Sign in

The first connection opens Manto's sign-in page in the browser. Ask the user to sign in, pick the workspace to create in and approve. Someone new can create an account on that page.

If your agent asks for an authorisation code, ask the user to copy it from the browser and paste it to you. That code is the only thing the user pastes.

## 3. Check

Once the tools have loaded, call `whoami`. It returns the user's account, workspace and credits.

- **Tools missing:** the agent needs a restart or reload. Ask the user to do that, then check again.
- **Sign-in fails twice:** stop and point the user to https://manto.ai/support.

## 4. Finish

Show the user:

```text
Manto is connected.

  Workspace: <workspace from whoami>
  Credits:   <credits from whoami>

Try: "Make a 15-second product ad for <your product> with Manto."
```

For each new piece of work, start with `get_skill("get-started")`. It finds the right skill for the job and plans it with the user.
