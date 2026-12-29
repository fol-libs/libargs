# Completions & Manpages

From the same `Command` specification used for parsing and help rendering,
`libargs` provides a pure dynamic completion engine, static completion scripts
for four shells, and categorized Unix `man(7)` roff manpages.

## Dynamic Completion Engine (`complete_argv`)

`libargs::complete_argv(cmd[bor]: Command, words[bor]: vec[str], cursor: int): vec[CompletionCandidate]`
is a pure `fun[exp]` implementing Cobra `__complete`-style contextual completion:

```fol
typ[exp] CompletionCandidate: rec = {
    value: str,
    description: str,
    hint: ValueHint,
};
```

- Clamps `cursor` safely into `[0, len(words)]` and walks `words[0..cursor]` to
  resolve nested subcommands (and aliases), `--`, `--opt=val`, `-o=val`,
  attached `-oval`, multi-value options + `value_terminator`, globals, and
  `traverse_children`.
- Excludes `hidden` and `deprecated` args, subcommands, and `PossibleValue`s;
  filters out already-used single-occurrence args (re-suggesting `multiple`,
  `override_self`, and `Count`) and args conflicting via `conflicts_with`,
  `exclusive`, or exclusive `ArgGroup`s.
- Completes:
  - `--long=<val>` and `-s=<val>` options (with `PossibleValue` descriptions and
    `ignore_case`) plus `--flag=true` / `--flag=false` for `Flag` and `SetFalse`.
  - Pending option values (`PossibleValue`s or `ValueHint` candidate).
  - Flags before `--` (`--long`, `--no-<long>`, aliases, `-s`, `--help`/`-h`,
    `--version`/`-V`).
  - Visible subcommands, matching aliases, auto `help`, and active positional
    slots (honoring `last(true)` strictly after `--`, including 2nd+ post-`--`
    tokens).

### Built-In `completion` Subcommand Helper

Wire a standard `completion <shell>` subcommand in one call:

```fol
var cli: libargs::Command = libargs::cmd_with_completion_subcommand(build_cli());
```

This adds `completion` accepting a required `shell` positional with
`PossibleValue`s `bash`, `zsh`, `fish`, and `oslo` (each with help text).

## Static Shell Completion Emitters (`src/complete.fol`)

`libargs::generate_completion(cmd[bor]: Command, shell: ShellKind): str` is a
pure `fun[exp]` supporting four targets:

```fol
var bash_script: str = libargs::generate_completion([bor]cmd, libargs::ShellKind::Bash);
var zsh_script: str  = libargs::generate_completion([bor]cmd, libargs::ShellKind::Zsh);
var fish_script: str = libargs::generate_completion([bor]cmd, libargs::ShellKind::Fish);
var oslo_spec: str   = libargs::generate_completion([bor]cmd, libargs::ShellKind::Oslo);
```

All four emitters skip `hidden` and `deprecated` args/subcommands and `pv.hidden`
values, treat `ArgKind::SetFalse` as a boolean flag, honor per-node versions and
aliases, and map `ValueHint` (`FilePath`, `DirPath`, `Url`, `CommandName`,
`AnyPath`) alongside `ValueType::Path`:

- **`ShellKind::Bash`**: emits `_<name>_completions()` with `skip_next` & `--`
  subcommand scanner, subcommand aliases, `--opt=*` and `--flag=true|false`
  completions, glob-quoted short patterns (`'-?'`), `local IFS=$'\n'` for
  choices with spaces, and `compgen -f`/`-d`/`-c`.
- **`ShellKind::Zsh`**: emits `#compdef <name>` with `_arguments -s -S`,
  eval-safe `$funcstack[1]` footer, mutually exclusive flag prefixes
  (`(-c --config ...)`), `((value\:desc ...))` descriptions for rich
  `PossibleValue`s, `_files`/`_files -/`/`_urls`/`_command_names -e`, visible
  positionals, and subcommand alias + `help` dispatch.
- **`ShellKind::Fish`**: emits `complete -c <name>` rules guarded by
  `__fish_use_subcommand` and `__fish_seen_subcommand_from` (with aliases and
  `help`), single-line escaped `-a 'val\tdesc\ ...'` for rich `PossibleValue`
  descriptions, `-f` on boolean/count/`SetFalse` flags, quoted `-s '?'`, and
  `-F`/`__fish_complete_directories`/`__fish_complete_command`.
- **`ShellKind::Oslo`**: emits `oslo.complete.register("<name>", { ... })` with
  nested `subcommands`, `aliases`, `version`, auto `help`/`version` args,
  `kind = "set_false"`, `possible_values`, `possible_value_details` (structured
  `{ name, help }` entries), and full arg metadata.

## Categorized Unix Manpages (`src/man.fol`)

```fol
var root_man: str = libargs::render_manpage([bor]cmd, 1);
var sub_man: str  = libargs::render_manpage_for_cmd([bor]cmd, sub_cmd_id, 8);
```

- Clamps `section` to `1..9` with standard Unix manual titles and prefers
  `long_version` (falling back to `version_text`) in `.TH`.
- Emits `.SH OPTIONS`, custom `.SH <HEADING>` sections sorted by `display_order`,
  dedicated `.SH GLOBAL OPTIONS` on subcommands (`cmd_id > 0`), `CommandGroup`
  sections (`.SH <GROUP TITLE>` + `.SH ADDITIONAL SUBCOMMANDS`), indented
  `Possible values:` descriptions (skipping `pv.hidden`), and `[deprecated: ...]`
  notes for non-hidden deprecated items while skipping `hidden` items.
- Escapes backslashes (`\(rs`), hyphens (`\-`), and leading dots/apostrophes
  (`\&.`, `\&'`) and guarantees a non-empty body line after every `.TP`.
