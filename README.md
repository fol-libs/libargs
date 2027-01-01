# libargs

Pure-FOL (`fol` 0.11.1 or newer, `fol_model = "memo"`) declarative CLI argument parser,
themed help & diagnostics renderer, multi-candidate typo suggester, dynamic &
static shell completion engine, and Unix `man(7)` manpage generator. Shipped
strictly as a pure static library (`kind = "lib"`, no `cmd/`) with full Rust
`clap` v4 + Go `cobra`/`pflag` parity and dependencies strictly limited to
FOL's bundled `std` and [`libcolr`](https://github.com/fol-libs/libcolr).

## Features

- **Clap v4 + Cobra/pflag Spec & Static Linter**: flat arena `Command` &
  `Matches` trees (zero recursive types, zero `ali[exp]` wrappers), `SetFalse`,
  rich `PossibleValue` (help, aliases, hidden), `CommandGroup`, `help_heading`,
  `display_order`, `deprecated`, `suggest_for`, Cobra shorthands
  (`persistent_arg`, `mark_flags_mutually_exclusive`,
  `mark_flags_required_together`, `mark_flags_one_required`, `exact_args`,
  `min_args`, `max_args`, `range_args`, `no_args`), conditional constraints
  (`requires_if`, `required_unless_present*`, `required_if_eq`,
  `default_value_if`, `exclusive`), static `validate_spec`, and proved
  `thm[exp]` invariants (`src/types.fol`, `src/value.fol`, `src/wrap.fol`).
- **Pure POSIX/GNU/Clap/Cobra Parser (`parse_argv` / `parse_argv_with_prog`)**:
  short clusters (`-ims`, `-vvq`), attached values (`-n5`, `-o=val`),
  `--flag=true|false`, `--opt=val`, `--`, bare `-`, `override_self`,
  `require_equals`, `value_terminator`, `last`, `allow_negative_numbers`,
  `ignore_case` canonicalization, unambiguous prefix inference
  (`infer_subcommands`, `infer_long_args`), `subcommand_negates_reqs`,
  `args_conflicts_with_subcommands`, `subcommand_precedence_over_arg`,
  `traverse_children`, `multicall`, `trailing_var_arg`,
  `allow_external_subcommands`, deprecation warnings, and `suggest_top`.
- **Rich Typed Parsers & `Matches` Getters**: strict `Str`, `Int`, `UInt`,
  `Flt`, `Bool`, `Path`, `KeyVal`, `Duration` (`1h30m`, `500ms`), `ByteSize`
  (`64MiB`, `512KB`), and `NonEmptyStr` with `get_uint*`, `get_kv`/`get_all_kv`,
  `get_duration_ms*`, `get_bytes*`, `get_many_flt`, `get_groups`, `indices_of`,
  `events`, `warnings`, and `ValueSource` provenance.
- **5 Curated `libcolr` Themes, Categorized Help & Tree**: built-in `default`,
  `vivid`, `nord`, `catppuccin`, and `monochrome` themes (`effective_theme`),
  categorized `Global Options:`, custom headings, `CommandGroup` sections,
  live `[env: KEY=val]`, `Possible values:` help blocks, syntax-highlighted
  `Examples:` & `Usage:`, styled errors/warnings (`render_warning_styled`),
  Unicode command hierarchy tree (`render_tree_plain`/`render_tree_styled`),
  and strict `libcolr::strip_ansi(styled) == plain` parity.
- **Dynamic & Static Completions, JSON & Manpages**: pure `complete_argv`,
  `cmd_with_completion_subcommand`, `Bash`/`Zsh`/`Fish`, real
  `oslo.completion.spec` Lua (`ShellKind::Oslo`), Carapace/Oslo YAML
  (`ShellKind::Carapace`), zero-dep RFC 8259 JSON exporters (`src/json.fol`),
  and categorized `man(7)` roff (`render_manpage` / `render_manpage_for_cmd`).

