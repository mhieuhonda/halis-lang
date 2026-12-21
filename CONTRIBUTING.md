# Contributing to Halis

[Tiếng Việt](docs-vi/CONTRIBUTING.md)

## Build and test

Follow [the source build instructions](installation.md#building-from-a-clone). For a change against `main`, start with:

```sh
make bootstrap
make test
```

`make test` runs eight acceptance suites. Linux is the reference host for the full suite, including freestanding and cross-backend tests; the [CI workflow](.github/workflows/ci.yml) lists the macOS and Windows smoke checks. To work on one suite, use its target, for example `make suite-04-optimizers-acceptance`. `make lint` checks the tree's own sources; use `bin/hllint file.hls` for one file.

Put successful examples and their expected behavior in `tests/ok/`. Use `tests/fail/` for code that the compiler must reject. If an optimization changes which path handles an input, test both paths and retain the original output or diagnostic. Record the workload, host, toolchain, and before/after measurements for a performance change; see the [benchmark guide](benchmarks/README.md).

## Regenerate the compiler snapshot

After changing `src/hlc.hls`, `src/hlc/`, or any dependency loaded by the compiler, rebuild the snapshot with the repository tool:

```sh
make snapshot-regen
make bootstrap
make snapshot-verify
```

Commit `snapshot/hlc.c` and `snapshot/MANIFEST.json` with the source change. Do not edit the generated files by hand. Use `make snapshot-chain` for two independent bootstrap chains, or `make snapshot-chain CC2=clang` to use another C compiler in the second chain. `make snapshot-prove` checks the freestanding lineage on a supported host.

## Find the right place

| Path | Contents |
| --- | --- |
| `src/hlc/` | Lexer, parser, checker, analysis and code generation |
| `std/`, `core/` | Standard library and freestanding modules |
| `tools/` | Compiler-adjacent tools and the Stage-0 evaluator |
| `tests/ok/`, `tests/fail/`, `tests/acc/` | Runnable fixtures, rejection fixtures and acceptance suites |
| `Makefile`, `mk/`, `.github/workflows/` | Build recipes, test targets and CI |

Use four-space indentation, `snake_case` for functions and bindings, and `PascalCase` for types. Document public functions with their behavior and failure conditions. Prefer `Result[T, E]` for expected failures. Keep standard library modules written in Halis and declare only the effects they need. Add a fixture in `tests/ok/` and an example when introducing a standard library module.

Preserve overflow and bounds checks unless the compiler proves the check redundant. Keep effects, ownership and taint rules intact, and retain interpreter/native agreement. The v1.0 API is frozen; an intentional change to that surface needs the amendment process documented in [the specification](SPEC.md), not a silent ledger edit.

## Submit the change

Discuss larger changes in an issue first. Make a short-lived branch from `main`, keep the commits focused, and open a pull request with the test results. Use a short imperative subject such as `compiler: avoid copying unescaped literals` or `docs: clarify imports outside a checkout`. The repository uses linear history; wait for CI and address review before merging.

`release/1.0` receives bug-fix backports under the [LTS policy](LTS.md). Maintainers record each release in [RELEASES.md](RELEASES.md) before tagging it. See the [code of conduct](CODE_OF_CONDUCT.md) for collaboration and the [security policy](SECURITY.md) for private reports. Contributions use the [MIT License](LICENSE).
