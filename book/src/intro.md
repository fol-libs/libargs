# Introduction

`libargs` is a pure-FOL (`fol 0.8.x`, `fol_model = "memo"`) declarative CLI
argument parser, colored help & error renderer, typo suggester, shell completion
generator, and Unix `man(7)` manpage emitter. It is shipped strictly as a pure
static library (`kind = "lib"`) depending only on FOL's bundled `std` and
[`libcolr`](https://github.com/fol-libs/libcolr).

## Design Principles

1. **Pure Core, Thin OS Shell**
   - `parse_argv(cmd, argv, env)` is a 100% pure `fun[exp]` that never reads
     process state, never writes stdout/stderr, and never exits. Downstream CLIs
     can unit-test their entire command surface deterministically in milliseconds.
   - Effectful operations (`render_help_styled`, `render_error_styled`,
     `resolve_color_policy`, `detect_term_width`, `parse_os`,
     `parse_os_with_policy`, `run_or_exit`) live in explicit `pro[exp]` wrappers.
2. **Flat Arena Trees (Zero Recursive Types)**
   - `Command` stores all nodes in a flat `nodes: vec[CommandNode]` arena where
     `nodes[0]` is the root and `cmd.subcommand(child)` rebases all node IDs,
     parent links, and child lists automatically.
   - `Matches` stores the matched subcommand chain as a flat `frames: vec[MatchFrame]`
     plus an integer `cursor`, supporting arbitrary subcommand depth without
     recursive types.
3. **Canonical Root-Package Types**
   - Every public type (`Command`, `Arg`, `ArgGroup`, `Matches`, `ParseOutcome`,
     `ArgError`, `HelpConfig`, `HelpTheme`, `ShellKind`, `SpecIssue`) is declared
     directly in the `libargs` root namespace with zero `ali[exp]` wrappers.
   - `libcolr` types (`libcolr::ColorPolicy`, `libcolr::Style`) are used directly
     by their canonical names.
4. **Static Invariant Proofs**
   - `src/types.fol` exports formally proved `thm[exp]` invariants checked during
     `oslo make verify`: `short_dash_rejected`, `short_eq_rejected`,
     `short_space_rejected`, `arity_bounded_ordered`, and `exit_codes_distinct`.

## Adding `libargs` to a FOL Project

In `build.fol`:

```fol
build.add_dep({
    alias = "libargs",
    source = "git",
    target = "git+https://github.com/fol-libs/libargs.git",
    version = "tag:v0.1.0",
});
```

Import both `libargs` (and `libcolr` if calling styled renderers directly):

```fol
use std: pkg = {"std"};
use libcolr: pkg = {"libcolr"};
use libargs: pkg = {"libargs"};
```

## Standard Exit Codes

| Constant | Value | Meaning |
|---|---|---|
| `libargs::EXIT_OK` | `0` | Successful parse, `--help`/`-h`, or `--version`/`-V` |
| `libargs::EXIT_USAGE` | `2` | Usage, validation, or argument parsing error |
