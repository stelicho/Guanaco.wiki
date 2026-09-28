# Getting Started

## Build

Guanaco is plain C11 with no external dependencies beyond the standard
library, built with the `Makefile` in the repository root:

```
git clone https://github.com/stelicho/Guanaco.git
cd Guanaco
make            # build the `guanaco` binary
make test       # build, then run the built-in demos as a smoke test
make clean      # remove the binary and object files
```

Every push and pull request against `main` runs `make` and `make test`
via GitHub Actions, so `main` should always build cleanly.

## Running Guanaco

The CLI has three modes:

```
./guanaco                          run the built-in demos
./guanaco input.gua                tokenize + parse + eval + print debug info
./guanaco input.gua -o output.gcode   the real pipeline: write G-code to a file
```

- **No arguments** runs two built-in samples through the full pipeline —
  useful for confirming the build works and for seeing what the debug
  output looks like without writing a file first.
- **`input.gua` alone** parses and evaluates the file, then prints:
  the token stream, the parsed AST, the evaluated result of `main`, and
  (if `main` is shaped like motion data) a preview of the G-code it
  would produce. Nothing is written to disk. This is the mode to reach
  for while writing a program.
- **`input.gua -o output.gcode`** is the real pipeline: no debug
  output, just evaluate `main` and write the resulting G-code to
  `output.gcode`. This is what you'd actually feed to a controller.

If parsing fails, Guanaco prints one `line:col: error: ...` diagnostic
per problem it can recover from and resynchronize at (see the
[Language Guide](Language-Guide) for what "recover" means here), then
exits non-zero. If parsing succeeds but evaluation fails at runtime —
an unbound variable, a type mismatch, an unmatched `match`, an
uncaught exception, etc. — Guanaco prints a single
`line:col: runtime error: ...` (or `uncaught exception: ...`)
diagnostic and exits immediately. There is no partial output on a
runtime error: G-code is only written after the whole evaluation of
`main` succeeds.

## Your first program

Every Guanaco program is a sequence of top-level `let`/`type`/`exception`
declarations. There is no `main` *function* — `main` is a top-level
**binding** whose *value*, once evaluated, is what gets turned into
G-code (or, in debug mode, just printed).

Create `hello.gua`:

```ocaml
let square s =
  Linear ({ x = s; y = 0.0 }, 500.0)
  :: Linear ({ x = s; y = s }, 500.0)
  :: Linear ({ x = 0.0; y = s }, 500.0)
  :: Linear ({ x = 0.0; y = 0.0 }, 500.0)
  :: []

let main = square 10.0
```

Run it in debug mode first to see what it evaluates to:

```
./guanaco hello.gua
```

Near the bottom you'll see `main = [Linear (...); Linear (...); ...]`
followed by a G-code preview — four `G1` lines tracing a 10x10 square.
Once it looks right, write the real file:

```
./guanaco hello.gua -o hello.gcode
```

From here, the [Language Guide](Language-Guide) covers the rest of the
language, and [Motion & G-code](Motion-and-Gcode) covers every move
constructor (`Rapid`, `Linear`, `ArcCW`/`ArcCCW`, `Dwell`, `ToolChange`,
`SpindleSpeed`, `Sequence`) and exactly what line of G-code each one
produces.
