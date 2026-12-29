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
| | `circle(C, r)` / `circle(center=C, radius=r)` | Center `C`, radius `r` |
| | `circle(C, through=P)` | Center `C`, passing through `P` |
| `segment` | `segment(A, B)` | Segment between `A` and `B` |
| | `segment(A, by=V)` | Segment from `A` to `A + V` (`up`, `down`, `left`, `right`, `dir(angle)` built in) |
| `arrow` | `arrow(A, B)` / `arrow(v)` / `arrow(A, by=v)` | Vector arrow with a head (optional `head=0.35`); `arrow(v)` starts at `(0,0)` |
| `line` | `line(A, B)` | Infinite line through `A` and `B` |
| | `line(A, by=V)` | Infinite line through `A` in direction `V` |
| `grid` | `grid()` / `grid(n)` / `grid(n, s)` | Transformable coordinate grid from `-n` to `n`, spacing `s` (default `10`, `1`) |
| `arc` | `arc(.25)` | A quarter of the unit circle, from its right side; `arc(-.25)` goes clockwise |
| | `arc(.25, center=C, radius=3)` | Pick the center and the size |
| | `arc(.25, start=.5)` / `arc(start=.5, end=.75)` | Start partway around; say how far, or say where it stops |
| | `arc(.25, start=A, center=C)` | Start at the dot `A` and turn around `C`; the dot sets the radius |
| | `arc(from=A, to=B, center=C)` | From dot to dot, counterclockwise; it stops in line with `B`. Short: `arc(C, from=A, to=B)` |
| | `arc(C, from=A, to=B, cw)` | The same, clockwise |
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

### What circles and arcs look like in Desmos

A circle is a **walk**. The number `t` goes from 0 to 1, and the point goes once around the circle. At `t = 0` it is on the right side, at `t = 0.25` it is at the top, and at `t = 1` it is back where it started.

| You write | The Desmos row | How to read it |
|---|---|---|
| `a = circle()` | `a = c_ircleVM(t)` | One walk around the circle of radius 1 centered at (0,0) |
| `b = circle(A, 3)` | `b = c_ircleVMp(t, A, 3)` | The same walk, with center `A` and radius 3. The `p` means you pick the parameters |
| `c = a.scale(2).shift(4, 0)` | `c = 2·a + (4,0)` | Take `a`, double it, move it 4 to the right |
| `P = a(0.25)` | `P = a with t=0.25` | Stop the walk a quarter of the way around |
| `a.show(fill)` | the same `a` row with its fill turned on | No extra row is added |

**Math outside, helpers inside.** Your own rows stay in the open. Every helper that VizMod adds sits in the `VizMod` folder. The circle and arc helpers have `VM` in their names, so you can see they are ours. Older ones, like `r_otate`, don't have it yet. Open the folder and the first thing you see is a note: a link to the guide, then one plain sentence for each helper in the folder. When a new helper arrives, its sentence joins the end. If you edit the note, your words stay.

**Stopping a walk inside another walk.** Desmos allows only one `with` in a row. If a line needs two, VizMod adds a small helper to the folder: `a_atVM(s) = a with t=s`. Read `a_atVM(0.25)` as "`a`, at a quarter of the way."

**It works both ways.** You can change the row in Desmos by hand, and VizMod can read it back as a VizMod line. Older graphs that use two rows for a curve still open and keep their two rows.

**An arc is a piece of the circle's walk.** `arc(.25)` goes a quarter of the way around and stops.

| You're thinking | You write | The Desmos row |
|---|---|---|
| just a quarter | `arc(.25)` | `a_rcVM(t, .25)` |
| the other way, clockwise | `arc(-.25)` | `a_rcVM(t, -.25)` |
| sitting at `A`, radius 3 | `arc(.25, center=A, radius=3)` | `a_rcVMp(t, A, 3, .25, 0)` |
| start partway around | `arc(.25, start=.5)` | `a_rcVMp(t, (0,0), 1, .25, .5)` |
| where it stops | `arc(start=.5, end=.75)` | `a_rcVMp(t, (0,0), 1, .75-.5, .5)` |
| start at this dot | `arc(.25, start=B, center=A)` | `a_rcVMp(t, A, distance(A,B), .25, v_2tVM(B-A))` |
| from this dot to that dot | `arc(from=a, to=b, center=c)` | `a_rcVMp(t, c, distance(c,a), v_2tVMp(c,a,b), v_2tVM(a-c))` |

There are only two arc helpers. `a_rcVM` is the short one. `a_rcVMp` takes everything, always in this order: `t`, center, radius, how far, where from. Desmos has no optional inputs, so there you type the last 0 yourself.

**Dots become turns.** `a_rcVMp` wants numbers, so small helpers go back and forth between arrows and turns:

| Helper | You give it | You get | Example |
|---|---|---|---|
| `v_2tVM(v)` | an arrow | the turn it points at, from 0 up to 1 | `v_2tVM((0,1))` is `.25` |
| `v_2tVMp(C,A,B)` | a center and two dots | the turn around `C` from `A` to `B`, counterclockwise | `v_2tVMp((0,0),(1,0),(0,1))` is `.25` |
| `t_2vVM(k)` | a turn | the arrow of length 1 that points that way | `t_2vVM(.25)` is `(0,1)` |

Now the long row reads left to right: center `c`; radius, the distance from `c` to `a`; how far, the turn from `a` to `b`; where from, the turn of the arrow `a-c`.

**How `v_2tVM` finds the turn.** It asks how well the arrow lines up with (1,0). That is `v.x` divided by the arrow's length: `1` means the same way, `0` means straight up or down, and `-1` means the opposite way. `arccos` changes that number into a turn. Arrows above and below the x-axis can have the same alignment, so if the arrow points down, it takes the long way around instead. Straight up is `.25` and straight down is `.75`. An arrow with no length gets `0`, so the helper is never undefined.

**When `b` passes `a`.** The arc always goes counterclockwise, so as `b` slides past `a`, the arc jumps from nothing to almost a full circle. That is the long way around, not a mistake.

An input that `circle` or `arc` doesn't know, like `centre=A`, is an error, so you never get the wrong picture without a message.

Segments and the other curves still use two rows for now, and pie slices (`.show(sector)`) are still drawn as polygons.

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
| `.drag` | `P.drag(x \| y \| xy \| off)` | Let a point be dragged, or lock it. A new point like `A = (1, 0)` or `P = (a, b)` is locked until you ask; `on(…)` drags already. A dot that is already in the graph keeps the drag it has. Sets Desmos's own `dragMode`; adds no sliders |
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
