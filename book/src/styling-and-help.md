# Styling, Help & OS Integration

`libargs` separates pure plain-text rendering (`fun[exp]`) from terminal-styled
rendering (`pro[exp]` via `libcolr`) while enforcing the strict invariant:

```fol
libcolr::strip_ansi(styled) == plain
```

## Help Sections & Wrapping

Both `render_help_plain(cmd[bor], cmd_id, cfg[bor])` and
`render_help_styled(cmd[bor], cmd_id, cfg[bor], pol[bor])` emit the following
sections, omitting any section that has no visible entries:

1. **Header**: `<name> <version>`, optional `author` (in `--help` mode), and
   `about` (`long_about` in `--help` mode).
2. **`Usage:`**: auto-generated from visible options, positionals, and child
   subcommands (or `usage_override`).
3. **`Arguments:`**: visible positionals (`<REQ>`, `[OPT]`, `[VAR]...`) with
   inline `[default: ...]`, `[env: ...]`, and `[possible values: ...]`.
4. **`Options:`**: visible local + inherited global flags/options, plus auto
   `-h, --help` (respecting `disable_help_short` / `disable_help_flag`) and
   root `-V, --version` (respecting `disable_version_flag`).
5. **`Commands:`**: visible child subcommands plus auto `help`.
6. **`Environment:`**: summary of all visible arguments bound to `.env(...)`.
7. **`Examples:`** & **`after_help`**: indented example lines and footer note.

Column padding and word wrapping (`src/wrap.fol`) measure every token with
`libcolr::visible_len`, so ANSI SGR escape sequences never distort alignment or
exceed the configured column width (`40..160`, default `80`).

## Error Diagnostics & Typo Suggestions

`render_error_plain([bor]err)` and `render_error_styled([bor]err, [bor]pol)`
format structured `ArgError` values:

```text
error: unexpected argument '--indnt' found

  tip: a similar argument exists: '--indent'

Usage: libbash fmt [OPTIONS] [FILES]...

For more information, try '--help'.
```

Typo suggestions are computed purely in `src/suggest.fol` via Damerau-Levenshtein
(Optimal String Alignment) distance with unit transposition cost across visible
flags (including globals, long aliases, and `--no-<long>` negatables),
subcommands, and `possible_values`.

## Customizing `HelpTheme` and `HelpConfig`

```fol
var[mut] cfg: libargs::HelpConfig = libargs::help_config_default();
cfg.width = 100;
cfg.long_mode = true;
cfg.theme.header = libcolr::style_default().yellow().bold().underline();

var pol: libcolr::ColorPolicy = libcolr::policy_truecolor();
var styled: str = libargs::render_help_styled([bor]cmd, 0, [bor]cfg, [bor]pol);
```

## Hosted OS Wrappers (`src/os.fol`)

| Procedure | Behavior |
|---|---|
| `resolve_color_policy(mode)` | Maps `ColorMode::Never` -> `policy_plain()`, `Always` -> `OVERRIDE_FORCE_ON`, `Auto` -> `libcolr::detect_policy()` (`NO_COLOR`, `CLICOLOR`, `CLICOLOR_FORCE`, `FORCE_COLOR`, `TERM`, `isatty`) |
| `detect_term_width(override)` | Precedence: explicit override > `$COLUMNS` > `std::term::tty_size(STDOUT)` > `80`, clamped `40..160` |
| `collect_os_argv()` | Collects `std::os::arg(1..argc-1)`, skipping `argv[0]` |
| `collect_os_env(cmd[bor])` | Reads non-empty process env vars referenced by any arg in `cmd` |
| `parse_os(cmd[bor])` | Collects OS argv/env and parses with styled help via the root `color_mode` |
| `parse_os_with_policy(cmd[bor], pol[bor])` | Same as `parse_os`, using an explicit `libcolr::ColorPolicy` |
| `run_or_exit(cmd[bor])` | Prints styled help/version to stdout or styled error to stderr; returns `opt[Matches]` |
