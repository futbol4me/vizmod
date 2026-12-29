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
| `name = …` | `seg`, `arrow`, `square`, `circle` and `grid` can't name what they make: `seg = seg(A, B)` is an error (try `seg1`) |

---

## 2. Shapes & Generators (All Overloads)

| Function | Overloads | Notes |
|---|---|---|
| `square` | `square(side)` / `square(side, L)` | A square from (0,0), drawn as a curve. A last argument `L` gives the corner list `[(0,0),(1,0),(1,1),(0,1)]`; `L` is reserved |
| `circle` | `circle()` | Unit circle at `(0,0)`, radius `1` |
| | `circle(C, r)` / `circle(center=C, radius=r)` | Center `C`, radius `r` |
| | `circle(C, through=P)` | Center `C`, passing through `P` |
| `segment` | `seg(A, B)` | Segment between `A` and `B` |
| | `seg(A, by=V)` | Segment from `A` to `A + V` (`up`, `down`, `left`, `right`, `dir(angle)` built in) |
| `arrow` | `arrow(A, B)` / `arrow(v)` / `arrow(A, by=v)` | Vector arrow. The head is solid and 0.3 units on any arrow of length 1 or more, smaller on shorter ones (change it with `head=0.5`). `a.show(outline)` makes it hollow and `a.opacity(0.3)` fades head and shaft together; `arrow(v)` starts at `(0,0)` |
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
| `graph` | `graph(f(x), a, b)` | Plot `f(x)` over `[a, b]`. Named, it is a curve like any other: `g(.5)` is the dot halfway along, `g.shift(v)` a moved copy |
| `on` | `on(seg(A, B))` | Draggable point constrained to a segment |
| | `on(circle(C, r))` / `on(c1)` | Draggable point constrained to a circle |
| | `on(b)` with `b = circle().scale(2, 1)` | Draggable point on a moved copy of any curve; also in place, `on(circle().scale(2, 1))` |
| | `on(graph(f(x), a, b))` / `on(g)` / `on(f)` | Draggable point on a graph, or along a whole function `f` |
| | `on(F)` with `F(t) = (t, t^2)` | Draggable point on a curve you wrote yourself, as far as its `t` goes |
| `intersection` | `intersection(a, b)` | Crossing of two lines, circles, or line + circle |
| | `intersection(a, b, near=P)` | Pick the crossing nearest to `P` |
| `angle` | `angle(A, B, C)` | Directed angle at vertex `B`, the short way: between -1/2 and 1/2 of a turn |
| | `angle(v)` | Which way the arrow `v` points, in turns. It undoes `dir(turn)`, but forgets the length |
| `v_2trVM` | `p = v_2trVM(v)` | The arrow `v` as `(turn, length)`: aim first, then how far. `(0,2)` gives `(.25,2)` |
| `t_r2vVM` | `v = t_r2vVM(p)` | The way back. `t_r2vVM(v_2trVM(v))` is `v` again, for every `v`, even `(0,0)` |
| `distance` | `distance(A, B)` | Euclidean distance |
| `midpoint` | `midpoint(A, B)` | Midpoint of `A` and `B` |
| `dot` | `dot(u, v)` | Dot product |

### What circles, arcs and segments look like in Desmos

A circle is a **walk**. The number `t` goes from 0 to 1, and the point goes once around the circle. At `t = 0` it is on the right side, at `t = 0.25` it is at the top, and at `t = 1` it is back where it started.

| You write | The Desmos row | How to read it |
|---|---|---|
| `a = circle()` | `a = c_ircleVM(t)` | One walk around the circle of radius 1 centered at (0,0) |
| `b = circle(A, 3)` | `b = c_ircleVMp(t, A, 3)` | The same walk, with center `A` and radius 3. The `p` means you pick the parameters |
| `c = a.scale(2).shift(4, 0)` | `c = 2·a + (4,0)` | Take `a`, double it, move it 4 to the right |
| `P = a(0.25)` | `P = a with t=0.25` | Stop the walk a quarter of the way around |
| `s = seg(A, B)` | `s = s_egVM(t, A, B)` | Walk straight from `A` to `B` |
| `l1 = line(A, B)` | `l1 = l_ineVM(t, A, B)` | A long line through both dots |
| `v1 = arrow(A, B)` | `v1 = a_rrowVM(t, A, B)` | The shaft, then around the head. With `head=0.5` it is `a_rrowVMp(t, A, B, 0.5)` |
| `q1 = square(2)` | `q1 = s_quareVM(t, 2)` | Around the square |
| `S = star(5, 2)` | `S = p_olygonVM(t, 5, 2)` | Around the corners; `regular(5)` is `p_olygonVM(t, 5, 1)` |
| `G = grid()` | `G = g_ridVM(t, 10, 1)` | The upright lines, then the flat ones |
| `a1.show(sector)` | `s_ectorVM(t, C, A, t_urn)` | Out to `A`, around the arc, back to the center |
| `a.show(fill)` | the same `a` row with its fill turned on | No extra row is added |

**Math outside, helpers inside.** Your own rows stay in the open. Every helper that VizMod adds sits in the `VizMod` folder. Every new helper has `VM` in its name, so you can see it is ours and it never clashes with a name of yours. Older ones, like `r_otate`, don't have it. Open the folder and the first thing you see is a note: a link to the guide, then one plain sentence for each helper in the folder. When a new helper arrives, its sentence joins the end. If you edit the note, your words stay.

**Stopping a walk inside another walk.** Desmos allows only one `with` in a row. If a line needs two, VizMod adds a small helper to the folder: `a_atVM(s) = a with t=s`. Read `a_atVM(0.25)` as "`a`, at a quarter of the way."

