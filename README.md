# Canvas Mood Board

An infinite canvas for collecting ideas, built with React 19, TypeScript and React Flow (`@xyflow/react`).

## Features

- Node types for text, notes, links, images, video, embedded pages, Markdown, documents and sketches
- Drag and drop from a sidebar, resizable nodes, deletable connections
- Paste URLs, images or text straight onto the canvas
- Save and load the board as JSON
- Minimap, zoom and pan

Link previews are fetched through the public `api.allorigins.win` proxy. It receives the full link URL, including query parameters and fragments, so don't add links that contain private tokens.

**Known limitation:** edits made inside text and sticky-note nodes are not included in the JSON export and are lost on reload.

## Shortcuts

| Keys | Action |
| --- | --- |
| Ctrl+V | Paste from clipboard |
| Ctrl+S | Export board to JSON |
| Ctrl+O | Import board from JSON |

## Run locally

Requires Node.js 20.19+ or 22.12+.

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```
