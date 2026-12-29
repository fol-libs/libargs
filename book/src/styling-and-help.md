# Styling, Help & OS Integration

`libargs` separates pure plain-text rendering (`fun[exp]`) from terminal-styled
rendering (`pro[exp]` via `libcolr`) while enforcing the strict invariant:

```fol
libcolr::strip_ansi(styled) == plain
```

## Help Sections & Wrapping

`render_help_plain(cmd[bor], cmd_id, cfg[bor])`,
`render_help_styled(cmd[bor], cmd_id, cfg[bor], pol[bor])`, and the convenience
wrapper `render_help_for_path_styled(cmd[bor], cmd_id, long_mode, width, pol[bor])`
emit the following sections, omitting any section that has no visible entries:

1. **Header**: `<name> <version>` (honoring per-node `.with_version(...)`),
   optional `author` (in `--help` mode), and `about` (`long_about` in `--help`
   mode).
2. **`Usage:`**: auto-generated from required options, `[OPTIONS]`, positionals,
   and child subcommands (or `usage_override`).
3. **`Arguments:`**: visible positionals (`<REQ>`, `[OPT]`, `[VAR]...`) with
   inline `[default: ...]`, `[env: ...]`, `[possible values: ...]`, and
   `(required)`.
4. **`Options:`**: visible local + inherited global flags/options (displaying
   `--[no-]<long>` for negatable flags and `[aliases: ...]` for arg aliases),
   plus auto `-h, --help` (respecting `disable_help_short` / `disable_help_flag`)
   and per-node `-V, --version` when `version_text` is non-empty and
   `!disable_version_flag`.
5. **`Commands:`**: visible child subcommands (filtering out `.hidden(true)`
   subcommands and showing `[aliases: ...]`) plus auto `help`.
6. **`Environment:`**: summary of all visible arguments bound to `.env(...)`.
7. **`Examples:`** & **`after_help`**: indented example lines and footer note.

### ANSI-Aware Wrapping & Proofs (`src/wrap.fol`)

- Column padding and `wrap_text` measure every token with `libcolr::visible_len`,
  closing active SGR sequences (`\e[0m`) at line breaks and reopening them on
  continuation lines so styled output wraps cleanly without bleeding color into
  left-column indentation.
- `clamp_help_width` is formally verified by `clamp_help_width_bounds`
  (`40 <= clamp_help_width(w) <= 160`) and `clamp_help_width_default`
  (`clamp_help_width(0) == 80`).

## Error Diagnostics & Typo Suggestions

`render_error_plain([bor]err)`, `render_error_styled([bor]err, [bor]pol)`, and
`render_error_styled_with_theme([bor]err, [bor]theme, [bor]pol)` format
structured `ArgError` values:

```text
error: unexpected argument '--indnt' found

  tip: a similar argument exists: '--indent'

Usage: libbash fmt [OPTIONS] [FILES]...

For more information, try '--help'.
```

Typo suggestions are computed purely in `src/suggest.fol` via Damerau-Levenshtein
(Optimal String Alignment) distance with length-delta pruning and unit
transposition cost across visible flags (including globals, aliases,
`--no-<long>` negatables, and single-dash tips such as `-H` -> `-h`, `-v` ->
`-V`, `-indnt` -> `--indent`), visible subcommands, and `possible_values`.

## Customizing `HelpTheme` and `HelpConfig`

```fol
var[mut] cfg: libargs::HelpConfig = libargs::help_config_default();
cfg.width = 100;
cfg.long_mode = true;
cfg.theme.header = libcolr::style_default().yellow().bold().underline();

var pol: libcolr::ColorPolicy = libcolr::policy_truecolor();
var styled_help: str = libargs::render_help_styled([bor]cmd, 0, [bor]cfg, [bor]pol);
var styled_err: str  = libargs::render_error_styled_with_theme([bor]err, [bor]cfg.theme, [bor]pol);
```

## Hosted OS Wrappers (`src/os.fol`)

| Routine | Behavior |
|---|---|
| `effective_color_mode(cmd[bor], cmd_id)` | Pure `fun[exp]` walking from `cmd_id` to root; first non-`Auto` `ColorMode` wins |
| `resolve_color_policy(mode)` | Evaluates `ColorMode` against stdout TTY and `NO_COLOR`/`CLICOLOR`/`CLICOLOR_FORCE`/`FORCE_COLOR`/`TERM` |
| `resolve_stderr_color_policy(mode)` | Same policy resolution evaluated against stderr TTY (`std::term::isatty(2)`) |
| `detect_term_width(override)` | Precedence: explicit override > `$COLUMNS` > `std::term::tty_size(STDOUT)` > `80`, clamped `40..160` |
| `collect_os_argv()` | Collects `std::os::arg(1..argc-1)`, skipping `argv[0]` |
| `collect_os_env(cmd[bor])` | Reads non-empty process env vars referenced by any arg in `cmd` |
| `parse_os(cmd[bor])` | Collects OS argv/env, parses via `parse_argv_detailed`, and renders styled help for the matched command path |
| `parse_os_with_policy(cmd[bor], pol[bor])` | Same as `parse_os`, using an explicit `libcolr::ColorPolicy` |
| `run_outcome(cmd[bor])` / `run_or_exit(cmd[bor])` | Prints styled help/version to stdout or stderr-policy-styled error to stderr; returns `RunOutcome::Ok(Matches)` or `RunOutcome::Exit(code)` (`0` or `2`) |
