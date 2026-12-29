# VizMod Study Guide (v0.60 — 2026-12-20)

A 5-minute field guide to reading, writing, and polishing **VizMod** (compiled in 0 ms by `extension/lib.js`). Full syntax table: [VIZMOD-REFERENCE.md](VIZMOD-REFERENCE.md).

---

## 1. The One Mental Model

**VizMod is a live spreadsheet of points and shapes.**
- **Transform dots make a new copy:** `box.scale(2)` leaves `box` alone; `B = box.scale(2)` names the copy.
- **Look dots style in place:** `B.color(blue)` paints `B`.
- **Left to right:** `S.scale(2).rotate(30 deg).shift(1, 0)` scales first, then rotates, then shifts.
- **Data ≠ paint:** A list `S = [A, B, C, D]` is just points; `S.show(fill)` or `S.show(outline)` draws it.

### Three Style Rules (Ed, Dec 2026)
1. **Math first, styling second:** Put pure definitions, sliders, shapes, and Function-Land verbs in the top block; put `.color()`, `.size()`, `.label()`, `.drag()`, `.hide()`, `.show(fill)` in a styling block below.
2. **Verbs over raw expansions:** Use `arc`, `rotate`, `shift`, `scale`, `dir` instead of raw `cos`/`sin`. Wrap any repeated chain into a named verb (`place(p) = p.rotate(...).shift(Q)`) and dot-call `.place()`.
3. **Play, don't break:** Every draggable dot rides a bounded slider or an `on(...)` path. A new point is locked until you write `.drag(…)`; a dot from an older graph may still need `.drag(off)`.

---

## 2. The 6 Buckets (What Works Today)

### A. Values, Points & Lists
```text
a = 1.2 in 0..2 by 0.01     # slider with value, bounds, step
time = 0..10                # slider starting at 0
a, b = 3, 2                 # multiple definitions on one line
p, q = [(0, 1), (2, 1)].label()  # each name gets its own point; looks go to all of them
P = (a, b)                  # point; it stays put unless you add .drag(xy), .drag(x) or .drag(y)
S = [A, B, C, D]            # point list
b1..b4 = S                  # unpack corners out of a list
f(x) = x^2                  # regular Desmos function
```
*Tip:* Anywhere a number fits, `?` auto-creates a loose slider (e.g. `S.rotate(?)`). `seg`, `arrow`, `square`, `circle` and `grid` can't name what they make (`seg = seg(A, B)` is an error; use `seg1`).

### B. Shapes & Constructions
```text
seg(A, B)                   # piece from A to B (or seg(A, by=3*dir(30 deg)))
arrow(v)                    # vector arrow from (0,0) to v, solid head; also arrow(A, B), arrow(A, by=v)
line(A, B)                  # endless line (also line(A, by=V))
circle(C, 2)                # center + radius (or circle(C, through=P), or circle())
arc(.25)                    # quarter of the unit circle; add center=A, radius=3
arc(from=a, to=b, center=c) # dot to dot, counterclockwise; add cw for clockwise
square(2)                   # square from (0,0) as a curve; square(2, L) gives corner list
polygon(A, B, C)            # filled polygon (or polygon(S), star(5, 2), regular(6))
grid(5)                     # transformable grid -5..5 (grid(n, step))
g = graph(f(x), -6, 6)      # a curve: g(.5), g.shift(v), on(g)
```
Built-in directions: `up`, `down`, `left`, `right`, `dir(30 deg)`.

### C. Connect, Measure & Piecewise
```text
p = on(seg(A, B))           # bead that slides on a segment, circle, arc, curve, or a moved copy of one
X = intersection(l1, l2)    # crossing (add near=P when two crossings exist)
d = dist(A, B)              # distance (or distance(A, B)); len(v) for vector length
M = mid(A, B)               # midpoint (or midpoint(A, B)); any other spot: s = seg(A, B), then s(.25)
unit(v), perp(v)            # unit vector (safe at 0), 90° CCW perpendicular
dot(u, v), det(u, v)        # dot product, 2D determinant (signed area)
ang = angle(A, B, C)        # signed angle at B in turns (or angle(v) for a vector)
p = v_2trVM(v)              # arrow -> (turn, length): aim first, then how far
v = t_r2vVM(p)              # and back again
when(x > 0, x, 0)           # piecewise (supports <, <=, >, >=, == and chains)
ifUndef(expr, 0)            # safe scalar fallback when undefined or ±∞
```

