# Guanaco Wiki

Guanaco is a host-side compiler/generator for CNC and 3D-printer toolpaths.
Instead of writing G-code as a flat list of coordinates, you describe tool
motion as **functional expressions and algebraic data types**, in a small
OCaml-flavored language. Guanaco parses and evaluates that description,
then emits standard G-code/M-code/T-code text that runs unmodified on
existing controllers (GRBL, Marlin, LinuxCNC, etc).

This wiki is a user guide for the language and the CLI. For the project's
own design notes, module-by-module status, and versioning policy, see the
[README](https://github.com/stelicho/Guanaco#readme) instead — this wiki
is about *using* Guanaco, the README is about *building/maintaining* it.

## Pages

- **[Getting Started](Getting-Started)** — build it, run it, write your
  first `.gua` file.
- **[Language Guide](Language-Guide)** — a full tour of the language:
  bindings, functions, pattern matching, records, ADTs, lists, tuples,
  exceptions, and the built-in numeric functions.
- **[Motion & G-code](Motion-and-Gcode)** — the built-in `point`/`move`
  vocabulary and exactly what G-code each constructor emits.
- **[Examples](Examples)** — complete, runnable programs, walked through
  line by line.

## In a hurry?

```
git clone https://github.com/stelicho/Guanaco.git
cd Guanaco
make
./guanaco                     # run the built-in demos
./guanaco path.gua            # tokenize/parse/eval + debug dump
./guanaco path.gua -o out.gcode  # write real G-code to a file
```

Then head to [Getting Started](Getting-Started) for the walkthrough, or
[Examples](Examples) if you'd rather learn from working code first.
