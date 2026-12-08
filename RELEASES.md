# Halis releases

> **Tiếng Việt:** bản dịch tiếng Việt của tài liệu này nằm tại [`docs-vi/RELEASES.md`](docs-vi/RELEASES.md).

The release record for the Halis toolchain. Every tag cut on this
repository has a home on this page; the discipline is enforced on the
CI side (a tag push without a matching `## [vX.Y.Z]` section below is
refused by the pipeline).

Versioning follows [Semantic Versioning]. Support follows the
published [LTS policy](LTS.md): every LTS line gets **3 years of
bug-fix support** and **5 years of security support**, counted from
the day its base release was cut.

**Current stable: v1.0.3** — released 2026-12-08, LTS line
`release/1.0` (opened at v1.0.0; bug fixes through **2029-10-29**,
security fixes through **2031-10-29**).

---

## [v1.0.3] — 2026-12-08 — the deep-scan patch

The patch where the audit read the whole tree. Between v1.0.2 and
this cut the deep-scan campaign walked the toolchain end to end —
checker, proof pass, codegen, runtime, std, core, the OS-dev
constants and every gate that pinned them — and what it found, it
closed: fifty-seven commits, the battery green at every step of
the road. What came with the sweep:

- **Memory safety, closed at the edges.** A value moved with
  take()/drop() inside a while/for body is rejected on the next
  iteration — the loop driver joins every back edge into the
  fixpoint and the diagnostic names the cause (PR #50).
  Unbounded recursion on hosted x86-64 Linux is a clean
  `panic: stack overflow` (exit 101) instead of a bare SIGSEGV: a
  SIGSEGV/SIGBUS handler on a per-thread alternate stack, no
  /proc/self/maps read. Borrowed channels crossing
  future_ready/chan.send/spawn/async_spawn take their +1 instead
  of passing raw, the stream/future combinators own their channel
  references instead of leaking them into the binding, and
  proc_spawn children no longer inherit sibling pipes. SPEC,
  SECURITY and the guarantee report describe the new behaviour.
- **Silent miscompiles, gone.** The numbered waves — nineteen
  holes, eighteen more, then fifteen across LTO, PGO, SIMD and
  the x86 IRQ stub — closed the ways native and interpreter
  disagreed: a builtin's owned arguments generate exactly once
  (the `||` branch emitted a temp with no declaration), a match
  arm's binding stays out of the later arms, sibling-scope
  literals with differing caps go to the heap layout, the escape
  analysis sees every same-named let, generic instantiations emit
  their requires check, LTO's DCE keeps #[irq_handler] and
  #[section] bodies, PGO's parser does not hang on a leading
  space, and the proof pass stops trusting stale length facts —
  a whole-call-graph may-shrink fixpoint, so -O fast stops
  dropping bounds checks the interpreter still paid.
- **The bare-metal constants tell the silicon's truth.** The GDT
  encoder had bytes 5 and 6 swapped and the flag nibble mirrored
  (the SDM's Figure 3-8 puts ACCESS at 5) — a table that loads
  and then decodes every descriptor wrong, invisible to every
  gate because encode→decode round-trips are symmetric under both
  layouts. PCI config addresses are 0xCF8/0xCFC as SPEC section 40
  always said (they shipped as 0xF8/0xFC), the LAPIC NMI/SMI
  delivery modes were swapped, idt_ist_install no longer ORs the
  IST index into the type attribute (ist=1 made every gate a
  trap gate), and the rest of the nine self-contradictory
  constants — TSS/IDT IST packing, PIC remap bounds, the LAPIC
  stride and TPR, the page-fault mask, the DMA cover test,
  Multiboot field truncation — read what the silicon reads now.
  The historical fixtures that pinned the pre-correction values
  are waived on the record: the compat census certifies 308/316
  green, 8 waived, 0 regressions.
- **std tells the truth on the edges.** A Cookie header like
  sid=hello.world killed the server — client input meets a shape
  validator now, not a panicking decoder. The JSON stream reader
  takes RFC 8259 separators seriously ([1 2], [1,], {"a":} are
  errors), SSE blank lines honor CRLF and CR terminators, TOML
  \u/\U escapes emit real UTF-8 (\u00e9 was one Latin-1 byte where
  é is two; \U0001F600 panicked), the GNU LongLink pseudo-entry
  recovers tar names past 100 bytes, INT64_MIN survives
  duration_mul, BigDecimal and duration_to_str, and the no-libc
  strtod applied its decimal exponent backwards ("2.5" parsed as
  250.0). Exact float formatting lands with {:e}, NDJSON streams
  join the family, and the name-collision guard splits into fn
  and type namespaces — fn Pair beside struct Pair is a legal
  program now.
- **Faster at the runtime's core.** Strings are one malloc (the
  header-plus-data pair is gone), empty maps and boxed lists stay
  lazy, empty enum variants are immortal, the interpreter's value
  struct rides a payload, and the lexer takes literal runs whole:
  2x faster boot, 9x the sort bench, 1.35x self-compile — the
  suite battery 713s → 693s serial, 470s in lanes. A six-bench
  e2e_watch campaign under the criterion runner records the
  numbers, and the benchmarks README carries every axis
  measured.
- **`hlc run` — the one-step command.** `hlc run [flags]
  prog.hls [args...]` folds the three commands a run used to be
  into one: every flag passes through, everything after the
  input file is the program's own argv, spawned without a shell,
  and hlc exits with the program's exit code. The artifacts live
  in a private scratch and leave nothing behind; a failed build
  keeps the generated C and names it; HLS_CC / HLS_CFLAGS pick
  the compiler. A five-section gate drives the CLI, and the CI
  smoke greets it.
- **The suites got fast, and a fresh checkout works.** The
  driver prewarms a content-addressed build cache — the corpus
  gcc minute is paid once and every gate copies it — and the
  scratch storms are gone (7300 mkdirs, 2600 cps): suite_01
  253s → 28s, suite_02 245s → 12s. Five acceptance targets never
  built the binaries their gates drive (every run died rc=127 on
  a fresh checkout), the size gate builds the tool its legs
  drive, the serve gate waits for the watcher's seeding cycle
  before it writes (the CI flake, closed), the freeze gate
  finished its own crossing with no python child anywhere, the
  determinism trace names channels as the program's own, and the
  LTS audit fails closed on a line it cannot see.
- **The docs speak Vietnamese.** Every one of the eleven markdown
  files has a twin under docs-vi/ — README, SPEC, SECURITY,
  CONTRIBUTING, CODE_OF_CONDUCT, RELEASES, LTS, RC,
  installation, benchmarks and the VS Code readme — plus an
  index at docs-vi/index.md. Code blocks stay byte-identical,
  identifiers, tool names and diagnostics untouched, and every
  English page names its twin under the title.
- **Fixed along the way.** hlfmt -d crashed on deletes-heavy
  diffs and mis-numbered its hunks; hlscli spawns argv directly
  at all ten call sites — shell metacharacters in paths and user
  args are never command syntax — and install ships core/, the
  std set (config, graphql, http2, regex) and hlfmt (importing
  std.config no longer links against a partial install); bare
  `make lint` covers the tree's own sources; the sandbox re-join
  stops flagging ./f.txt at the root and the sandbox's readlink
  probe stays out of Windows hosted builds (MinGW has no readlink
  — the bootstrap was dying on the implicit declaration); the
  http body race, cookie padding and the io/csv round-trips are
  gone; and the xdiff legs ride the native twins.

---

## [v1.0.2] — 2026-11-16 — the fleet goes native

The patch where Python leaves the toolchain for good. v1.0.1 still
shipped ~70 tools as `.py` twins beside their compilers; every one of
them — `hlboot` to `hlwasm-pack` — is now Halis running on its own
bootstrap, the lab interpreter `hlinterp` left the tree, and the CI
workflows build and drive binaries only. What came with the crossing:

- **The debugger, native (Stage 121).** `bin/hls-dap` speaks the full
  Debug Adapter Protocol over stdio: breakpoints (with snapping),
  stepping, stack, variables, evaluate, exception stops on panics.
  Two builtins carry it — `read_byte()`, the byte-exact blocking
  stdin read a frame body needs, and `stdout_flush()`, the
  per-message pipe flush a hosted C stdout does not do on its own.
  The nine-section acceptance gate drives it live (85 assertions);
  the VS Code factory launches the binary directly, no interpreter.
- **The language server, native (Stages 113–115).** `hls-lsp` runs
  as one native binary — definitions, hover, inlay hints, rename and
  the refactor engines — gated by three protocol-level suites driving
  the real server over stdio.
- **The test estate becomes Halis.** Every Python suite and battery
  is now a `tests/acc/*.hls` gate compiled by `hlc` itself; the suite
  driver runs lanes in parallel, builds the tools it drives, and
  ignites one shared Stage-0 compiler per run instead of hundreds.
- **Faster at the hot core.** The lexer matches runs instead of
  bytes, the evaluator pins names to their env frame, string
  literals intern, `s = s + x` builders grow in place, lists of
  primitives drop their per-element boxes, and the bootstrap seed
  ignites at -O1.
- **Fixed along the way.** The bare-metal aarch64 and riscv64 images
  actually boot; channel refcounts ride atomics (a real race); the
  process table takes its lock before fork; assorted gate and
  workflow flakes that only CI could see.

---

## [v1.0.1] — 2026-10-29 — the installer's own release

The first patch on the 1.0 line, cut from main where the
release-binary work landed. v1.0.0's archives still carried the bare
compiler — `hlc`, the licence, the readme — so the installer's
whole-SDK check refused the only stable release there was, and the
one-liner in the README had nothing to install. v1.0.1's archives are
the SDK the pipeline builds since: `bin/hlc`, `bin/hlfmt`, `std/`,
`core/`, the canonical example and a VERSION record, on all six
platforms, under one `SHA256SUMS`.

Fixed with it:

- **The Release pipeline's Windows legs** prove the formatter's fixed
  point in a form the Windows CRT cannot scramble. A MinGW program's
  redirected stdout is a text-mode stream — every `\n` it emits lands
  in the file as `\r\n` — so the byte law is judged in memory
  (`hlfmt -c`) and the emitted stream is compared modulo exactly that
  CR. The Linux and macOS legs gain the same in-memory check; their
  byte-for-byte diff keeps its shape.
- **install.sh** records in `.manifest` only the bin entries an
  install actually creates — the launcher or the bare compiler, never
  both, and the formatter under the name it carries on this OS — so
  `--uninstall` no longer names a path that was never written. The
  acceptance gate calls the formatter by its real name on Windows
  (`hlfmt.exe`), and an upgrade that switches the compiler's spelling
  removes the one the previous install left behind, when that
  install's own record claims it.
- **installation.md** speaks the installer's errors as the installer
  says them, and the bootstrap comment matches Stage 142 — the
  committed C snapshot, no seed.

---

## [v1.0.0] — 2026-10-29 — the first LTS release

The stable release everything before it was walking toward. The
candidate line (rc.1 → rc.4) rehearsed the cut; this is the cut
itself. The version markers — the snapshot manifest, the editor
manifest, this record — moved to 1.0.0 with one voice, the release
candidate anchor retired with the release commit, the tag was cut,
and `hls-lts init --tag v1.0.0` opened the support line `release/1.0`.
From this day the published LTS policy is the clock: bug fixes
through 2029-10-29, security fixes through 2031-10-29.

What v1.0 ships:

- **The language.** Nine statically tracked effects (`IO`, `Fs`,
  `Clock`, `Args`, `Exit`, `Net`, `Rand`, `Proc`, `Conc`) with
  default-deny purity; taint tracking (`tainted[T]`, taint sources
  and sinks, the `std.sanitize` family); ownership with `drop` /
  `clone` / `take` and use-after-move rejected at compile time;
  checked arithmetic and bounds on every operation; contracts,
  refinement types and a proof engine that can retire checks it has
  proven dead; generics, enums with exhaustive `match`, `?` error
  propagation, and no null, no globals, no undefined behaviour.
- **A self-hosted toolchain.** The compiler (`hlc`) is written in
  Halis; the bootstrap is pure HLS from the committed C snapshot
  (`snapshot/hlc.c`) and proves the fixed-point law on every build;
  `make snapshot-chain` re-runs the bootstrap as two independent
  ignitions and byte-compares every hop. The formatter, linter,
  language server, debug adapter, REPL, benchmark runner, package
  manager, snapshot kit, freeze tool and release kit are all Halis
  too.
- **Targets.** Native C, LLVM IR, WebAssembly (`wasm32` with JS-FFI
  and DOM bindings), and the bare-metal triples `x86_64-unknown-none`,
  `aarch64-unknown-none`, `riscv64-unknown-none` — with
  `#![freestanding]` / `#![no_std]` modes, boot protocols, interrupt
  and MMIO syntax for OS development.
- **A standard library** of 60+ pure-HLS modules across the three
  application families the project promised from day one: CLI tools,
  web applications, and operating-system development.
- **A verification estate.** Fifteen documented soundness guarantees
  with a bug-bounty scope, cross-implementation differential suites
  (interpreter, native C, wasm, LLVM), RSS-stability certification,
  a deterministic scheduler, and a fuzz corpus seeded from real
  packages.
- **Governance that a tool can read.** The API surface travels
  frozen and digest-pinned with a hash-chained amendment ledger; the
  LTS policy is rendered from the constants its gates enforce;
  two independent third-party security-audit kits (the engagement,
  the evidence passes, the findings, the seal) travelled with the
  release candidates; the compatibility suite replays every prior
  release's accepted corpus against today's toolchain.

Support for this release runs under the [LTS policy](LTS.md). The
road that produced it — 150 stages, ten phases, from the bootstrap
seed to a compiler that proves its own bootstrap byte for byte — is
history now; the working record of what came before it is the git
history itself.

---

## The candidate line

Four release candidates rehearsed the release between 2026-10-28 and
2026-10-29, one round each, each anchored in the tree
(`bin/hls-rc declare`) and each closed under the feature freeze
(`bin/hls-rc gate` — fixes and chores land, features are named and
refused). The last candidate's record is kept in [RC.md](RC.md).

### [v1.0.0-rc.4] — 2026-10-29 — sign-off

The final approval. `bin/hls-rc signoff` cuts the signer's name into
the anchor — the tree must be green at the signing moment, and
`signoff --check` re-derives the verdict at every gate rather than
trusting an archived signature. One signature per candidate, the
record speaking it exactly once, the successor line naming v1.0.0.

### [v1.0.0-rc.3] — 2026-10-28 — final dry-run

The release day walked end to end on a scratch world before it was
walked on the real tree: the markers moved, the anchor retired, the
tag cut, the LTS line opened, the windows becoming the clock — and
the morning after rehearsed with it, the backport and the first
patch release included.

### [v1.0.0-rc.2] — 2026-10-28 — bug-fix round

The hardening pass. A missing input file is named at exit 2 on both
front-ends, never a panic on a path the user typed; an unwritable
destination is refused before codegen; a broken output pipe dies
quietly. The freeze stayed green across the round.

### [v1.0.0-rc.1] — 2026-10-28 — feature freeze

The candidate declared. The readiness checklist held on all its
laws, the anchor was written, and from the anchor to the release
every commit was judged: BUGFIX and CHORE may land, FEATURE and
UNKNOWN are named sha by sha and refused.

---

## The alpha era (v0.1.0 → v0.166.0-alpha)

One hundred and ninety alpha releases between 2026-08-27 and
2026-10-28 built everything above, in ten phases. The per-release
narratives of that era lived in the changelog that this page
replaces; the record that matters is what the releases left behind.

| Era | Versions | What it built |
|-----|----------|---------------|
| Foundation | v0.1.0 – v0.4 | The bootstrap seed, the self-hosted compiler, the fixed point, modules, enums and generics, ownership |
| Security model | v0.5 – v0.9 | Fine-grained effects, the `pure` keyword, taint tracking, the sandbox |
| Backends & optimisation | v0.21 – v0.37 | HLIR, LLVM, WebAssembly, PGO, LTO, SIMD, cross-compilation, verified tail calls, escape analysis |
| Concurrency & proofs | v0.27 – v0.35 | Data-race-free concurrency, contracts, the proof engine, the testing ecosystem and fuzzing |
| Standard library | v0.53 – v0.71 | I/O, fs, net, HTTP/1.1 + HTTP/2, JSON streaming, regex, hashing, collections, sync, threads, time, archives, UUID/ULID |
| CLI track | v0.72 – v0.82 | Argument parsing, TUI, colour, progress, structured logging, config, shell completion, docs and man pages |
| Web track | v0.78 – v0.95 | Routers, HTTP server, WebSocket, cookies, sessions, CSRF, templates, SSE, GraphQL, OpenAPI, JS-FFI, SSR, wasm packaging |
| OS-dev foundation | v0.96 – v0.115 | Freestanding mode, `no_std` core, allocators, page tables, interrupt/MMIO/port syntax, boot protocols, bare-metal triples, DWARF 5 |
| Verification & supply chain | v0.116 – v0.131 | Invariant inference, refinement types, side-channel analysis, constant-time verification, SBOM, signed packages, transparency logs, capability tokens, audit-log signing |
| DX & governance | v0.132 – v0.166 | LSP/DAP/REPL/benchmarks, snapshot testing, compatibility replay, migration tooling, deprecation, semver enforcement, the four regression dashboards, independent audits, the API freeze, the pure-HLS bootstrap, the LTS policy |

---

## Versioning and support

- **Semantic Versioning** governs all tags; `hls-pkg` enforces it on
  dependencies (requirement dialect, publish immutability, verify
  drift).
- **LTS lines** are major.minor streams declared with
  `hls-lts init --tag vX.Y.0`; a line's branch takes backports only,
  cut patch releases with no gaps, and is audited by the day each
  commit landed. See [LTS.md](LTS.md).
- **Pre-1.0 releases are unsupported.** The alpha tags remain
  available for the compatibility suite's time-travel replays, but
  no promise attaches to them.

[Semantic Versioning]: https://semver.org/spec/v2.0.0.html
