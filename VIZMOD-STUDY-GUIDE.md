# VizMod Study Guide (v0.53 snapshot — 2026-12-09)

A 5-minute field guide to reading, writing, and polishing **VizMod** (formerly CoreScript, compiled in 0 ms by `extension/lib.js`). Full syntax table: [VIZMOD-REFERENCE.md](VIZMOD-REFERENCE.md).

---

## 1. The One Mental Model

**VizMod is a live spreadsheet of points and shapes.**
- **Transform dots make a new copy** (`box.scale(2)` leaves `box` alone; `B = box.scale(2)` names the copy).
- **Look dots style in place** (`B.color(blue)` paints `B`).
- **Left to right:** `S.scale(2).rotate(30 deg).shift(1, 0)` scales first, then rotates, then shifts.
- **Data ≠ paint:** A list `S = [A, B, C, D]` is just points; `S.show(fill)` or `S.show(outline)` draws it.

---

## 2. The 6 Buckets (Everything That Works Today)

### A. Values, Points & Lists
```text
a = 1.2 in 0..2 by 0.01     # slider with value, bounds, step
time = 0..10                # slider starting at 0
a, b = 3, 2                 # multiple definitions on one line
P = (a, b)                  # point (auto-draggable if made of sliders/numbers)
S = [A, B, C, D]            # point list
b1..b4 = S                  # unpack corners out of a list
f(x) = x^2                  # regular Desmos function
```
*Tip:* Anywhere a number fits, `?` auto-creates a loose slider (e.g. `S.rotate(?)`).

### B. Shapes & Constructions
```text
segment(A, B)               # piece from A to B (or segment(A, by=3*dir(30 deg)))
line(A, B)                  # endless line (also line(A, by=V))
circle(C, 2)                # center + radius (or circle(C, through=P), or circle())
arc(C, from=P, to=Q)        # CCW arc (add , cw or turn=1/4)
square()                    # unit square [(0,0),(1,0),(1,1),(0,1)]
polygon(A, B, C)            # filled polygon (or polygon(S), or star(5, 2), regular(6))
grid(5)                     # transformable grid -5..5 (grid(n, step))
graph(f(x), -6, 6)          # transformable curve
```
Built-in directions: `up`, `down`, `left`, `right`, `dir(30 deg)`.

### C. Connect & Measure
```text
p = on(segment(A, B))       # bead constrained to slide on a segment, circle, or curve
X = intersection(l1, l2)    # crossing (add near=P when two crossings exist)
d = distance(A, B)
M = midpoint(A, B)
ang = angle(A, B, C)        # signed angle at B, in turns
dot(u, v)                   # dot product; also P.x, P.y, B - A
```

### D. Motion (Pure Pipes)
```text
S.shift(2, 1)               # slide by vector (or .shift(v))
S.move(from=b1, to=y2)      # grab corner b1 and drop it on y2
S.rotate(30 deg, around=P)  # default unit is turns (1/4 = 90 deg); + is CCW
S.rotate(around=P, from=A, to=B)   # aim ray PA onto ray PB
S.scale(2, 1, around=P)     # stretch (1 arg = uniform)
S.reflect(across=line(A, B))
S.shear(0.5)
```

**Reusable Transformations (your own functions):**
```text
TS(p) = p.rotate(a deg).scale(2, 1)    # steps run left to right
ST(p) = p.scale(2, 1).rotate(a deg)
G.TS()                                 # use it on any shape, point, curve, or grid
```

### E. Look & Interaction
```text
P.drag(xy)                  # native dragMode: x | y | xy | off
P.color("#334155")          # named color or hex
P.size(14)                  # point size
L.width(3)                  # line width (number only)
L.style(dashed)             # solid | dashed | dotted (points: point | open | cross)
L.opacity(0.4)              # 0..1 (number only)
S.show(fill)                # fill | outline | dots | sector
S.fill(0.2)                 # fill opacity
P.label("A", above, large)  # text or value: P.label(value), a.label(value, deg, round=1)
P.onClick(a=1, b=0)         # clickable Desmos action! (or P.onClick(reset(sliders)))
[A, B, C].hide()            # batch look on a list
all(points).except(P).hide()
```

### F. Organize & Edit
```text
clear()                     # wipe sheet (undoable)
folder("Beat 1", [A, B]).hide()   # group & hide a reveal beat
rename(x1, y2)
remove(X)
```

---

## 3. Three Real Examples to Study (Easiest → Deepest)

