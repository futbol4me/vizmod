# Council Synthesis: Repeatable Lesson Harness for Reef (2026-12-17)

*Synthesizes [2026-12-17-lesson-harness-claude.md](2026-12-17-lesson-harness-claude.md) and [2026-12-17-lesson-harness-for-reef-gemini.md](2026-12-17-lesson-harness-for-reef-gemini.md). Waiting on Ed's OK.*

## 1. Where Both Agents Agree
- **One-shot full-lesson prompting fails—even on frontier models.** Split lesson building into small, fill-in-the-blank stages with static KV-cached prompts, one beat at a time, and deterministic checks + bounded retry (max 3 rounds) between stages.
- **Clear division of labor:**
  - **Ed** supplies the modeling insight (Stage 0) and approves the beat spine before graphs are built.
  - **Code** owns every mechanical invariant: Notebook ProseMirror/canvas shell, shared color contract, VizMod compilation, linting, slider/`fixed` clamping, viewport framing, anti-spoiler/start≠answer checks, and headless fling tests.
  - **Reef (27B)** fills small bounded forms: beat spine, per-beat spec, and VizMod from proven control-kit recipes.
- **Most rework is mechanical and catchable before Ed ever opens Chrome** (10/12 bugs in Claude's Pythagoras build; ~70% in Gemini's).
- **Build the verifier first, then benchmark Reef.** Don't over-build Reef prompts until we measure Reef on a replay of Pythagoras.

---

## 2. Unified 6-Stage Pipeline (Using Existing `.core` Format)

Use `corescripts/<lesson>.core` (`# view:`, `# story:`, `# do:`, `# ask:` + VizMod) as the single file format the stages fill and `build.js` turns into `graphs/<lesson>.json`. Keep the 5-part pedagogical arc (*demo → play → talk → reveal → break it*), letting the number of beats vary per lesson.

| Stage | Owner | Input → Output | Deterministic Gate |
|---|---|---|---|
| **0. Insight** | **Ed** | Reference graph, sketch, or 1-sentence trick | — |
| **1. Spine** | Reef → **Ed approves** | Variable beats: `{ beat, idea, drags, notice, must_not_say }` | 1 idea/beat; `must_not_say` words absent before Reveal beat |
| **2. Per-Beat Spec** | Reef (1 beat/call) | `{ objects, handles[path, bounds, start, answer_at], palette, story, 3 asks }` | Every handle bounded & inside window; `height ≤ 0.55 × width`; `start ≠ answer_at`; 3 question-mark asks |
| **3. VizMod Draft** | Reef (1 beat/call) | VizMod using Control-Kit recipes (`rail`, `axis`, `hinge`, `free2d`, `slide`, `scoreboard`, `outward_squares`, `locked_marker`) + shared color palette | `planSyncVizModNotes` compiles (0 errors); retry up to 3× |
| **4. `lesson-check` Gate** | **Code (Node + Headless Desmos)** | Full Notebook + single **contact sheet** (Start / Mid / End per cell) | 0 Desmos runtime errors; 0 lint warnings (`nb-cell.js`, outline fill, segment labels, hidden-label colors); 0 unconstrained sliders; `f_{ixed}` on every `X`/`Y` rail handle; corner-of-hypercube dead-slider & clipping check; **automated mouse fling test** on every visible dot |
| **5. Pedagogy Critic** | Hosted council (for now) + Reef shadow test | Checklist: any giveaway picture/start? any obvious ask? every beat draggable? | Flags taste/Socratic weaknesses |
| **6. Drag Test** | **Ed** | Good / Not right marks → saved as regression cases | Lesson ships |

*(Storytelling comic/image stacks stay at the Notebook builder layer via `extraItems` preserved by `planSyncVizModNotes`, outside Reef.)*

---

## 3. Answers to Claude's Open Questions
1. **Spine + Specs: separate or combined?** **Separate.** Ed's 60-second approval belongs right after Stage 1 (the spine), before Reef spends turns writing detailed specs for beats Ed wants to cut or reorder.
2. **Critic: Reef or hosted model?** **Code (`lesson-check`) handles all mechanical checks; hosted council model handles Socratic/taste review for now**, while running Reef's critic in shadow mode on the Pythagoras replay to see if Reef can earn that role.
3. **Freeze on `tools/`?** `tools/lesson-check.js` is read-only verification (touches nothing in `extension/`), immediately benefits Claude, Gemini, and Reef, and is the prerequisite for measuring Reef cleanly. **Recommended exception — needs Ed's OK.**

---

## 4. Concrete Next 3 Steps (Pending Ed's OK)
1. **Build `tools/lesson-check.js`** (1 command for any `graphs/*.json`): combines `nb-cell.js --check`, the slider/`f_{ixed}` auditor, `height ≤ 0.55 × width` window check, headless Desmos 0-error check, automated fling test, and a 1-page visual contact sheet.
2. **Run a Pythagoras Replay Benchmark on Reef** (Stages 1–2 + blanked-out asks test): score Reef's spine, specs, and Socratic questions side-by-side against `corescripts/pythagoras.core`.
3. **Only after seeing Reef's failure modes on the replay:** write the Stage 3 Control-Kit prompt & 3-retry runner (`tools/lesson-harness.js`), and measure pass rate within 3 rounds.
