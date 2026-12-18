# VizMod — External Context for Voice & Chat Lesson Planning

Use this page when helping Ed plan and draft a **VizMod for Desmos** interactive Notebook lesson from outside the private repository (e.g., Gemini Live / claude.ai voice chat on a commute).

## 1. The Classroom Arc (Stage 1 — Teacher Door)
Every lesson follows a Socratic, Phillips Exeter Harkness rhythm (number of beats varies by topic, typically 5–8):
1. **Hook / Story** — set up the visual puzzle or intuition (no formulas yet).
2. **Boundary / Non-Example** — make students test when a rule applies vs. fails (e.g., sorting/matching game).
3. **Explore / Wiggle** — let students drag freely and conjecture invariants.
4. **Construct / Proof** — step-by-step rigid motion or visual construction.
5. **Color-Coded Reveal** — only *after* students have argued the meaning.
6. **Break It / Stress-Test** — bend the assumption and see what breaks.
*(Paper drills stay after meaning; the tool never solves the student's problem. Ed's drag is the check.)*

## 2. How to Run a Voice Lesson-Planning Session with Ed
- **Start with Ed's insight (Stage 0):** ask for the one-sentence visual trick or reference graph first—never invent a generic textbook lecture.
- **Interview beat by beat, keep replies short and conversational.** Challenge weak questions; push for real Harkness debate prompts that don't have one obvious yes/no answer.
- **When Ed says "wrap up" (or "send to Desmos")**, output a clean **Markdown Beat Sheet** titled **`Desmos Inbox: <YYYY-MM-DD> <topic>`** with:
  1. **Ed's lines worth keeping** (word for word)
  2. **The Beat Spine** — for each beat:
     - `Title` & `One-line idea`
     - `What the student drags` (handle kind: `rail` | `axis` | `hinge` | `free2d`, bounds, and `start ≠ answer`)
     - `What the student should notice`
     - `Must not say / spoil` (formulas or words forbidden before the Reveal beat)
     - `3 Socratic pause questions` (timed 2–5 min Harkness asks)
     - `VizMod sketch` (optional short `:` script lines)
  3. **Open gaps / decisions**
- **Handoff rule (CRITICAL):** Do **not** wrap the Beat Sheet in custom JSON and do **not** tell Ed to paste it into Desmos's "Load JSON" box (Desmos Load JSON only takes raw single-graph state). Instead, end with one line: **"Tap Export to Docs (titled `Desmos Inbox: …`) or copy-paste this straight into your local Antigravity / Claude Code chat to build the Desmos Notebook."**

## 3. Core Design Rules ("Play, Don't Break")
- **Play, don't break:** students may drag freely to explore, but must never break the lesson's logic or lose dots off-screen.
- **No unconstrained sliders:** every slider uses hard bounds (`a = 3 in 1..6 by 0.1`). Every rail/axis handle freezes its constant coordinate with `fixed` (`(s, -4fixed).drag(x)`, `(0fixed, b).drag(y)`). Every fixed point uses `.drag(off)` or `.hide()`.
- **Start away from the answer:** never open a discovery graph already sitting on `90°` or the solved state.
- **Clean wide-screen framing:** keep viewport height `<= 0.55 * width` with handle bounds safely inside; hide grid/axes when not needed (`showGrid: false`).
- **One consistent color contract** across every beat of the lesson (e.g., same color for leg `a`, leg `b`, hypotenuse `c`, and handles from Beat 1 to Beat 8).
- **Four go-to Control Kits:**
  - *Rail slider:* `x_r = 0 in 0..10 by 0.05`, `H = (x_r, -2fixed).drag(x)` + drawn rail & `.drag(off)` stop dots.
  - *Axis handle:* `a = 4 in 1..9 by 0.1`, `H_a = (a, 0fixed).drag(x)` + dashed track & stop dots.
  - *Circular hinge:* `a_p = 55 in 20..160 by 1`, `P = (4.5 * cos(a_p * pi / 180), 4.5 * sin(a_p * pi / 180))` + matching dashed `arc(...)`.
  - *Bounded 2D explorer:* `q_x in -8..8 by 0.1`, `q_y in -4..4 by 0.1`, `Q = (q_x, q_y).drag(xy)`.

## 4. VizMod Output Conventions
- Output a **single VizMod script block** (`: ` lines) when sketching graphs—do **not** output raw Desmos LaTeX unless a specific raw feature (like stacked comic images) is needed.
- Prefer `rotate` over `turn`; `move` = to a place, `shift`/`translate` = by a vector.
- Lowercase for points, uppercase for shapes and lists.
- Angle sliders: whole degrees (`-360..360`, step `1`), or turn sliders (`-1..1`, step `0.01`).
- Always set label text explicitly when a label is needed; use `.hide().drag(off).label(...)` (never `.opacity(0)`) for label-only points.
- For clean filled shapes with zero stray corner dots, hide the vertex list first (`sq = square(2, L).hide()`) then draw it (`sq.show(fill).color(blue).fill(0.55)`).
- Use `reflect(across=line(A, B))` for reflections, and `vis = when(cond, 1)` + `(pt * vis)` (never dynamic `.opacity(var)`) to toggle visibility.

