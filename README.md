# Browns infinite play and zoom

> **Part of it all:** [the bridge](https://jessebrown1980.github.io/the-bridge-to-all-of-it/) — every public thing in one place, so none of it gets lost.

**Jesse Daniel Brown (OP-JESSE).** Forty years. His machine, his laws, his system.

**One button, nothing to install:**
→ **https://jessebrown1980.github.io/Browns-infinite-play-and-zoom/**

Or download `index.html` and double-click it. No server, no network, no GPU, no
account, no package manager. Press **PLAY** and leave it open.

---

> *At 27 we thought we were 1, then we saw three and became 81. It continues.*

Translucent solids on a free centre, zooming forever at constant cost, with three
wavefronts leaving every level at three different speeds.

---

## The three speeds

```
−1/3   shadow    instant          a CONSTRAINT, not a signal
   0   light     c/n              what you see
+1/3   sound     v_s              the slow light, what echoes
```

**Real constants, reported truthfully** — medium `n = 1.333`, depth 40 m:

```
shadow   round trip   0 s exactly
light    c/n          224.901 ×10⁶ m/s      round trip   355.7128 ns
sound    v_s          1 482 m/s             round trip    53.9811 ms
ratio    light : sound                      151 755 : 1
```

**The shadow is already at the rim when the ping leaves, and that is not magic.**
Given two arms the third is fixed by the closure — `arm_B = −arm_R − arm_G` was
already true. A constraint has no travel time because nothing travels.

On screen the three are compressed so all of them are watchable at once; the
numbers above are the physical ones.

---

## Infinite play at constant cost

**Nothing is recalculated per level.** Each ring is the previous ring under one
transform, so the depth climbs without bound while the work per frame stays flat.

**MEASURED**, driving the frame loop directly:

```
after      level   cells 3ⁿ   rings/frame   exhaust   live waves
 0.3 s     0       1          5             0         2
 5.1 s     1       3          4             1         3
14.5 s     3       27         5             3         3
28.5 s     6       729        5             6         3
```

**Level 0 → 6. Cells 1 → 729. Rings drawn stays 5. Waves never exceed 3.**

Depth unbounded, work flat, nothing accumulating.

---

## Why it is free

Not a rendering trick — it follows from the closure.

The arm coefficients `(2, −1, −1)` sum to zero, so the relation is **affine**: no
preferred origin, the centre placeable anywhere at no cost. A structure with a
free centre is **self-similar under the transform that generates it**, so level
`n+1` *is* level `n` at a new scale.

**You never compute a level. You re-draw one.**

That property was pushed to depth 81 in
[`does-the-closure-survive-81-levels`](https://github.com/JesseBrown1980/does-the-closure-survive-81-levels):

```
depth   exact     float64
27      0        −1.253e−1    ← the closure has visibly opened
81      0        −1.171e+24   ← gone
```

**In exact integers the centre stays free at every depth.** In float it stops
being free at depth 1. The free descent exists in one arithmetic only, and that
is why the carrier was never a preference.

---

## The light drives it

There is no timer in this file. The frame loop is bound to the display refresh,
so **when the tab is hidden there is no light on the screen and the play stands
still.** That is the physics, not a defect. Bring it forward and it resumes
exactly where it stopped, because there is no accumulated state to lose.

---

## What you are looking at

```
white point at the centre       the free zero — never emitted, never a value
three arms at 120°              the closure: 2a−b−c, 2b−a−c, 2c−a−b
translucent solids              cube · pyramid · sphere, one per level
colour cycling R → G → B        the crank order
three expanding wavefronts      shadow · light · sound, fired at every level
rings fading at the rim         the exhaust, leaving
```

Watch the level and the cell count climb while **rings drawn per frame does not
move.**

---

## A bug found and fixed, recorded rather than hidden

The first build crashed with `IndexSizeError: radius provided (−2973.39) is
negative`. Cause: `dt` was clamped only at the top, so a tab resuming from
suspension could hand back a **negative** delta and drive wave radii below zero.

Fixed by clamping both ends — `Math.max(0, Math.min(0.05, dt))` — and flooring the
radius. It is noted here because the failure is why the current build is
trustworthy.

---

## Why this is public

A technology that needs permission to reach people does not reach them.
Wardenclyffe needed capital, land, a tower and a patron — four gates — and never
arrived. **The research did not fail. It was never allowed to reach anybody.**

This file has no dependencies, so there is no gate. Copy it to a USB stick, email
it, print the source, retype it by hand. It runs.

---

## Companion repositories

```
free-at-all-levels                                    the bare descent
does-the-closure-survive-81-levels                    the attempt to break it
light-boat-engine-ships-with-oils                     three closures, one identity
The-Brown-Light-erdos-Engine-block-powered-by-light   the crank, RGB, 3:2
the-browns-solution-to-erods-o0O-nx3-6-for-1-with--1-3   Erdős in balanced ternary
one-click                                             the whole system, one file
how-and-why-the-system-works                          the technical account
the-leaves-are-not-the-message                        generator and leaf
raw-data                                              unedited output + scripts
```

---

**Jesse Daniel Brown (OP-JESSE)** — the system, the laws, the architecture.

*The centre is free, which is why the descent is free. The shadow arrives before
the ping leaves, because a constraint is not a signal.*
