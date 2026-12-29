# Migration Guide

This chapter shows how downstream FOL CLIs replace hand-rolled `while (i < argc)`
loops with declarative `libargs` specifications and `run_outcome`.

## Pattern 1: Mutual Exclusion, Bounded Ints & Stdin `-` (`libbash`)

```fol
fun build_libbash_cli(): libargs::Command = {
    return libargs::cmd_new("libbash")
        .with_version("0.1.0")
        .about("Bash/POSIX shell parser, linter, and formatter")
        .arg_required_else_help(true)
        .subcommand(libargs::cmd_new("fmt")
            .alias("format")
            .about("Format Bash scripts")
            .arg(libargs::flag("write").help("Rewrite each FILE in place"))
            .arg(libargs::flag("check").help("List unformatted files and exit 1"))
            .arg(libargs::option("indent").value_name("N").int_range(0, 64).default_val("4").help("Spaces per indent level"))
            .arg(libargs::flag("tabs").help("Indent with tabs"))
            .arg(libargs::positional("files").multiple(true).default_val("-").value_type(libargs::ValueType::Path))
            .arg_group(libargs::group_new("mode").args({ "write", "check" }))
            .arg_group(libargs::group_new("indent_style").args({ "indent", "tabs" })));
};
```

Because `ArgGroup` mutual exclusion ignores `ValueSource::Default`, running
`libbash fmt --tabs` succeeds cleanly even though `--indent` has a default of
`"4"`, while `libbash fmt --indent 2 --tabs` returns `ArgErrorKind::GroupConflict`.

## Pattern 2: Global Flags, Short Clustering & `stop_at_positional` (`libregx`)

```fol
fun build_libregx_cli(): libargs::Command = {
    return libargs::cmd_new("libregx")
        .with_version("0.1.0")
        .about("Pure-FOL regular expression engine")
        .arg(libargs::flag("ignore-case").short("i").global(true).help("Case-insensitive matching"))
        .arg(libargs::flag("multiline").short("m").global(true).help("^ and $ match line boundaries"))
        .arg(libargs::flag("dotall").short("s").global(true).help(". matches newlines"))
        .subcommand(libargs::cmd_new("replace")
            .about("Replace regex matches")
            .stop_at_positional(true)
            .arg(libargs::flag("first").help("Replace only the first match"))
            .arg(libargs::positional("pattern").required(true))
            .arg(libargs::positional("repl").required(true))
            .arg(libargs::positional("file").default_val("-")));
};
```

Both `libregx -ims replace pat -repl file.txt` and
`libregx replace -ims -- -pat -repl -` parse cleanly with zero manual flag
loops.

## Pattern 3: Cross-Arg `requires`, `default_missing_value` & `overrides_with` (`libcolr`)

```fol
fun build_paint_subcmd(): libargs::Command = {
    return libargs::cmd_new("paint")
        .about("Style text with SGR colors and OSC 44xxx extensions")
        .arg(libargs::positional("text").required(true))
        .arg(libargs::option("tone").int_range(0, 255))
        .arg(libargs::option("tone-mode").possible_values({ "oklab", "oklch", "srgb" }).requires("tone"))
        .arg(libargs::option("color").possible_values({ "auto", "always", "never" }).default_missing_value("always"))
        .arg(libargs::flag("plain").overrides_with("color"))
        .arg(libargs::option("style").value_delimiter(",").multiple(true));
};
```

- `--color` without a value binds `"always"`; `--color=never` binds `"never"`.
- `--color=always --plain` resolves cleanly with `plain` active and `color` cleared.

## Pattern 4: Multi-Arg Repeatable Flags, Event Order & Passthrough (`vb`)

```fol
fun build_vb_cli(): libargs::Command = {
    return libargs::cmd_new("vb")
        .with_version("0.1.0")
        .about("Linux namespace/Landlock/seccomp process sandbox")
        .trailing_var_arg(true)
        .stop_at_positional(true)
        .arg(libargs::flag("unshare-all").help("Unshare all supported namespaces"))
        .arg(libargs::option("ro-bind").value_name("SRC DEST").num_args(2, 2).multiple(true).value_hint(libargs::ValueHint::AnyPath))
        .arg(libargs::option("rw-bind").value_name("SRC DEST").num_args(2, 2).multiple(true).value_hint(libargs::ValueHint::AnyPath))
        .arg(libargs::positional("command").multiple(true).required(true).value_hint(libargs::ValueHint::CommandName));
};
```

For `vb --unshare-all --ro-bind /usr /usr --rw-bind /tmp /tmp ls -la /usr`:
- `m.get_groups("ro-bind")` returns `{ { "/usr", "/usr" } }`.
- `m.events()` and `m.indices_of("ro-bind")` preserve exact CLI ordering between interleaved `--ro-bind` and `--rw-bind` mounts.
- `m.raw_trailing()` returns `{ "ls", "-la", "/usr" }`.

## Pattern 5: Repurposing `-h` & Entrypoint Wiring with `run_outcome` (`syslink`)

```fol
var start_cmd: libargs::Command = libargs::cmd_new("start")
    .about("Start the server")
    .disable_help_short(true)
    .arg(libargs::option("host").short("h").long("host").default_val("127.0.0.1"))
    .arg(libargs::option("port").short("p").int_range(1, 65535).default_val("8080"));
```

Setting `.disable_help_short(true)` frees `-h` for `--host` while keeping
`--help` active and keeping `validate_spec` clean. In `main()`, dispatch via
`libargs::run_outcome([bor]cmd)`:

```fol
pro[] main(): int = {
    var cmd: libargs::Command = build_cli();
    when (libargs::run_outcome([bor]cmd)) {
        is(libargs::RunOutcome::Ok(m)) { return run_app([bor]m); }
        is(libargs::RunOutcome::Exit(code)) { return code; }
    };
};
```