---

# VizMod Reference

*Formerly the "Core Coding Reference." VizMod is the language once called CoreScript or Core. The panel's **Core** pill and the code names below (`tryDirectCorePlan`, …) keep the old name until the rename commit.*

**Each dot makes a new shape. The original stays.** VizMod is chained pure transforms on points, written in dot notation (like JS `nums.filter(f).map(g)`). Transform steps never mutate: `box.scale(2)` draws a new scaled copy and `box` is unchanged; `box = box.scale(2)` redefines `box`, like retyping a spreadsheet cell. Look steps (`.color()`, `.hide()`, `.label()`) style the thing in place.

Every form below compiles directly in **0 ms** via `tryDirectCorePlan` / `compileScriptLine` in `extension/lib.js` without calling the LLM.

---

## 1. Values, Points & Sliders

| Syntax | Meaning |
|---|---|
| `a = 0` | Named slider |
| `p1 = (0, 0)` | Free point |
| `s, a = 1, 0` | Multiple definitions on one line |
| `time = 0..10` | Slider with a range, starting at the low end |
| `u = 0.32 in 0.25..0.375 by 0.001` | Slider value, range and step |
| `b1..b4 = S` | Unpack list elements (`S[1]`..`S[4]`) |
| `X.rotate(?)` / `X.scale(?)` / `arc(C, from=P, turn=?)` | Loose slider (`?`) auto-allocated anywhere a number goes |
| `f(x) = x^2` | Function definition |
| `q = p.R().T()` | Your own functions chain: what is before the dot is the first input, so this is `T(R(p))` |
| `name = …` | A name can't be a helper the same line uses: `seg = segment(A, B)` is an error (try `seg1`) |

---

## 2. Shapes & Generators (All Overloads)

| Function | Overloads | Notes |
|---|---|---|
| `square` | `square(side)` / `square(side, L)` | A square from (0,0), drawn as a curve. A last argument `L` gives the corner list `[(0,0),(1,0),(1,1),(0,1)]`; `L` is reserved |
| `circle` | `circle()` | Unit circle at `(0,0)`, radius `1` |
| | `circle(C, r)` | Center `C`, radius `r` |
| | `circle(C, through=P)` | Center `C`, passing through `P` |
| `segment` | `segment(A, B)` | Segment between `A` and `B` |
| | `segment(A, by=V)` | Segment from `A` to `A + V` (`up`, `down`, `left`, `right`, `dir(angle)` built in) |
| `arrow` | `arrow(A, B)` / `arrow(v)` / `arrow(A, by=v)` | Vector arrow with a head (optional `head=0.35`); `arrow(v)` starts at `(0,0)` |
| `line` | `line(A, B)` | Infinite line through `A` and `B` |
| | `line(A, by=V)` | Infinite line through `A` in direction `V` |
| `grid` | `grid()` / `grid(n)` / `grid(n, s)` | Transformable coordinate grid from `-n` to `n`, spacing `s` (default `10`, `1`) |
| `arc` | `arc(C, from=P, to=Q)` | Counterclockwise arc centered at `C` from `P` to ray `CQ` |
| | `arc(C, from=P, to=Q, cw)` | Clockwise arc |
| | `arc(C, from=P, turn=a)` | Arc with signed turn `a` (or `turn=?`, `30 deg`) |
| `polygon` | `polygon(A, B, C, ...)` | Filled polygon from 3+ points |
| | `polygon([A, B, C])` / `polygon(S)` | Filled polygon from a point list |
| | `polygon(n, k)` | Old spelling of `star(n, k)` (still compiles, with a note) |
| `star` | `star(n, k)` / `star(n, k, L)` | Star `{n/k}` as a curve; `L` gives its corner list |
| `regular` | `regular(n)` / `regular(n, L)` | Regular `n`-gon as a curve; `L` gives its corner list |
| `graph` | `graph(f(x), a, b)` | Plot `f(x)` over `[a, b]` |
| `on` | `on(segment(A, B))` | Draggable point constrained to a segment |
| | `on(circle(C, r))` / `on(c1)` | Draggable point constrained to a circle |
| | `on(graph(f(x), a, b))` / `on(f)` | Draggable point constrained to a curve |
| `intersection` | `intersection(a, b)` | Crossing of two lines, circles, or line + circle |
| | `intersection(a, b, near=P)` | Pick the crossing nearest to `P` |
| `angle` | `angle(A, B, C)` | Directed angle at vertex `B` |
| `distance` | `distance(A, B)` | Euclidean distance |
| `midpoint` | `midpoint(A, B)` | Midpoint of `A` and `B` |
| `dot` | `dot(u, v)` | Dot product |

