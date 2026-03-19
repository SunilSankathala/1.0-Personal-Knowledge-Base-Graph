# Knowledge Graph - Assignment 1

A personal knowledge base graph viewer built as a single HTML file.

## How to Run

### Option 1: Direct Browser (Simplest)
Just double-click `knowledge-graph.html` and open it in any browser.

### Option 2: Local Server (Recommended)
```bash
npx serve .
# Then open http://localhost:3000
```

## Features
- Interactive graph canvas with physics simulation
- Card-style nodes with title, note, degree badge
- Curved edges with relationship labels and animated particles
- 3 layout modes: Force, Radial, Tree
- Full CRUD: add/edit/delete nodes and edges
- localStorage persistence (survives page refresh)
- Search bar (press `/` to focus)
- Minimap, zoom controls, fit-to-screen
- Drag nodes to reposition
- Right panel with node detail editing
- Highlighted connected nodes on selection

## Tech Stack
- Vanilla HTML5 + CSS3 + JavaScript (Canvas API)
- No dependencies, no build step required

## Assignment Requirements Covered
- Graph view with directed edges and relationship labels
- Node interaction with detail panel (click to select, edit inline)
- CRUD: add node, add edge, delete node (removes edges), delete edge
- localStorage persistence
- Stretch goals: drag reposition, connected node highlighting, animated particles

## File Structure
```
knowledge-graph.html   ← Complete app (open this)
README.md              ← This file
```

## Author
Sunil — Internship Assignment, CloudMotiv IT Technologies