**It works both ways.** You can change the row in Desmos by hand, and VizMod can read it back as a VizMod line. Older graphs that use two rows for a curve still open and keep their two rows.

**Several points at once.** `a, b, c = [(0,1), (2,1), (3,1)].label()` writes three plain rows, `a=(0,1)`, `b=(2,1)` and `c=(3,1)`, each with its label. Any looks or steps at the end go to all of them. With nothing at the end, you can leave the brackets out: `a, b, c = (0,1), (2,1), (3,1)`.

**An arc is a piece of the circle's walk.** `arc(.25)` goes a quarter of the way around and stops.

| You're thinking | You write | The Desmos row |
|---|---|---|
| just a quarter | `arc(.25)` | `a_rcVM(t, .25)` |
| the other way, clockwise | `arc(-.25)` | `a_rcVM(t, -.25)` |
| sitting at `A`, radius 3 | `arc(.25, center=A, radius=3)` | `a_rcVMp(t, A, A+(3,0), .25)` |
| start partway around | `arc(.25, start=.5)` | `a_rcVMp(t, (0,0), t_2vVM(.5), .25)` |
| where it stops | `arc(start=.5, end=.75)` | `a_rcVMp(t, (0,0), t_2vVM(.5), .75-.5)` |
| start at this dot | `arc(.25, start=B, center=A)` | `a_rcVMp(t, A, B, .25)` |
| from this dot to that dot | `arc(from=a, to=b, center=c)` | `a_rcVMp(t, c, a, a_ngVMp(a,c,b,1))` |
| the same two dots, clockwise | `arc(from=a, to=b, center=c, cw)` | `a_rcVMp(t, c, a, a_ngVMp(a,c,b,-1))` |

There are only two arc helpers. `a_rcVM` is the short one. `a_rcVMp` takes everything, always in this order: `t`, center, start dot, how far. There is no radius to give: the start dot already sets the size.

**How it moves.** `a_rcVMp(t,C,A,t_urn) = C + r_otate(A-C, t_urn·t)`. Take the arrow from the center `C` to the dot `A`, turn it, and put it back on `C`. No start dot in your line? VizMod makes one: `A+(3,0)` is 3 to the right of `A`, and `t_2vVM(.5)` is the dot half a turn around the circle of radius 1.

**How far, from dot to dot.** `a_ngVMp(a,c,b,s)` is the angle at `c` from `a` to `b`, in turns, going the way you pick: `s=1` is counterclockwise and `s=-1` is clockwise. Say `b` is a quarter turn counterclockwise from `a`. Then `1` gives `.25`, and `-1` gives `-.75`, the long way around. In your line, put `cw` anywhere inside `arc( )`; leave it out for counterclockwise.

Inside, `a_ngVMp(A,B,C,s) = s·mod(s·a_ng(A,B,C), 1)`. Plain `a_ng` gives the short way, between `-.5` and `.5`. The answer here is always between -1 and 1 and never reaches them, so an arc from dot to dot is never a full circle. For that, write `circle(c, distance(c,a))`.

**Where it stops.** Straight out from `c` toward `b`. That spot is `b` itself when `a` and `b` are equally far from `c`.

**How `a_ng` finds the angle.** It is a dot product. Two arrows start at `B`: `u` points to `A` and `v` points to `C`, both resized to length 1. Then `u·v` says how well they line up: `1` is the same way, `0` is a right angle, and `-1` is the opposite way. `arccos` changes that number into an angle. The determinant `d_et2(u,v)` gives the sign: negative means `C` is clockwise from `A`. The answer is never undefined: if two of the dots touch, the angle is 0.

**When `b` passes `a`.** The arc keeps the direction you picked, so as `b` slides past `a`, the arc jumps from nothing to almost a full circle. That is the long way around, not a mistake.

An input that `circle` or `arc` doesn't know, like `centre=A`, is an error, so you never get the wrong picture without a message.

**A segment is a straight walk.** `s = seg(a, b)` writes `s = s_egVM(t,a,b)`, and `s_egVM(t,A,B) = A + t·(B-A)`: start at `A` and go `t` of the way along the arrow to `B`. So `s(.25)` is the dot a quarter of the way. A dot you can drag, `p = on(s)`, keeps a longer `(…, …)` row, because Desmos drags nothing else.

**A dot on an arc says arc too.** `p = on(arc(.25))` writes a slider `u_1` and `p = (a_rcVM(u_1,.25).x, a_rcVM(u_1,.25).y)`: the arc's walk, stopped at `u_1`. It is written as `(…, …)` so you can drag it. A dot on a moved copy works the same way: with `b = circle().scale(2, 1)`, `p = on(b)` writes `p = ((b with t=u_1).x, (b with t=u_1).y)`.

**Each shape is one helper.** `a_rrowVM`, `l_ineVM`, `s_quareVM` and `g_ridVM` need no other helpers: the math is inside their own row. `.show(fill)` switches on Desmos's own fill on the shape's row. `g = graph(f(x), a, b)` is one row with no helper: `g = (x, f(x)) with x = a + (b-a)·t`.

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
| `.opacity` | `X.opacity(0.3)` | Line and point opacity, 0 to 1. A filled shape's fill fades with it, unless `.fill(…)` gave the fill its own number |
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
| `# note` | Your own note, on its own line or at the end of a line: `seg(A, B)  # from A to B`. Leave a space before the `#`. VizMod and the model never see it |
| `// hint` | Hint passed to the LLM |
