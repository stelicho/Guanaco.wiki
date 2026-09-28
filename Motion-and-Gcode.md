# Motion & G-code

Guanaco seeds every program's environment with a small motion
vocabulary — a `point`/`move` algebraic data type and the numeric
builtins from the [Language Guide](Language-Guide). None of this is
special syntax: it's just an ordinary `type` declaration and a handful
of constructors that happen to mean something to the G-code emitter.

## The `point`/`move` types

```ocaml
type point = { x : float; y : float; z : float }

type move =
  | Rapid of point
  | Linear of point * float          (* target, feedrate *)
  | ArcCW  of point * point * float  (* target, center, feedrate *)
  | ArcCCW of point * point * float
  | Dwell of float
  | ToolChange of int
  | SpindleSpeed of float
  | Sequence of move list
```

This block isn't parsed or type-checked automatically — it's just
documentation of the shape the G-code emitter (`gcode.c`) expects.
Constructors need no registration at all: any `UIDENT` already works
as a constructor tag the moment it's applied, so `Linear (...)` works
whether or not `move` was ever declared in your file.

**`x`/`y` are required** on every point; **`z` defaults to `0.0`** when
absent, matching the style used throughout this wiki's own examples
(which only ever set `x`/`y` for flat, 2D moves).

## What each constructor emits

A program's `main` (or the argument of `Sequence`, or anything reached
by walking `::`/`[]`) is walked constructor by constructor, in order,
tracking the tool's current `x`/`y`/`z` position as it goes:

| Constructor                          | G-code emitted                              |
| ------------------------------------- | -------------------------------------------- |
| `Rapid { x; y; z }`                   | `G0 X.. Y.. Z..`                             |
| `Linear ({ x; y; z }, feed)`          | `G1 X.. Y.. Z.. F..`                         |
| `ArcCW (target, center, feed)`        | `G2 X.. Y.. Z.. I.. J.. F..`                  |
| `ArcCCW (target, center, feed)`       | `G3 X.. Y.. Z.. I.. J.. F..`                  |
| `Dwell seconds`                       | `G4 P..`                                     |
| `ToolChange n`                        | `T.. M6`                                     |
| `SpindleSpeed speed`                  | `M3 S..`                                     |
| `Sequence moves`                      | (walks `moves` in order; no line of its own) |

All coordinates and feedrates print with 4 decimal places (`%.4f`).

`ArcCW`/`ArcCCW`'s `I`/`J` are **GRBL-style relative center offsets**,
computed as `center - current_position` at the moment the arc is
emitted — not the center's absolute coordinates. This is why the
emitter has to track position across the whole walk rather than
handling each move in isolation: the very next `I`/`J` (or the next
`ArcCW`/`ArcCCW` after that) depends on where the *previous* move left
the tool.

Guanaco's `gcode_emit` accepts three shapes for the top-level value:
a single move, an explicit `Sequence of move list`, or — most
commonly — a **bare list of moves** with no `Sequence` wrapper at all
(`::`/`[]`-built, e.g. whatever `main` evaluates to in the
[Getting Started](Getting-Started) example). All three walk the same
way; `Sequence` is just a constructor that happens to *contain* a list
rather than *being* one.

## When it fails

If `main` doesn't evaluate to something shaped like the table above —
e.g. a plain tuple, like the "shapes" example in
[Examples](Examples) — the G-code step reports which piece didn't
match (`gcode: expected a move constructor, got tuple`, `gcode: point
is missing a float 'x' field`, etc.) to stderr and fails, rather than
emitting garbage. In debug mode (`./guanaco input.gua`, no `-o`) this
shows up right after the `--- G-code preview ---` header; with `-o`,
Guanaco exits non-zero and writes nothing.
