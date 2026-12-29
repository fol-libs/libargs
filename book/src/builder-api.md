# Builder API & Spec Linter

`libargs` uses a fluent, value-returning builder API in `src/arg.fol` and
`src/command.fol`. Every modifier takes `self` by value and returns an updated
`Command`, `Arg`, or `ArgGroup`.

## Defining Commands

Start with `libargs::cmd_new(name)` and chain modifiers:

```fol
fun build_cli(): libargs::Command = {
    return libargs::cmd_new("vine")
        .with_version("0.1.0")
        .about("Linux overlay mesh VPN")
        .long_about("Manage overlay mesh tunnels, configuration, and daemon lifecycle.")
        .author("fol-libs contributors")
        .subcommand_required(true)
        .arg_required_else_help(true)
        .example("vine daemon run -c /etc/vine.toml")
        .after_help("See 'vine help <subcommand>' for command-specific options.")
        .arg(libargs::flag("verbose").short("v").count(true).global(true).help("Increase verbosity"))
        .subcommand(libargs::cmd_new("daemon")
            .alias("d")
            .about("Manage the vine daemon")
            .subcommand_required(true)
            .subcommand(libargs::cmd_new("run")
                .with_version("2.0.0")
                .alias("r")
                .about("Run daemon in foreground")
                .arg(libargs::option("config")
                    .short("c")
                    .alias("cfg")
                    .value_name("PATH")
                    .value_type(libargs::ValueType::Path)
                    .value_hint(libargs::ValueHint::FilePath)
                    .default_val("/etc/libvine/vine.toml")
                    .env("VINE_CONFIG")
                    .help("Path to configuration file"))));
};
```

### `Command` Modifiers

| Method | Purpose |
|---|---|
| `.with_version(ver)` | Sets version string and enables `-V`/`--version` on root or any subcommand |
| `.alias(name)` | Registers an alternate name for matching a subcommand |
| `.hidden(b)` | Hides a subcommand from help, typo suggestions, completions, and manpages while keeping it parseable |
| `.about(text)` / `.long_about(text)` | Short (`-h`) and extended (`--help`) descriptions |
| `.author(text)` | Optional author line in `--help` and manpage `.SH AUTHOR` |
| `.usage(override)` | Replaces the auto-generated `Usage:` line |
| `.example(line)` / `.after_help(text)` | Appends example lines and trailing help notes |
| `.arg(a)` / `.arg_group(g)` | Registers an `Arg` or `ArgGroup` on the command node |
| `.subcommand(sub)` | Arena-merges a child `Command` tree (supports arbitrary depth) |
| `.subcommand_required(req)` | Requires a subcommand on bare invocation (`MissingSubcommand`) |
| `.arg_required_else_help(b)` | Returns `ParseOutcome::Help` when invoked with no arguments on that node |
| `.allow_hyphen_values(allow)` | Allows unknown hyphen-prefixed tokens to bind as positionals |
| `.allow_external_subcommands(allow)` | Captures unrecognized subcommands + verbatim trailing args |
| `.trailing_var_arg(enable)` | Captures remaining args verbatim once a variadic positional starts |
| `.stop_at_positional(enable)` | Treats all tokens after the first positional as positionals |
| `.disable_help_flag(b)` / `.disable_help_short(b)` | Disables `--help`/`-h` or frees `-h` (e.g. for `-h/--host`) |
| `.disable_version_flag(b)` | Disables `-V`/`--version` even when `.with_version(...)` is set |
| `.help_width(cols)` / `.color_mode(mode)` | Overrides default help width (`40..160`) and `ColorMode` (subcommands override ancestors when not `Auto`) |

> **Note:** Because FOL canonicalizes identifiers case-insensitively in module
> symbol tables, the version builder is named `.with_version(...)` so it does
> not collide with the exported `libargs::VERSION` constant.

## Defining Arguments & Groups

Three constructors cover all argument kinds:

- `libargs::flag(id)` — boolean switch (`long_name = id`, `min_args = 0`, `max_args = 0`). Call `.count(true)` to switch to `ArgKind::Count` (`-vvv` -> `3`), or `.negatable(true)` to auto-register `--no-<long>`.
- `libargs::option(id)` — key/value option (`long_name = id`, `value_name = UPPER(id)`, `min_args = 1`, `max_args = 1`).
- `libargs::positional(id)` — positional operand (`value_name = UPPER(id)`, `min_args = 1`, `max_args = 1`). Calling `.multiple(true)` automatically sets `max_args = -1` (unbounded).

### Key `Arg` Modifiers

- Naming & docs: `.short(ch)`, `.long(name)`, `.alias(name)`, `.value_name(name)`, `.help(text)`, `.long_help(text)`, `.hidden(true)`.
- Sources & cardinality: `.required(true)`, `.default_val(val)`, `.default_missing_value(val)` (makes `--opt` without a value bind `val` while `--opt=foo` binds `foo`), `.env(var_name)`, `.multiple(true)`, `.num_args(min_n, max_n)`, `.value_delimiter(",")`, `.global(true)`.
- Validation & constraints: `.value_type(ValueType)`, `.value_hint(ValueHint)`, `.int_range(lo, hi)`, `.flt_range(lo, hi)`, `.possible_values(vals)`, `.allow_hyphen_values(true)`, `.conflicts_with(other_id)`, `.overrides_with(other_id)`, `.requires(other_id)`.

### `ValueHint`

Shell completion generators consult `ValueHint` alongside `ValueType::Path`:

- `ValueHint::Unknown` (default)
- `ValueHint::FilePath`
- `ValueHint::DirPath`
- `ValueHint::Url`
- `ValueHint::CommandName`
- `ValueHint::AnyPath`

### `ArgGroup`

Group arguments for mutual exclusion (default `multiple = false`) or
at-least-one requirements (`required = true`):

```fol
var mode_grp: libargs::ArgGroup = libargs::group_new("mode")
    .args({ "write", "check" })
    .required(true);
```

## Static Spec Linter (`validate_spec`)

Run `libargs::validate_spec([bor]cmd)` in unit tests to catch specification bugs
before shipping:

```fol
var issues: vec[libargs::SpecIssue] = libargs::validate_spec([bor]cmd);
```

`validate_spec` checks every node across the arena for:
- Empty command names, duplicate child subcommand names, or invalid/colliding subcommand aliases.
- Empty or duplicate argument IDs, short flags, long names, arg aliases, `--no-<long>` negatable collisions, and global-vs-ancestor collisions.
- Invalid short bytes (rejects `-`, `=`, spaces, multi-byte strings) or invalid long/alias names (leading `-`, `=`, whitespace).
- `-h`/`--help` and `-V`/`--version` collisions when the corresponding auto flags are enabled.
- Invalid `num_args` bounds (`!arity_valid`), inverted `int_range`/`flt_range`, and invalid `default_val` / `default_missing_value` against type, range, or `possible_values`.
- Required positionals placed after optional positionals, or any positional placed after a variadic positional.
- Self-referential or dangling `conflicts_with`, `overrides_with`, `requires`, and duplicate or dangling `ArgGroup` member IDs.
