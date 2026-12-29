# Themes, Categorized Help, Tree & OS Integration

`libargs` separates pure plain-text rendering (`fun[exp]`) from terminal-styled
rendering (`pro[exp]` via `libcolr`) while enforcing the strict invariant across
**all 5 built-in themes** and all renderers (help, errors, warnings, and tree):

```fol
libcolr::strip_ansi(styled) == plain
```

## Five Curated `libcolr` Themes

`HelpTheme` provides 13 semantic `libcolr::Style` slots (`header`, `literal`,
`placeholder`, `meta`, `error`, `tip`, `banner`, `meta_value`, `description`,
`example_cmd`, `example_comment`, `error_subject`, `warning`) and auto-degrades
gracefully from truecolor to ANSI-256 / ANSI-16 / plain via `libcolr::ColorPolicy`:

| Constructor | Style |
|---|---|
| `help_theme_default()` | Clean ANSI-16 palette suited for both light and dark terminals |
| `help_theme_vivid()` | High-contrast truecolor palette (emerald, electric sky, warm gold, coral) |
| `help_theme_nord()` | Arctic Nord truecolor palette (frost blues, aurora accents, snow banner) |
| `help_theme_catppuccin()` | Catppuccin Mocha truecolor palette (mauve, blue, teal, peach, pink) |
| `help_theme_monochrome()` | Pure typographic attributes (bold, italic, dim, underline) with zero RGB |

Attach a theme to any command or subcommand with `.theme(libargs::help_theme_nord())`.
`libargs::effective_theme(cmd[bor], cmd_id)` walks `cmd_id -> root` and returns
the nearest custom theme (falling back to `help_theme_default()`).

## Categorized Help Layout & Live Env Values

Four help renderers share identical layout logic:
- `render_help_plain(cmd[bor], cmd_id, cfg[bor])` / `render_help_plain_with_env(cmd[bor], cmd_id, cfg[bor], env[bor])`
- `render_help_styled(cmd[bor], cmd_id, cfg[bor], pol[bor])` / `render_help_styled_with_env(cmd[bor], cmd_id, cfg[bor], env[bor], pol[bor])`
- `render_help_for_path_styled(cmd[bor], cmd_id, long_mode, width, pol[bor])` (automatically uses `effective_theme`)

Sections emitted (omitting any empty section):
1. **Header & `before_help` / `before_long_help`**: styled banner (`<path> <version>`),
   author (`--help`), `about`/`long_about`, and intro notes.
2. **`Usage:`**: syntax-highlighted required options, `[OPTIONS]`, positionals,
   and subcommand slot (honoring `subcommand_value_name`, e.g. `[ACTION]`).
3. **`Arguments:`**: visible positionals stably sorted by `display_order`.
4. **Categorized Options** (each stably sorted by `display_order`):
   - `Options:` — local options without a custom `help_heading` plus auto `-h`/`--help` and `-V`/`--version`.
   - `<help_heading>:` — custom heading sections in order of first appearance.
   - `Global Options:` — on subcommands (`cmd_id > 0`), inherited ancestor globals without a custom heading (Cobra style).
   - Displays `--[no-]<long>`, `[aliases: ...]`, `(required)`, `[default: ...]`,
     `[env: KEY=val]` (when present in `env` and `!hide_env_values`), and
     indented `Possible values:` descriptions in `long_mode` (honoring
     `hide_default_value`, `hide_env`, `hide_env_values`, `hide_possible_values`).
   - Hidden and deprecated items are omitted by default and tagged `[deprecated: ...]`
     when `cfg.show_hidden == true`.
5. **Categorized Commands**: each non-empty `CommandGroup` renders under
   `<cg.title>:`; remaining visible subcommands (+ auto `help`) render under
   `subcommand_help_heading`, `Additional Commands:`, or `Commands:`.
6. **`Environment:`**, syntax-highlighted **`Examples:`** (`# comments`, `$`,
   flags, `<placeholders>`, commands), and **`after_help` / `after_long_help`**.

### ANSI-Aware Wrapping & Proofs (`src/wrap.fol`)

- `wrap_text` measures visible columns with `libcolr::visible_len` and closes
  (`\e[0m`) and reopens active SGR sequences across line breaks.
- `clamp_help_width_bounds` and `clamp_help_width_default` formally prove
  `40 <= clamp_help_width(w) <= 160` and `clamp_help_width(0) == 80`.

## Styled Errors, Warnings & Unicode Command Tree

- `render_error_plain([bor]err)` / `render_error_styled([bor]err, [bor]pol)` /
  `render_error_styled_with_theme([bor]err, [bor]theme, [bor]pol)` highlight
  quoted subjects (`'--prto'`, `'xml'`) with `theme.error_subject`, colorize
  `Usage:`, and format both single and multi-candidate `did you mean ...` tips.
- `render_warning_plain(msg)` and `render_warning_styled(msg, [bor]theme, [bor]pol)`
  format deprecation/runtime warnings cleanly (deduplicating any leading
  `"warning: "` prefix).
- `render_tree_plain([bor]cmd)` and `render_tree_styled([bor]cmd, [bor]theme, [bor]pol)`
  render the full visible command hierarchy with Unicode box connectors
  (`├──`, `└──`, `│`), sorted by `display_order`, with aliases and `about`
  descriptions.

## Hosted OS Wrappers (`src/os.fol`)

| Routine | Behavior |
|---|---|
| `effective_color_mode(cmd[bor], cmd_id)` | Pure `fun[exp]` walking `cmd_id -> root`; first non-`Auto` wins |
| `resolve_color_policy(mode)` / `resolve_stderr_color_policy(mode)` | Evaluates `ColorMode` against stdout / stderr (`isatty(2)`) and `NO_COLOR`/`CLICOLOR`/`CLICOLOR_FORCE`/`FORCE_COLOR` |
| `detect_term_width(override)` | Override > `$COLUMNS` > `tty_size(STDOUT)` > `80`, clamped `40..160` |
| `collect_os_argv()` / `collect_os_env(cmd[bor])` | Collects `argv[1..]` and referenced non-empty process env vars |
| `parse_os(cmd[bor])` / `parse_os_with_policy(cmd[bor], pol[bor])` | Parses with `argv[0]` (`multicall`), live env, and `effective_theme` styled help |
| `run_outcome(cmd[bor])` / `run_or_exit(cmd[bor])` | Prints styled help/version (stdout), styled deprecation warnings & errors (stderr); returns `RunOutcome::Ok(Matches)` or `RunOutcome::Exit(code)` |
