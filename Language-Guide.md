# Language Guide

Guanaco's language borrows OCaml's expression forms — `let`, `match`,
algebraic data types, currying — because they're a good fit for
describing shapes, without pulling in a full OCaml toolchain. It is
**not** full OCaml: there is no module system and no type checker.
Record literals and constructor applications are *self-describing* at
their use site instead — a bare `UIDENT` like `Circle` or `Not_found`
works as a constructor/exception tag the instant it's used, with no
`type`/`exception` declaration required.

A Guanaco program is a sequence of top-level `let`, `type`, and
`exception` declarations. Whichever `let` is named `main` is the
program's result — see [Getting Started](Getting-Started).

## Comments

```ocaml
(* a comment, which may (* nest *) safely *)
```

## Literals and basic types

```ocaml
42          (* int *)
3.14        (* float -- ints and floats are distinct; see "Numbers" below *)
true, false (* bool *)
"hello\n"   (* string, with \n \t \r \\ \" escapes *)
```

## Bindings

```ocaml
let name = 5
let add a b = a + b            (* function of two arguments *)
let rec fact n =                (* recursive; requires at least one parameter *)
  if n = 0 then 1 else n * fact (n - 1)
```

`let name = value in body` is the expression form, usable anywhere:

```ocaml
let area =
  let r = 2.0 in
  r *. r *. 3.14159
```

