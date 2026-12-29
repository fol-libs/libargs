# Parsing Semantics, Suggester & Matches

The core parser exposes four pure `fun[exp]` entrypoints:
- `libargs::parse_argv(cmd[bor], argv[bor], env[bor]): ParseOutcome`
- `libargs::parse_argv_detailed(cmd[bor], argv[bor], env[bor]): DetailedParse`
- `libargs::parse_argv_with_prog(cmd[bor], prog_name, argv[bor], env[bor]): ParseOutcome`
- `libargs::parse_argv_detailed_with_prog(cmd[bor], prog_name, argv[bor], env[bor]): DetailedParse`

```fol
typ[exp] ParseOutcome: ent = {
    con Ok: Matches;
    con Help: str;
    con Version: str;
    con Err: ArgError;
};
```

## POSIX / GNU / Clap v4 / pflag Tokenization Rules

1. **Short Flag Clustering & Attached Values (`-ims`, `-n5`, `-o=val`)**
   - `-ims` sets `-i`, `-m`, and `-s`; `-vvq` increments a `Count` flag twice.
   - `-n5` and `-ivn5` attach the cluster tail as the option value; `-o=val`
     strips the leading `=` and marks `has_eq = true` (satisfying
     `require_equals(true)`).
2. **Long Options, `SetFalse`, `--flag=bool` & Versions**
   - `--opt=val` binds `"val"`; `--opt=` binds `""` (valid for `Str`/`Path`,
     rejected for `Int`, `UInt`, `Flt`, `Bool`, `KeyVal`, `Duration`,
     `ByteSize`, `NonEmptyStr`).
   - `--help=...` and `--version=...` return `InvalidValue`.
   - `--version` prints `long_version_text` (falling back to `version_text`);
     `-V` prints `version_text`.
   - Both `ArgKind::Flag` and `ArgKind::SetFalse` accept `--flag=true|false|1|0|yes|no|on|off`
     (invalid bool -> `InvalidValue`).
   - `ArgKind::SetFalse` initializes `bool_val = true` (`present = false`);
     passing it on CLI sets `bool_val = false` (`present = true`).
   - Negatable flags (`.negatable(true)`) accept `--no-<long>` last-wins.
   - `.override_self(true)` cleanly replaces previous CLI values/occurrences.
   - `.require_equals(true)` rejects `--opt val`, `-o val`, and `-oval` with
     `InvalidValue`, accepting `--opt=val` and `-o=val`.
   - `.default_missing_value(v)` binds `v` when `--opt` has no following value.
3. **Terminators, `last(true)` & Negative Numbers**
   - `--` switches to positional-only mode; bare `"-"` is always a value/operand.
   - `.last(true)` positionals only bind tokens appearing after `--` (jumping
     past optional unsatisfied pre-`--` positionals).
   - `.value_terminator(tok)` stops multi-value option or variadic positional
     consumption at `tok` and advances past `tok`.
   - `.allow_negative_numbers(true)` accepts `looks_like_number(tok)` (`-5`,
     `-.5`, `-1e-3`) even on `Str`/`Path` without accepting non-numeric `-foo`.
4. **Canonicalization, Arity & Prefix Inference**
   - `.ignore_case(true)` and `PossibleValue` aliases normalize matched inputs
     to the canonical `pv.name` in `Matches` and `events()`.
   - `.num_args(lo, hi)` and `.value_delimiter(",")` validate expanded token
     counts and record per-occurrence group sizes for `get_groups`.
   - `.infer_subcommands(true)` and `.infer_long_args(true)` dispatch unique
     visible prefixes (including aliases and `--no-<long>`) and return
     `ArgErrorKind::AmbiguousPrefix` listing candidates when `>= 2` match.
5. **Subcommand Policies, `traverse_children`, `multicall` & Warnings**
   - `global(true)` / `.persistent_arg(...)` flags propagate top-down and mirror
     bottom-up across arbitrary depth without overwriting shadowed locals.
   - `.subcommand_negates_reqs(true)` skips ancestor `required`,
     `required_unless_*`, `required_if_eq`, and required `ArgGroup` checks when
     a child subcommand is matched.
   - `.args_conflicts_with_subcommands(true)` returns `Conflict` if a local
     non-global CLI arg is combined with a child subcommand.
   - `.subcommand_precedence_over_arg(true)` matches a child subcommand even
     after positionals have been seen.
   - `.traverse_children(true)` allows ancestor non-global flags on child
     subcommands and records them onto the owning ancestor frame.
   - `.multicall(true)` with `parse_argv_with_prog` dispatches a child
     subcommand from `basename(prog_name)` (`argv[0]` in `parse_os`/`run_outcome`).
   - Using any `.deprecated(msg)` arg or subcommand on CLI pushes a deduplicated
     warning into `m.warnings()`.