---

## 3. Transform Verbs (Left → Right, Point → Point)

| Verb | Overloads | Notes |
|---|---|---|
| `rotate` (`turn`) | `X.rotate(a)` | Rotate around `(0,0)` in turns |
| | `X.rotate(30 deg)` / `X.rotate(1.5 rad)` | Explicit angle unit |
| | `X.rotate(a, around=P)` / `X.rotate(a, P)` | Rotate around `P` |
| | `X.rotate(around=P, from=A, to=B)` | Align ray `PA` onto ray `PB` |
| `scale` | `X.scale(s)` | Uniform scale from `(0,0)` |
| | `X.scale(sx, sy)` / `X.scale((sx, sy))` | Non-uniform scale from `(0,0)` (also `X.scale(v)` for a vector `v`) |
| | `X.scale(s, around=P)` / `X.scale(s, P)` | Uniform scale around `P` |
| | `X.scale(sx, sy, around=P)` / `X.scale(sx, sy, P)` | Non-uniform scale around `P` |
| `shift` (`translate`) | `X.shift(dx, dy)` / `X.shift((dx, dy))` | Relative shift by `(dx, dy)` |
| `move` | `X.move(to=P)` / `X.move(P)` | Move origin to `P` |
| | `X.move(from=A, to=B)` | Move so `A` lands on `B` |
| `reflect` (`flip`) | `X.reflect(line(A, B))` / `X.reflect(L)` | Reflect across a line |
| `shear` | `X.shear(k)` | Horizontal shear by `k` |
| `map` | `X.map(u, v)` / `X.map(u, v, origin=P)` | Send (1,0) to `u` and (0,1) to `v` |
| your own | `S(p) = p.rotate(a).scale(2)`, then `X.S()` | A reusable transformation is a function |

---

## 4. Terminal Look & Styling

Transform dots make new shapes; look dots style the thing in place.

| Method | Overloads | Notes |
|---|---|---|
| `.show` | `X.show()` | Unhide |
| | `X.show(fill)` | Draw list or inline transform chain as filled polygon |
| | `X.show(outline)` | Draw as unfilled outline |
| | `X.show(dots)` | Show points |
| | `a1.show(sector)` / `a1.show(sector, radius=r)` | Pie slice for arc or angle |
| `.hide` | `X.hide()` | Hide |
| `.color` | `X.color(blue)` / `X.color("#hex")` | Set color |
| `.style` | `X.style(solid \| dashed \| dotted)` | Set line style |
| | `P.style(point \| open \| cross)` | Set point style |
| `.opacity` | `X.opacity(0.3)` | Line and point opacity, 0 to 1 |
| `.width` | `X.width(2.5)` | Line width |
| `.size` | `P.size(12)` | Point size |
| `.fill` | `X.fill(0.2)` | Fill opacity of polygons and regions, 0 to 1 |
| `.drag` | `P.drag(x \| y \| xy \| off)` | Set native Desmos `dragMode` (zero injected sliders) |
| `.label` | `X.label()` | Show name label |
| | `X.label("text")` | Custom text label (combinable with orientation & size) |
| | `X.label(value)` / `X.label(value, deg, round=1)` | Show live value (combinable with orientation & size) |
| | `X.label("(${p.x}, ${round(q.y, 1)})")` | `${…}` fills in a live value: a name, a coordinate, or any expression (the compiler adds a hidden helper line, since Desmos fills in only bare names) |
| | `X.label(above \| below \| left \| right \| center)` | Set `labelOrientation` |
| | `X.label(small \| medium \| large)` | Set `labelSize` |
| | `X.label(off)` | Hide label |
| Groups | `all()`, `all(points)`, `all(lines)`, `all(shapes)`, `all(labels)` | Apply look/edit to a group; supports `.except(A, B)` |

---

## 5. Edit Commands & Directives

| Command | Meaning |
|---|---|
| `clear()` | Clear all expressions (undoable) |
| `remove(X)` | Delete `X` (or hide if still referenced) |
| `rename(A, B)` | Rename `A` to `B` |
| `folder("name", all())` / `folder("name", [A, B])` | Group expressions into a collapsed folder |
| `undo()` / `reset()` | Undo last step / reset sliders |
| `// sliders: auto` / `// sliders: ask` | Auto-create `= 1` sliders for unknown names vs. 1-tap `Add slider` chips |
| `# note` | Private thought (stripped before compiler/LLM) |
| `// hint` | Hint passed to the LLM |
