# Sekai plugin

Publish a game you made with AI to [Sekai](https://sekai.ai), a platform with millions of players, from Claude, ChatGPT, Codex, Cursor and other AI tools. You connect Sekai once, then ask your AI tool to upload the game. It lands in your private drafts, you play it, and when you say so it is published to the Sekai feed, where people play it, like it, comment, share it and remix it.

This repository is the official plugin for the hosted Sekai MCP server. It points your AI tool at `https://mcp.sekai.ai/mcp/directory`, where it can search Sekai's asset library (images, sound, 3D models, fonts), upload a single-file HTML game as a private draft, and publish it. You sign in with your own Sekai account when the tool asks (OAuth). There is no API key.

Docs: https://mcp.sekai.ai/docs/directory · Landing page: https://sekai.ai/mcp

Studio opens a playable preview beside the conversation. Draw on a frame, drop a reference image, or describe a change. The agent sends the new game version back to Studio.

## What you can ask for

- "Upload this game to my Sekai drafts. Don't publish it yet."
- "Looks good. Publish it."
- "Make me a one-tap game about a cat catching fish and put it in my Sekai drafts."

## ChatGPT

Open Plugins, search for Sekai and press Install, then sign in to Sekai when it asks.

## Claude app and claude.ai

Settings → Connectors → Add custom connector, name it `sekai`, paste `https://mcp.sekai.ai/mcp`, then Connect.

## Claude Code

```
/plugin install sekai --marketplace sekai-app/sekai-plugin
```

Then `/mcp` → `sekai` → Authenticate.

## Codex

```
codex plugin marketplace add sekai-app/sekai-plugin
codex plugin add sekai@sekai-plugin
```

## Cursor

One click: [Add Sekai to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=sekai&config=eyJ1cmwiOiJodHRwczovL21jcC5zZWthaS5haS9tY3AvZGlyZWN0b3J5In0=)

Or place this repository under `~/.cursor/plugins/local/sekai` and reload Cursor.

## VS Code

[Install in VS Code](vscode:mcp/install?%7B%22name%22%3A%22sekai%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.sekai.ai%2Fmcp%2Fdirectory%22%7D)

## Any MCP client

Add a remote (streamable HTTP) server at `https://mcp.sekai.ai/mcp`. The server supports OAuth 2.0 with dynamic client registration and PKCE. Uploads on this address include the creation session; the plugin manifests above use `https://mcp.sekai.ai/mcp/directory`, where uploads carry a short creation summary instead (see https://mcp.sekai.ai/docs/directory).

## Questions

**Is it free?** Yes. A Sekai account is free and so is connecting your AI tool. You use the AI tool you already have.

**What kind of game can I upload?** One HTML file that runs in a browser, up to about 1.5 MB. Most people play Sekai on a phone held upright, so touch controls matter. Your AI tool reads Sekai's rules before it uploads and adjusts the game.

**Can my AI tool publish without asking me?** No. Every upload is a private draft first, and it is published only when you ask.

**Who will play it?** People in the Sekai feed, in the app and on sekai.ai. Every published game also has a `sekai.ai/play` link that opens in a browser.

**Which tools work?** ChatGPT, Claude (the app, claude.ai and Claude Code), Codex, Cursor, Gemini, Grok, Muse, Lovable, Replit, VS Code and any other client that can add a remote MCP server and sign in through a browser. Steps for each are at https://sekai.ai/mcp.

## Privacy and terms

Uploads through the plugin carry a short creation summary (what you asked to build and the main steps), written by the assistant for that project only. The plugin does not collect conversation history.

https://sekai.ai/privacy · https://sekai.ai/terms · support@sekaiapp.com
