# Introduction

`libargs` is a pure-FOL (`fol` 0.11.1 or newer, `fol_model = "memo"`) declarative CLI
argument parser, themed help & diagnostics renderer, multi-candidate typo
suggester, dynamic & static shell completion engine, and Unix `man(7)` manpage
generator. It delivers full Rust `clap` v4 + Go `cobra`/`pflag` parity with
curated [`libcolr`](https://github.com/fol-libs/libcolr) styling and is shipped
strictly as a pure static library (`kind = "lib"`, no `cmd/`) depending only on
FOL's bundled `std` and `libcolr`.

## Design Principles

1. **Pure Core, Thin OS Shell**
   - `parse_argv`, `parse_argv_detailed`, `parse_argv_with_prog`,
     `parse_argv_detailed_with_prog`, `complete_argv`, `validate_spec`,
     `render_help_plain`, `render_help_plain_with_env`, `render_error_plain`,
     `render_warning_plain`, `render_tree_plain`, `generate_completion`,
     `cmd_to_json*`, `matches_to_json*`, `error_to_json*`, `candidates_to_json`,
     and `render_manpage` / `render_manpage_for_cmd` are 100% pure `fun[exp]`
     routines with zero process or I/O side effects.
   - Effectful operations (`render_help_styled`, `render_help_styled_with_env`,
     `render_help_for_path_styled`, `render_error_styled`,
     `render_error_styled_with_theme`, `render_warning_styled`,
     `render_tree_styled`, `resolve_color_policy`,
     `resolve_stderr_color_policy`, `detect_term_width`, `parse_os`,
     `parse_os_with_policy`, `run_outcome`, `run_or_exit`) live in explicit
     `pro[exp]` wrappers.
2. **Flat Arena Trees (Zero Recursive Types)**
   - `Command` stores all nodes in a flat `nodes: vec[CommandNode]` arena where
     `nodes[0]` is the root and `cmd.subcommand(child)` rebases all node IDs,
     parent links, and child lists automatically.
   - `Matches` stores the matched subcommand chain as a flat `frames: vec[MatchFrame]`
     plus an integer `cursor`, supporting arbitrary subcommand depth without
     recursive types.
3. **Canonical Root-Package Types**
   - Every public type (`Command`, `CommandGroup`, `Arg`, `PossibleValue`,
     `ArgCondition`, `ArgGroup`, `ValueType`, `ValueHint`, `ValueSource`,
     `ParsedEvent`, `Matches`, `ParseOutcome`, `DetailedParse`, `RunOutcome`,
     `ArgError`, `HelpConfig`, `HelpTheme`, `ShellKind`, `CompletionCandidate`,
     `SpecIssue`) is declared directly in the `libargs` root namespace with zero
     `ali[exp]` wrappers.
   - `libcolr` types (`libcolr::ColorPolicy`, `libcolr::Style`) are used directly
     by their canonical names.
4. **Static Invariant Proofs**
   - `src/types.fol`: `short_dash_rejected`, `short_eq_rejected`,
     `short_space_rejected`, `arity_bounded_ordered`, `exit_codes_distinct`.
   - `src/value.fol`: `duration_units_ordered`, `byte_binary_units_ordered`,
     `byte_decimal_below_binary`.
   - `src/wrap.fol`: `clamp_help_width_bounds` (`40..160`),
     `clamp_help_width_default` (`0 -> 80`).

## Module Map

| Module | Purpose |
|---|---|
| `src/lib.fol`, `src/types.fol` | Constants (`VERSION`, `EXIT_OK`, `EXIT_USAGE`), canonical types, enum helpers, core proofs |
| `src/arg.fol`, `src/command.fol` | `PossibleValue`, `Arg`, `ArgGroup`, arena `Command`, Cobra shorthands, `cmd_with_completion_subcommand` |
| `src/value.fol`, `src/validate.fol` | Strict typed value parsers, unit proofs, `canonicalize_possible_value`, `validate_spec` |
| `src/parser.fol`, `src/matches.fol` | Full Clap v4 + Cobra parser engine and typed `Matches` query API |
| `src/suggest.fol` | Damerau-Levenshtein (OSA) edit distance, `suggest_top`, `suggest_for` synonyms |
| `src/wrap.fol`, `src/help.fol` | SGR-preserving wrapping, 5 built-in `libcolr` themes, categorized help, errors/warnings, Unicode tree |
| `src/os.fol` | Hosted OS wrappers (`effective_color_mode`, stdout/stderr policies, `parse_os`, `run_outcome`) |
| `src/complete.fol`, `src/man.fol` | Dynamic `complete_argv`, `Bash`/`Zsh`/`Fish`/`oslo.completion.spec`/`Carapace` YAML, categorized `man(7)` roff |
| `src/json.fol` | Zero-dep pure RFC 8259 JSON exporters (`cmd_to_json*`, `matches_to_json*`, `error_to_json*`, `candidates_to_json`) |

## Adding `libargs` to a FOL Project

In `build.fol`:

```fol
build.add_dep({
    alias = "libargs",
    source = "git",
    target = "git+https://github.com/fol-libs/libargs.git",
    version = "tag:v0.2.0",
});
```

Import `libargs` (and `libcolr` when invoking styled renderers directly):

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
