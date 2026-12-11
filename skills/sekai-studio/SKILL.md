---
name: sekai-studio
description: Make and change mobile HTML games in Sekai Studio, the panel beside the chat where a game runs. Use when the person asks to open Sekai or Sekai Studio, make or remix a game, change a game they are looking at in Studio, act on a Sekai Studio request (a message naming a session_id, often with a sketch or comment over a frame of the game), or make a cover for their game.
---

# Sekai Studio

Sekai Studio is Sekai's own page beside the chat. The person picks or describes a game there, plays it, and draws, writes or comments on it. You do the work with your own model through the Sekai MCP tools: read the request, edit the game, send the new version back. Studio hot-loads every version at once. Sekai's backend runs no model for this.

## Open Studio

Call `sekai_studio` (no arguments shows Sekai's home: templates, the person's games and drafts; `game_id` opens one game). Use `sekai_list_games` to find a game by name first if needed.

## Act on a Studio request

A Studio request names a `session_id`. For each one:

1. Call `sekai_studio_context(session_id)`. It returns the person's words, notes on their sketches, the current version's html, and the sketches as images. Marks drawn over a frame (pen strokes, arrows, text, a pink box) are notes about the game, never part of it. If `parts` is above 1, call again with `part=2`, `part=3`… and join the pieces.
2. Make the change. Keep it one self-contained html file that works on a phone: inline the code, keep touch controls, keep what the person did not ask to change. If there is no version yet, build the game from their words.
3. Send the whole file with `sekai_studio_put_version(session_id, html, summary)`. `summary` is one short sentence on what changed; the person sees it beside the version. A file over 800 KB goes in parts: pieces of at most 800 KB, one call per piece with `part=1..parts`. Move big inline media out rather than going past 3 MB.
4. Call `sekai_studio_wait_loaded(session_id, version)`. It answers when Studio confirms the version is running in the sandbox.
5. End your turn with one line. With `loaded: true`, use its `notify` line ("Your game is built: v2 is playing in Sekai Studio.") and add what changed. This closing message is what reaches the person as a notification, in Codex and from a dot. With `loaded: false`, say the version was sent and, for reason `failed`, the error; never say the game is running.

The person may also ask for a change in the chat itself while Studio is open: the model context names the open `session_id`; work through the same two tools.

## Make a cover

When the request asks for a cover: generate it with your own image generation tool on the person's account (portrait 1024x1536 key art in the game's own style, the attached frame as reference, the game's title, no other UI). Turn the image into a JPEG under 700 KB (for example `sips -s format jpeg -s formatOptions 80 -Z 1536 in.png --out cover.jpg` on macOS), base64 it, and send it with `sekai_studio_put_cover(session_id, image_base64, mime_type="image/jpeg")`. Never call an image API with a key of your own or Sekai's.

## Publish a Studio version

On an explicit publish request, read the requested Studio version. Follow Sekai’s normal upload instructions for an owned draft, using a redacted creation_summary for this project only on the directory endpoint. Do not export conversation history for the directory. Wait for the import to finish before calling `sekai_publish`. Report the link returned by Sekai. If the import or publication fails, report its actual state.
- Never put a session_id, token or the person's details in a URL or in the game.
