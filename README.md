# Canvas Mood Board

An infinite canvas for collecting ideas, built with React 19, TypeScript and React Flow (`@xyflow/react`).

## Features

- Node types for text, notes, links, images, video, embedded pages, Markdown, documents and sketches
- Drag and drop from a sidebar, resizable nodes, deletable connections
- Paste URLs, images or text straight onto the canvas
- Save and load the board as JSON
- Minimap, zoom and pan

Link previews are fetched through the public `api.allorigins.win` proxy.

## Shortcuts

| Keys | Action |
| --- | --- |
| Ctrl+V | Paste from clipboard |
| Ctrl+S | Export board to JSON |
| Ctrl+O | Import board from JSON |

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```
