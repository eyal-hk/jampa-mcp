# Jampa

Review your own saved conversations, personal goals and shared meeting summaries in Jampa. Only connect to an assistant you trust. A request can send sensitive personal information to its provider. It can rename, archive or delete your own conversations when requested. Responses are not professional care.

This repository contains public installation settings. A Jampa account and sign-in are required. The connector is free. Your AI provider may have plan restrictions. Check the destination and permissions before you approve access.

**Server** `https://jampa-api.jampa.ai/mcp` · Streamable HTTP · OAuth with PKCE

## Install from this repository

Use one method per client. If you already configured this server manually, remove the duplicate configuration before adding the plugin.

**Claude Code** — Run the following in a Claude Code conversation.

```text
/plugin install jampa --marketplace eyal-hk/jampa-mcp
```

**Codex** — Run these commands in a terminal with the Codex CLI and Node.js installed. Select the plugin in a new conversation. The first connection may open your default browser.

```sh
codex plugin marketplace add eyal-hk/jampa-mcp
codex plugin add jampa@jampa-mcp
```

## Manual setup and other clients

* [![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=Jampa&config=%7B%22url%22%3A%22https%3A%2F%2Fjampa-api.jampa.ai%2Fmcp%22%2C%22oauth%22%3A%7B%22clientId%22%3A%22jampa-desktop-mcp%22%2C%22redirectUri%22%3A%22http%3A%2F%2F127.0.0.1%3A8769%2Foauth%2Fcallback%22%2C%22oauthScopes%22%3A%5B%22jampa.read%22%2C%22jampa.write%22%5D%7D%7D) or merge [kiro.json](kiro.json) into your MCP settings.
* [Add to Cursor](https://cursor.com/install-mcp?name=jampa&config=eyJ1cmwiOiJodHRwczovL2phbXBhLWFwaS5qYW1wYS5haS9tY3AiLCJhdXRoIjp7IkNMSUVOVF9JRCI6ImphbXBhLWN1cnNvciIsInNjb3BlcyI6WyJqYW1wYS5yZWFkIiwiamFtcGEud3JpdGUiXX19) or merge [mcp.json](mcp.json) into your Cursor settings.
* **Claude** — Open Customize → Connectors → Add custom connector. Use the server URL above, then connect in the browser. For **Claude Code**, merge [claude-code.json](claude-code.json) into your project's `.mcp.json` and authenticate from `/mcp`.
* **Gemini CLI** — Run `gemini extensions install https://github.com/eyal-hk/jampa-mcp`. In Gemini CLI, run `/mcp auth jampa`.
* **VS Code** — Add the server from [vscode.json](vscode.json) to the user MCP configuration. Run MCP: List Servers, select Jampa and authenticate.
* **Perplexity** — Add a custom remote connector with the server URL. The public client ID is `jampa-perplexity`. The scopes are `jampa.read jampa.write`.
* **Mistral Vibe CLI** — Add [vibe.toml](vibe.toml) to the Vibe configuration.
* **Codex** — Merge [codex.toml](codex.toml) into `~/.codex/config.toml`. For other desktop clients accepting local MCP commands, including Windsurf, JetBrains and Cline, merge [desktop.json](desktop.json) into your MCP settings. Both local configurations run the pinned mcp-remote adapter via Node.js and npx. They use a local callback on port 8769. Connect one server at a time.

Use the same Google account as on the Jampa website. Return to the original conversation and ask “What tasks were shared in my latest meeting?” if the assistant has not resumed your request.

[Disconnect an assistant](https://admin.jampa.ai/ai-connect) · [Help](https://admin.jampa.ai/ai-connections/help) · [Privacy](https://admin.jampa.ai/ai-connections/privacy) · [Terms](https://admin.jampa.ai/ai-connections/terms) · [Contact](mailto:info@jampa.ai)

## Google Antigravity

Download and extract this repository, then run `agy plugin install .` from its root. Open `/plugin`, expand `jampa` under Installed, and choose **Sign in**. The plugin connects directly to the production server using [mcp_config.json](mcp_config.json). [Antigravity installation guide](https://antigravity.google/docs/build-plugins/)

## Claude and Grok on the web

* In [Claude](https://claude.ai/plugins), choose **Add → Add marketplace → Add from a repository**. Enter `eyal-hk/jampa-mcp`, choose **Use**, then **Sync** if offered. Add Jampa, register automatically and select **Connect**.
* In [Grok Connectors](https://grok.com/connectors), choose **Add a custom connector**. Use **Jampa** and the server URL above. Leave custom headers empty.

Check that sign-in opens `admin.jampa.ai` for your intended account. After approving access, ask “Which Jampa profiles can I access?” to confirm your connection. Never paste a password or an authorization link into chat.