## Value Precedence & Constraint Validation Order

Fallbacks run in strict priority order per frame:

`ValueSource::Cli` > `ValueSource::Env` > `default_value_if` > `default_val` > `ValueSource::Missing`

Post-parse validation runs bottom-up in deterministic order:
1. `subcommand_required` (`MissingSubcommand`) and Cobra leaf positional bounds (`exact_args`/`min_args`/`max_args`/`range_args`/`no_args` -> `TooFewValues`/`TooManyValues`).
2. `args_conflicts_with_subcommands` (`Conflict`).
3. `exclusive(true)` and `conflicts_with` (`Conflict`, active `Cli`/`Env` only).
4. `requires` and `requires_if` (`MissingDependency`).
5. `ArgGroup` mutual exclusion, `ArgGroup.conflicts_with` / `requires` (targeting either arg IDs or other group IDs), and `ArgGroup.required` (unless negated).
6. `required`, `required_unless_present`, `required_unless_present_any`, `required_unless_present_all`, and `required_if_eq` (unless negated), plus positional `min_args`.

## Multi-Candidate Typo Suggester (`src/suggest.fol`)

- `suggest_top(input, candidates[bor], max_dist, max_results): vec[str]` ranks
  candidates by Damerau-Levenshtein (OSA) edit distance, prefix affinity, and
  length delta.
- `suggest_flags_top`, `suggest_subcommands_top` (checking `CommandNode.suggest_for`
  synonyms first, e.g. `"rm"` -> `"remove"`), `suggest_values_top`, and
  `format_suggestions` produce single suggestions (`'--indent'`) or multi-candidate
  tips (`did you mean '--format' or '--force'?`).

## Querying `Matches`

| Method | Return Type | Behavior |
|---|---|---|
| `m.is_present(id)` / `m.count(id)` | `bol` / `int` | Presence and occurrence count |
| `m.get_bool(id)` | `bol` | Resolved boolean (`SetFalse` defaults `true`, last-wins) |
| `m.get_str(id)` / `m.get_str_or(id, fb)` | `opt[str]` / `str` | First string value (canonicalized for `PossibleValue`) |
| `m.get_int(id)` / `m.get_int_or(id, fb)` | `opt[int]` / `int` | Signed 64-bit integer |
| `m.get_uint(id)` / `m.get_uint_or(id, fb)` | `opt[int]` / `int` | Unsigned integer (`0..INT64_MAX`) |
| `m.get_flt(id)` / `m.get_flt_or(id, fb)` | `opt[flt]` / `flt` | Finite float |
| `m.get_kv(id)` / `m.get_all_kv(id)` | `opt[EnvPair]` / `vec[EnvPair]` | First or all `KEY=VAL` pairs |
| `m.get_duration_ms(id)` / `m.get_duration_ms_or(id, fb)` | `opt[int]` / `int` | Duration in milliseconds |
| `m.get_bytes(id)` / `m.get_bytes_or(id, fb)` | `opt[int]` / `int` | Byte size in bytes |
| `m.get_many(id)` / `m.get_many_int(id)` / `m.get_many_flt(id)` | `vec[T]` | All values across occurrences |
| `m.get_groups(id)` | `vec[vec[str]]` | Values grouped per occurrence |
| `m.indices_of(id)` / `m.events()` | `vec[int]` / `vec[ParsedEvent]` | Exact CLI token positions and ordered event stream |
| `m.warnings()` | `vec[str]` | Deduplicated deprecation warnings across active & child frames |
| `m.value_source(id)` | `ValueSource` | `Cli`, `Env`, `Default`, or `Missing` |
| `m.subcommand_name()` / `m.subcommand_matches()` | `opt[str]` / `opt[Matches]` | Advance to matched child frame |
| `m.raw_trailing()` / `m.external_subcommand()` / `m.external_args()` | `vec[str]` / `opt[str]` | Passthrough and external subcommand captures |
