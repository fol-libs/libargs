# Parsing Semantics & Matches

The core parser exposes two pure `fun[exp]` entrypoints:
- `libargs::parse_argv(cmd[bor], argv[bor], env[bor]): ParseOutcome`
- `libargs::parse_argv_detailed(cmd[bor], argv[bor], env[bor]): DetailedParse`
  (returns `outcome` plus `help_cmd_id` and `help_long` so callers can re-render
  styled help for the exact subcommand and `-h`/`--help` mode).

```fol
typ[exp] ParseOutcome: ent = {
    con Ok: Matches;
    con Help: str;
    con Version: str;
    con Err: ArgError;
};
```

## POSIX / GNU Tokenization Rules

1. **Short Flag Clustering & Attached Values**
   - `-ims` sets `-i`, `-m`, and `-s` in one token.
   - `-vvq` increments a `Count` flag twice and sets `-q`.
   - `-n5`, `-c/etc/vine.toml`, and `-ivn5` attach the remainder of the cluster
     directly as the option's first value.
2. **Long Options (`--opt val`, `--opt=val`, `--opt=`)**
   - `--opt=val` binds `"val"` without consuming the next argv token.
   - `--opt=` binds an empty string `""` (valid for `Str` and `Path`; rejected
     as `InvalidValue` for `Int`, `Flt`, and `Bool`).
   - `--help=...` and `--version=...` are rejected as `InvalidValue` rather
     than silently printing help or version.
   - Boolean flags accept `--flag`, `--flag=true`, and `--flag=false`.
   - Repeated `Bool` options use last-wins semantics for `get_bool(id)`.
   - Negatable flags (`.negatable(true)`) accept `--no-<long>` with last-wins
     toggling (`--color --no-color` -> `false`, `--no-color --color` -> `true`).
   - `.default_missing_value("auto")` lets `--opt` alone (or followed by another
     flag) bind `"auto"`, while `--opt=always` or `--opt always` binds the
     explicit value.
3. **Terminators & Bare `-`**
   - `--` switches the parser to positional-only mode for all remaining tokens.
   - Bare `"-"` is always treated as a positional operand or option value (stdin
     sentinel), never as a flag.
4. **Negative Numbers & Hyphen Values**
   - An option expecting a value accepts a hyphen-prefixed token when
     `arg.allow_hyphen_values` or `cmd.allow_hyphen_values` is enabled, when
     the token is bare `"-"`, or when `value_type` is `Int`/`Flt` and
     `looks_like_number(tok)` matches signed integers, decimal shorthands
     (`-.5`, `-5.`), or scientific notation (`-1e-3`, `-1.5E+2`).
   - Non-numeric `-foo` where an option expects a value returns `MissingValue`
     rather than silently swallowing the following flag.
   - Per-positional `.allow_hyphen_values(true)` allows unknown `-foo`/`--bar`
     tokens to bind to that positional slot.
5. **Multi-Value Options (`num_args` & `value_delimiter`)**
   - `.num_args(2, 2).multiple(true)` consumes exact pairs per occurrence
     (`--bind /src /dst --bind /a /b`) and records group sizes for `get_groups`.
   - Fewer than `min_args` tokens returns `MissingValue` (0 tokens) or
     `TooFewValues` (`1..min_args-1` tokens); exceeding `max_args` returns
     `TooManyValues`.
   - `.value_delimiter(",")` splits tokens before type, range, `possible_values`,
     and arity validation; greedy `num_args` consumption stops before non-value
     flags, subcommands, and auto-injected `help`.
