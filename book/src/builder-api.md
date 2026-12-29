# Builder API, Typed Values & Spec Linter

`libargs` uses a fluent, value-returning builder API in `src/arg.fol` and
`src/command.fol`. Every modifier takes `self` by value and returns an updated
`Command`, `Arg`, `PossibleValue`, or `ArgGroup`.

## Defining Commands

Start with `libargs::cmd_new(name)` and chain Clap v4 and Cobra-style modifiers:

```fol
fun build_cli(): libargs::Command = {
    return libargs::cmd_new("atlas")
        .with_version("2.0.0")
        .long_version("2.0.0 (rev 42)")
        .about("Cloud deployment orchestrator")
        .before_help("Manage clusters and deployments.")
        .theme(libargs::help_theme_nord())
        .command_group("core", "Core Commands")
        .persistent_arg(libargs::flag("verbose").short("v").count(true).help("Increase verbosity"))
        .subcommand(libargs::cmd_new("deploy")
            .group("core")
            .alias("dep")
            .about("Deploy a service")
            .exact_args(1)
            .arg(libargs::option("timeout").value_type(libargs::ValueType::Duration).default_val("1m30s"))
            .arg(libargs::option("limit").value_type(libargs::ValueType::ByteSize).default_val("128MiB"))
            .arg(libargs::positional("service").required(true)));
};
```

### `Command` Modifiers & Cobra Shorthands

| Method | Purpose |
|---|---|
| `.with_version(ver)` / `.long_version(ver)` | Sets short (`-V`) and long (`--version`) version strings on root or any subcommand |
| `.alias(name)` / `.hidden(b)` / `.deprecated(msg)` | Subcommand alias, visibility, and deprecation warning/hiding |
| `.about(t)` / `.long_about(t)` / `.author(t)` | Short (`-h`) and detailed (`--help`) descriptions and author line |
| `.before_help(t)` / `.before_long_help(t)` | Intro text rendered above `Usage:` |
| `.after_help(t)` / `.after_long_help(t)` | Footer text rendered below `Examples:` |
| `.usage(override)` / `.example(line)` | Custom `Usage:` line and syntax-highlighted example lines |
| `.subcommand_help_heading(t)` / `.subcommand_value_name(n)` | Custom heading and `Usage:` placeholder (`<ACTION>`/`[ACTION]`) for subcommands |
| `.command_group(id, title)` / `.group(group_id)` | Categorizes child subcommands into titled groups |
| `.display_order(ord)` / `.suggest_for(names)` | Stable help/tree sort order (default `999`) and exact typo synonyms (`"rm"` -> `"remove"`) |
| `.arg(a)` / `.persistent_arg(a)` / `.arg_group(g)` | Registers local arg, global/persistent arg, or `ArgGroup` |
| `.subcommand(sub)` / `cmd_with_completion_subcommand(cmd)` | Arena-merges a child tree or appends the standard `completion <shell>` subcommand |
| `.subcommand_required(b)` / `.arg_required_else_help(b)` | Require subcommand or emit help on bare invocation |
| `.infer_subcommands(b)` / `.infer_long_args(b)` | Unambiguous prefix matching (`AmbiguousPrefix` on `>= 2` hits) |
| `.subcommand_negates_reqs(b)` / `.args_conflicts_with_subcommands(b)` | Ancestor requirement/conflict rules when a child subcommand matches |
| `.subcommand_precedence_over_arg(b)` / `.traverse_children(b)` / `.multicall(b)` | Subcommand priority, ancestor flag traversal, and `argv[0]` multicall dispatch |
| `.allow_hyphen_values(b)` / `.allow_external_subcommands(b)` / `.trailing_var_arg(b)` / `.stop_at_positional(b)` | Hyphen, passthrough, and external subcommand controls |
| `.disable_help_flag(b)` / `.disable_help_short(b)` / `.disable_version_flag(b)` | Controls built-in `-h`/`--help` and `-V`/`--version` |
| `.help_width(cols)` / `.color_mode(mode)` / `.theme(t)` | Layout width (`40..160`), `ColorMode`, and custom `HelpTheme` |
| `.mark_flags_mutually_exclusive(ids)` / `.mark_flags_one_required(ids)` / `.mark_flags_required_together(ids)` | Cobra shorthands wiring exclusive groups, required groups, or mutual `requires` |
| `.exact_args(n)` / `.min_args(n)` / `.max_args(n)` / `.range_args(lo, hi)` / `.no_args()` | Cobra leaf positional count bounds (`pos_min_args` / `pos_max_args`) |

> **Note:** Because FOL canonicalizes identifiers case-insensitively in module
> symbol tables, the version builder is named `.with_version(...)` so it does
> not collide with `libargs::VERSION`.

## Defining Arguments, `PossibleValue` & Groups

