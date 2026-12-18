# VizMod for Desmos — Side Panel Manual (v0.5801)

A quick reference for every bar, button, toggle, and menu in the Chrome side panel.

---

## 1. Top Bar
- **Status dot + version badge (`v0.5801`)**: Shows connection state to the active Desmos tab.
- **Undo / Redo** (`↶` / `↷`): Steps backward/forward through graph changes made by the panel.
- **🖼 (Add image)**: Opens the image dialog to add an image expression from a URL, clipboard paste (`⌘V`), or file.
- **Guide** (`?` shortcut): Toggles the quick VizMod cheat-sheet drawer below the input box.
- **Full ↗**: Opens the full VizMod Syntax Guide in a new browser tab.
- **☰ (Menu)**: Switches between **Workspace**, **Recipes**, **Notebook** (visible on `desmos.com/notebook` pages), **Lint**, **Settings**, and **Legacy** (old 2D Build & Old Function Library).

---

## 2. Tab Status & Local Graphs Bar
- **Tab badge + Copy link**: Shows the current Desmos page type/ID and copies its share or `/view` link.
- **Local graphs (`host`)…**: Lists `.json` files in `graphs/` from whichever Mac is set in **☰ → Settings → Remote Agent & Live Bridge → Bridge URL** (`this Mac` when set to `Local (127.0.0.1)` with `npm run live` running here, or `m1air` when set to Tailscale). Hover the dropdown to see the exact URL.
  - By default, if the current tab is already a saved Desmos URL, loading opens a **fresh blank tab** so you don't accidentally overwrite your saved doc.
- **File…**: Opens Finder directly on **this Mac** to load any `.json` graph or Notebook file (e.g. `~/desmos-copilot/graphs/*.json`) — works with **no bridge and no `npm run live`**.
- **Versions…**: Appears when a graph selected from `Local graphs` has archived versions; lets you roll back to an earlier snapshot.
- **Clean file** *(checkbox, appears when a `Local graphs` file is selected)*: When checked, **Save to Desmos** publishes the untouched `.json` file from `graphs/` (keeping tickers/sliders at `0` even if you played with the tab).
- **Replace current** *(checkbox)*: When checked, loading via `Local graphs…` or `File…` replaces the **current** Desmos tab (keeping its URL) instead of opening a fresh blank tab. Use this when you want to overwrite an existing Desmos URL and hit **Save** in Desmos.
- **filename…** *(text box)*: Name used by **Save local** and **Save to Desmos**.
- **Save local**: Saves the current Desmos state to `graphs/<filename>.json` (and archives a version).
- **Save to Desmos**: Opens a fresh blank Desmos tab and saves a brand-new copy under `<filename>` (never overwrites).

---

## 3. Workspace (Main View)
- **Target cell** *(Notebook pages only)*: Chooses which **2D graph cell** in the Notebook VizMod will edit.
- **Input box**: Type VizMod script or plain English.
  - `⌘/Ctrl + Enter`: Send to the active target.
  - `⌘/Ctrl + /`: Cycle target (**VizMod** → **Ask** → **Log**).
- **Target pills**:
  - **VizMod**: Compiles/builds into the current 2D graph (or selected Notebook 2D graph cell).
  - **Ask**: Answers questions about the current graph or full Notebook without editing it.
  - **Log**: Opens the **Agent** & **Log & Notes** drawer.
- **Compare** *(when enabled in Settings)*: Sends VizMod requests to comparison models in parallel.
- **🎙 (Mic)**: Dictates into the input box using Chrome speech recognition.
- **+ Graph**: Opens a blank Desmos graph in a new tab and connects.
- **Send ⌘↵** / **Stop** / **Clear**: Sends the input, stops an in-flight request, or clears the box and output.

### VizMod Pane
- **Sync Notes ⌘↵**: Compiles all `: ` Notes in Desmos's left expression list (`⌘/Ctrl + Enter` inside Desmos also triggers this).
- **Receipt card**: Shows what VizMod read, said, any disambiguation choices, and the lines written, plus **+ note**.
- **Scene (read-only)**:
  - **Refresh scene**: Decompiles the current graph into readable VizMod.
  - **Load into box**: Copies the decompiled VizMod script into the input box for editing.
- **Model conversation**: Expandable raw request/reply log with **Copy conversation**.

### Ask Pane
- **Send to VizMod**: Copies the last Q&A into the input box for VizMod.
- **New thread**: Clears the Ask conversation.
- **+ note**: Saves a note to the session log.

---

## 4. Log & Agent Drawer (`Log` pill)
Two tabs at the top: **Agent** and **Log & Notes**.

### Agent Tab
- **Target (`agy`)**: Selects which `tmux` agent window on your bridge to wake.
- **Mode (`Desmos only` / `Code mode`)**: `Desmos only` blocks repo code edits; `Code mode` allows code edits.
- **↻**: Refreshes bridge connection status and replies.
- **Send**: Wakes the `tmux` agent with your message.
- **Include screen + Desmos**: Attaches a screenshot and the current Desmos state.
- **Auto-load graph**: Automatically loads a graph/notebook file named in an agent reply.

### Log & Notes Tab
- **Save note** + **Tags (`Note`, `Bug`, `Idea`, `UI`, `Good`)**: Saves a note to the session log (and syncs to the bridge) without waking `agy`.
- **Record all builds**: Streams every VizMod build, Undo, and error to `logs/live/` on the bridge (resets to off on panel restart).
- **Snap**: Saves a screenshot + state snapshot to `logs/live/` without waking an agent.
- **Export & session options**: Start a **New session**, **Copy MD**, **Download MD**, **Download JSON**, or **Clear log**.

---

## 5. Menu Tabs (`☰`)
- **Recipes**: Reusable constructions (**+ Teach**, **Top / Recent / A–Z** sort, **Export / Import / Clear**, **New blank graph**).
- **Notebook** *(Notebook pages only)*:
  - **Refresh** / **Copy map**: Reads the Notebook structure and linked variables.
  - **Linked variables / Sliders / Could be linked / Check**: Shows shared tokens, sliders, unlinked duplicates, and issues.
  - **Learn a control**: **Take snapshot** → change one thing in Desmos → **What changed?** → **Copy finding**.
- **Lint**: **Run lint** checks the current graph for common issues (**Re-run when the graph changes**).
- **Settings**:
  - **Endpoint & Model**: Presets for **Reef (Tailscale)**, **Reef (Home LAN)**, **Splash direct**, **Home LAN fallback**, **List models**, **API key**, **JSON mode**, **Model thinking**, **Insert new lines**, **Max repair rounds**.
  - **Remote Agent & Live Bridge**: Bridge URL presets (**Local**, **m1air Tailscale**) and **Bridge token**.
  - **Compare models**: Configure parallel comparison models.
  - **Save / Test connection**: Saves settings and tests the model endpoint.
  - **Graph JSON**: **Copy JSON** / **Load JSON** (paste raw Desmos JSON to replace the current graph).
  - **Session log & notes** / **Captured test cases**: Export or clear logs and saved Build test cases.