`let` can also destructure a tuple or record pattern instead of naming
a single value — see "Destructuring `let`" below. `let rec` always
needs a plain name (there's nothing to recurse into with a pattern) and
at least one parameter (a non-function `let rec` is a runtime error).

## Numbers

Ints and floats are **distinct** and don't mix: `+`/`-`/`*`/`/` are
int-only, `+.`/`-.`/`*.`/`/.` are float-only, and mixing kinds (or
using the wrong operator family) is a runtime error. Convert with
`float_of_int` / `int_of_float`. Numeric builtins: `sin`, `cos`, `sqrt`
(all float → float) — handy for helices, involute gears, or spirals
computed rather than hand-plotted. Integer division by zero is a
runtime error.

## Operators, tightest to loosest

| Tightest → Loosest                          | Operators                          |
| -------------------------------------------- | ----------------------------------- |
| field access                                 | `.field`                            |
| function/constructor application            | `f x`, `Circle 2.0`                 |
| unary negation                               | `-`, `-.`                           |
| multiplicative                               | `*`, `/`, `*.`, `/.`                |
| additive                                     | `+`, `-`, `+.`, `-.`                |
| cons (right-assoc)                           | `::`                                |
| append (right-assoc)                         | `@`                                 |
| comparison                                   | `<`, `<=`, `>`, `>=`                |
| equality                                     | `=`, `<>`                           |
| logical and (short-circuit)                  | `&&`                                |
| logical or (short-circuit)                   | `\|\|`                                |
| bare-comma tuples                            | `,`                                  |

`=`/`<>` do **structural** equality/inequality, recursing into
lists/tuples/records/constructors. `<`/`<=`/`>`/`>=` only work on
int/float/string — there's no ordering defined on compound values.

## Functions

Anonymous functions with `fun`, and full currying:

```ocaml
let add = fun a b -> a + b
let add5 = add 5        (* partial application: a closure over a=5 *)
let eleven = add5 6
```

## `if`

```ocaml
if x > 0 then "positive" else "non-positive"
```

Both branches are required (there's no statement-`if`); the condition
must be a `bool`.

## Tuples and lists

```ocaml
let pair = (1, 2.0, "three")     (* a 3-tuple *)
let xs = [1; 2; 3]               (* sugar for 1 :: 2 :: 3 :: [] *)
let ys = xs @ [4; 5]              (* append *)
```

## Algebraic data types and pattern matching

```ocaml
type shape =
  | Circle of float
  | Rectangle of float * float     (* multi-field: bundled as a tuple *)

let area s =
  match s with
  | Circle r -> r *. r *. 3.14159
  | Rectangle (w, h) -> w *. h
```

`type` declarations are parsed for documentation but never checked —
you can construct `Circle 2.0` whether or not `shape` was ever declared.
Constructors take zero or one argument; a "multi-field" constructor
just takes one tuple argument, same as OCaml sugar.

`match` patterns: wildcard `_`, variables (which bind), int/float/
bool/string literals, `[]`/`::`, tuples, constructors (nullary or with
one nested pattern), and records. There are no or-patterns.

Record patterns may **omit fields** — only the ones you list are
checked, since there's no type to check exhaustiveness against — and
support field shorthand, `{ x; y }` as sugar for `{ x = x; y = y }`:

```ocaml
let describe p =
  match p with
  | { x = 0.0; y = 0.0 } -> "origin"
  | { x; y } -> "elsewhere"   (* binds x and y from the record's fields *)
```

## Records

```ocaml
type point = { x : float; y : float }

let p = { x = 1.0; y = 2.0 }
let px = p.x                      (* field access *)
let moved = { p with x = 5.0 }    (* functional update: copies every
                                      field except the ones overridden *)
```

`{ base with field = expr; ... }` is disambiguated from a plain record
literal automatically — you never need to write anything different for
one versus the other.

## Destructuring `let`

`let <pattern> = value in body` works for parenthesized tuple patterns
and brace record patterns (with the same field-shorthand as `match`):

```ocaml
let (a, b) = (1, 2) in a + b        (* 3 *)
let { x; y } = p in x +. y
```

This form only works inside `let ... in`; top-level `let` and `let rec`
still require a plain name.

## `List.map` and `List.iter`

```ocaml
let doubled = List.map (fun n -> n * 2) [1; 2; 3]   (* [2; 4; 6] *)
let checked = List.iter (fun n -> if n < 0 then raise (Invalid_arg "negative") else n) xs
```

These aren't ordinary curried values — they only work applied to
**both** arguments in one call, `List.map f xs`. Writing `List.map f`
alone (to apply the list later) reports a clear error rather than
"unbound variable", but genuinely doesn't work — there's no delayed/
partial form. `List.iter`'s real use is forcing evaluation across
every element (e.g. so a checking function can raise on the first bad
one) — Guanaco has no mutation or I/O builtins, so it has no other
observable side effect (yet) to iterate for.

`Module.name` is general syntax, not `List`-specific: any `UIDENT.lident`
is parsed as one qualified identifier. Only `List.map`/`List.iter`
currently mean anything; anything else (`Foo.bar`) is just an
identifier that's unbound unless something else defines it.

## Exceptions

```ocaml
exception Not_found
exception Invalid_arg of string

let safe_div a b =
  if b = 0 then raise (Invalid_arg "division by zero") else a / b

let describe_div a b =
  try
    let r = safe_div a b in
    "ok"
  with
  | Invalid_arg msg -> "caught"   (* msg is bound here (the string passed
                                      to Invalid_arg above) even though
                                      this example doesn't use it *)
  | Not_found -> "not found"
```

`exception Name [of type]` declarations are parsed like a `type`
variant case, purely for documentation — like constructors, any
`UIDENT` already works as an exception tag the moment it's `raise`d, no
declaration required. `raise` is an ordinary function (`raise expr` is
just unary application, like `sin x`), so it works anywhere a function
call does. `try body with pattern -> expr | ...` reuses exactly the
same pattern grammar as `match`. An exception with nothing to catch it
is fatal — Guanaco prints `line:col: uncaught exception: ...` and
exits, the same way a runtime type error would.

## Errors

There's no type checker, so most mistakes surface at runtime rather
than parse time: an unbound variable, calling a non-function, an
arithmetic operator given the wrong kind, a `match` with no matching
arm, a record missing a field, an uncaught exception. Each prints one
`line:col: runtime error: ...` (or `uncaught exception: ...`) line to
stderr and stops the program — there's no recovery once evaluation is
running (unlike `try`/`with`, which is Guanaco's *only* way to
recover from something at runtime instead of crashing).