## Installation

In `build.fol`:

```fol
build.add_dep({
    alias = "libargs",
    source = "git",
    target = "git+https://github.com/fol-libs/libargs.git",
    version = "tag:v0.2.0",
});
```

## Quick Start

```fol
use libargs: pkg = {"libargs"};

fun build_cli(): libargs::Command = {
    return libargs::cmd_new("atlas")
        .with_version("1.0.0")
        .about("Deploy and inspect services")
        .theme(libargs::help_theme_vivid())
        .persistent_arg(libargs::flag("verbose").short("v").count(true).help("Increase verbosity"))
        .arg(libargs::option("timeout").value_type(libargs::ValueType::Duration).default_val("30s").help("Request timeout"))
        .arg(libargs::option("limit").value_type(libargs::ValueType::ByteSize).default_val("64MiB").help("Memory ceiling"))
        .arg(libargs::option("retries").value_type(libargs::ValueType::UInt).default_val("3").help("Retry attempts"))
        .arg(libargs::positional("target").required(true).help("Service name"));
};

pro[] main(): int = {
    var cmd: libargs::Command = build_cli();
    when (libargs::run_outcome([bor]cmd)) {
        is(libargs::RunOutcome::Ok(m)) {
            var target: str = m.get_str_or("target", "");
            var timeout_ms: int = m.get_duration_ms_or("timeout", 30000);
            var limit_bytes: int = m.get_bytes_or("limit", 67108864);
            var retries: int = m.get_uint_or("retries", 3);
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
| `src/lib.fol`, `src/types.fol` | Facade constants, canonical types (`PossibleValue`, `ArgCondition`, `CommandGroup`, `CompletionCandidate`, `HelpTheme`), `thm[exp]` proofs |
| `src/arg.fol`, `src/command.fol` | Fluent `PossibleValue`, `Arg`, `ArgGroup`, arena `Command`, Cobra shorthands, and `cmd_with_completion_subcommand` |
| `src/value.fol`, `src/validate.fol` | Strict typed parsers (`UInt`, `KeyVal`, `Duration`, `ByteSize`, `NonEmptyStr`), unit proofs, and `validate_spec` |
| `src/parser.fol`, `src/matches.fol` | Pure Clap v4 + Cobra parser (`parse_argv`, `parse_argv_with_prog`) and typed `Matches` query API |
| `src/suggest.fol` | Damerau-Levenshtein (OSA) edit distance, `suggest_top`, and `suggest_for` synonym tips |
| `src/wrap.fol`, `src/help.fol` | SGR-preserving wrapping + proofs, 5 `libcolr` themes, categorized help, styled errors/warnings, and Unicode tree |
| `src/os.fol` | Hosted OS wrappers (`effective_color_mode`, `resolve_*_color_policy`, `parse_os`, `run_outcome`, `run_or_exit`) |
| `src/complete.fol`, `src/man.fol` | Dynamic `complete_argv`, `Bash`/`Zsh`/`Fish`/`oslo.completion.spec`/`Carapace` YAML, categorized `man(7)` roff |
| `src/json.fol` | Zero-dep RFC 8259 JSON exporters (`cmd_to_json*`, `matches_to_json*`, `error_to_json*`, `candidates_to_json`) |

## Commands

Build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo):

```sh
oslo make fmt       # format all FOL files
oslo make check     # typecheck and verify all theorems
oslo make test      # run all pure parser, linter, theme, completion, and manpage suites
oslo make verify    # fmt-check + check + test
oslo make build     # build static library into .fol/install/lib/liblibargs.a
```

## Documentation & Attribution

- Full handbook: [`book/`](book/src/SUMMARY.md) (build locally with `mdbook build book`)
- Upstream credits: [ACKNOWLEDGMENT.md](ACKNOWLEDGMENT.md)
- License: MIT — see [LICENSE](LICENSE)
