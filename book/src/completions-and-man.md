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

### Target Details

- **`ShellKind::Bash`**:
  - Emits `_<sanitized_name>_completions()` using `COMP_WORDS`, `COMP_CWORD`,
    and `COMPREPLY`, registered with `complete -F`.
  - Tracks arbitrary subcommand nesting via a `case "${cmd_path}:${word}"`
    dispatcher.
  - Completes `--opt=value`, `--opt value`, `possible_values`, `compgen -f`
    for `ValueType::Path`, negatable `--no-<long>` flags, and auto `-h`/`--help`/
    `-V`/`--version` while excluding `hidden` args.
- **`ShellKind::Zsh`**:
  - Emits `#compdef <name>` with per-subcommand `_<path>()` functions calling
    `_arguments -s -S`.
  - Escapes `\`, `'`, `[`, `]`, and `:` in option descriptions, emits
    `:NAME:(choices)` for `possible_values`, `:PATH:_files` for
    `ValueType::Path`, and uses `_describe 'command' commands` state dispatch
    for nested subcommands.
- **`ShellKind::Fish`**:
  - Emits `complete -c <name>` rules guarded by `__fish_use_subcommand` and
    multi-level `__fish_seen_subcommand_from` predicates.
  - Uses Fish-native single-quote escaping (`\\`, `\'`), `-s`/`-l`/`-d`/`-r`,
    `-a` for `possible_values`, and `-F` for `ValueType::Path`.
- **`ShellKind::Oslo`**:
  - Emits a Lua module calling `oslo.complete.register("<name>", { ... })` with
    the nested `subcommands` table (using `["<name>"] = { ... }` keys so
    hyphenated subcommands remain valid Lua), visible args, `value_type`,
    `possible_values`, `global`, `negatable`, and escaped Lua strings.

## Unix Manpages (`src/man.fol`)

`libargs::render_manpage(cmd[bor]: Command, section: int): str` is a pure
`fun[exp]` emitting standard `man(7)` roff source:

```fol
var roff: str = libargs::render_manpage([bor]cmd, 1);
```

- Clamps `section` to `1..9` (defaulting to `1` if out of range).
- Emits `.TH`, `.SH NAME`, `.SH SYNOPSIS`, `.SH DESCRIPTION`, `.SH ARGUMENTS`,
  `.SH OPTIONS`, `.SH SUBCOMMANDS` (covering all nested descendant commands),
  `.SH ENVIRONMENT`, `.SH EXAMPLES`, `.SH EXIT STATUS` (`0` and `2`), plus
  optional `.SH AUTHOR` and `.SH NOTES`.
- Escapes backslashes (`\\`), hyphens (`\-`), and leading dots/apostrophes
  (`\&.`, `\&'`) so user descriptions never trigger unintended roff macros.
- Downstream CLIs can wire completion/manpage subcommands in a few lines and
  pipe the output to `man -l -` or install it under `$PREFIX/share/man/man1/`.