6. **Subcommands, Globals, Overrides & Passthrough**
   - Subcommands match by primary `name` or any `.alias(...)` (including hidden
     subcommands). Any node with `.with_version(...)` supports `-V`/`--version`.
   - `global(true)` flags propagate top-down and mirror bottom-up across any
     nesting depth (including 3+ levels where an intermediate node shadows the
     ID with a non-global arg) without overwriting shadowed local arguments.
   - `.overrides_with(other_id)` clears the earlier argument when the later one
     is supplied on the CLI (last-wins), preventing `Conflict` between them.
   - `.arg_required_else_help(true)` returns `ParseOutcome::Help` when a node
     receives zero tokens.
   - `app help [subcmd...]`, `app help -h`, and `app help --help` resolve the
     target help view and return `ParseOutcome::Help`.
   - `.stop_at_positional(true)` treats every token after the first positional
     as positional.
   - `.trailing_var_arg(true)` captures remaining tokens (including unknown
     short/long flags and `--help`) verbatim into `raw_trailing()` without
     leaking help triggers.
   - `.allow_external_subcommands(true)` captures an unrecognized subcommand
     name and all remaining tokens in `external_subcommand()` / `external_args()`.

## Value Precedence & Validation Order

After token scanning finishes, `libargs` fills fallbacks in strict priority
order:

`ValueSource::Cli` > `ValueSource::Env` > `ValueSource::Default` > `ValueSource::Missing`

- For `Flag` env vars, `"true"`, `"1"`, `"yes"`, `"on"` (case-insensitive) set
  `true`; `"false"`, `"0"`, `"no"`, `"off"`, and `""` set `false` without
  marking the flag active for conflicts.
- A `Flag` with `.default_val("false")` resolves `get_bool(id) == false` and
  `is_present(id) == false` when not passed on CLI/Env.
- For `Option` / `Positional` env vars, empty strings fall through to
  `Default` / `Missing`.

Post-parse constraint validation then runs bottom-up in deterministic order:
1. `subcommand_required` (`MissingSubcommand`)
2. `conflicts_with` (`Conflict` — fires only when both args are active `Cli`/`Env`, never `Default`)
3. `requires` (`MissingDependency` — target must be present from any source)
4. `ArgGroup` (`GroupConflict` on `>= 2` active `Cli`/`Env` members when `!multiple`; `GroupRequired` on 0 present members when `required`)
5. `required` (`MissingRequired`, reporting all missing required args) and positional `min_args` (`TooFewValues`)

## Querying `Matches`

Every query operates on the active cursor frame `m.frames[m.cursor]`:

| Method | Return Type | Behavior |
|---|---|---|
| `m.is_present(id)` | `bol` | `true` when argument is present from CLI, Env, or active Default |
| `m.count(id)` | `int` | Number of occurrences (e.g. `-vvv` -> `3`) |
| `m.get_bool(id)` | `bol` | Resolved boolean value (last-wins for repeated Bool options; `false` if absent) |
| `m.get_str(id)` / `m.get_str_or(id, fb)` | `opt[str]` / `str` | First string value |
| `m.get_int(id)` / `m.get_int_or(id, fb)` | `opt[int]` / `int` | Parsed integer value |
| `m.get_flt(id)` / `m.get_flt_or(id, fb)` | `opt[flt]` / `flt` | Parsed float value |
| `m.get_many(id)` / `m.get_many_int(id)` / `m.get_many_flt(id)` | `vec[str]` / `vec[int]` / `vec[flt]` | All values across occurrences |
| `m.get_groups(id)` | `vec[vec[str]]` | Values grouped per occurrence (for `num_args(2, 2)`) |
| `m.indices_of(id)` | `vec[int]` | 0-based argv token indices where `id` was supplied on CLI |
| `m.events()` | `vec[ParsedEvent]` | Ordered stream of `{ arg_id, argv_index, values }` CLI parse events |
| `m.value_source(id)` | `ValueSource` | `Cli`, `Env`, `Default`, or `Missing` |
| `m.subcommand_name()` / `m.subcommand_matches()` | `opt[str]` / `opt[Matches]` | Advance to matched child subcommand frame |
| `m.raw_trailing()` | `vec[str]` | Verbatim trailing args captured under `trailing_var_arg` |
| `m.external_subcommand()` / `m.external_args()` | `opt[str]` / `vec[str]` | External subcommand name and verbatim args |

> **Note:** `has` is a reserved keyword in FOL, so `Matches` exposes
> `is_present(id)` as the presence predicate.
