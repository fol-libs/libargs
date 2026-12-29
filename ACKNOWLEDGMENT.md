# Acknowledgments

`libargs` is a pure-FOL declarative CLI argument parsing, help formatting,
shell completion, and manpage generation library. Its API design, parsing
semantics, diagnostics, and output formats are inspired by the following
open-source projects and standards.

## Library Inspiration

- **[`clap-rs/clap`](https://github.com/clap-rs/clap)** (MIT / Apache-2.0,
  Kevin Knapp, Ed Page & contributors) — inspired the fluent `Command`, `Arg`,
  `PossibleValue`, and `ArgGroup` builder API, `ValueSource` provenance,
  `ArgError` diagnostics (`error:` / `tip:` / `Usage:`), `global` flag
  propagation, `SetFalse`, `override_self`, `require_equals`,
  `value_terminator`, `last`, `allow_negative_numbers`, `infer_subcommands`,
  `infer_long_args`, `multicall`, conditional constraints (`requires_if`,
  `required_unless_present*`, `required_if_eq`, `default_value_if`,
  `exclusive`), `trailing_var_arg`, `allow_hyphen_values`,
  `allow_external_subcommands`, `num_args`, `value_delimiter`, custom
  `help_heading` sections, and help layout (implemented from scratch in pure
  FOL).
- **[`spf13/cobra`](https://github.com/spf13/cobra)** (Apache-2.0, Steve
  Francia & contributors) — inspired categorized `CommandGroup` sections,
  `Global Options:` rendering on subcommands, `persistent_arg`,
  `traverse_children`, flag constraint shorthands
  (`mark_flags_mutually_exclusive`, `mark_flags_required_together`,
  `mark_flags_one_required`), positional argument count validators
  (`exact_args`, `min_args`, `max_args`, `range_args`, `no_args`),
  `suggest_for` command synonyms, deprecation warnings, and `__complete`-style
  dynamic completion (`complete_argv`, `cmd_with_completion_subcommand`).
- **[`spf13/pflag`](https://github.com/spf13/pflag)** (BSD-3-Clause, Steve
  Francia, Go `flag` authors & contributors) — inspired `--flag=true|false`
  boolean flag assignment, `-o=val` short equals syntax, and POSIX/GNU flag
  conventions.
- **[`libcolr`](https://github.com/fol-libs/libcolr)** (MIT, Trim Bresilla) —
  provides terminal color policy detection (`detect_policy`,
  `detect_policy_with_override`, `detect_policy_from_env`, `policy_plain`,
  `policy_truecolor`), styled rendering (`paint`, `Style`, truecolor SGR with
  automatic downgrade), and ANSI-aware width/stripping helpers (`visible_len`,
  `strip_ansi`).

## Standards, Algorithms & Shell Conventions

- **POSIX Utility Syntax Guidelines** (IEEE Std 1003.1 §12.2) & **GNU
  `getopt_long`** — short flag clustering (`-ims`), attached short option
  values (`-n5`), `--opt=value` and `--opt value`, `--` end-of-options
  terminator, bare `-` stdin operand, and standard exit status `0` vs `2`.
- **[`no-color.org`](https://no-color.org/)** and
  **[`CLICOLOR` / `CLICOLOR_FORCE`](https://bixense.com/clicolors/)** —
  terminal color enablement precedence evaluated through `libcolr`.
- **Optimal String Alignment (Damerau-Levenshtein) Distance** — pure-FOL edit
  distance with unit transposition cost driving single- and multi-candidate
  typo suggestions (`suggest_top`) for unknown flags, subcommands, and choices.
- **[`oslo`](https://github.com/termworks/oslo)** — native Lua completion
  registration format (`oslo.complete.register`) alongside Bash, Zsh, and Fish
  completion scripts.
- **Unix `man(7)` / `groff_man(7)`** — roff macro conventions (`.TH`, `.SH`,
  `.TP`, `.RS`/`.RE`, `\fB`, `\fI`, `\(rs`/hyphen/dot/quote escaping) for
  generated manpages.
