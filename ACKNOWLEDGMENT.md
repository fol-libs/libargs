# Acknowledgments

`libargs` is a pure-FOL declarative CLI argument parsing, help formatting,
shell completion, and manpage generation library. Its API design, parsing
semantics, diagnostics, and output formats are inspired by the following
open-source projects and standards.

## Library Inspiration

- **[`clap-rs/clap`](https://github.com/clap-rs/clap)** (MIT / Apache-2.0,
  Kevin Knapp, Ed Page & contributors) — inspired the fluent `Command`, `Arg`,
  and `ArgGroup` builder API, `ValueSource` provenance, `ArgError` diagnostics
  (`error:` / `tip:` / `Usage:`), `global` flag propagation,
  `trailing_var_arg`, `allow_hyphen_values`, `allow_external_subcommands`,
  `num_args`, `value_delimiter`, `conflicts_with`/`requires`, and help section
  layout (implemented from scratch in pure FOL).
- **[`libcolr`](https://github.com/fol-libs/libcolr)** (MIT, Trim Bresilla) —
  provides terminal color policy detection (`detect_policy`,
  `detect_policy_with_override`, `policy_plain`, `policy_truecolor`), styled
  rendering (`paint`, `Style`), and ANSI-aware width/stripping helpers
  (`visible_len`, `strip_ansi`).

## Standards, Algorithms & Shell Conventions

- **POSIX Utility Syntax Guidelines** (IEEE Std 1003.1 §12.2) & **GNU
  `getopt_long`** — short flag clustering (`-ims`), attached short option
  values (`-n5`), `--opt=value` and `--opt value`, `--` end-of-options
  terminator, bare `-` stdin operand, and standard exit status `0` vs `2`.
- **[`no-color.org`](https://no-color.org/)** and
  **[`CLICOLOR` / `CLICOLOR_FORCE`](https://bixense.com/clicolors/)** —
  terminal color enablement precedence evaluated through `libcolr`.
- **Optimal String Alignment (Damerau-Levenshtein) Distance** — pure-FOL edit
  distance with unit transposition cost driving typo suggestions for unknown
  flags, subcommands, and `possible_values`.
- **[`oslo`](https://github.com/termworks/oslo)** — native Lua completion
  registration format (`oslo.complete.register`) alongside Bash, Zsh, and Fish
  completion scripts.
- **Unix `man(7)` / `groff_man(7)`** — roff macro conventions (`.TH`, `.SH`,
  `.TP`, `\fB`, `\fI`, hyphen/dot/quote escaping) for generated manpages.
