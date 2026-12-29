# Completions, JSON Exporters & Manpages

From the same `Command` specification used for parsing and help rendering,
`libargs` provides a pure dynamic completion engine, static completion specs
for five targets (`Bash`, `Zsh`, `Fish`, real `oslo.completion.spec` Lua, and
`Carapace`/Oslo YAML), zero-dependency RFC 8259 JSON exporters, and
categorized Unix `man(7)` roff manpages.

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
- Completes `--long=<val>`, `-s=<val>`, `--flag=true|false`, pending option
  values, flags before `--`, visible subcommands/aliases/auto `help`, and
  active positional slots (honoring `last(true)` strictly after `--`).

### Built-In `completion` Subcommand Helper

```fol
var cli: libargs::Command = libargs::cmd_with_completion_subcommand(build_cli());
```

Adds `completion <shell>` accepting `bash`, `zsh`, `fish`, `oslo`, and `carapace`.

## Static Shell Completion Emitters (`src/complete.fol`)

`libargs::generate_completion(cmd[bor]: Command, shell: ShellKind): str` is a
pure `fun[exp]` supporting five targets:

```fol
var bash_script: str = libargs::generate_completion([bor]cmd, libargs::ShellKind::Bash);
var zsh_script: str  = libargs::generate_completion([bor]cmd, libargs::ShellKind::Zsh);
var fish_script: str = libargs::generate_completion([bor]cmd, libargs::ShellKind::Fish);
var oslo_lua: str    = libargs::generate_completion([bor]cmd, libargs::ShellKind::Oslo);
var carapace_yml: str = libargs::generate_completion([bor]cmd, libargs::ShellKind::Carapace);
```

- **`ShellKind::Bash`**: emits `_<name>_completions()` with `skip_next` & `--`
  scanner, subcommand aliases, `--opt=*` and `--flag=true|false` completion,
  glob-quoted patterns (`'-?'`), `local IFS=$'\n'` for choices with spaces, and
  `compgen -f`/`-d`/`-c`.
- **`ShellKind::Zsh`**: emits `#compdef <name>` with `_arguments -s -S`,
  eval-safe `$funcstack[1]` footer, mutually exclusive flag prefixes,
  `((value\:desc ...))` descriptions, `_files`/`_files -/`/`_urls`/`_command_names -e`,
  and subcommand alias + `help` dispatch.
- **`ShellKind::Fish`**: emits `complete -c <name>` rules with
  `__fish_use_subcommand` / `__fish_seen_subcommand_from`, single-line escaped
  `-a 'val\tdesc\ ...'` for rich `PossibleValue` descriptions, `-f` on boolean,
  count, and `SetFalse` flags, quoted `-s '?'`, and directory/command/file hints.
- **`ShellKind::Oslo`**: emits real `oslo.completion.spec { command = "...", ... }`
  Lua accepted directly by `oslo` (`persistent` vs `flags` split per node,
  Carapace/Oslo modifier suffixes `=`/`?`/`*`/`!`/`&`, `nargs`, `default`,
  `values = { "$list(,)", "name\tdesc", "$files", "$directories", "$executables" }`,
  `positional`, `positional_any`, `dash`, `dash_any`, `parsing`, and sequence
  `subcommands = { { name = "...", ... } }`).
- **`ShellKind::Carapace`**: emits strict subset YAML compatible with both
  Carapace and Oslo (`~/.config/oslo/completion/<cmd>.yaml`), including
  `persistentflags`, `flags` (with inline `{description, nargs}`),
  `exclusiveflags`, `completion` (`flag`, `positional`, `positionalany`, `dash`,
  `dashany`), and recursive `commands`.

## Zero-Dependency JSON Exporters (`src/json.fol`)

All 7 exporters are 100% pure `fun[exp]` with RFC 8259 string escaping (`\"`,
`\\`, `\b`, `\f`, `\n`, `\r`, `\t`, `\u00XX` for `< 0x20`) and zero external
dependencies beyond `std` and `libcolr`:

| Function | Output |
|---|---|
| `cmd_to_json(cmd)` / `cmd_to_json_pretty(cmd)` | Recursive `Command` tree schema (`args`, `groups`, `command_groups`, policies, `subcommands`) |
| `matches_to_json(m)` / `matches_to_json_pretty(m)` | `command_path`, `cursor`, `warnings`, and full `frames` (`args`, `events`, `raw_trailing`, `external_*`) |
| `error_to_json(err)` / `error_to_json_pretty(err)` | `kind`, `exit_code` (`2`), `command_id`, `command_path`, `subject`, `detail`, `suggestion`, `suggestions`, `usage_line` |
| `candidates_to_json(cands)` | Array of `{ "value", "description", "hint" }` completion items |

## Categorized Unix Manpages (`src/man.fol`)

```fol
var root_man: str = libargs::render_manpage([bor]cmd, 1);
var sub_man: str  = libargs::render_manpage_for_cmd([bor]cmd, sub_cmd_id, 8);
```

- Clamps `section` to `1..9` with standard Unix manual titles and prefers
  `long_version` (falling back to `version_text`) in `.TH`.
- Emits `.SH OPTIONS`, custom `.SH <HEADING>` sections sorted by `display_order`,
  dedicated `.SH GLOBAL OPTIONS` on subcommands (`cmd_id > 0`), `CommandGroup`
  sections, indented `Possible values:` descriptions, and `[deprecated: ...]`
  notes for non-hidden deprecated items while skipping `hidden` items.
- Escapes backslashes (`\(rs`), hyphens (`\-`), and leading dots/apostrophes
  (`\&.`, `\&'`) and guarantees a non-empty body line after every `.TP`.
