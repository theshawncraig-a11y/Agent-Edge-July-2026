# Agent Edge Redesign Handoff

## Project

- Folder: `/Users/shawn.craig/Documents/Agent Edge Redesign copy`
- Main file: `agent_edge_preview.html`
- Preview URL when server is running: `http://localhost:4174/agent_edge_preview.html`
- Start preview server from this folder:

```bash
python3 -m http.server 4174
```

## Current Direction

This is a static HTML/CSS/JS redesign of the Agent Edge newsletter. The visual direction is premium SaaS / CINC-style: clean section rhythm, strong typography, teal and light-blue accents, dark navy sections with grid texture, and light sections with subtle dotted texture.

Keep edits scoped. The user has been iterating visually section by section and usually wants the existing layout preserved unless they explicitly ask for a redesign.

## Important Sections

- `#market-insights`: National Housing Snapshot with five stat cards and a Key Takeaway.
- `#hot-topic`: Daily Prospecting Guide / Agent Workflow dark section with compact workflow diagram, checklist, and pipeline stages.
- `#top-headlines`: Top Headlines article cards.
- `#client-spotlight`: Light Client Spotlight section directly after Top Headlines.
- `#market-intel`: Dark Market Intel section.
- `#latest-cinc-articles`: Latest CINC Articles resource cards.

## Client Spotlight Current State

The Client Spotlight video card intentionally does **not** use a YouTube iframe because the video produced YouTube Error 153 when embedded.

Current behavior:

- The video card is a normal link.
- It opens `https://www.youtube.com/watch?v=xm-cq1HIOJM` in a new tab.
- The card keeps the thumbnail-player visual treatment:
  - rounded video card
  - local static image
  - dark gradient overlay
  - centered play button
  - title: `Watch Ryan O'Neill's CINC story`
  - subtitle: `The Minnesota Real Estate Team`

Current cover image:

- `assets/ryan-oneill-client-spotlight-cover.png`
- This was copied from `assets/minnesota-team-12-year-cinc-partnership.png` so the requested path resolves immediately.
- The image tag includes an `onerror` fallback to `https://img.youtube.com/vi/xm-cq1HIOJM/hqdefault.jpg`.

Do not reintroduce:

- YouTube iframe
- YouTube embed URL
- modal player
- JavaScript that replaces the thumbnail with an iframe

## Recent Fix

The broken YouTube thumbnail URL:

```html
https://img.youtube.com/vi/xm-cq1HIOJM/maxresdefault.jpg
```

was replaced with:

```html
assets/ryan-oneill-client-spotlight-cover.png
```

with a fallback to YouTube `hqdefault.jpg`.

## Verification Notes

Useful checks after editing:

```bash
rg -n "maxresdefault|youtube.com/embed|replaceChildren|video-thumbnail-player|ryan-oneill-client-spotlight-cover" agent_edge_preview.html
node -e "const fs=require('fs'); const s=fs.readFileSync('agent_edge_preview.html','utf8'); const css=(s.match(/<style>([\\s\\S]*?)<\\/style>/)||[])[1]||''; const script=(s.match(/<script>([\\s\\S]*?)<\\/script>/)||[])[1]||''; new Function(script); console.log({braceBalance:(css.match(/\\{/g)||[]).length-(css.match(/\\}/g)||[]).length, scriptParses:true});"
curl -I http://localhost:4174/agent_edge_preview.html
```

Expected:

- No `maxresdefault` in the Client Spotlight image.
- No `youtube.com/embed`.
- No iframe injection script.
- CSS brace balance is `0`.
- The page returns HTTP 200 from the local server.
