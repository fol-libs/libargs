# Parsing Semantics & Matches

The core parser `libargs::parse_argv(cmd[bor], argv[bor], env[bor])` is a pure
`fun[exp]` returning a `ParseOutcome` algebraic sum type:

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
   - Boolean flags accept `--flag`, `--flag=true`, and `--flag=false`.
   - Negatable flags (`.negatable(true)`) accept `--no-<long>` with last-wins
     toggling (`--color --no-color` -> `false`, `--no-color --color` -> `true`).
3. **Terminators & Bare `-`**
   - `--` switches the parser to positional-only mode for all remaining tokens.
   - Bare `"-"` is always treated as a positional operand or option value (stdin
     sentinel), never as a flag.
4. **Negative Numbers & Hyphen Values**
   - An option expecting a value accepts a hyphen-prefixed token when
     `arg.allow_hyphen_values` or `cmd.allow_hyphen_values` is enabled, when
     the token is bare `"-"`, or when `value_type` is `Int`/`Flt` and
     `looks_like_number(tok)` matches `^-[0-9]+(\.[0-9]+)?$`.
   - Non-numeric `-foo` where an option expects a value returns `MissingValue`
     rather than silently swallowing the following flag.
   - Per-positional `.allow_hyphen_values(true)` allows unknown `-foo`/`--bar`
     tokens to bind to that positional slot.
5. **Multi-Value Options (`num_args` & `value_delimiter`)**
   - `.num_args(2, 2).multiple(true)` consumes exact pairs per occurrence
     (`--bind /src /dst --bind /a /b`) and records group sizes for `get_groups`.
   - Fewer than `min_args` tokens returns `MissingValue` (0 tokens) or
     `TooFewValues` (`1..min_args-1` tokens).
   - `.value_delimiter(",")` splits each token before type, range, and
     `possible_values` validation.
6. **Subcommands, Globals & Passthrough**
   - `global(true)` flags may appear before or after subcommands at any nesting
     depth; values propagate top-down and mirror bottom-up without overwriting
     shadowed non-global local arguments. Repeated global `Count` flags sum
     across levels, and child CLI values override parent CLI values for
     single-value options.
   - When a command has subcommands (and no explicit `"help"` child),
     `app help [subcmd...]` resolves the target subcommand and returns
     `ParseOutcome::Help`.
   - `.stop_at_positional(true)` treats every token after the first positional
     as positional.
   - `.trailing_var_arg(true)` captures remaining tokens verbatim into
     `raw_trailing()` (and into the variadic positional if present).
   - `.allow_external_subcommands(true)` captures an unrecognized subcommand
     name and all remaining tokens in `external_subcommand()` / `external_args()`.

## Value Precedence & Validation Order

After token scanning finishes, `libargs` fills fallbacks in strict priority
order:

`ValueSource::Cli` > `ValueSource::Env` > `ValueSource::Default` > `ValueSource::Missing`

- For `Flag` env vars, `"true"`, `"1"`, `"yes"`, `"on"` (case-insensitive) set
  `true`; `"false"`, `"0"`, `"no"`, `"off"`, and `""` set `false` without
  marking the flag active for conflicts.
- For `Option` / `Positional` env vars, empty strings fall through to
  `Default` / `Missing`.

Post-parse constraint validation then runs bottom-up in deterministic order:
1. `subcommand_required` (`MissingSubcommand`)
2. `conflicts_with` (`Conflict` — fires only when both args are active `Cli`/`Env`, never `Default`)
3. `requires` (`MissingDependency` — target must be present from any source)
4. `ArgGroup` (`GroupConflict` on `>= 2` active `Cli`/`Env` members when `!multiple`; `GroupRequired` on 0 present members when `required`)
5. `required` (`MissingRequired`) and positional `min_args` (`TooFewValues`)

## Querying `Matches`

Every query operates on the active cursor frame `m.frames[m.cursor]`:

| Method | Return Type | Behavior |
|---|---|---|
| `m.is_present(id)` | `bol` | `true` when argument is present from CLI, Env, or Default |
| `m.count(id)` | `int` | Number of occurrences (e.g. `-vvv` -> `3`) |
| `m.get_bool(id)` | `bol` | Resolved boolean value (`false` if absent) |
| `m.get_str(id)` / `m.get_str_or(id, fb)` | `opt[str]` / `str` | First string value |
| `m.get_int(id)` / `m.get_int_or(id, fb)` | `opt[int]` / `int` | Parsed integer value |
| `m.get_flt(id)` / `m.get_flt_or(id, fb)` | `opt[flt]` / `flt` | Parsed float value |
| `m.get_many(id)` / `m.get_many_int(id)` | `vec[str]` / `vec[int]` | All values across occurrences |
| `m.get_groups(id)` | `vec[vec[str]]` | Values grouped per occurrence (for `num_args(2, 2)`) |
| `m.value_source(id)` | `ValueSource` | `Cli`, `Env`, `Default`, or `Missing` |
| `m.subcommand_name()` / `m.subcommand_matches()` | `opt[str]` / `opt[Matches]` | Advance to matched child subcommand frame |
| `m.raw_trailing()` | `vec[str]` | Verbatim trailing args captured under `trailing_var_arg` |
| `m.external_subcommand()` / `m.external_args()` | `opt[str]` / `vec[str]` | External subcommand name and verbatim args |

> **Note:** `has` is a reserved keyword in FOL, so `Matches` exposes
> `is_present(id)` as the presence predicate.
