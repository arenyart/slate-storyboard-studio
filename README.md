# Slate — Storyboard & Screenplay Studio (Clean Offline Edition)

A lightweight, **100% offline** standalone storyboard drawing and Hollywood-standard screenplay studio—starting from a clean blank canvas with zero preloaded demo content and zero external network dependencies.

## Quick Start
1. Unzip `slate-storyboard-studio-clean.zip`.
2. Double-click `index.html` to open it in any modern desktop browser (Chrome, Safari, Firefox, or Edge) — **no internet connection, build step, or server required**.
3. Your work, custom panel sizes, and theme choice save automatically to your browser's `localStorage`. Use **File → Save Project Backup (.json)** for portable backups.

## Features
- **100% Offline & Self-Contained**: All Tailwind CSS styles are precompiled and embedded directly in `index.html` for instant startup with zero CDN requests.
- **Multi-Layer Drawing Canvas & Tablet Support**:
  - **Brushes**: Seam-free Ink Pen (`B`), Bristol-Paper Graphite Pencil (`P`), Copic Chisel Marker (`M`), Soft Airbrush (`S`), and Eraser (`E`) with full Wacom/Apple Pencil hardware pressure, tilt shading, palm rejection, and barrel eraser support.
  - **Selections & Masks**: Rect Select (`V`) and Freehand Lasso (`W`) let you **paint strictly inside** the selection (with Fill, Invert `Ctrl+Shift+I`, Clear `Del`, and Deselect `Esc`/`Ctrl+D`) or drag/scale corners to **Cut & Move**.
  - **Shapes, Fill & Rich Text**: Line (`L`, `Shift` for 45°), Rect (`R`), Ellipse (`O`), Camera Arrow (`A`), Flood Fill (`G`), and multi-line Canvas Text (`T` — 5 fonts, sizes 14–120px, bold/italic, alignment, dark/light backdrop).
  - **Precision Controls & Navigation**: Type exact brush Size (`1–100`) and Opacity (`1–100%`), zoom (`25%–500%`) with scroll wheel or `Ctrl` + Wacom middle-button drag, and pan with Wacom pen middle-button (hover or click-and-tap), `Space+Drag`, or Hand (`H`).
  - **Layers & Guides**: 3 layers (**Rough**, **Tone**, **Ink**), Rule of Thirds, Center Axis & Crosshair, Action/Title Safe (on by default), Onion Skinning, reference image import, and 20-step per-shot Undo/Redo (`Ctrl/Cmd+Z`).
- **Drag-to-Reorder & Resizable Workspace**: Horizontal mouse-wheel scrolling in the Shot Timeline, drag-to-reorder shots in both Timeline and Board Overview, and resizable panel dividers (double-click any divider to reset).
- **Paginated Hollywood Screenplay Editor**: Automatic 54-line US Letter pages (~1 min/page) with Page 2+ numbering, orphan/widow protection, live page-eighths & runtime readout, full element shortcuts (`Tab`, `Enter`, `Ctrl/Cmd+1–7`), `+ Beat` snippets, Title Page editor, and bidirectional shot linking.
- **Unified File Menu, Animatic & 3-Way Themes**: Open/save `.json` projects, import/export `.fountain` screenplays, export `.png` frames, print/save paginated PDF Screenplays or 2×3 Storyboard Sheets, preview timing in the **Animatic** player, and switch between **Adobe Dark**, **Studio Grey**, and **Light** themes.
