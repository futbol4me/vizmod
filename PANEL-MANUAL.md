# VizMod for Desmos — Side Panel Manual (v0.6404)

A quick reference for every bar, button, toggle, and menu in the Chrome side panel.
You can also open this live beside Desmos via **Help ▾ → Buttons & Save Guide ↗**.

---

## The Three Save Buttons

| Button | Where it is | What it does | Link |
|---|---|---|---|
| **Save** | Desmos page (top bar) | Overwrites the open Desmos graph or notebook | Same link — **updates your website** |
| **Save to `<name>` / Save as…** | Our panel | Writes `graphs/<name>.json` on your Mac (archives a version) | Local file only |
| **Save new copy ↗** | Our panel | Opens a fresh blank Desmos tab and saves a brand-new cloud copy | Brand-new link — **never updates an old website link** |

### Common Jobs

- **Update a lesson on the website:** Open the lesson's own Desmos page (signed in) → check **Replace current** → pick the file and click **Load** → check how it looks *(don't drag; if it has an auto-playing intro, click **Load** once more right before Save)* → click **Save** on the Desmos page.
- **Put a new lesson on Desmos:** Select the file in `Local graphs…` → leave **Clean file** checked → click **Save new copy ↗** (link is copied automatically).
- **Keep a copy on this Mac:** Click **Save to `<name>`** (or **Save as…** for a new filename).
- **Go back to an older version:** Pick the file in `Local graphs…` → pick an older snapshot in **Versions…**.

---

## 1. Top Bar
- **Status dot + version badge (`v0.6404`)**: Shows connection state to the active Desmos tab.
- **Undo / Redo** (`↶` / `↷`): Steps backward/forward through graph changes made by the panel.
- **🖼 (Add image)**: Opens the image dialog to add an image expression from a URL, clipboard paste (`⌘V`), or file.
- **Help ▾**:
  - **Buttons & Save Guide ↗**: Pops out a small window beside Desmos explaining the 4 jobs and every panel button.
  - **VizMod Quick Card (`?`)**: Toggles the searchable VizMod cheat-sheet drawer inside the panel.
  - **Full VizMod Manual ↗**: Opens the full VizMod Syntax Guide (`core-guide.html`) in a new browser tab.
- **☰ (Menu)**: Switches between **Workspace**, **Recipes**, **Notebook** (visible on `desmos.com/notebook` pages), **Lint**, **Settings**, and **Legacy** (old 2D Build & Old Function Library).

---

## 2. Tab Status & Local Graphs Bar
- **Tab badge + Copy link**: Shows the current Desmos page type/ID and copies its share or `/view` link.
- **Local graphs (`host`)…**: Lists `.json` files in `graphs/` from whichever Mac is set in **☰ → Settings → Bridge URL**. Picking a name only selects it; click **Load** to open.
- **Load**: Opens the selected file (in a fresh blank tab by default so you don't overwrite your open Desmos doc).
- **File…**: Opens Finder on **this Mac** to load any `.json` graph or Notebook file — works even when `npm run live` is off.
- **Versions…**: Appears when the selected file has archived versions in `graphs/history/`; lets you roll back.
- **Clean file** *(checkbox)*: When checked, **Save new copy ↗** publishes the untouched `.json` file from `graphs/` instead of the live tab you dragged. *(Note: on a Notebook with a playing intro, Desmos can still tick briefly before Save finishes.)*
- **Replace current** *(checkbox)*: When checked, **Load** and **File…** replace the **current** Desmos tab (keeping its URL) instead of opening a fresh blank tab. Asks first if you have unsaved edits.
- **Save to `<name>` / Save as…**: Saves the current tab to its bound file in `graphs/<name>.json` (or prompts for a new filename if unbound) and archives a numbered version.
- **Save new copy ↗**: Opens a fresh blank Desmos tab and saves a brand-new copy on `desmos.com` (never overwrites an existing link).

---

## 3. Workspace (Main View)
- **Target cell** *(Notebook pages only)*: Chooses which **2D graph cell** in the Notebook VizMod will edit.
- **Input box**: Type VizMod script or plain English (`⌘/Ctrl + Enter` sends; `⌘/Ctrl + /` cycles **VizMod** → **Ask** → **Log**).
- **Target pills**:
  - **VizMod**: Compiles VizMod script in 0 ms or translates plain English via Reef into the active 2D graph (or chosen Notebook graph cell).
  - **Ask**: Answers questions about the current graph or full Notebook without editing it.
  - **Log**: Opens the **Agent** (`agy`/`claude` over tmux bridge) & **Log & Notes** drawer.
- **Sync Notes `⌘↵`** *(2D graphs)*: Compiles every `: ` VizMod note in Desmos's left expression list.
- **Refresh scene / Load into box**: Reads the current graph back into the read-only Scene summary or copies its VizMod script into the input box.
