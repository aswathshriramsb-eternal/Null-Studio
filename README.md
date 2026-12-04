# NullStudio

An offline- group canvas and runnable workflow studio. Built with TypeScript, HTML5 Canvas 2D (`SpatialGrid`), Yjs CRDTs and Node.js WebSocket storage.

[![CRDT Acceptance Tests](https://img.shields.io/badge/CRDT%20Tests-7%2F7%20Passed-brightgreen)](tests/crdt/acceptance.test.js)

[![Feature Tests](https://img.shields.io/badge/Feature%20Tests-6%2F6%20Passed-brightgreen)](tests/features_test.js)

[![Scale Benchmark](https://img.shields.io/badge/10%2C000%20Objects-0.10ms%20Query-blue)](tests/benchmark_scale.js)

[![PWA](https://img.shields.io/badge/PWA-Offline%20Ready-informational)](manifest.json)

---

## Main Features

### 1. Live. Offline CRDTs

- **Yjs as One Source of Truth**: Every client ends up with the state. This works through the `y-websocket` relay, the optional `y-webrtc` peer-to-peer link and `y-indexeddb` for use in the browser.

- **Text Merging Down to the Letter**: When two people type in the note at once, the edits blend letter by letter using `Y.Text`.

- **Undo/Redo That Stays Yours**: `Ctrl+Z` and `Ctrl+Y` roll back or replay your own local changes (`LOCAL_ORIGIN`). Peoples work is left alone.

- **Conflict Badges You Can Click**: When simple values clash (`x`, `y`, `width`, `height`, `color`), you see which one won and which one lost. One click brings the value back.

- **Working Together & Testing It**: See cursors of peers, comment threads on each object, capped voting rounds with ranked results, task assignments, a two-client view (`Alice` & `Bob`) and a simulation with 1,000 workers running at once.

### 2. Visual Workflow Automation (DAG Engine)

- **Runs in Order**: Connected canvas nodes run in order using Kahns algorithm. Cycles are caught.

- **Dry-Run vs. Live HTTP**: Dry-run checks the graph order and payloads on your machine. Live mode sends the HTTP/webhook steps out.

- **Chaos Mode & Dead-Letter Queue (DLQ)**: You can force failures to test error handling. Then look at the failed payloads. Replay steps from the DLQ drawer.

- **Build Workflows With Plain Words**: Type a prompt. Get a connected multi-step pipeline.

### 3. Canvas Synthesis (Local-First)

- **Board Summarizer**: Gives you a summary: key points, decisions, action items, risks and next steps. Exports as Markdown.

- **Mind Map Generator**: Builds radial mind maps. Places the connectors for you.

- **Semantic Clustering & Duplicate Detection**: Groups related notes by how similar their words are. Flags near-duplicates so you can merge them.

- **Task Extraction**: Turns board notes into Kanban tasks you can assign, after you review them.

### 4. Diagramming, Templates & Export

- **Canvas Tools**: Marquee multi-select, align and distribute, 8-point resize, rotation, snap-to-grid, smart alignment guides and /elbow/curved connectors.

- **13 Built-In Templates**: Brainstorming, SWOT, Business Model Canvas, Kanban, User Journey, Mind Map, Decision Flowchart, System Architecture, Roadmap, Sprint Planning, Incident Response, Onboarding and Payment Flow.

- **Presentation Mode**: Fullscreen slides with camera moves, a slide counter and speaker notes.

- **6 Export Formats**: High-Res PNG, Vector SVG, Printable PDF, Markdown Notes, Schema v2 JSON (with import) and Tasks CSV.

### 5. Spatial Rendering & Server Persistence

- **2D Spatial Grid**: Viewport frustum culling (`SpatialGrid`) works together with a dot grid, a minimap and a live telemetry HUD (frame rate, frame time, total/visible/culled counts).

- **Durable Server Backups**: Append-.bin` update journals with snapshot compaction in `./data/backups/`, plus query-token RBAC (`editor` vs. `Viewer`).

---

## Quick Start

### Prerequisites

- Node.js v18+

- npm v9+

### 1.. Install

```bash

git clone https://github.com/Krishnacymk/nullstudio.git

cd nullstudio

npm install

```

### 2. Configure Environment (Optional)

```bash

cp.env.example.env

# Optional: set GEMINI_API_KEY, PORT, DATA_DIR or webhook URLs

```

### 3. Run Locally

```bash

# Development client (Vite, http://localhost:5173):

npm run dev

# Build production bundle and start the WebSocket relay + app server (http://localhost:3000):

npm run build

npm run start

```

---

## Automated Tests & Benchmarks

```bash

# CRDT 7-case acceptance suite

npm test

# Feature & integration suite (6 cases)

npm run test:features

# 10,000-object grid & CRDT benchmark

npm run test:scale

# Additional suites

npm run test:fuzz

npm run test:load

npm run test:1000

# Run full test suite

npm run test:all

```

---

## Keyboard Shortcuts

| Shortcut | Action |

| :--- | :--- |

| `V` | Select & marquee tool |

| `N` | Sticky note |

| `R` | Box / rectangle |

| `C` Circle |

| `T` | Text |

| `L` | Connector arrow |

| `F` | Presentation slide frame |

H` / `Space + Drag` | Pan camera |

| `0` | Fit content to screen |

| `Wheel` | Zoom in / out

| `Ctrl+Z` / `Cmd+Z` | Isolated undo |

| `Ctrl+Y` / `Cmd+Y` | Redo |

| `Ctrl+D` / `Cmd+D` | Duplicate selected |

| `Ctrl+G` / `Ctrl+Shift+G` | Group / ungroup selected |

| `Ctrl+A` / `Cmd+A` | Select all |

| `Delete` / `Backspace` | Delete selected

| `Escape` | Clear selection / exit presentation |

---

## Scale Benchmark (`npm run test:scale`)

Measured locally via `node tests/benchmark_scale.js`:

| Object Count | CRDT Insertion | Viewport Query Time | Serialized Update Size |

| :--- | :--- | :--- | :---

| **500** | 24 ms 0.273 ms | 102.4 KB |

| **1,000** 30 ms | 0.139 ms | 206.5 KB |

| **5,000** 133 ms | 0.080 ms | 1,080.6 KB |

| **10,000** 183 ms | **0.099 ms** | 2,177.6 KB |