### D. Motion & Linear Algebra (Pure Pipes)
```text
S.shift(2, 1)               # slide by vector (or .shift(v))
S.move(from=b1, to=y2)      # grab corner b1 and drop it on y2
S.rotate(30 deg, around=P)  # default unit is turns (1/4 = 90 deg); + is CCW
S.rotate(around=P, from=A, to=B)   # aim ray PA onto ray PB
S.scale(2, 1, around=P)     # stretch (1 arg = uniform)
S.reflect(line(A, B))       # reflect across a line
S.shear(0.5)                # horizontal shear
G.map(u, v)                 # send (1,0) -> u and (0,1) -> v (optional origin=P)
```

**Reusable Function-Land Verbs (chainable!):**
```text
R(p) = p.rotate(a deg)
T(p) = p.scale(2, 1).shift(1, 0)
q = p.R().T()               # chains left to right: T(R(p))
```

### E. Look & Interaction
```text
P.drag(xy)                  # native dragMode: x | y | xy | off
P.color("#334155")          # named color or hex
P.size(14)                  # point size
L.width(3)                  # line width (number only)
L.style(dashed)             # solid | dashed | dotted (points: point | open | cross)
L.opacity(0.4)              # 0..1 (number only); a shape's fill fades too
S.show(fill)                # fill | outline | dots | sector (sector takes radius=r)
S.fill(0.2)                 # fill opacity on its own (0..1)
P.label("(${P.x}, ${P.y})", above, large)   # live ${...} values, text, or value
P.onClick(S = S + n)        # clickable Desmos action (or P.onClick(reset(sliders)))
[A, B, C].hide().drag(off)  # chained batch look on a list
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

## 3. Real Examples to Study (Easiest → Deepest)

1. **[ladder.vizmod](../vizmod/ladder.vizmod)** *(25 lines)* — Sliders, `drag(x)`, `seg`, `midpoint`, hidden reveal `circle`.
2. **[why-matrices.vizmod](../vizmod/why-matrices.vizmod)** *(~55 lines)* — Preset buttons (`onClick`), live basis vectors, matrix intuition.
3. **[nudge.vizmod](../vizmod/nudge.vizmod)** *(3 graphs)* — Coordinate-search nudge game with `shift`, `onClick` Step button, path trail, and math-first / styling-second layout.
4. **[pythagoras.vizmod](../vizmod/pythagoras.vizmod)** — Multi-beat geometric proof using reusable Function-Land verbs and `.show(fill)`.
5. **[arrows-first.vizmod](../vizmod/arrows-first.vizmod)** — Stage 1 Vector Lesson with list broadcasting and reveal folders.

---

## 4. Remaining Gaps (Parked Until After Stage 1 Freeze)

1. **No multi-part Earned Tools:** You can chain point→point functions (`p.R().T()`), but there's no `define` macro yet for reusable multi-part shapes (like `box(p, w, h)`).
2. **No dynamic look or conditionals:** `.width(w)` and `.opacity(a)` take literal numbers only (not sliders), and there's no `X.show(when=scene==2)` yet.
3. **No viewport or ticker words:** Window bounds, axes/grid toggles, and `ticker(...)` are still set in Desmos or Notebook JSON.
4. **Single 2D graph per script:** Whole multi-cell Notebooks (text blocks, linked variable pills, layout) are still assembled by `sections.js` → `build.js` scripts into `graphs/*.json`.

---

## 5. How to Practice Right Now

1. Open any `# ===== Graph` section in [nudge.vizmod](../vizmod/nudge.vizmod) or [ladder.vizmod](../vizmod/ladder.vizmod) and paste it into the side panel's **VizMod** box (0 ms, no model call).
2. Edit 2 lines by hand (swap a color, add a `.rotate(30 deg)`, or wrap a chain in a Function-Land verb).
3. Fling every visible dot past the screen edge (**Play, don't break**).
