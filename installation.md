# Install Halis

[Tiếng Việt](docs-vi/installation.md)

## Install a release

Run the installer from a POSIX shell. It downloads `hlc`, `hlfmt`, and the `std/` and `core/` sources. It checks the archive against the release's `SHA256SUMS` before extracting it, then checks that the installed compiler can resolve a `std.` import.

```sh
curl -fsSLO https://raw.githubusercontent.com/mhieuhonda/halis-lang/main/install.sh
sh install.sh --prefix "$HOME/.local"
export PATH="$HOME/.local/bin:$PATH"
```

Add the `PATH` line to your shell profile to keep it for future sessions. Run `sh install.sh --ref v1.0.3 --prefix "$HOME/.local"` to select a release explicitly. The installer accepts release tags, not branch names or commit hashes. If you omit `--prefix`, it normally uses `/usr/local` when writable and `$HOME/.local` otherwise.

| Host | Use |
| --- | --- |
| Linux or macOS | Use the commands above. The SDK release set covers x86-64 and Arm64. You need `curl` or `wget`, an archive extractor, and `sha256sum` or `shasum`. |
| Windows | Use Git Bash or MSYS2 to install the Windows SDK. In WSL, install the Linux SDK from inside the distribution. |
| PowerShell without a POSIX shell | Download the Windows ZIP and its `SHA256SUMS` from [GitHub Releases](https://github.com/mhieuhonda/halis-lang/releases). Compare `Get-FileHash -Algorithm SHA256 <archive>` with the corresponding entry, extract it, and add its `bin` directory to `PATH`. Keep the SDK root as your working directory when compiling programs that import `std.` or `core.`, or vendor those directories. |
| Hosts without release archives | [Build from a checkout](#building-from-a-clone). On FreeBSD, use `gmake`. |

The installed version is in `<prefix>/share/halis/VERSION`. Run the same installer and prefix to upgrade, or use `sh install.sh --uninstall --prefix "$HOME/.local"` to remove a user install.

## Compile a program

Create `hello.hls`:

```hls
import "std.result"

fn main() -> int uses IO {
    let result: Result[int, str] = Result.Ok(42)
    println(result_unwrap_or(result, 0).to_str())
    return 0
}
```

```sh
hlc hello.hls hello.c
cc -O2 -o hello hello.c -lm -pthread
./hello
```

The program prints `42`. On Windows, use MinGW-w64 `gcc` in place of `cc` and run `./hello.exe`. You can substitute `hlc run hello.hls` for the three commands when the compiler can invoke your C toolchain. The SDK installer itself does not require a C compiler.

## Building from a clone

Install Git, GNU Make, and GCC or Clang. Use the MINGW64 shell with `mingw-w64-x86_64-gcc`, `make`, and `diffutils` on Windows x86-64.

```sh
git clone https://github.com/mhieuhonda/halis-lang.git
cd halis-lang
make bootstrap
make bin/hlfmt bin/hllint
make run F=examples/hello.hls
```

`make bootstrap` verifies the compiler against the committed C snapshot. See [Contributing](CONTRIBUTING.md) for test targets. To build a program that calls `net_tls_get`, install libcurl's development files and use `make run F=your-program.hls`; that recipe probes libcurl and passes the required flags when linking the program. A binary linked without libcurl cannot use that builtin.

## How `std.` and `core.` imports resolve

The compiler searches the source directory and its ancestors (up to five directories total), then tries its repository root and working directory. The installed `hlc` launcher can use the SDK as a working-directory fallback while preserving the input and output paths. With `--no-wrapper` or a manually unpacked SDK, compile from the SDK root or keep `std/` and `core/` in the project. `HALIS_HOME` sets the SDK root used by the launcher.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `hlc: command not found` | Put `<prefix>/bin` on `PATH`. |
| `module not found: std.…` | Use the SDK launcher or place the library where the compiler can find it. Check for an incomplete vendored `std/` directory. |
| Latest release cannot be resolved | Pass `--ref` to distinguish a GitHub API limit from an unavailable archive. |
| No matching archive | Check the host architecture and the files listed under the tag you requested. Some older releases shipped only the compiler. |
| Checksum mismatch | Stop and get a fresh archive and checksums from the release. If you set `HALIS_DIST_SERVER`, both are served by that mirror. |