1. **[ladder.core](../corescripts/ladder.core)** *(25 lines)* — Best first read. Sliders, `drag(x)`, `segment`, `midpoint`, hidden reveal `circle`.
2. **[why-matrices.core](../corescripts/why-matrices.core)** *(~55 lines)* — Preset buttons (`onClick`), live basis vectors, matrix intuition.
3. **[arrows-first.core](../corescripts/arrows-first.core)** *(290 lines)* — Real Stage 1 Vector Lesson written in VizMod. Best place to *feel* where VizMod shines (list broadcasting `segment(T, T + w)`, reveal `folder(...)`) and where it hurts (arrows + verbose styling).

---

## 4. Known Holes in VizMod Today (Where to Polish Next)

Every gap below showed up in real lesson graphs (not theory):

### 1. `map` is half-built (huge for linear algebra)
**Closed (2026-12-13):** `X.map(u, v)` sends (1, 0) to `u` and (0, 1) to `v`, and a named map is your own function: `T(p) = p.map(u, v)`, then `grid(5).T()`. Used in `graphs/vizmod-3-turning.json`. The notes below are kept as history.
Today `map()` **only accepts zero arguments** (`T = map().scale(2).rotate(a)`). What's missing:
- **Basis-vector map:** `T = map(u, v)` (or `map(u, v, origin=P)`) so dragging red `u` and green `v` immediately defines a matrix map you can pass to `G.apply(T)` and `square().apply(T)`. Today you have to fall back to manual algebra (`H = G.x*u + G.y*v`).
- **Map composition & application:** `C = A.then(B)` (chaining two named maps) and function-call ergonomics like `T(p)` alongside `p.apply(T)`.
- **List mapping (different sense of "map"):** Simple arithmetic broadcasts over point lists (`segment(T, T + w)` works!), but mapping a general transform or helper over a list of arbitrary items isn't first-class yet.

### 2. No first-class `arrow(A, B)`
**Closed:** `arrow(A, B)`, `arrow(v)`, `arrow(A, by=v)` are built in. `graphs/vizmod-1-vectors.json` draws every vector with them.
In [arrows-first.core](../corescripts/arrows-first.core), over half the file is hand-rolled unit-vector and normal-vector math to draw two tiny arrowhead segments (`Hl`, `Hr`) for every vector. A built-in `arrow(A, B)` / `arrow(A, by=v)` (compiling to pure 2D segments, never Desmos's buggy `/geometry` `vector()`) would cut vector lessons in half.

### 3. Look-chaining skips names, points, and lists
**Closed (2026-12-13):** `p.drag(xy).color(blue).label("P")` and `[A, B].label(off).color(red)` now chain, in the build box and in `:` Notes, and so does a `.show(fill)` anywhere in a chain.
`segment(A, B).color(red).width(4)` already chains on one line.
**Hole:** `p.drag(xy).color("#334155").size(14).label("p", above)` does **not**—the splitter in `extension/lib.js` only splits look chains on shape constructors and transform verbs, not on existing names (`p`), points (`(a, b)`), or lists (`[Hl, Hr]`). That forces 4 lines of boilerplate per styled point.

### 4. No Earned Tools (user-defined multi-part shapes)
You can define scalar math functions (`f(x) = x^2`), and you can save panel Recipes, but VizMod itself has no `define` / macro for reusable multi-part drawings (like `box(p, w, h)` or `tick(A, B)`).

### 5. No dynamic look, conditionals, viewport, or animation
- `.width(w)` and `.opacity(a)` reject slider names (literal numbers only).
- No `when` / conditional visibility (`X.show(when=scene==2)`).
- No graph-window controls (`window(-6..6, -6..6)`, `axes(off)`, `gridlines(off)`).
- No ticker / animation word (`ticker(t -> t + 0.02)`).

### 6. Single 2D graph only (no Notebook layer)
No VizMod words yet for Desmos Notebook structure (text blocks, linked variable pills, side-by-side layout, multi-beat scenes)—which is why Stage 1 Notebooks currently edit Notebook JSON directly.

---

## 5. How to Practice Right Now

1. Pick one graph in [ladder.core](../corescripts/ladder.core) or [arrows-first.core](../corescripts/arrows-first.core) and paste it into the side panel (0 ms, no model call).
2. Try editing 2 lines by hand (change a color, add a midpoint, chain `.rotate(30 deg)`).
3. Whenever you hit a line that feels ugly or missing, jot what you *wished* you could type—that's the spec for VizMod v2 once the Stage 1 freeze lifts.
