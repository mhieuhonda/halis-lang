<p align="center">
  <img src="docs/halis-logo.jpg" alt="Halis" width="144">
</p>

<h1 align="center">Halis</h1>

Halis is a compiled language with checked arithmetic, explicit effects, and a compiler written in Halis. Its default backend emits C, which GCC or Clang turns into a native executable. There is no garbage collector.

[Install](installation.md) · [Language reference](SPEC.md) · [Examples](examples/) · [Tiếng Việt](docs-vi/README.md)

## Run your first program

From a checkout, with GNU Make and GCC or Clang available:

```sh
git clone https://github.com/mhieuhonda/halis-lang.git
cd halis-lang
make bootstrap
make run F=examples/hello.hls
```

The first line of output is `Hello, Halis!`. To skip the compiler build, use a [prebuilt SDK](installation.md#install-a-release). You still need a C compiler to turn a Halis program into a native binary.

## Read the effects in the signature

```hls
fn square(n: int) -> int {
    return n * n
}

fn main() -> int uses IO {
    println(square(7).to_str())
    return 0
}
```

`square` has no declared effects. `main` declares `IO` because it calls `println`; remove the clause and the compiler rejects the call. The checker follows effects through calls. `hlc --audit` reports the expanded declaration alongside the effects it computed.

Integer overflow and invalid indexing are checked. The type checker tracks ownership and moves; `clone()` makes an explicit copy. Tainted values must be handled before reaching designated sinks. See the [specification](SPEC.md) for the rules and [security policy](SECURITY.md) for their scope and limits.

## Work with a program

| Task | Command |
| --- | --- |
| Compile and run from the checkout | `make run F=examples/hello.hls` |
| Run with arguments | `bin/hlc run app.hls -- arg1 arg2` |
| Emit C for a separate build | `bin/hlc app.hls app.c` |
| Print LLVM IR from a checkout | `make emit-llvm F=app.hls` |
| Inspect effects and taint flow | `bin/hlc --audit app.hls` |
| Diagnose optimizer decisions | `bin/hlc --opt-stats app.hls app.c` |
| Format and lint | `make bin/hlfmt bin/hllint`, then `bin/hlfmt -w app.hls` and `bin/hllint app.hls` |

Start with [`examples/`](examples/), then look through [`std/`](std/) for application libraries and [`core/`](core/) for freestanding code. For the editor setup, see [Halis in VS Code](editors/vscode/halis/README.md).

## How the compiler is built

`make bootstrap` builds `snapshot/hlc.c` with the system C compiler, then uses the result to compile `src/hlc.hls` back to C. The two C files must match byte for byte. The snapshot is generated from source and checked in so that a checkout can start without a preinstalled `hlc`.

For compiler work, use the [contributor guide](CONTRIBUTING.md). For performance work, start with [the benchmark guide](benchmarks/README.md), which separates native run time, compiler time, binary size, and memory.

## Releases

Use [GitHub Releases](https://github.com/mhieuhonda/halis-lang/releases) for binaries and [RELEASES.md](RELEASES.md) for the release record. `release/1.0` is the LTS branch; the [LTS policy](LTS.md) defines its support window. Maintainers use `hls-lts status` to inspect the support line and `make release-acceptance` to check the release state.

Halis is distributed under the [MIT License](LICENSE).
