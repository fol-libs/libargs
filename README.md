# libargs

Pure-FOL (`fol 0.8.x`, `fol_model = "memo"`) declarative CLI argument parser,
colored help & error renderer, typo suggester, shell completion generator, and
Unix `man(7)` manpage emitter. Pure library (`kind = "lib"`) with dependencies
strictly limited to FOL's bundled `std` and [`libcolr`](https://github.com/fol-libs/libcolr).

## Features

- **Flat Arena `Command` & `Matches` Trees**: zero recursive types, zero `ali[exp]`
  wrappers, arbitrary subcommand nesting depth (`cmd.subcommand(...)`), and static
  `thm[exp]` proofs for short-flag, arity, and exit-code invariants.
- **Strict POSIX/GNU Parsing (`parse_argv`)**: 100% pure `fun[exp]` core supporting
  short clustering (`-ims`, `-vvq`), attached short values (`-n5`, `-ivn5`),
  `--opt=val` & `--opt=`, `--` terminator, bare `-` stdin sentinel, negative numeric
  lookahead (`--seed -42`), negatable flags (`--no-<flag>`), fixed/variable `num_args`
  groups (`get_groups`), `value_delimiter`, `global` propagation, `stop_at_positional`,
  `trailing_var_arg`, and `allow_external_subcommands`.
- **Typed Extraction & Provenance**: strict `Str`, `Int`, `Flt`, `Bool`, and `Path`
  validation, inclusive `int_range`/`flt_range`, `possible_values`, `CLI > Env > Default`
  precedence with `ValueSource`, plus `conflicts_with`, `requires`, and `ArgGroup`.
- **Typo Suggestions & Static Spec Linter**: Damerau-Levenshtein (OSA) tips for
  unknown flags, subcommands, and enum choices; `validate_spec` catches collisions,
  invalid names, bad arities/ranges, positional ordering bugs, and dangling references.
- **Colored Help & Errors via `libcolr`**: ANSI-aware wrapping (`libcolr::visible_len`),
  auto-omitted sections, `NO_COLOR`/`CLICOLOR`/`CLICOLOR_FORCE`/`isatty` support, and
  strict `libcolr::strip_ansi(styled) == plain` equivalence.
- **Completions & Manpages**: generate `Bash`, `Zsh`, `Fish`, and `Oslo` completions
  and Unix `man(7)` roff manpages directly from the same `Command` tree.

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
        .arg(libargs::positional("name").required(true).help("Person to greet"));
};

pro[] main(): int = {
    var cmd: libargs::Command = build_cli();
    when (libargs::parse_os([bor]cmd)) {
        is(libargs::ParseOutcome::Ok(m)) {
            var who: str = m.get_str_or("name", "world");
            var times: int = m.get_int_or("repeat", 1);
            var verbose: bol = m.is_present("verbose");
            return libargs::EXIT_OK;
        }
        is(libargs::ParseOutcome::Help(text)) {
            var _w: str = std::io::write(text);
            return libargs::EXIT_OK;
        }
        is(libargs::ParseOutcome::Version(text)) {
            var _w: str = std::io::write(text + "\n");
            return libargs::EXIT_OK;
        }
        is(libargs::ParseOutcome::Err(err)) {
            var pol: libcolr::ColorPolicy = libargs::resolve_color_policy(libargs::ColorMode::Auto);
            var _e: str = std::io::write_err(libargs::render_error_styled([bor]err, [bor]pol));
            return libargs::EXIT_USAGE;
        }
    };
};
```

## Module Overview

| Module | Responsibility |
|---|---|
| `src/lib.fol`, `src/types.fol` | Facade constants (`VERSION`, `EXIT_OK`, `EXIT_USAGE`), canonical types, `thm[exp]` proofs |
| `src/arg.fol`, `src/command.fol` | Fluent `Arg`, `ArgGroup`, and arena-backed `Command` builders & lookups |
| `src/value.fol`, `src/validate.fol` | Strict typed value parsers, range/choice predicates, and `validate_spec` linter |
| `src/parser.fol`, `src/matches.fol` | Pure `parse_argv` state machine and typed `Matches` query API |
| `src/suggest.fol` | Damerau-Levenshtein (OSA) edit distance and flag/subcommand/choice suggestions |
| `src/wrap.fol`, `src/help.fol` | ANSI-aware wrapping plus plain (`fun`) and `libcolr`-styled (`pro`) help/error renderers |
| `src/os.fol` | Hosted OS wrappers (`resolve_color_policy`, `detect_term_width`, `parse_os`, `run_or_exit`) |
| `src/complete.fol`, `src/man.fol` | `Bash`, `Zsh`, `Fish`, `Oslo` completion emitters and `man(7)` roff generator |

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
