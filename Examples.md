# Examples

These are all real, runnable `.gua` programs. The first two are exactly
the built-in demos Guanaco runs when you invoke it with no arguments
(`./guanaco`); the third combines features from later in this wiki that
aren't in either built-in demo.

## 1. Motion IR: `ring`/`square`

```ocaml
let square s =
  Linear ({ x = s; y = 0.0 }, 500.0) :: []

let rec ring n r =
  match n with
  | 0 -> []
  | n -> square r @ ring (n - 1) r

let main = ring 3 5.0
```

`square s` builds a single-element list holding one `Linear` move to
`(s, 0)` at feedrate 500. `ring n r` calls `square r` `n` times and
appends the results with `@` — recursing down to `0` via `match`. This
demo is intentionally simple (it doesn't actually rotate anything
between repeats, despite the name), so `ring 3 5.0` evaluates to three
*identical* `Linear` moves:

```
main = [Linear ({ x = 5; y = 0 }, 500); Linear ({ x = 5; y = 0 }, 500); Linear ({ x = 5; y = 0 }, 500)]

G1 X5.0000 Y0.0000 Z0.0000 F500.0000
G1 X5.0000 Y0.0000 Z0.0000 F500.0000
G1 X5.0000 Y0.0000 Z0.0000 F500.0000
```

This is the shape that made the case for Guanaco in the first place —
run it with `./guanaco path.gua` and you'll see the full pipeline: the
token stream, the parsed AST, the evaluated `main` value shown above,
and finally these three `G1` lines as a G-code preview. See
[Motion & G-code](Motion-and-Gcode) for what every move constructor
emits, and [Getting Started](Getting-Started) for the CLI modes.

## 2. Variants, records, and list recursion

This one exercises features the first demo doesn't: a multi-field
(tuple) constructor, record field access, and structural recursion
over a list.

```ocaml
type shape =
  | Circle of float
  | Rectangle of float * float

let area s =
  match s with
  | Circle r -> r *. r
  | Rectangle (w, h) -> w *. h

type point = { x : float; y : float }

let midpoint p q =
  { x = (p.x +. q.x) /. 2.0; y = (p.y +. q.y) /. 2.0 }

let rec sum_list xs =
  match xs with
  | [] -> 0
  | head :: tail -> head + sum_list tail

let main =
  let c = Circle 2.0 in
  let r = Rectangle (3.0, 4.0) in
  let p = { x = 0.0; y = 0.0 } in
  let q = { x = 4.0; y = 3.0 } in
  let m = midpoint p q in
  let total = sum_list (1 :: 2 :: 3 :: []) in
  (area c, area r, m, total)
```

`main` here is a plain tuple, not motion data, so the G-code step
correctly reports that it isn't shaped like `move` data instead of
emitting anything:

```
main = (4, 12, { x = 2; y = 1.5 }, 6)

gcode: expected a move constructor, got tuple
```

That's expected — this demo is about the language, not G-code output.

## 3. Records, pattern matching, and exceptions together

```ocaml
type point = { x : float; y : float }

let origin = { x = 0.0; y = 0.0 }
let moved = { origin with x = 5.0 }

let describe p =
  match p with
  | { x = 0.0; y = 0.0 } -> "origin"
  | { x; y } -> "elsewhere"

exception Invalid_arg of string

let safe_div a b =
  if b = 0 then raise (Invalid_arg "division by zero") else a / b

let describe_div a b =
  try safe_div a b with
  | Invalid_arg _ -> -1

let doubled = List.map (fun n -> n * 2) (1 :: 2 :: 3 :: [])

let main =
  (describe origin, describe moved, moved.x,
   describe_div 10 2, describe_div 10 0, doubled)
```

Walking through it: `moved` is built from `origin` via functional
record update, so only `x` changes. `describe` pattern-matches on the
record, falling through to the `{ x; y }` shorthand arm (binding both
fields, unused here) for anything that isn't exactly the origin.
`safe_div` raises a declared exception on the invalid case;
`describe_div` catches it and substitutes `-1`. `doubled` runs
`List.map` fully applied to a function and a list in one call. This
evaluates to:

```
main = ("origin", "elsewhere", 5, 5, -1, [2; 4; 6])
```

See the [Language Guide](Language-Guide) for the rest of the language
these examples draw from — destructuring `let`, the full pattern
grammar, operator precedence, and the numeric builtins.
