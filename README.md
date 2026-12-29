# libargs

Pure-FOL declarative CLI argument parser with nested subcommands, typed/repeatable flags, environment fallbacks, colored help powered by [libcolr](https://github.com/fol-libs/libcolr), typo suggestions, and shell completion generation.

## Usage

In `build.fol`:

```fol
build.add_dep({
    alias = "libargs",
    source = "git",
    target = "git+https://github.com/fol-libs/libargs.git",
    version = "tag:v0.1.0",
});
```

## Commands

Build recipes live in `.make.lua` for [oslo](https://github.com/termworks/oslo):

```sh
oslo make fmt       # format all FOL files
oslo make check     # typecheck and verify proofs
oslo make test      # run test suite
oslo make verify    # fmt-check + check + test
oslo make build     # build static library + CLI into .fol/install/
```

## License

MIT. See [LICENSE](LICENSE).