Constructors:
- `libargs::flag(id)` — boolean switch (`min_args = 0, max_args = 0`). Use `.count(true)` for `ArgKind::Count`, `.set_false(true)` for `ArgKind::SetFalse`, or `.negatable(true)` for `--no-<long>`.
- `libargs::option(id)` — key/value option (`long_name = id`, `value_name = UPPER(id)`, `min_args = 1, max_args = 1`).
- `libargs::positional(id)` — positional operand (`multiple(true)` sets `max_args = -1`).
- `libargs::possible_val(name)` — rich choice with `.help(text)`, `.alias(name)`, `.hidden(b)`, registered via `.possible_value(pv)` (`.possible_values(vec[str])` remains 100% compatible and syncs `rich_possible_values`).

### `Arg` Modifiers

- **Naming & docs**: `.short(ch)`, `.long(name)`, `.alias(name)`, `.value_name(name)`, `.help(text)`, `.long_help(text)`, `.help_heading(title)`, `.display_order(ord)`, `.hidden(b)`, `.deprecated(msg)`, `.hide_default_value(b)`, `.hide_env(b)`, `.hide_env_values(b)`, `.hide_possible_values(b)`.
- **Sources & parsing**: `.required(b)`, `.default_val(v)`, `.default_missing_value(v)`, `.env(var)`, `.multiple(b)`, `.override_self(b)`, `.num_args(lo, hi)`, `.value_delimiter(d)`, `.value_terminator(tok)`, `.require_equals(b)`, `.last(b)`, `.ignore_case(b)`, `.allow_hyphen_values(b)`, `.allow_negative_numbers(b)`, `.global(b)`.
- **Types & hints**: `.value_type(ValueType)`, `.value_hint(ValueHint)` (`Unknown`, `FilePath`, `DirPath`, `Url`, `CommandName`, `AnyPath`), `.int_range(lo, hi)`, `.flt_range(lo, hi)`, `.possible_values(vs)`, `.possible_value(pv)`.
- **Constraints**: `.conflicts_with(id)`, `.conflicts_with_all(ids)`, `.overrides_with(id)`, `.exclusive(b)`, `.requires(id)`, `.requires_all(ids)`, `.requires_if(val, target_id)`, `.required_unless_present(id)`, `.required_unless_present_any(ids)`, `.required_unless_present_all(ids)`, `.required_if_eq(other_id, val)`, `.default_value_if(other_id, val, def_val)`.

### `ArgGroup`

`libargs::group_new(id)` supports `.args(ids)`, `.required(b)`, `.multiple(b)`,
`.conflicts_with(arg_or_group_id)`, and `.requires(arg_or_group_id)`.

## Strict `ValueType` Parsers & `Matches` Getters

| `ValueType` | Pure Parser (`src/value.fol`) | `Matches` Getter (`src/matches.fol`) |
|---|---|---|
| `Str` / `Path` | verbatim | `get_str`, `get_str_or`, `get_many` |
| `Int` | `parse_int_strict` (`INT64_MIN..INT64_MAX`) | `get_int`, `get_int_or`, `get_many_int` |
| `UInt` | `parse_uint_strict` (`0..INT64_MAX`) | `get_uint`, `get_uint_or` |
| `Flt` | `parse_flt_strict` (rejects NaN/Inf) | `get_flt`, `get_flt_or`, `get_many_flt` |
| `Bool` | `parse_bool_strict`, `parse_env_bool` | `get_bool` |
| `KeyVal` | `parse_key_val` (first `=`, non-empty key) | `get_kv`, `get_all_kv` (`vec[EnvPair]`) |
| `Duration` | `parse_duration_ms` (`ms`, `s`, `m`, `h`, `d`, compound `1h30m`) | `get_duration_ms`, `get_duration_ms_or` |
| `ByteSize` | `parse_byte_size` (`B`, `K`/`KiB`..`T`/`TiB`, `KB`..`TB`, plain) | `get_bytes`, `get_bytes_or` |
| `NonEmptyStr` | `check_non_empty` (`len > 0`) | `get_str`, `get_str_or` |

## Static Spec Linter (`validate_spec`)

Run `libargs::validate_spec([bor]cmd)` in unit tests to verify every arena node:
- Empty/duplicate command names, subcommand aliases, `CommandGroup` IDs/titles, and child `.group(id)` parent references.
- Empty/duplicate arg IDs, short/long/alias/`--no-<long>`/global/help/version collisions, invalid short bytes or long names.
- Invalid `num_args` bounds, `SetFalse`/flag/count `min_args > 0`, `last(true)` on non-positionals, `require_equals(true)` on positionals, inverted `int_range`/`flt_range`/`pos_min_args..pos_max_args`.
- Duplicate/empty `PossibleValue` names/aliases and invalid `default_val`, `default_missing_value`, or `default_value_if` values across all 10 `ValueType`s.
- Positional ordering violations (required after optional, any positional after variadic).
- Self-referential or dangling references in `conflicts_with`, `requires`, `overrides_with`, `requires_if`, `required_unless_present*`, `required_if_eq`, `default_value_if`, and `ArgGroup` members/`conflicts_with`/`requires`.
