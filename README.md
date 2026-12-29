# libargs

Pure-FOL (`fol 0.8.x`, `fol_model = "memo"`) declarative CLI argument parser,
colored help & error renderer, typo suggester, shell completion generator, and
Unix `man(7)` manpage emitter. Pure library (`kind = "lib"`) depending strictly
on FOL's bundled `std` and [`libcolr`](https://github.com/fol-libs/libcolr).

## Features

- **Flat Arena `Command` & `Matches` Trees**: zero recursive types, zero `ali[exp]`
  wrappers, arbitrary subcommand nesting (`subcommand`, `alias`, `hidden`,
  per-node `with_version`, `arg_required_else_help`), and formally proved
  `thm[exp]` invariants (`src/types.fol`, `src/wrap.fol`).
- **Strict POSIX/GNU Parsing (`parse_argv` / `parse_argv_detailed`)**: 100% pure
  `fun[exp]` core supporting short clusters (`-ims`, `-vvq`), attached values
  (`-n5`, `-ivn5`), `--opt=val`/`--opt=`, `--`, bare `-`, negative numeric
  lookahead (integers, decimals, scientific notation), negatable flags
  (`--no-<flag>`), `default_missing_value`, `overrides_with`, `num_args` groups
  (`get_groups`), `value_delimiter`, `global` propagation, `stop_at_positional`,
  `trailing_var_arg`, and `allow_external_subcommands`.
- **Typed Extraction, Order & Provenance**: strict `Str`, `Int`, `Flt`, `Bool`,
  and `Path` parsing, `get_many_flt`, inclusive `int_range`/`flt_range`,
  `possible_values`, `CLI > Env > Default` precedence (`ValueSource`), exact
  argv occurrence tracking (`indices_of`, `events`), plus `conflicts_with`,
  `requires`, and `ArgGroup`.
- **Typo Suggestions & Static Spec Linter**: Damerau-Levenshtein (OSA) tips for
  unknown flags (including single-dash hints), subcommands, and enum choices;
  `validate_spec` catches collisions, invalid names/defaults/aliases, bad arity
  or ranges, positional ordering bugs, and dangling references.
- **Colored Help, Errors & OS Shell via `libcolr`**: ANSI-aware wrapping with
  SGR preservation across line breaks (`wrap_text`), `render_help_for_path_styled`,
  `render_error_styled_with_theme`, `resolve_color_policy` /
  `resolve_stderr_color_policy`, `effective_color_mode`, `run_outcome` /
  `run_or_exit` (`RunOutcome`), and strict `libcolr::strip_ansi(styled) == plain`.
- **Completions & Manpages**: generate `Bash`, `Zsh`, `Fish`, and `Oslo`
  completions (honoring `ValueHint`, aliases, hidden items, and exclusions) and
  Unix `man(7)` manpages (`render_manpage` / `render_manpage_for_cmd`).

## Installation

In `build.fol`:

```fol
build.add_dep({
    alias = "libargs",
    source = "git",
    target = "git+https://github.com/fol-libs/libargs.git",
    version = "tag:v0.1.0",
});
```

## Quickstart

```fol
use libargs: pkg = {"libargs"};

fun build_cli(): libargs::Command = {
    return libargs::cmd_new("greeter")
        .with_version("0.1.0")
        .about("Greet users from the command line")
        .arg(libargs::flag("verbose").short("v").count(true).global(true).help("Increase verbosity"))
        .arg(libargs::option("repeat").short("n").int_range(1, 100).default_val("1").env("GREET_REPEAT").help("Repeat count"))
        .arg(libargs::option("format").possible_values({ "plain", "json" }).default_missing_value("json").help("Output format"))
        .arg(libargs::positional("name").required(true).value_hint(libargs::ValueHint::Unknown).help("Person to greet"));
};

pro[] main(): int = {
    var cmd: libargs::Command = build_cli();
    when (libargs::run_outcome([bor]cmd)) {
        is(libargs::RunOutcome::Ok(m)) {
            var who: str = m.get_str_or("name", "world");
            var times: int = m.get_int_or("repeat", 1);
            var verbose: bol = m.is_present("verbose");
            return libargs::EXIT_OK;
        }
        is(libargs::RunOutcome::Exit(code)) {
            return code;
        }
    };
};
```

## Module Overview

| Module | Responsibility |
|---|---|
| `src/lib.fol`, `src/types.fol` | Facade constants (`VERSION`, `EXIT_OK`, `EXIT_USAGE`), canonical types (`ValueHint`, `ParsedEvent`, `DetailedParse`, `RunOutcome`), `thm[exp]` proofs |
| `src/arg.fol`, `src/command.fol` | Fluent `Arg`, `ArgGroup`, and arena-backed `Command` builders & lookups |
| `src/value.fol`, `src/validate.fol` | Strict typed value parsers, range/choice predicates, and `validate_spec` linter |
| `src/parser.fol`, `src/matches.fol` | Pure `parse_argv` / `parse_argv_detailed` engine and `Matches` query API (`get_many_flt`, `indices_of`, `events`) |
| `src/suggest.fol` | Damerau-Levenshtein (OSA) edit distance and flag/subcommand/choice suggestions |
| `src/wrap.fol`, `src/help.fol` | SGR-preserving wrapping + `clamp_help_width` proofs; plain (`fun`) and styled (`pro`) help/error renderers |
| `src/os.fol` | Hosted OS wrappers (`effective_color_mode`, `resolve_color_policy`, `resolve_stderr_color_policy`, `detect_term_width`, `parse_os`, `run_outcome`, `run_or_exit`) |
| `src/complete.fol`, `src/man.fol` | `Bash`, `Zsh`, `Fish`, `Oslo` completion emitters and `man(7)` roff generators (`render_manpage`, `render_manpage_for_cmd`) |

## Commands

Build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo):

```sh
oslo make fmt       # format all FOL files
oslo make check     # typecheck and verify all theorems
oslo make test      # run pure parser, linter, golden help, completion, and manpage suites
oslo make verify    # fmt-check + check + test
oslo make build     # build static library into .fol/install/lib/liblibargs.a
```

## Documentation & Attribution

- Full handbook: [`book/`](book/src/SUMMARY.md) (build locally with `mdbook build book`)
- Upstream credits: [ACKNOWLEDGMENT.md](ACKNOWLEDGMENT.md)
- License: MIT — see [LICENSE](LICENSE)
