# Migration Guide

This chapter shows how downstream FOL CLIs adopt `libargs` with Clap v4 + Cobra
features, `libcolr` themes, typed values, dynamic completions, and tree views.

## Pattern 1: Cobra Shorthands, `arg_required_else_help` & Stdin `-` (`libbash`)

```fol
fun build_libbash_cli(): libargs::Command = {
    return libargs::cmd_new("libbash")
        .with_version("0.1.0")
        .about("Bash/POSIX shell parser, linter, and formatter")
        .theme(libargs::help_theme_nord())
        .arg_required_else_help(true)
        .subcommand(libargs::cmd_new("fmt")
            .alias("format")
            .about("Format Bash scripts")
            .arg(libargs::flag("write").help("Rewrite each FILE in place"))
            .arg(libargs::flag("check").help("List unformatted files and exit 1"))
            .arg(libargs::option("indent").value_name("N").int_range(0, 64).default_val("4").help("Spaces per indent level"))
            .arg(libargs::flag("tabs").help("Indent with tabs"))
            .arg(libargs::positional("files").multiple(true).default_val("-").value_type(libargs::ValueType::Path))
            .mark_flags_mutually_exclusive({ "write", "check" })
            .mark_flags_mutually_exclusive({ "indent", "tabs" }));
};
```

Because exclusive groups ignore `ValueSource::Default`, `libbash fmt --tabs`
succeeds cleanly even though `--indent` defaults to `"4"`, while
`libbash fmt --indent 2 --tabs` returns `ArgErrorKind::GroupConflict`.

## Pattern 2: Global Flags, Short Clustering & `stop_at_positional` (`libregx`)

```fol
fun build_libregx_cli(): libargs::Command = {
    return libargs::cmd_new("libregx")
        .with_version("0.1.0")
        .about("Pure-FOL regular expression engine")
        .persistent_arg(libargs::flag("ignore-case").short("i").help("Case-insensitive matching"))
        .persistent_arg(libargs::flag("multiline").short("m").help("^ and $ match line boundaries"))
        .persistent_arg(libargs::flag("dotall").short("s").help(". matches newlines"))
        .subcommand(libargs::cmd_new("replace")
            .about("Replace regex matches")
            .stop_at_positional(true)
            .arg(libargs::flag("first").help("Replace only the first match"))
            .arg(libargs::positional("pattern").required(true))
            .arg(libargs::positional("repl").required(true))
            .arg(libargs::positional("file").default_val("-")));
};
```

## Pattern 3: Rich `PossibleValue`, `Duration`, `ByteSize`, `KeyVal` & Conditional Rules

```fol
fun build_deploy_subcmd(): libargs::Command = {
    return libargs::cmd_new("deploy")
        .about("Deploy service with typed limits and conditional defaults")
        .arg(libargs::option("mode").ignore_case(true)
            .possible_value(libargs::possible_val("tls").help("Encrypted HTTPS listener"))
            .possible_value(libargs::possible_val("plain").help("Unencrypted HTTP listener"))
            .requires_if("tls", "cert"))
        .arg(libargs::option("cert").value_hint(libargs::ValueHint::FilePath))
        .arg(libargs::option("port").value_type(libargs::ValueType::UInt).default_value_if("mode", "tls", "443").default_val("80"))
        .arg(libargs::option("timeout").value_type(libargs::ValueType::Duration).default_val("1m30s"))
        .arg(libargs::option("memory").value_type(libargs::ValueType::ByteSize).default_val("256MiB"))
        .arg(libargs::option("env").short("e").value_type(libargs::ValueType::KeyVal).multiple(true))
        .arg(libargs::flag("cache").set_false(true).help("Disable build cache"));
};
```

Extract strongly typed values with `m.get_uint_or("port", 80)`,
`m.get_duration_ms_or("timeout", 90000)`, `m.get_bytes_or("memory", 268435456)`,
`m.get_all_kv("env")`, and `m.get_bool("cache")` (`true` unless `--cache` is passed).

## Pattern 4: Repeatable Multi-Arg Flags, `last(true)` & Event Order (`vb`)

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

- `m.get_groups("ro-bind")` returns each `(SRC, DEST)` pair.
- `m.events()` and `m.indices_of("ro-bind")` preserve exact CLI order across interleaved flags.
- `m.raw_trailing()` captures the child command verbatim.

## Pattern 5: Completions, Command Tree & `run_outcome` Entrypoint

```fol
fun build_app(): libargs::Command = {
    var base: libargs::Command = libargs::cmd_new("mycli")
        .with_version("1.0.0")
        .theme(libargs::help_theme_catppuccin())
        .command_group("core", "Core Commands")
        .subcommand(libargs::cmd_new("tree").about("Print command hierarchy"));
    return libargs::cmd_with_completion_subcommand(base);
};

pro[] main(): int = {
    var cmd: libargs::Command = build_app();
    when (libargs::run_outcome([bor]cmd)) {
        is(libargs::RunOutcome::Ok(m)) {
            when (m.subcommand_name()) {
                on (sn) {
                    if (sn == "tree") {
                        var pol: libcolr::ColorPolicy = libargs::resolve_color_policy(libargs::ColorMode::Auto);
                        var th: libargs::HelpTheme = libargs::effective_theme([bor]cmd, 0);
                        var _w: str = std::io::write(libargs::render_tree_styled([bor]cmd, [bor]th, [bor]pol));
                    };
                }
                * { }
            };
            return libargs::EXIT_OK;
        }
        is(libargs::RunOutcome::Exit(code)) { return code; }
    };
};
```
