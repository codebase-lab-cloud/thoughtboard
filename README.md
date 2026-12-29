# ThoughtBoard — Sketch & Mindmap Studio

A fast, Excalidraw-style sketchy whiteboard, mindmap, and diagram studio that runs right in your browser (desktop & mobile PWA) with **private GitHub repo JSON sync**.

## Live App
- https://codebase-lab-cloud.github.io/upskilling/ *(or `/thoughtboard/` once renamed in GitHub Settings)*

## Features
- **Sketchy & Clean Modes**: True hand-drawn double-pass lines, bowed strokes, corner overshoot, and diagonal **hachure fills** (plus Clean mode and Solid fill toggle).
- **Drawing Tools**: Select / Marquee Multi-Select (`1`/`V`), Rectangle (`2`/`R`), Dotted Frame (`F`), Ellipse (`3`/`O`), Diamond (`4`/`D`), Arrow (`5`/`A`), Line (`6`/`L`), Freehand Pen (`7`/`P`), Direct-on-Canvas Text (`8`/`T`), Sticky Notes (`N`), and Eraser (`9`/`E`).
- **Quick-Connect Hover Arrows**: Hover over any shape, icon, sticky note, or table to drag out anchored arrows directly from any edge.
- **Interactive Chart & Table Builders**: Create custom **Flowcharts**, **Hierarchical Charts**, **Treemaps**, **Dendrograms**, and editable **Tables** with your own data.
- **16 Data & Flowchart Vector Icons**: Database, Server, Cloud, API, User, Document, Storage, Pipeline, Analytics, Auth, Queue, Filter, Warehouse, Stream, ML Model, and Dashboard.
- **Pages & Collapsible Folders**: Organize boards into folders/groups with in-app modals (rename, duplicate, move, delete).
- **Links & Formatting**: Attach clickable URLs to any element, format text (size, bold, italic, alignment) in the unified properties panel, `Shift + Scroll` to pan horizontally, `Ctrl+C`/`V`/`Z`/`Y`/`A`/`D`.
- **Private GitHub Repo Sync (`web-hub`)**: Stores all pages and folders in `thoughtboard-data.json` inside your private `codebase-lab-cloud/web-hub` repository using a **memory-only** fine-grained PAT (`Contents: Read & write`), replicating `trackr`'s sync architecture.
- **Mobile & PWA Ready**: Responsive layouts, safe-area insets, mobile Style drawer, two-finger pinch-to-zoom, and custom ThoughtBoard icons.
