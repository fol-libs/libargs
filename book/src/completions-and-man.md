# Completions & Manpages

From the same `Command` specification used for parsing and help rendering,
`libargs` generates shell completion scripts and Unix `man(7)` roff manpages
with zero duplication.

## Shell Completions (`src/complete.fol`)

`libargs::generate_completion(cmd[bor]: Command, shell: ShellKind): str` is a
pure `fun[exp]` supporting four targets:

```fol
var bash_script: str = libargs::generate_completion([bor]cmd, libargs::ShellKind::Bash);
var zsh_script: str  = libargs::generate_completion([bor]cmd, libargs::ShellKind::Zsh);
var fish_script: str = libargs::generate_completion([bor]cmd, libargs::ShellKind::Fish);
var oslo_spec: str   = libargs::generate_completion([bor]cmd, libargs::ShellKind::Oslo);
```

All four emitters consistently:
- Skip `.hidden(true)` arguments, `.hidden(true)` subcommands, and descendants of
  hidden subcommands.
- Emit argument aliases, subcommand aliases, and negatable `--no-<long>` flags
  (defaulting to `Disable --<long>` when `help_text` is empty).
- Honor per-node `.with_version(...)` and `.disable_version_flag(...)`.
- Map `ValueHint` (`FilePath`, `DirPath`, `Url`, `CommandName`, `AnyPath`)
  alongside `ValueType::Path`.

### Target Details

- **`ShellKind::Bash`**:
  - Emits `_<sanitized_name>_completions()` using `COMP_WORDS`, `COMP_CWORD`,
    and `COMPREPLY`, registered with `complete -F`.
  - Scans `COMP_WORDS` with `skip_next` (so option values do not hijack
    subcommand dispatch), stops on `--`, and dispatches both primary subcommand
    names and aliases across arbitrary nesting depth.
  - Completes `--opt=value`, `--opt value`, glob-quoted short/long patterns
    (e.g. `'-?'`), `possible_values` containing spaces via `local IFS=$'\n'` and
    `$'...'`, and `compgen -f` / `-d` / `-c` for path, directory, and command
    hints.
- **`ShellKind::Zsh`**:
  - Emits `#compdef <name>` with per-subcommand `_<path>()` functions calling
    `_arguments -s -S` and an eval-safe footer (`if [ "$funcstack[1]" = "_fn" ]`).
  - Emits mutually exclusive flag groups (`(-c --config ...)`) for single-use
    flags, symmetric `conflicts_with`, and non-multiple `ArgGroup`s.
  - Escapes `\`, `'`, `[`, `]`, and `:` in descriptions, maps `ValueHint` to
    `_files`, `_files -/`, `_urls`, and `_command_names -e`, preserves visible
    positionals, and dispatches subcommand aliases and `help`.
- **`ShellKind::Fish`**:
  - Emits `complete -c <name>` rules guarded by `__fish_use_subcommand` and
    multi-level `__fish_seen_subcommand_from` predicates (including subcommand
    aliases and `help` in `not __fish_seen_subcommand_from`).
  - Quotes special short/long/program tokens (such as `-s '?'`), adds `-f` on
    boolean/count flags, and maps `ValueHint` to `-F`,
    `__fish_complete_directories`, and `__fish_complete_command`.
- **`ShellKind::Oslo`**:
  - Emits a Lua module calling `oslo.complete.register("<name>", { ... })` with
    nested `subcommands` (`["<name>"] = { ... }`), subcommand `aliases` and
    `version`, auto `help` and `version` args, and full arg metadata (`aliases`,
    `value_type`, `value_hint`, `required`, `multiple`, `min_args`, `max_args`,
    `value_delimiter`, `env_var`, `default_value`, `default_missing_value`,
    `possible_values`, `global`, `negatable`).

## Unix Manpages (`src/man.fol`)

Two pure `fun[exp]` routines emit standard `man(7)` roff source:

```fol
var root_man: str = libargs::render_manpage([bor]cmd, 1);
var sub_man: str  = libargs::render_manpage_for_cmd([bor]cmd, sub_cmd_id, 8);
```

- Clamps `section` to `1..9` (defaulting to `1`) and maps each section to its
  standard Unix manual title (e.g. `1` -> `"General Commands Manual"`, `5` ->
  `"File Formats Manual"`, `8` -> `"System Manager's Manual"`).
- Emits `.TH`, `.SH NAME`, `.SH SYNOPSIS`, `.SH DESCRIPTION` (including
  subcommand aliases), `.SH ARGUMENTS`, `.SH OPTIONS` (including negatable
  `--no-<long>` entries and per-node `-V`/`--version`), `.SH SUBCOMMANDS`
  (covering visible descendants with their aliases, versions, positionals,
  options, and negatables), `.SH ENVIRONMENT`, `.SH EXAMPLES`,
  `.SH EXIT STATUS` (`0` and `2`), plus optional `.SH AUTHOR` and `.SH NOTES`.
- Guarantees a non-empty body line after every `.TP`, skips hidden args and
  subcommands, and escapes backslashes (`\(rs`), hyphens (`\-`), and leading
  dots/apostrophes (`\&.`, `\&'`) so user text never triggers unintended roff
  macros.
- Downstream CLIs can pipe the output to `man -l -` or install it under
  `$PREFIX/share/man/man1/`.
