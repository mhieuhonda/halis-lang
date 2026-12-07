# Halis language specification (HLS)

> **Tiếng Việt:** bản dịch tiếng Việt của tài liệu này nằm tại [`docs-vi/SPEC.md`](docs-vi/SPEC.md).

> **Halis** is a secure, native-first programming language designed
> around three principles: **safety by default, explicitness for
> auditability, performance via AOT compilation**. The compiler is
> self-hosted; the bootstrap proves its own fixed point on every
> build. This document is the reference for the language as released
> in **v1.0.0** — the frozen surface, the semantics, and every
> subsystem of the toolchain.

- Source files: `*.hls`
- Self-hosted compiler: `src/hlc.hls` (HLS → C → native; LLVM IR and HLIR emitters included)
- Bootstrap seed: `snapshot/hlc.c` — the compiler's own emission, committed in the tree and content-addressed by `snapshot/MANIFEST.json`
- Versioning: semantic; the language surface is frozen at v1.0 (see `tests/api_freeze.json` and `hls-freeze`)
- Releases: [RELEASES.md](RELEASES.md) · Support: [LTS.md](LTS.md)

---

## 1. Design philosophy

1. **Safety is the default, not an option.** Overflow-checked arithmetic,
   bounds-checked arrays, safe-halt on divide-by-zero. In v0.2 there is **no
   switch to disable checks** — the "fast unchecked mode" is only unlocked by
   formal proof (Stage 17).
2. **Explicitness for auditability.** Every variable must have a declared
   type. No implicit type inference, no implicit casts, no hidden globals, no
   hidden state. An auditor can read line by line and know exactly what
   happens.
3. **I/O is an effect, effects must be declared.** Reading a single line of a
   `fn` that lacks `uses IO` lets the compiler **guarantee** (via static
   analysis) that the function is pure — no disk writes, no screen output, no
   network or environment reads.
4. **No null.** No null references exist. Uninitialised data does not exist
   (no declaring a variable without assigning it).
5. **Performance via AOT.** HLS compiles to C and then to native machine code.
   No VM, no GC in the v0.2 core (memory model: see section 11).

---

## 2. Lexical rules

### 2.1. Source code
- Source files are UTF-8 byte strings. The v0.2 lexer works on **bytes**.
- Strings in HLS v0.2 are **byte strings**; full Unicode API lands in Stage 6.

### 2.2. Whitespace & newlines
- Space, tab, CR, LF are all whitespace. **Newlines are not grammatically
  significant.**
- Anti-ambiguity rule: a *new statement* cannot start with `(`, `[`, `.` or a
  unary operator. If those tokens appear in statement position, the parser
  treats them as a continuation of the previous expression. So statements like
  `(x);` `[1,2];` `-x;` are always syntax errors (they are meaningless).

### 2.3. Comments & attributes
- `#` to end of line. No block comments in v0.2.
- EXCEPTION (Stage 28+): `#[...]` is an outer attribute list, not a
  comment (see §27–§31). EXCEPTION (Stage 77): `#![...]` is a
  crate-level attribute (see §31). Only the exact `#`+`[` and
  `#`+`!`+`[` trigraphs open attributes — `#! note` is still a
  comment.

### 2.4. Identifiers
- `[A-Za-z_][A-Za-z0-9_]*`. Convention: functions/variables `snake_case`,
  structs `PascalCase`.
- Cannot clash with keywords. Keywords (20): `fn let mut return if else while
  for in break continue struct impl import uses true false enum match pure`.
  (`pure` was added in Stage 9-beta / v0.6.0-alpha.)

### 2.5. Reserved keywords (unused, error if encountered): `secure`, `trait`,
`tainted` (NOTE: `tainted` is not a keyword — it is a built-in generic type
name recognised by the parser, like `list` and `map`. You can still use
`tainted` as an identifier for variables/functions; only in type position
does it denote the taint wrapper.)

### 2.6. Numbers
- Integer: `[0-9][0-9_]*` (underscores for readability: `1_000_000`). Type
  `int` — two's complement, signed 64-bit. Range: −9,223,372,036,854,775,808 …
  9,223,372,036,854,775,807. The literal `-9223372036854775808` (INT64_MIN) is
  valid (the parser folds the minus sign); a positive literal exceeding
  INT64_MAX is a compile error.
- Float: `[0-9][0-9_]* . [0-9][0-9_]*` (digits required on both sides of the
  dot). Type `float` — IEEE 754 binary64. No scientific notation in v0.2.

### 2.7. Strings
- `"..."`, escapes: `\n` `\t` `\\` `\"`. Any other escape is a syntax error.
- Strings containing raw newlines are an error. The empty string `""` is
  valid.

### 2.8. Operators & symbols
```
->  ==  !=  <=  >=  <  >  =  +  -  *  /  %  !  &&  ||  ?  =>
(  )  {  }  [  ]  ,  :  . 
```
`=>` is the match-arm operator (see §5 grammar). Lone `&` and `|` are
lexical errors. No bitwise operators in v0.3 (each bitwise operator
will be added with its own checked semantics — later stage).
The `?` postfix operator is the error-propagation operator (section 12).

---

## 3. Types

| Type      | Meaning                                  | C representation (backend) |
|-----------|------------------------------------------|----------------------------|
| `int`     | signed 64-bit integer, **overflow-checked** | `int64_t`               |
| `float`   | 64-bit IEEE 754 float                    | `double`                   |
| `bool`    | `true` / `false`                         | `bool`                     |
| `str`     | byte string, explicit length            | `hl_str*`                  |
| `list[T]` | dynamic array of `T`                    | `hl_list*`                 |
| `map[str, T]` | hash map with `str` keys, `T` values | `hl_map*`               |
| `void`    | only used as a return type (empty)      | —                          |
| `Name`    | user-defined struct (reference semantics) | `Name*`                  |
| `Name`    | user-defined enum (sum type, reference semantics) | `Name*`       |
| `Name[T1, T2, ...]` | generic instantiation of a struct/enum | mangled name |

Rules:
- **No implicit casts.** `int → float` requires `x.to_float()`, the reverse
  `x.to_int()`.
- Structs have **reference semantics** (like a checked pointer); assigning a
  struct assigns the reference. Move semantics & ownership arrive in Stage 8.
- Enums have **reference semantics** too — variant values are heap-allocated
  tagged unions. (See section 11b for the memory model.)
- `map` in v0.3 only has `str` keys (general key support: later stage).
- `==`/`!=` comparison applies to: `int`, `float`, `bool`, `str`. `list`,
  `map`, structs, enums **cannot** be compared with `==` in v0.3.
- Ordering comparison `< <= > >=` applies to: `int`, `float` (numeric) and
  `str` (bytewise, like `memcmp`).
- Generic types are **monomorphised**: each instantiation produces its own
  C type/function (no boxing, no virtual dispatch — performance equal to
  hand-written code).

---

## 4. Program structure

A `.hls` file is a sequence of **top-level** declarations (any order, forward
references allowed):

```
program        := crate_attr* (structdef | enumdef | impl | fndef | import)*
crate_attr     := "#![" ("freestanding" | "no_std") "]"   # Stage 77/78, see §31–§32
structdef      := "struct" Ident typeparams? "{" field ("," field)* ","? "}"
field          := Ident ":" type ("=" expr)?          # default value is optional (Stage 7)
enumdef        := "enum" Ident typeparams? "{" variant ("," variant)* ","? "}"
variant        := Ident ("(" type ("," type)* ","? ")")?
typeparams     := "[" Ident ("," Ident)* "]"
impl           := "impl" Ident "{" fndef* "}"
fndef          := "fn" Ident typeparams? "(" params? ")" ("->" type)? ("pure" | "uses" efflist)? block
efflist        := effect ("," effect)*
effect         := "IO" | "Fs" | "Clock" | "Args" | "Exit"
params         := param ("," param)* ","?
param          := "mut"? Ident ":" type
type           := "int" | "float" | "bool" | "str" | "void"
                | "list" "[" type "]"
                | "map" "[" "str" "," type "]"
                | Ident typeargs?                      # struct/enum name, optionally generic
typeargs       := "[" type ("," type)* "]"
import         := "import" string-literal
block          := "{" stmt* "}"
```

- **The `main` function** is required: `fn main() -> int` or `fn main()`; it
  has no parameters. The return value is the process exit code; a void `main`
  returns 0.
- No globals, no global constants. Imports load other `.hls` files (Stage 6).
- Duplicate names (function–function, struct–struct, enum–enum, duplicate
  methods inside one `impl`) are errors. A struct and an enum cannot share a
  name.
- Structs must have at least 1 field. **Struct fields may have default
  values** (Stage 7): `struct Point { x: int, y: int = 0 }`. When a struct
  literal omits a field that has a default, the default is used. Fields with
  defaults must come **after** fields without defaults (so the syntactic
  order is still well-defined).
- **Enums (Stage 7)** declare a sum type. Each variant has 0 or more
  payload types. Example:
  ```
  enum Color { Red, Green, Blue }
  enum Shape {
      Circle(float),
      Rect(float, float),
      Point
  }
  enum Option[T] { Some(T), None }
  enum Result[T, E] { Ok(T), Err(E) }
  ```
- **Type parameters** (generics) appear in `[...]` right after the name. They
  are uppercase by convention but the language does not enforce this.
  Generic functions, structs and enums are monomorphised at the call site /
  use site — every distinct instantiation gets its own generated code.

### 4.1. Imports

```
import "path/to/file.hls"     # relative path
import "std.str"              # standard library module
import "core.option"          # freestanding-safe module (Stage 78)
```

- Imports are resolved relative to the importing file's directory, except for
  `std.*` modules (resolved to `<repo>/std/`) and `core.*` modules
  (resolved to `<repo>/core/`, Stage 78) which are resolved by the compiler.
- Each `.hls` file is compiled once per program; circular imports are an error.
- Imported top-level declarations (structs, functions, methods) become visible
  in the importing file. Duplicate names across files are an error.
- In `#![freestanding]` / `#![no_std]` crates (Stage 77/78, see
  §31–§32), `import "std.*"` is rejected — only `core.*` and relative
  imports are allowed.

---

## 5. Statements

```
stmt := let | assign | "if" ... | "while" ... | "for" ... | "return" ...
      | "break" | "continue" | "match" ... | callstmt

let     := "let" "mut"? Ident ":" type "=" expr
assign  := lvalue "=" expr
lvalue  := Ident (("." Ident) | ("[" expr "]"))*
if      := "if" expr block ("else" (if | block))?
while   := "while" expr block
for     := "for" Ident ":" type "in" expr block
return  := "return" expr?
match   := "match" expr "{" arm ("," arm)* ","? "}"     # Stage 7
arm     := pattern "=>" expr
pattern := (Ident ".")? Ident ("(" Ident ("," Ident)* ")")?  # constructor pattern
        | "_"                                            # wildcard
callstmt:= call-expression          # expression-statements must be function/method calls
```

Rules:
- `let` declares a binding. **`mut` governs REASSIGNMENT of the binding**:
  only `let mut x` (or a `mut x` parameter) may write `x = new_value`.
- Field assignment (`p.x = v`) and index assignment (`xs[i] = v`) mutate the
  **contents** of data through a reference — allowed on any binding
  (consistent with `xs.push(v)`).
- **No shadowing:** declaring a name already visible in an enclosing scope is
  an error. Sibling scopes (two different loops both naming `i`) are fine.
  **Pattern bindings in `match` arms** introduce a new scope: each arm's
  bindings shadow the outer scope for the duration of that arm only — this
  is the one and only shadowing exception, and it is safe because arms are
  mutually exclusive.
- `if`/`while`: the condition **must be `bool`** — no "truthiness". In
  condition position and the `for` iterable position (the position directly
  before a `{` block), struct literals must be wrapped in parentheses to
  disambiguate from the block.
- `for x: T in expr`: `expr` must be `list[T]`. The list length is
  **snapshotted once** on entry; elements appended during iteration are not
  visited. The loop variable `x` is immutable and only exists inside the loop
  body.
- `return` without a value is only for `void`-returning functions. For
  functions with a return type, **every path must return** (conservative
  flow analysis; `while` is not considered a return path). A `match` is
  considered a return path iff it is exhaustive and every arm returns.
- `break`/`continue` are only valid inside a loop body.
- An expression-statement must be a **call** (function or method). `x + 1;` is
  an "expression has no effect" error.
- `match` (Stage 7): the scrutinee expression must have an enum type. Arms
  are checked for **exhaustiveness** — either every variant is covered, or a
  wildcard `_ =>` arm is present. Every arm's expression must have the same
  type, which becomes the type of the `match` expression. A `match` is
  itself an expression and can appear wherever expressions can (with the
  usual caveat that in condition / iterable position, struct literals
  inside arms are unaffected because the `{` of the match is the
  delimiter).

---

## 6. Expressions & precedence

From lowest to highest:

| Precedence | Operator          | Notes |
|-----------|--------------------|---------|
| 1 (low)   | `\|\|`             | short-circuit |
| 2         | `&&`               | short-circuit |
| 3         | `==` `!=`          | type-dependent (section 3) |
| 4         | `<` `<=` `>` `>=`  | int/float/str |
| 5         | `+` `-`            | `+` on str is concatenation |
| 6         | `*` `/` `%`        | int: checked; float: IEEE |
| 7         | `!` `-` (unary)   | negation / checked unary minus |
| 8         | `?` (postfix)      | error-propagation (Stage 7, section 12) |
| 9 (high)  | `.` `[` `(`        | postfix: field, index, call |

Operands:
- Literals: `int`, `float`, `true`, `false`, `str`.
- `Ident` — variable/parameter (type from declaration).
- `(expr)` — grouping.
- `[e1, e2, ...]` — list literal. Element type inferred from context (declared
  type at `let`, parameter type, return type, element type of an enclosing
  literal). The empty literal `[]` requires a contextual type. All elements
  must have the exact same type.
- `Name { f1: e1, f2: e2, ... }` — struct literal: **all non-defaulted fields,
  in declared order** (field names written explicitly for auditability).
  Fields with default values may be omitted. Only allowed where context
  permits (not directly as an `if`/`while` condition).
- `Name.Variant` — enum variant with no payload. (Stage 7)
- `Name.Variant(a1, a2, ...)` — enum variant with payload(s). (Stage 7)
- `match scrutinee { arm, arm, ... }` — match expression (Stage 7, section 5).
- Function call `f(a, b)`, method call `x.m(a, b)`, field access `x.f`,
  index access `xs[i]` (only `list`; `i` must be `int`, runtime bounds check).
- `expr?` — error-propagation operator (Stage 7, section 12). The operand
  must have an enum type with an `Err` variant (one payload) or a `None`
  variant (no payload). The expression yields the unwrapped success value.
  On the error variant, the enclosing function immediately returns the
  error value (which must be assignable to the enclosing function's return
  type).
- Operands of `&&`/`||` must be `bool`.

---

## 7. Arithmetic semantics — "every operation is checked"

| Operation | Semantics |
|-----------|-----------|
| `a + b` (int) | 64-bit add; overflow → `panic "integer overflow"` |
| `a - b`, `a * b` (int) | same — overflow is a panic |
| `-a` (int) | `-INT64_MIN` is a panic |
| `a / b` (int) | `b == 0` → panic; `INT64_MIN / -1` → panic (overflow) |
| `a % b` (int) | remainder sign follows the **dividend** (like C); checked like division |
| `a / b` (float) | IEEE 754 (divide-by-0 → `inf`/`nan` — no panic) |
| `xs[i]` | `0 <= i < len` — out of range → `panic "array access out of bounds"` |
| `s.byte_at(i)` | bounds check as above |
| `s.slice(a, b)` | requires `0 <= a <= b <= len` — violation is a panic |

`float` arithmetic follows IEEE 754, no checks. Printing a float uses the
`%.6f` format.

---

## 8. Builtin functions (global)

| Function | Type | Effect | Notes |
|-----|------|----------|---------|
| `print(s: str)` | `void` | IO | print without newline |
| `println(s: str)` | `void` | IO | print with newline |
| `panic(msg: str)` | never returns | — | halt program, exit code 101 |
| `exit(code: int)` | never returns | Exit | exit with `code` |
| `str(x)` | `str` | — | `x ∈ {int, float, bool, str}` |
| `int(s: str)` | `int` | — | error if string is not a valid integer literal |
| `len(x)` | `int` | — | `str` (byte count), `list`, `map` |
| `range(a: int, b: int)` | `list[int]` | — | `[a, b)` — `a >= b` → empty |
| `map_new()` | `map[str, T]` | — | `T` taken from the surrounding context |
| `read_file(path: str)` | `str` | Fs | read entire file; I/O error → panic |
| `write_file(path: str, content: str)` | `void` | Fs | write entire file; error → panic |
| `args()` | `list[str]` | Args | command-line arguments; `args()[0]` is the program |
| `clock_ms()` | `int` | Clock | milliseconds (monotonic clock) |
| `chr(i: int)` | `str` | — | 1-byte string; `i` outside 0..255 → panic |
| `file_exists(path: str)` | `bool` | Fs | returns `true` if `path` is a regular file |
| `drop(x: T)` | `void` | — | (Stage 8-alpha) release ownership of `x`; `x` becomes moved |
| `clone(x: T)` | `T` | — | (Stage 8-alpha) return an independent deep copy of `x` |
| `take(x: T)` | `T` | — | (Stage 8-alpha) move `x`'s value out; `x` becomes moved |
| `tainted_args()` | `list[tainted[str]]` | Args | (Stage 10-alpha) argv, wrapped as tainted |
| `taint_mark(x: T)` | `tainted[T]` | — | (Stage 10-alpha) wrap any value as tainted |
| `taint_unwrap(x: tainted[T])` | `T` | — | (Stage 10-alpha) explicit untaint (escape hatch) |
| `read_file_tainted(path: str)` | `tainted[str]` | Fs | (Stage 10-beta) read file; result is tainted |
| `net_lookup(host: str)` | `str` | Net | (Stage 9 release) DNS lookup; returns first IPv4 as string; tainted host → error |
| `rand_int(max: int)` | `int` | Rand | (Stage 9 release) uniform random int in `[0, max)`; `max <= 0` → panic |
| `rand_float()` | `float` | Rand | (Stage 9 release) uniform random float in `[0.0, 1.0)` |
| `rand_seed(s: int)` | `void` | Rand | (Stage 9 release) seed the PRNG; same seed → same sequence (deterministic, shared with native) |
| `proc_exec(cmd: str)` | `int` | Proc | (Stage 9 release) run shell command via `system()`; returns exit code (0 on success, 1..255 on failure, 128+signum on signal); tainted cmd → error |
| `join(parts: list[str], sep: str)` | `str` | — | (Stage 19, v0.35.0-alpha) O(n) whole-list join: total length computed once, one allocation, one copy per element |
| `has_feature(name: str)` | `bool` | — | (Stage 21, v0.37.0-alpha) compile-time constant folded from `--target-feature` (exact match; requires a string literal) — the `cfg(feature)` dispatch |
| `simd_cpu_supports(name: str)` | `bool` | — | (Stage 21) runtime CPU probe (CPUID on x86; NEON baseline on aarch64) |

`int(s)`: allows a leading minus sign, only accepts digits 0–9, value must
fit in int64 range, otherwise panics with "cannot convert string to int".

## 8b. Builtin methods

**str:** `len() -> int`, `byte_at(i: int) -> int`, `slice(a: int, b: int) -> str`,
`find(sub: str) -> int` (−1 if not found), `contains(sub: str) -> bool`,
`starts_with(p: str) -> bool`, `ends_with(p: str) -> bool`,
`split(sep: str) -> list[str]` (empty sep → panic), `trim() -> str` (strip
bytes ≤ 0x20 from both ends), `to_int() -> int`, `to_float() -> float`
(invalid string → panic), `to_str() -> str`.

**int:** `to_str() -> str`, `to_float() -> float`, `abs() -> int`
(`abs(INT64_MIN)` → panic).

**float:** `to_str() -> str` (`%.6f`), `to_int() -> int` (truncate towards 0),
`abs() -> float`.

**bool:** `to_str() -> str`.

**list[T]:** `len() -> int`, `push(v: T)`, `get(i: int) -> T` (bounds check),
`set(i: int, v: T)`, `pop() -> T` (empty → panic).

**map[str, T]:** `len() -> int`, `set(k: str, v: T)`, `get_or(k: str, dflt: T) -> T`,
`has(k: str) -> bool`, `keys() -> list[str]` (**insertion order**).

**struct:** user-defined methods via `impl`. Methods must have a first
parameter named `self` of that struct type: `fn get_x(self: Point) -> int { ... }`.
To mutate fields: declare `mut self: Point`.

---

## 9. The effects system

- **Five fine-grained effects** (Stage 9-alpha): `IO` (console print),
  `Fs` (filesystem), `Clock` (monotonic clock), `Args` (command-line args),
  `Exit` (process exit). Each builtin maps to exactly one effect (see §8).
- **Reserved effect names** (recognized but no builtins yet, error if used):
  `Net`, `Rand`, `Proc`. These will be enabled in a later stage.
- **`uses IO` is a blanket alias** — backwards compatible with all v0.3/v0.4
  code. At parse time, `uses IO` expands to the entire IO family
  `{IO, Fs, Clock, Args, Exit}`, granting every currently-defined effect.
- **Fine-grained declaration** (NEW in v0.5.0-alpha): a function can declare
  only the specific effects it needs — `uses Fs`, `uses Clock`, or
  combinations like `uses Fs, Clock`. The declared set is a **capability**:
  the function may call only builtins/callees whose computed effect set is a
  subset of the declared set.
- The analysis is a **monotone fixpoint on the static call graph**: each
  function's computed effect set is the union of its builtins' effects and
  the computed sets of all its callees. The fixpoint converges because the
  effect universe is finite (5 elements).
- **Method calls are call-graph edges** (v0.16.0-alpha): `x.method()` counts
  exactly like a plain call for effect propagation — the method's computed
  effects flow into the caller's set. Struct field DEFAULT expressions are
  evaluated at each construction (in the calling context), so they form a
  synthetic `@default.<Struct>` node: every function that constructs the
  struct inherits the defaults' effects.
- **Default-deny**: a function with no `uses` clause has an empty declared
  set. Any builtin call (or call to a callee with a non-empty computed set)
  is a compile error.
- Violations → compile error, naming the function, the missing effect, and
  the violating callee.
- Consequence: every function without a `uses` clause is **guaranteed pure**
  (no possible I/O, filesystem, clock, args, or exit side effect). This is
  the foundation for later optimisations and verification.

Example:

```hls
fn double(x: int) -> int {          # PURE — guaranteed by the compiler
    return x * 2                    # no `uses` clause => no capabilities
}

fn greet(name: str) -> int uses IO {
    println("Hello " + name)        # IO must be declared
    return 0
}

# Fine-grained: only filesystem capability, nothing else.
fn read_config(path: str) -> str uses Fs {
    return read_file(path)
}

# Combination: only filesystem and clock.
fn save_with_timestamp(path: str) -> int uses Fs, Clock {
    let t: int = clock_ms()
    write_file(path, "ts=" + t.to_str())
    return t
}
```

The fixpoint analysis works through the entire call graph:

```hls
fn log_to_file(path: str, msg: str) -> void uses Fs {
    write_file(path, msg)             # Fs effect (direct)
}

fn log_warning(path: str, msg: str) -> void uses Fs {
    log_to_file(path, "[WARN] " + msg)  # Fs effect (transitive)
}

fn main() -> int uses IO {
    # IO blanket grants Fs too, so the call to log_warning is satisfied.
    log_warning("/tmp/app.log", "started")
    return 0
}
```

If `log_warning` had no `uses` clause, the compiler would report:
```
function 'log_warning' calls 'log_to_file' which requires effect 'Fs'
not declared (declared: (none - pure); missing: Fs)
```

---

## 10. The arena memory model (the pre-ownership design, kept for the record)

- v0.3 uses **arena allocation**: every string/list/map/struct/enum/variant
  is allocated and **never freed** during the process lifetime. Short
  programs (CLIs, the compiler itself) never have a problem.
- This is a deliberate decision to keep the v0.3 core small, verifiable, with
  no use-after-free, no double-free **structurally** (there is no `free`!).
- Ownership / borrow checker and exact memory reclamation: **Stage 8** of the
  roadmap.
- Deep recursion: see §11 — a native stack overflow is a `panic: stack
  overflow` (exit 101) on hosted x86-64 Linux.

## 11. Errors & panics

- Compile errors (type, effect, syntax): halt at compile time, with line
  numbers.
- `panic(msg)`: prints `panic: <msg>` (with location when running on Stage-0)
  to stderr, exits with code **101**.
- **Stack overflow** (hosted builds on x86-64 Linux): unbounded
  recursion that runs off the end of a stack prints `panic: stack
  overflow` to stderr and exits with code **101** — on the main thread
  and in spawned tasks, whatever `ulimit -s` is (including
  `unlimited`), under `hls-sandbox` too. The report comes from a signal
  handler on a per-thread alternate stack, so stdout is not flushed and
  a `#[panic_handler]` is not called for this panic. Faults that are
  not a stack overflow, and SIGSEGV/SIGBUS sent with `kill`/`raise`,
  keep their previous disposition. Freestanding, `--no-libc`, other
  architectures and other operating systems keep the platform's
  default fault behaviour.
- v0.3 introduces **controlled error handling** via `Result[T, E]` and the
  `?` operator (section 12). `panic` is now **reserved for programming bugs**
  — invariant violations, impossible states. Expected failures (file not
  found, parse error, invalid input) must be reported via `Result`, not
  `panic`.

## 11b. Enum values & memory layout

- An enum value is a heap-allocated tagged union: a tag identifying the
  variant, plus (optional) a payload slot.
- Variants with no payload (`None`, `Red`, `Point`) carry no payload —
  the value is still heap-allocated for uniform reference semantics.
- Variants with one or more payloads carry the payload values inline in the
  union. Payloads use the same C representation as ordinary values (so a
  `str` payload is a `hl_str*`, a `list[T]` payload is a `hl_list*`, an `int`
  payload is an `int64_t`, a nested enum/struct payload is a pointer).
- The C backend generates a `typedef struct { int tag; union { ... } data; } Name;`
  per enum, and a `Name*` constructor per variant. Constructors of
  zero-payload variants return the same shared singleton (or a fresh
  allocation — the choice is invisible to the program because enums are
  compared by tag, not by pointer equality).
- The interpreter represents an enum value as a Python dict
  `{"enum": "Color", "var": "Red", "data": [...]}`.

## 12. The `?` error-propagation operator

`expr?` is a postfix operator that **propagates errors**.

- The operand `expr` must have an enum type. The enum must have either:
  - an `Err` variant with exactly one payload (the error type), or
  - a `None` variant with no payload (treating absence as the "error").
- For `Result[T, E]`: `expr?` checks the tag. If `Ok(v)`, the expression
  yields `v` (type `T`). If `Err(e)`, the enclosing function **immediately
  returns `Result.Err(e)`** — the enclosing function's return type must be
  assignable from `Result.Err(e)` (usually it must return `Result[_, E]`).
- For `Option[T]`: `expr?` checks the tag. If `Some(v)`, yields `v`. If
  `None`, the enclosing function immediately returns `Option.None` (the
  enclosing function must return some `Option[_]`).
- The `?` operator cannot be used in `main` (main has no return type to
  propagate into — use `match` or `panic` in main).
- Inside an arm of a `match`, `?` propagates out of the enclosing function,
  not out of the `match` (this matches Rust's semantics).

Example:

```hls
import "std.result"
import "std.option"

fn parse_pos(s: str) -> Result[int, str] {
    # int_parse returns Result[int, str]; ? propagates Err early.
    let n: int = int_parse(s)?
    if n < 0 {
        return Result.Err("negative")
    }
    return Result.Ok(n)
}

fn first(xs: list[int]) -> Option[int] {
    if xs.len() == 0 {
        return Option.None
    }
    return Option.Some(xs.get(0))
}

fn use_first(xs: list[int]) -> Option[int] {
    let v: int = first(xs)?       # returns Option.None if first() returned None
    return Option.Some(v + 1)
}
```

## 13. What Halis deliberately does NOT have

| Feature | Stage |
|---------|-------|
| Bitwise operators (`&` `\|` `^` `<<` `>>`) with checked semantics | later |
| Full borrow checking (one mut borrow OR many shared) | 8-beta |
| Capability tokens for `Net`/`Rand`/`Proc` effects (reserved names, no builtins yet) | 9-beta |
| Taint tracking (`tainted[T]`), sandboxed compile mode | 10 |
| SSA IR + optimisation | 11 |
| Direct LLVM backend | 12 |
| Closures, function pointers, async | 16 |
| Catching panics | not planned (panic = bug, by design) |

---

## 14. Complete example program

```hls
# primes.hls — Sieve of Eratosthenes, demonstrating types, loops, lists
fn sieve(n: int) -> list[int] {
    let flags: list[bool] = []
    let i: int = 0
    while i < n {
        flags.push(i >= 2)
        i = i + 1
    }
    let result: list[int] = []
    let p: int = 2
    while p < n {
        if flags.get(p) {
            result.push(p)
            let multiple: int = p * p
            while multiple < n {
                flags.set(multiple, false)
                multiple = multiple + p
            }
        }
        p = p + 1
    }
    return result
}

fn main() -> int uses IO {
    let primes: list[int] = sieve(100)
    let i: int = 0
    while i < primes.len() {
        print(primes.get(i).to_str() + " ")
        i = i + 1
    }
    println("")
    return 0
}
```

## 14b. Example — enum + match + `?`

```hls
import "std.result"
import "std.option"

enum Tree {
    Leaf,
    Node(int, Tree, Tree)
}

fn sum(t: Tree) -> int {
    return match t {
        Tree.Leaf => 0,
        Tree.Node(v, l, r) => v + sum(l) + sum(r)
    }
}

fn parse_pair(s: str) -> Result[int, str] {
    let parts: list[str] = s.split(",")
    if parts.len() != 2 {
        return Result.Err("expected two parts")
    }
    let a: int = int_parse(parts.get(0))?
    let b: int = int_parse(parts.get(1))?
    return Result.Ok(a + b)
}

fn main() -> int uses IO {
    let t: Tree = Tree.Node(1, Tree.Node(2, Tree.Leaf, Tree.Leaf), Tree.Leaf)
    println("sum = " + sum(t).to_str())        # sum = 3
    let r: Result[int, str] = parse_pair("3,4")
    return match r {
        Result.Ok(v) => v,
        Result.Err(_) => 1
    }
}
```

## 15. Interpreter vs native semantic compatibility

The two implementations (the reference interpreter `boot/` and the
self-hosted compiler `src/hlc.hls`) must produce **identical output** on the
same program (differential testing — see the suite gates under
`tests/acc/`, driven by `tests/run_tests.sh`). The only
allowed difference: panic messages on Stage-0 include the line location, the
native version does not (debug info: Stage 11).

---

## 16. Ownership & memory model

Stage 8 of the roadmap calls for memory safety without GC, **ending the
arena model**. It shipped in two steps:

- **Stage 8-alpha (v0.4.0-alpha):** the three ownership primitives
  (`drop` / `clone` / `take`) with a static "moved" tracking pass.
- **Stage 8-beta (v0.19.0-alpha):** the **end of the arena** — the
  generated C runtime is now reference-counted, and the codegen performs
  a static **ownership analysis pass** that inserts exact
  retain/release/free at compile time. A memory-stress program now runs
  with a completely flat RSS (verified by the boot suite gate's
  memory-stress section under a 256 MB address-space limit) and `clone()` supports every
  owned type.

This follows the ROADMAP's explicitly sanctioned downgrade path
("ref-counting + ownership analysis pass"): full borrow-checking syntax
(`&mut`/lifetime annotations) is NOT part of the language; instead the
compiler proves the retention balance statically and the runtime
enforces it with non-atomic reference counts. Observable program
behaviour is unchanged — the aliasing semantics of v0.1–v0.18 are
preserved exactly (assignment still creates a reference, mutation is
visible through all references); what changed is that memory is now
reclaimed deterministically at scope exit.

### 16.1. The three primitives

| Primitive | Type | Behaviour |
|-----------|------|----------|
| `drop(x: T) -> void` | builtin | Marks binding `x` as **moved**. Subsequent use of `x` is a compile error. Runtime: releases `x`'s retain immediately and nulls the binding (the scope-exit cleanup becomes a no-op). |
| `clone(x: T) -> T` | builtin | Returns an **independent deep copy** of `x` (works for **every** owned type: `str`, `list`, `map`, `struct`, `enum`, `tainted[...]`). `x` is NOT moved. |
| `take(x: T) -> T` | builtin | Returns `x`'s value and marks binding `x` as **moved** — the binding's retain transfers to the consumer. |

**Stage 8-beta restriction:** `take()`/`drop()` are rejected inside a
`while` condition or a `for` iterable — the header re-evaluates on every
iteration, so a move would hand NULL to the callee from the second
iteration on. Both compilers enforce this with the error
`take() cannot be used inside a loop condition or iterable (the binding
would be moved on every iteration)`.

### 16.2. Use-after-move is a compile error

Once a binding is moved (via `drop(x)` or `take(x)`), any subsequent
reference to `x` produces a compile-time error:

```hls
fn main() -> int uses IO {
    let s: str = "hello"
    drop(s)
    println(s)            # compile error: use of moved value: s
    return 0
}
```

The error is raised at the use site, with the offending variable name. The
underlying value is still in memory (the runtime is arena-based), but the
compiler refuses to let you reference it.

### 16.3. Revival via reassignment

A moved `let mut` binding can be **revived** by reassignment:

```hls
fn main() -> int uses IO {
    let mut s: str = "first"
    drop(s)               # s is now moved
    s = "second"          # s is revived — fresh ownership
    println(s)            # OK: prints "second"
    return 0
}
```

Field/index assignment on a moved binding is **not** revived — only whole-
binding assignment (`x = ...`) revives.

### 16.4. `clone()` — independent deep copy

`clone(x)` returns an independent copy: mutating the clone does not affect
the original. This is the primary tool for code that needs to share data
without giving up ownership.

```hls
fn main() -> int uses IO {
    let xs: list[int] = [1, 2, 3]
    let ys: list[int] = clone(xs)
    ys.push(4)                      # only ys changes
    println(xs.len().to_str())      # 3
    println(ys.len().to_str())      # 4
    return 0
}
```

### 16.5. `take()` — explicit ownership transfer

`take(x)` is for transferring ownership out of a binding when you no longer
need it locally. Common use: passing a value to a consuming function without
paying for a `clone`.

```hls
fn consume(s: str) -> int {
    return s.len()
}

fn main() -> int uses IO {
    let s1: str = "hello hieu"
    let n: int = consume(take(s1))   # s1 is now moved
    println("consumed=" + n.to_str())
    # println(s1)                    # would be a compile error: use of moved value
    return 0
}
```

### 16.6. Moves across branches and loops

The moved-state is tracked per control-flow path and joined
conservatively: after a construct, a binding counts as moved if it was
moved before the construct, or if ANY path that reaches the join point
moved it. A revive (`s = ...`) inside a branch therefore clears a move
made inside that same branch, but not one made before the `if` — the
join keeps the state from before the construct. Reassign after the
construct instead.

```hls
fn main() -> int uses IO {
    let s: str = "hello"
    if true {
        drop(s)              # s is moved inside this arm
    }
    println(s)               # compile error: use of moved value: s
    return 0
}
```

- **`if` / `match`**: an arm that always leaves (`return`, `break`,
  `continue`, a `never` expression) contributes nothing to the state
  after the construct; every other arm's moves are unioned in.
- **Loops** (`while`, `for`): the body may run zero, one or many
  times. The state at the loop top joins the state on entry with every
  **back edge** — each `continue`, and the body's own fall-through end
  (a path that leaves through `return`, `break` or a `never` call does
  not reach the loop top). The body is re-checked against that merged
  state until nothing new is moved; the code after the loop sees the
  loop-top state joined with every `break`. So a value moved in one
  iteration and read in the next is rejected with
  `use of moved value: s (moved in a previous iteration of the loop)`:

  ```hls
  fn consume(s: str) -> int {
      return s.len()
  }

  fn main() -> int uses IO {
      let s: str = "hello"
      let mut i: int = 0
      while i < 3 {
          println(consume(take(s)).to_str())   # compile error: moved in a
          i = i + 1                            # previous iteration
      }
      return 0
  }
  ```

  A loop that moves an outer binding is sound when every back edge
  revives it (`drop(s)` then `s = "..."`), or when the move is
  followed by `break` / `return` on that path. Because the entry state
  stays in the join, a binding moved before the loop is still moved
  after it even if the body revives it — the body may run zero times.
- The loop condition re-runs on every iteration, so it is checked
  against the merged loop-top state as well; `take()` / `drop()` in a
  condition or iterable is rejected outright (§16.1).

### 16.7. The memory model

Every heap value (string, list, map, struct, enum instance) begins with an
`int64_t refcnt` field. The codegen's ownership analysis pass classifies
every expression as **fresh** (carries one unowned retain — literals,
concatenations, `clone`, call results, `pop`, `keys`, list/struct/enum
literals) or **borrowed** (points at a retain owned elsewhere — idents,
field/index access). The discipline:

- **Bindings own one retain**, released by a C cleanup attribute at
  block exit — this covers `break`/`continue`/`return` automatically
  because the C compiler itself runs the cleanups on every control-flow
  path.
- **Function parameters own one retain of each argument** — call sites
  pass fresh values raw and wrap borrowed values in `hl_retain(...)`.
- **Containers own their elements**: `push`/`set`/`map.set` and struct
  constructors store own-wrapped values; element destructors are
  function pointers (`free` for primitive boxes, typed releases for
  pointers) supplied at container creation.
- **`return` of a borrowed value** adds one retain for the caller;
  returning a fresh value transfers it. `return take(x)` nulls the
  binding before the jump so the transfer is exact.
- **Fresh values consumed in borrowed positions** (e.g. the left operand
  of a `+` concat) are hoisted into temporaries with cleanups, so
  nothing leaks even in expression trees.
- `print`/`println`/`panic`/`read_file`/`write_file`/`file_exists`
  **consume** their argument (release after use).

Primitive values (int/float/bool) are never boxed outside containers and
carry no refcount; container boxes are single-owner allocations freed by
the container. The `?` operator retains the payload on success and
retains the error value on the early-return path, so `Result` chains are
leak-free. `match` arm bodies are own-wrapped so the match always yields
an owned value regardless of which arm fired.

Known (documented) limitations of the refcount model:

| Limitation | Explanation |
|------------|-------------|
| Cycles leak | A struct whose field references (a copy of) itself keeps the last retain alive — same trade-off as Swift's non-ARC-optional mode. Cycles are rare because HLS has no references, only values. |
| Deep struct chains recurse on release | Releasing a 1M-node linked struct recurses (stack depth = chain length). Lists/maps/strings release iteratively; the compiler itself (the largest HLS program) uses index pools, not pointer chains. |
| Non-atomic refcounts | Single-threaded by design; Stage 16 (concurrency) will revisit. |
| `exit()`/`panic()` skip cleanups | The process is terminating; reachable-at-exit blocks are bounded by live bindings. |

### 16.8. `clone()` on every owned type

`clone()` is now supported for `str`, `list[...]`, `map[str, ...]`,
`struct`, `enum`, and `tainted[...]` (which clones as its inner type —
taint is a compile-time property). The native compiler generates one
`hl_clone_<mangled-type>` helper per instantiation, recursively cloning
pointer children; the interpreter uses `deep_clone`. Mutating a clone
never affects the original:

```hls
let a: Outer = Outer { name: "original", inner: Inner { label: "in", nums: [1, 2, 3] } }
let b: Outer = clone(a)
b.inner.nums.push(99)              # only b changes
```

The v0.4.0-alpha limitation table is now resolved in full: clone covers
all owned types, `drop` reclaims at runtime, and the exact-free
requirement is enforced by the boot suite gate's memory-stress
section (the `suite_01_boot` acceptance gate).

---

## 17. Fine-grained effects & capabilities

Stage 9 of the roadmap called for splitting the single `IO` effect into
fine-grained, individually-declared capabilities, plus capability tokens
that flow from `main` down through the call graph. The Stage 9 release
(v0.20.0-alpha) **completes the effect taxonomy**: the original five IO
family effects plus three new independent effects (`Net`, `Rand`, `Proc`)
are all active with builtins. The fixpoint analysis tracks effect SETS,
and a function's declared effects are its static capabilities.

### 17.1. The eight active effects

| Effect | Builtins it gates | Capability scope |
|--------|-------------------|------------------|
| `IO` | `print`, `println` | console output |
| `Fs` | `read_file`, `write_file`, `file_exists`, `read_file_tainted` | filesystem access |
| `Clock` | `clock_ms` | monotonic clock read |
| `Args` | `args`, `tainted_args` | command-line arguments |
| `Exit` | `exit` | process termination |
| `Net` | `net_lookup` | DNS resolution (network access) |
| `Rand` | `rand_int`, `rand_float`, `rand_seed` | random number generation |
| `Proc` | `proc_exec` | subprocess control via system() |

`Net`, `Rand`, `Proc` are **independent** effects — they are NOT part
of the IO family. A function must declare them explicitly to use the
corresponding builtins; the blanket `uses IO` does NOT cover them. No
reserved effects remain (the reserved set is empty as of v0.20.0-alpha).

**Shared PRNG:** the `Rand` builtins use a 64-bit LCG with the same
Knuth-MMIX constants in both the Stage-0 interpreter and the native C
runtime. This makes the sequence **deterministic across implementations**
— the same seed produces the same sequence of ints and floats in both
backends. Critical for differential testing: tests using `rand_seed` +
`rand_int` / `rand_float` produce identical output in both backends.

### 17.2. The `uses` clause — declared capabilities

Grammar (Stage 9 release):
```
fndef := "fn" ... ("uses" effect ("," effect)*)? block
effect := "IO" | "Fs" | "Clock" | "Args" | "Exit"
        | "Net" | "Rand" | "Proc"
```

- `uses IO` — **blanket alias**: at parse time, expands to the entire IO
  family `{IO, Fs, Clock, Args, Exit}`. Backwards compatible with all
  v0.3/v0.4 code. **Does NOT include Net, Rand, or Proc** — declare
  those explicitly if your function uses net/rng/subprocess builtins.
- `uses Fs` — only filesystem capability.
- `uses Fs, Clock` — filesystem and clock.
- `uses Net` — network capability (net_lookup).
- `uses Rand` — random-number capability (rand_int, rand_float, rand_seed).
- `uses Proc` — subprocess capability (proc_exec).
- `uses IO, Net` — blanket IO family + network.
- `uses Bogus` — parse error: "unknown effect 'Bogus'; known effects:
  IO, Fs, Clock, Args, Exit, Net, Rand, Proc".
- No `uses` clause — empty declared set (default-deny: pure function).

**Taint sinks among the new builtins:** `net_lookup` and `proc_exec` are
taint sinks (passing a tainted host enables DNS rebinding; passing a
tainted command enables shell injection). The checker rejects tainted
values at those argument positions just like it does for `print`,
`write_file`, etc.

### 17.3. Capability semantics — declared ⊇ computed

A function's declared effects ARE its capabilities. The compiler computes,
for each function, the SET of effects its body transitively requires (the
union of its builtins' effects and its callees' computed effect sets,
iterated to a fixpoint). The capability check is a subset test:

```
declared_effects(function) ⊇ computed_effects(function)
```

If `computed - declared` is non-empty, the compiler reports the missing
effect, the violating callee/builtin, and the function name.

### 17.4. Default-deny — `main` is the root capability holder

A function with no `uses` clause has an empty declared set. It cannot call
any builtin with an effect, and cannot transitively call any function
whose computed effect set is non-empty. This is **default-deny**: purity
is the default, capabilities must be explicitly requested.

`main` is the root capability holder — it can declare any effect. Library
functions can be more restrictive: a library that only needs to read files
can declare `uses Fs` and be statically guaranteed to never touch the
clock, never read command-line args, never print to the console.

### 17.5. Example — transitive capability propagation

```hls
# Library function: filesystem capability only.
fn load_config(path: str) -> str uses Fs {
    return read_file(path)
}

# Library function: filesystem + clock capabilities.
fn save_with_ts(path: str, content: str) -> void uses Fs, Clock {
    let t: int = clock_ms()
    write_file(path, content + " @ " + t.to_str())
}

# Application code: IO blanket grants all five effects.
fn main() -> int uses IO {
    let cfg: str = load_config("/etc/app.conf")
    save_with_ts("/var/log/app.log", "started")
    println("loaded " + cfg.len().to_str() + " bytes")
    return 0
}
```

If `load_config` accidentally called `println`, the compiler would report:

```
function 'load_config' calls 'println' which requires effect 'IO'
not declared (declared: Fs; missing: IO)
```

### 17.6. Implementation notes

- The fixpoint is monotone and bounded (5-element effect universe). The
  iteration order is deterministic in both Stage-0 (Python `dict` order)
  and the self-hosted compiler (`ctx.fn_order` list), so the bootstrap
  fixed-point test (Stage 5) is preserved.
- The C codegen is unaffected — `uses` clauses are pure compile-time
  annotations; no runtime effect tracking is emitted.
- Existing v0.3/v0.4 code with `uses IO` continues to compile unchanged
  (the parse-time expansion to the IO family is transparent).

### 17.7. Status of Stage 9 release

The Stage 9 release lifts the two remaining limitations of Stage 9-beta:

| Original limitation | Status in v0.20.0-alpha |
|---------------------|--------------------------|
| `Net`, `Rand`, `Proc` reserved but no builtins | **DONE** — five new builtins (net_lookup, rand_int, rand_float, rand_seed, proc_exec) activate all three effects |
| Capability tokens are not first-class values (can't be passed as args, stored in structs) | DEFERRED — the capability system continues to use implicit declared effects. First-class capability tokens are deferred to a future stage. |
| Per-builtin effect taxonomy is fixed (no user-defined effects) | DEFERRED — user-defined effects are deferred to a future stage. |

**Acceptance criterion (Stage 9):** A program that doesn't declare `uses
Net` CANNOT call `net_lookup` even through 5 function layers — the
compile error points to the exact call chain. Same for `uses Rand` /
`rand_int` and `uses Proc` / `proc_exec`. This is enforced by the same
fixpoint + subset-test mechanism that backs all five IO-family effects.

The two original Stage 9-beta targets — `hlc --audit` flag and the
explicit `pure` keyword — **shipped in v0.6.0-alpha**. See §18 below.

---

## 18. Explicit purity (`pure` keyword) & audit mode

Stage 9-beta shipped two features on top of the Stage 9-alpha effects
system:

### 18.1. The `pure` keyword

A function declared `fn f(...) pure` is **explicitly pure**:
- It MUST have no `uses` clause. `pure` and `uses` are mutually
  exclusive at parse time (the parser rejects `fn f(...) pure uses IO`
  with a clear error).
- The checker verifies that its computed effect set is empty. If any
  transitive callee is effectful, the checker reports the violating
  edge with a witness, e.g.:
  ```
  function 'helper' is declared 'pure' but transitively uses effects
  IO (declared pure but callee chain is not pure)
  ```

Purity was previously implicit (a function with no `uses` is pure);
`pure` makes it explicit and self-documenting. The `is_pure` field is
stored on `FnInfo` in `hlc.hls` (renamed from `pure` because `pure` is
now a keyword and cannot be a struct literal field name).

### 18.2. The `--audit` flag

`hlc --audit <file.hls>` and `bin/hlboot --audit <file.hls>` print the
full capability / effect tree of every function in the program:

- Declared effects (or `pure`) per function.
- Computed effects (the fixpoint result) per function.
- An OK/VIOLATION status per function.
- A summary count (how many functions declared pure / with effects).
- The active vs reserved effects table.
- The `uses IO` blanket-alias expansion reminder.

Useful for security review and supply-chain audits.

### 18.3. Reserved-effect reporting

`--audit` also surfaces the reserved-effect table (`Net`, `Rand`,
`Proc`): they are recognized by the parser but error if used in a
`uses` clause. They will be enabled in a later stage, but until then
the compiler rejects any program that tries to use them.

---

## 19. Taint tracking

Stage 10 ships a **static taint tracking** system that prevents
input-driven vulnerabilities (injection, XSS, path traversal) at the
type level. Stage 10-alpha (v0.7.0-alpha) introduced the `tainted[T]`
type and three taint builtins. Stage 10-beta (v0.8.0-alpha) extends the
model with a second taint source (`read_file_tainted`), extended
`--audit` taint-flow reporting, and new pure-query helpers in
`std.taint` (`taint_check_byte_at`, `taint_concat`, `taint_concat_clean`).

### 19.1. The `tainted[T]` type

`tainted[T]` is a built-in generic type (alongside `list[T]`,
`map[str, T]`). At the C-runtime level, `tainted[T]` is represented the
same as `T` — the taint is a **compile-time property only** in the
native backend. The Stage-0 interpreter uses a runtime wrapper dict
`{"tainted": True, "value": <T>}` to provide defence-in-depth (so a
checker bug doesn't silently let tainted data reach a sink in
interpreted mode). Runtime taint enforcement in the native backend
(defence-in-depth) is deferred to a later Stage 10 sub-release.

The checker rejects passing a `tainted[T]` value to any of these sinks:
`print`, `println`, `read_file`, `read_file_tainted`, `write_file` (both
the path argument and the content argument), `file_exists`, `exit`.

### 19.2. Taint builtins

Four taint builtins (all pure except `tainted_args` and `read_file_tainted`):

| Builtin | Effect | Type | Stage |
|---------|--------|------|-------|
| `tainted_args()` | `Args` | `list[tainted[str]]` | 10-alpha |
| `read_file_tainted(path)` | `Fs` | `str -> tainted[str]` | 10-beta |
| `taint_mark(x)` | (none) | `T -> tainted[T]` | 10-alpha |
| `taint_unwrap(x)` | (none) | `tainted[T] -> T` | 10-alpha |

`tainted_args()` is the **taint source** for command-line inputs —
every program's argv is tainted by default. `read_file_tainted(path)`
is the **second taint source** for file contents — useful when the
file is untrusted (e.g. user uploads, downloaded config). `taint_unwrap`
is the explicit "I accept the risk" escape hatch; the user should
normally use a sanitizer instead.

### 19.3. Sanitisers (`std.sanitize`)

The standard library provides six sanitizers in `std/sanitize.hls`.
Each takes a `tainted[str]` and returns a clean `str`:

| Sanitizer | Behaviour |
|-----------|-----------|
| `sanitize_html(t)` | escapes `< > & " ' /` for safe HTML body rendering |
| `sanitize_html_attr(t)` | escapes for an HTML attribute value |
| `sanitize_path(t)` | rejects empty / NUL / absolute / `..` segments |
| `sanitize_sql_identifier(t)` | only `[A-Za-z_][A-Za-z0-9_]*`; panic otherwise |
| `sanitize_sql_string(t)` | doubles `'` and `\` for SQL string literals |
| `sanitize_command(t)` | rejects 23 shell metacharacters (whitespace, `; | & \` $ ( ) < > ! \ " ' * ? [ ] { }`) |
| `sanitize_filename(t)` | only `[A-Za-z0-9._-]+`, no leading dot |

### 19.4. Pure queries on tainted values (`std.taint`)

`std/taint.hls` provides pure-query helpers on `tainted[str]` that DO NOT
expose the inner string to the caller — useful for routing on argv
without exposing the inner string to a sink:

- `taint_check_len(t) -> int` (Stage 10-alpha)
- `taint_check_is_empty(t) -> bool` (Stage 10-alpha)
- `taint_check_starts_with(t, prefix) -> bool` (Stage 10-alpha)
- `taint_check_ends_with(t, suffix) -> bool` (Stage 10-alpha)
- `taint_check_equals(t, literal) -> bool` (Stage 10-alpha)
- `taint_check_contains(t, sub) -> bool` (Stage 10-alpha)
- `taint_slice(t, start, end) -> tainted[str]` — the slice result
  REMAINS tainted (a slice of attacker-controlled bytes is still
  attacker-controlled). (Stage 10-alpha)
- `taint_check_byte_at(t, i) -> int` — pure byte-at-index query.
  Returns an int (not a taint vector for any sink). (Stage 10-beta)
- `taint_concat(t1, t2) -> tainted[str]` — concatenate two tainted
  strings; result REMAINS tainted. (Stage 10-beta)
- `taint_concat_clean(t, clean) -> tainted[str]` — concatenate a
  tainted string with a clean literal; result REMAINS tainted. (Stage
  10-beta)

### 19.5. Taint-flow audit

The `--audit` flag now reports the taint flow of the program in addition
to the per-function effect tree (Stage 9-beta). Specifically, it lists:

- Functions calling each taint source: `tainted_args`, `read_file_tainted`.
- (Planned: functions calling each taint sink: `print`, `println`,
  `read_file`, `write_file`, `file_exists`, `exit`.)
- (Planned: functions calling the explicit untaint: `taint_unwrap`,
  each `std.sanitize.*` helper.)

This is useful for security review and supply-chain audits — at a
glance the auditor can see which functions handle attacker-controlled
input and which functions reach sinks.

### 19.6. What Stage 10 still does NOT do

- Sandboxed compile mode (a program only running inside a granted
  directory / socket set) — later Stage 10 sub-release.
- First-class taint labels (e.g. `tainted[str, Html]` vs
  `tainted[str, Sql]` so HTML-tainted values cannot be used in SQL
  even after `sanitize_html`) — future Stage 10 work.
- Runtime taint flag in the native backend (defence-in-depth) — future
  Stage 10 work. The Stage-0 interpreter already has this via its
  wrapper dict.
- Taint sources beyond argv and file content (e.g. `read_line` if added,
  HTTP request body if added) — currently only argv and read_file_tainted
  are taint sources.

## 20. HLIR — Halis Intermediate Representation

The mid-level IR is built from the AST (post-type-check) and fed to an
optimiser pipeline. It is a *light* SSA form: HLS already disallows
shadowing and uninitialised variables, so every binding has exactly one
definition point at the source level — the IR inherits "implicit SSA"
for free.

### 20.1. IR structure

- `Instr` — a single instruction with `dest` (SSA name or None), `op`,
  `args` (operands), `line`, `attrs`.
- `Block` — a linear sequence of `Instr`s ending in a terminator
  (branch / jump / return / panic).
- `HLIRFunction` — params, return type, effects, blocks.
- `HLIRModule` — functions.

### 20.2. Op codes

`const`, `binop`, `unop`, `call`, `method`, `builtin`, `load`, `store`,
`list_new`, `list_get`, `list_set`, `list_len`, `map_new`, `map_get`,
`map_set`, `struct_new`, `struct_get`, `struct_set`, `branch`, `jump`,
`return`, `panic`, `match`, `qmark`.

### 20.3. Optimiser pipeline

1. `constant_fold` — fold literal arithmetic and string concatenation.
   Tracks constants propagated through `OP_LOAD` (the IR's `let` lowering).
   Respects `OP_STORE` mutations.
2. `copy_propagate` — replace `%t1 = %t0` uses with `%t0`.
3. `dead_code_elim` — remove instructions whose result is never used and
   that have no side effects.

### 20.4. `-O fast` mode

Annotates provably-safe binops (e.g. `a + 0`, `a * 0`) with
`attrs["safe_overflow"] = True` so the codegen can skip the C-level
overflow check. Today the codegen ignores this annotation; consuming
it is the Stage 11 release target.

### 20.5. CLI flags

- `bin/hlboot --emit ir FILE.hls` — print the HLIR of every function
  (tools/hlemit.hls, the printer on the compiler's own front-end).
- `hlc --opt-stats FILE.hls` — run the optimiser, print per-pass
  statistics (self-hosted: the compiler's own pipeline).

## 21. LLVM IR text backend

A separate backend that emits LLVM IR text (`.ll`) from a checked HLS
program. The IR can be assembled by `llc` or `clang` (when available)
into a native binary. The C backend remains the primary codegen path;
the LLVM backend is a parallel infrastructure.

### 21.1. Type mapping

| HLS type | LLVM type |
|----------|-----------|
| `int` | `i64` |
| `float` | `double` |
| `bool` | `i1` |
| `str` | `ptr` (pointer to `%hl_str`) |
| `void` | `void` |
| `list[T]`, `map[str,T]`, `struct`, `enum`, `tainted[T]` | `ptr` (opaque) |

### 21.2. Arithmetic

Integer arithmetic uses `llvm.sadd/ssub/smul.with.overflow.i64` with
explicit overflow-path branches to `hl_die`. Division by zero is checked
before `sdiv`/`srem`. Float arithmetic uses `fadd`/`fsub`/`fmul`/`fdiv`/
`frem` (no overflow check needed).

### 21.3. CLI flags

- `bin/hlboot --emit llvm FILE.hls` — print the LLVM IR of the program.
- `bin/hlboot --emit lto FILE.hls` — print the whole-program LTO'd
  (DCE'd) LLVM IR; the keep/drop report line rides stderr.
- `--target TRIPLE` — set the LLVM target triple (e.g. `aarch64-linux`).

### 21.4. Limitations

- Full method dispatch (today method calls are emitted as opaque calls
  to `hl_method_<name>`).
- Full struct/enum/list/map lowering with typed field access.
- Match expression lowering (today `match` falls through to a runtime
  dispatch).
- Stack probes for deep recursion.
- PGO (profile-guided optimisation).
- Verify the IR text assembles correctly via `llc`/`clang`.
- Thrice-clean bootstrap: HLS→LLVM→native→self-compile.

## 22. Package manager `hls-pkg`

A content-addressed package manager CLI with the full manifest →
lockfile → audit → build cycle. Dependencies are verified by SHA-256 of
resolved file content, and the package's declared `effects.allowed`
surface is enforced: if any dependency's computed effects are not in the
allowed set, the lock fails.

### 22.1. Commands

- `hls-pkg init NAME` — create a new package skeleton.
- `hls-pkg add NAME GIT PATH [--tag T | --branch B] [--version REQ]`
  — add a git dep; `--version` records a semver requirement
  (Stage 131, v0.149.0-alpha), grammar-checked before it reaches the
  manifest.
- `hls-pkg lock` — resolve deps, compute SHA-256, write
  `hls-pkg.lock`; validates every version and requirement first, and
  refuses a pinned ref that does not satisfy its requirement.
- `hls-pkg audit` — print the total effect report of the dep tree.
- `hls-pkg verify` — verify lockfile SHA-256 hashes still match, the
  recorded requirements still hold, and the manifest has not drifted
  since the lock.
- `hls-pkg build [--entry main.hls]` — compile the package (versions
  and requirements validated first).
- `hls-pkg semver check|cmp|bump|sat` — the semver laws as a CLI
  (Stage 131). `check VERSION` exits 0 valid / 1 invalid (the failing
  clause is named); `cmp A B` prints -1/0/1 by spec §11 precedence
  (build metadata ignored); `bump major|minor|patch VERSION` prints
  the bumped version (pre-release and build drop);
  `sat VERSION REQ` exits 0 satisfied / 1 not / 2 malformed.

### 22.2. Manifest format (`hls-pkg.toml`)

```toml
[package]
name = "mylib"
version = "0.1.0"

[dependencies]
std.str = { git = "https://github.com/.../halis-lang.git", path = "std/str.hls" }
mymath  = { git = "https://github.com/foo/bar.git", path = "src/math.hls",
            tag = "v1.4.0", version = "^1.4" }

[effects]
allowed = []   # empty = pure library
```

`[package].version` must be a valid semantic version
(`MAJOR.MINOR.PATCH[-PRERELEASE][+BUILD]`, semver 2.0.0 — no leading
zeros in the core or in numeric pre-release identifiers). `lock`,
`build` and `publish` refuse a manifest whose own version does not
parse; `publish` additionally requires one (there is no silent
fallback).

A dependency's `version` field is a REQUIREMENT (Stage 131). The
dialect: caret `^1.2.3` (>=1.2.3 <2.0.0; the first non-zero component
pins: `^0.2.3` -> <0.3.0, `^0.0.3` -> <0.0.4), tilde `~1.2.3`
(>=1.2.3 <1.3.0), comparators `>= > <= < =` (a FULL bound is
required — a partial after a comparator is refused by name),
wildcards `*`, `1.x`, `1.2.*`, bare partials (`1.2` means
>=1.2.0 <1.3.0), hyphen ranges `1.2.3 - 2.0` (>=1.2.3 <2.1.0), and
space/comma separated conjunctions. `||` alternatives are refused.
A pre-release version satisfies a requirement only when some
comparator carries a pre-release tag on the same (major, minor,
patch) tuple — `^1.2.3` never matches `1.3.0-beta`, and `*` matches
nothing pre-release.

`lock` enforces the requirement against the pinned ref: a semver tag
directly (one optional leading `v` is stripped), a moving ref
(branch/main/path) via the dependency's own manifest version. A
requirement that cannot be checked (non-semver tag, manifest-less
branch) is a refusal, not a warning.

`publish` enforces the immutability law: a name@version already in
the transparency log with DIFFERENT content is refused (semver
requires a bump, not a rewrite); identical content republishes as a
no-op (no second ledger row; the op is still recorded in the audit
log). Build metadata does not change the identity — 1.2.3+a and
1.2.3+b are one version.

### 22.3. Lockfile format (`hls-pkg.lock`, JSON)

Records per-package: `name`, `source`, `version` (the resolved tag /
branch), `requirement` (the recorded semver requirement, when the
dependency declares one), `sha256`, `effects`,
`transitive_effects`, `resolved_path`.

`hls-pkg verify` re-checks the requirement law: the lockfile's
recorded requirement must equal the manifest's current one (drift is
a failure naming both texts), and the resolved version must still
satisfy it.

The ledger and the clone cache honour `HLS_PKG_TRANSPARENCY_LOG` and
`HLS_PKG_CACHE` overrides (Stage 131) — opt-in isolation for tests
and parallel CI; the defaults are unchanged.

## 23. Developer tooling

Three tools provide the core developer experience:

### 23.1. `hlfmt` — opinionated formatter

- 4-space indentation; no tabs.
- One statement per line.
- Single space after commas, colons, around binary operators.
- **Idempotent: running twice = running once.**
- Subcommands: `hlfmt FILE` (print), `hlfmt -w FILE` (write),
  `hlfmt -c FILE` (check), `hlfmt -d FILE` (diff).
- **Comments are preserved in all positions** (Stage 116,
  v0.135.0-alpha). Every `#` comment that enters a file comes out of
  it — leading banners, comments above declarations, interior block
  comments, trailing notes after statements, comments on brace lines
  (`{ # note`, `} # note`), comments between `}` and a following
  `else`, inside struct bodies and struct literals, between match
  arms, between parameters, mid-expression between continuation
  lines, inside call argument lists, and the trailing note at EOF.
  - **Attribute sigils are not comments.** `#[...]` and `#![...]`
    open attributes (the lexer emits `#` `!` `[` as sym tokens); the
    comment scanner skips the whole bracket group — bracket-depth
    aware and string-aware, so `#[doc("# not a comment")]` holds —
    and keeps scanning behind it, so a genuine comment after an
    attribute on the same line (`#[cold] # why`) survives. Reading
    attributes as comments used to duplicate an attribute line that
    also carried tokens (formatting was not idempotent) and to
    swallow the comment behind it.
  - **Comment-only lines re-indent to the canonical block indent.**
    A stale source indent does not survive a pass — code never kept
    one either. Top-level comments land at column 0.
  - **Trailing comments attach exactly once, at leave-time**, after
    the last output segment the source line produced. A one-line body
    (`fn f() -> int { return 0 } # done`) flushes several output
    lines; the note lands after the final one (`} # done`), never on
    each.
  - **The preservation law**: comment count, text (byte-exact UTF-8),
    and relative order survive a pass; `hlfmt -c` flags any file
    whose comments sit at a non-canonical indent.
- **Team configuration: `.hlfmt.toml`** (Stage 117, v0.136.0-alpha).
  Every knob the formatter used to hardcode is a file. Resolution:
  `--config PATH` pins one file and disables discovery, `--no-config`
  ignores discovery, otherwise the walk starts at the TARGET file's
  directory and climbs to the filesystem root — the nearest
  `.hlfmt.toml` wins (a sub-team can pin a stricter style without
  forking the repo-root file; the cwd is never consulted).
  - **Keys and defaults** (defaults equal the pre-117 constants, so
    teams that never write the file get byte-identical output):
    `indent_width` — spaces per level, 1–8, default 4;
    `indent_style` — `"space"` or `"tab"`, default `"space"`;
    `final_newline` — trailing newline at EOF, default true;
    `max_blank_lines` — a run of source blanks collapses to at most
    this many, 0–4, default 1;
    `reindent_comments` — comment-only lines take the canonical block
    indent (the Stage 116 law), default true; `false` replays the raw
    source prefix verbatim, a minimal-diff escape hatch for legacy
    trees that still round-trips (the replayed prefix is exactly what
    the next pass reads).
  - **The grammar is strict**: an unknown key, a wrong type, an
    out-of-range integer, an off-list choice, a duplicate key, any
    table other than the optional `[hlfmt]`, a missing value, an
    unterminated string, or an invalid escape is a hard error (exit 2)
    naming file and line. A config resolves before the target is read,
    so a rejected config never touches the file. Inline `#` comments
    after values, blank lines, and leading comments are accepted.
  - **The fixed-point law**: a given configuration formats as a fixed
    point under itself — run twice with the same config, the second
    pass changes nothing. An empty config file is byte-identical to no
    config at all. `--print-config FILE` prints the resolved values
    (with their source) as TOML, for CI debugging.

### 23.2. `hllint` — safety rules linter

10 rules: `L001` unused-binding, `L002` unused-function,
`L003` unused-struct-field, `L004` ignored-result,
`L005` explicit-unwrap, `L006` unnecessary-effects,
`L007` dead-code-after-return, `L008` long-function,
`L009` shadowing, `L010` empty-impl.

Subcommands: `hllint FILE`, `hllint --strict FILE`,
`hllint --rule L001 FILE`, `hllint --list`.

- **Autofix mode** (Stage 118, v0.137.0-alpha). Eight of the rules
  have a mechanical, semantics-preserving fix; `hllint --fix FILE`
  applies them and writes the file, `hllint --diff FILE` prints the
  would-be changes as a unified diff and writes nothing (exit 1 while
  fixes are pending, 0 when clean — the `git diff --exit-code`
  convention, for CI). The two flags are mutually exclusive.
  - **The fixable set, and what the fix is**: `L001` renames the
    binding to the underscore convention (`let x` → `let _x`) — a
    scope rename that rewrites the declaration AND every consistent
    occurrence inside the enclosing function (reads, assign targets
    like `y = exit(1)`, pattern payload bindings), so a blind spot in
    the reference collector cannot turn the fix into a break; the
    value expression is untouched, side effects included. `L002`
    renames the definition of an unused function (`fn f` → `fn _f` —
    an unused function has no call sites). `L004` wraps the statement
    in a typed discard: `parse_it("hi")` becomes
    `let _ignored: T = parse_it("hi")`, with `T` the checker's own
    result-type text and the name unique per run (`_ignored`,
    `_ignored2`, ... — two identical names in one function would be
    shadowing). `L006` deletes the whole `uses ...` clause (it only
    fires when the computed effect set is empty, so the clause is
    provably dead weight). `L007` deletes the unreachable run up to
    the enclosing block's closing brace (nested blocks, strings and
    comments inside the dead code go with it; the brace survives with
    no stale indent glued to it). `L010` deletes the empty impl
    block. `L011`/`L012` delete the `#[inline(always)]` /
    `#[tail_call]` attribute line; a sibling attribute on the same
    line survives.
  - **What is never auto-fixed, and why**: `L003` (deleting a field
    breaks constructors and layout), `L005` (choosing how to handle
    the error is a design decision), `L008` (refactoring a long
    function is a design decision), `L009` (never fires). Extern
    declarations are never renamed (the name is the C symbol) and
    their `uses` clause is part of the FFI contract the parser
    demands; handler/section functions are never renamed (they are
    invoked from outside the call graph). An ambiguous definition
    site — two `fn save` in different impls, say — is skipped with a
    reason, never guessed.
  - **The fix protocol is pessimistic**: every fix is planned as a
    byte-span delete/insert/replace located through the token stream
    (each token offset is verified to round-trip against the source
    bytes), applied to a copy, and kept only if the copy parses, at
    least one warning is resolved, no unfixable rule gains warnings,
    and the total does not grow. On top of that, the whole crate
    (the file plus every transitive import, via the boot loader's
    merge) must re-load and re-check no worse than before — a
    different checker error is a new break and rolls the round back;
    the same error is the pre-existing one and stands; a formerly
    broken file that now checks clean is the L007 rescue case. A
    rolled-back round leaves the file byte-identical and reports
    `not auto-fixed [RULE] line N: reason`.
  - **The fixed-point law**: `--fix` loops (at most 8 rounds) until
    no fixable warning remains — deleting dead code can strand a
    function, whose rename is the next round's work — so one run
    leaves the file as clean as the fixable rules can get it. A
    second `--fix` run on a fixed file changes nothing.
  - **The convention change** (the one rule-visible behaviour change):
    `L002` no longer flags functions whose short name starts with
    `_` — the same "intentionally unused" convention `L001` already
    honours for bindings, and the accepted end state of the L002
    fix itself.

### 23.3. `hls-lsp` — language server

Minimal LSP server over JSON-RPC stdio:
- `initialize` / `shutdown` / `exit`.
- `textDocument/didOpen` / `didChange` / `didClose`.
- `textDocument/hover` — show the inferred type of an identifier.
- `textDocument/definition` — find the function/struct/enum definition;
  resolves through the same import rules boot.py enforces, extended
  with the package layers (hls-pkg.lock `resolved_path`,
  `.hls-pkg-deps/`, `HLS_PKG_DEPS`) — go-to-definition across packages.
- `textDocument/completion` — keyword + identifier completion.
- `textDocument/inlayHint` (Stage 114) — parameter names at call sites
  and types on match-arm payload bindings. Signatures resolve in the
  checker's own order (curated builtins, then the local program, then
  the files the document imports); a hint is emitted only when the
  argument count exactly matches the parameter count and the callee is
  unambiguous — a wrong hint is worse than no hint. Match bindings
  show the checker's instantiated payload type when the checker ran,
  falling back to the raw variant payloads.
- `textDocument/codeAction` (Stage 115) — the refactor actions, each
  shipped as a WorkspaceEdit the checker has already accepted:
  `refactor.inline` splices a `let` binding's initializer into its uses
  (parenthesised when it is more than one token) and deletes the
  binding with its line and its `#[stack]`/`#[boxed]` attributes,
  refusing reassigned bindings, assignments written through a use,
  initializers naming a reassigned local, and call-bearing initializers
  with two or more uses; `refactor.extract` binds the selection (or the
  identifier — or whole call — under the cursor) to a fresh name placed
  before the statement, its type decided by probe — the finished edit
  is checked for every candidate type and ships only when EXACTLY ONE
  candidate survives (a `panic(...)` selection passes all and earns
  none). Selections inside assignment targets, inside match arms, or
  spanning two statements are refused.
- `textDocument/rename` (Stage 115) — scope-aware. A local (let, param,
  for variable, match payload binding) renames exactly the occurrences
  its declaration binds, inside its function; a field renames the
  declarations, the `.name` accesses and the struct-literal keys; a
  method renames the impl declarations and its call sites; a name that
  is both field and method is refused; every other symbol keeps the
  textual cross-document contract. A rename that would not check is
  refused, never shipped.
- `textDocument/publishDiagnostics` — runs the checker, publishes errors.
- `--check FILE` one-shot mode prints diagnostics to stdout.

### 23.4. `hltest` — snapshot testing

The roadmap's `assert_snapshot!`: HLS has no macro syntax, so the
assertion is the stdlib function `std.test.assert_snapshot(name,
value)` (both `str`, `uses IO`). The test renders a value once,
deterministically, and the RUNNER does the comparing — the assertion
writes a length-framed record to stdout, hltest parses the records
out of the test's captured stdout, and each is compared against the
file's snapshot store.

- **The wire protocol.** One record is
  `__SNAP__ <name> <byte-len>\n<value bytes>\n` — a marker line, then
  exactly `byte-len` value bytes, then one frame-separator newline.
  Values are length-prefixed, so any content is safe inside a value
  (embedded marker-lookalike lines included); the parser scans for the
  prefix anywhere OUTSIDE consumed values, so a marker glued mid-line
  by preceding `print()` noise still parses — records are never
  silently lost — and a stray `__SNAP__ ` in diagnostic output fails
  loudly as a protocol error, the same reserved-prefix discipline as
  `__HLTEST_SKIP__:`. Names are 1..96 bytes of `[A-Za-z0-9_.:-]` (no
  spaces or newlines: the header is space-separated). A duplicate name
  within one test fails the test — two records racing for one store
  slot is non-determinism, not data.
- **The store.** `__snapshots__/<stem>.snap` next to the test file
  (one store per file — the process pool can never contend for one).
  Two fixed header lines (a v1 magic line and the generator note; no
  paths, so the file is position-independent and byte-identical across
  machines and clones), then records
  `@@@ <test> <name> <len>\n<value>\n` sorted by (test, name): the
  store is a byte-stable function of its record set, so reruns do not
  churn it and `git diff` shows only real value changes. Comparison is
  byte-exact; nothing is trimmed, re-encoded, or normalised. The store
  is a generated artifact owned by the tool — anything the writer would
  not have produced is corruption, reported as a failing synthetic
  `<snapshots>` result with the byte offset, and NEVER silently
  regenerated (`git checkout` is the remedy).
- **Verify (the default) fails on drift, with the fix in the
  message.** A missing record is `new snapshot 'name' - no stored value
  (record it: run hltest --update-snapshots)`; a changed value fails
  with a line-wise unified diff (stored vs received, byte lengths
  alongside, capped at 60 diff lines per record) and the accept hint;
  a stored name the test no longer produces is `obsolete`; records for
  test functions that are not in the file at all are a file-level
  `<snapshots>` failure naming them.
- **`--update-snapshots` (`-u`) is the accept path.** New and changed
  values are recorded, obsolete ones pruned; passing lines carry the
  annotation `snapshots: +N new, ~M changed, -K pruned` and a summary
  line names the stores the run touched. The merge is careful about
  what it overwrites: tests that did not run (`--grep`-filtered) or ran
  without passing KEEP their records (a broken run must not destroy
  data); a test that panicked or exited non-zero never records its
  partial output (freezing garbage would be worse than failing). An
  all-pruned store is deleted; the file is rewritten atomically (tmp +
  rename) and only when its bytes actually change — a fixed point
  leaves the file, its mtime, and the report silent.
- **The design consequence of building on println/print:** the
  assertion carries `uses IO` (a value leaving the process is I/O by
  any honest accounting, and the calling test declares it too); the
  value crosses a TAINT SINK (a tainted value cannot be snapshotted
  without an explicit sanitise / `taint_unwrap` decision — a snapshot
  is exactly where untrusted data must not flow silently); and the
  protocol bytes are ordinary stdout whose Stage-0/native byte-parity
  is a standing invariant — so ONE store serves both backends, and a
  test file's `main` (the differential path) prints the same records
  hltest would parse. Zero language-surface change: no new builtins,
  no checker or codegen edits — the stage is tooling, and the tool
  owns the format.
- **The gate** (`make snapshot-acceptance`, 8 sections, 51 checks)
  drives the real CLI over the ok fixture and its committed store: the
  exact wire bytes, the store framing and determinism, the mismatch
  diff and the accept path, a seven-case corrupt-store matrix (each
  refused in both modes), new/obsolete/prune/`--grep`-safety,
  protocol-error rejects, parallel update without cross-file
  contamination, exit codes and JUnit, the interpreter/native
  differential for the fixture, and the fixed-point no-op.

### 23.5. `hltest` — parameterised (table-driven) tests

HLS has no attributes on functions and no closures, so the roadmap's
parameterised tests are expressed entirely in DATA plus a naming
convention the runner drives. A parameterised test is a top-level
`fn test_<name>(row: R)` that takes EXACTLY ONE parameter; its cases
live in a companion `fn cases_<name>() -> list[std.test.TestCase[R]]`
in the same file, where `TestCase[T] { name: str, row: T }` is a
generic struct in `std.test` (pure data, no new builtins — the stage
stays tooling-plus-stdlib, zero checker or codegen edits).

- **One row, one test.** The runner executes the table, validates
  every row, then runs the test ONCE PER ROW, each row in its own
  fresh Interp with the row's `row` value as the sole argument (the
  table re-executes inside that Interp, so no value ever crosses
  process states). Every row is reported as its own result named
  `test_<name>#<case-name>` — its own PASS/FAIL/SKIP, its own timing,
  its own JUnit testcase, its own snapshot-store key. A failing row
  fails alone; the table's other rows still run.
- **The wrapper makes the convention type-safe.** The `name` field is
  checked as `str`, the `row` field carries the case data with its
  real type R (a struct of inputs + expected outputs is the shape
  table tests are for; primitives and payload-less enums work too),
  and the declared return type `list[TestCase[R]]` pins R to exactly
  the type the test takes. When both declared types are readable, the
  runner cross-checks them statically — a mismatch fails before any
  row runs, naming BOTH types; parsing uncertainty (type vars,
  qualified names) skips the check silently, and runtime shape
  validation is the backstop.
- **Convention errors fail loudly, with the fix in the message**: a
  parameterised test with no table (the expected companion fn is
  named), a table with parameters, a test with two parameters, a
  table that panics or exits, a table returning anything but a list
  of TestCase values (the diagnostic names what it got), a duplicate
  case name (two rows would race for one report line and one store
  slot), a case name outside `1..96 bytes of [A-Za-z0-9_.:-]` (the
  snapshot-name charset — a row's report line is also its store key,
  and `#` cannot appear in an HLS fn name so the row suffix is
  unambiguous), a stray `cases_*` fn with no matching parameterised
  test (the typo case), and the reverse — a table whose matching test
  lost its parameter. An EMPTY table is a SKIP with its reason, never
  a silent pass.
- **Snapshots compose per row.** A row's `assert_snapshot` records
  key on `(test_<name>#<case>, snapshot-name)`; the store grammar
  widens additively from `<test>` to `<test>[#<case>]` (stores
  written before this stage verify unchanged). A row dropped from the
  table is dead: verify fails under the base name naming the dead row
  key, and `-u` prunes exactly it. Stale SHAPE is detected both ways
  — plain records left behind after a test became parameterised, and
  row records left behind after it became plain — as file-level
  `<snapshots>` failures, pruned by `-u`. Rows that exist but were
  not selected keep their records everywhere.
- **`--grep` knows rows**: it matches the base fn name (the whole
  table runs) or a full row name (`test_x#case`). A base-unmatched fn
  still has its table executed — selection needs the row universe —
  but a table-level problem in an unselected fn is SUPPRESSED:
  `--grep` is a selection tool, and a filtered fn's broken table must
  not fail a targeted run; the full, unfiltered run reports it. A
  grep matching nothing is a `<no-tests>` skip with its reason.
- **`mark_skip` works in rows and (fixed here) everywhere.** The
  Stage 18 SKIP classification compared `str(exception)` against the
  reserved prefix — but a Stage-0 str panic arrives as BYTES, so
  `str()` yields the `b'...'` repr, the prefix never matched, and
  every `mark_skip` was reported FAIL with a repr'd payload. The
  classification now runs on the raw message (bytes or str), and
  panic detail lines are decoded for display.
- **The differential path stays honest**: `TestCase[T]` is ordinary
  HLS data, so the native compiler compiles the whole convention (the
  fixture's `main` mirrors the runner — loop over the table, call the
  test per row — skipping a SKIP-marked row the way the runner
  reports it), and the interpreter and native binary agree byte for
  byte on the output, snapshot records included.
- **The gate** (`make cases-acceptance`, 8 sections, 45 checks)
  drives the real CLI over ok fixtures and temp probes: the
  per-row execution and naming semantics (struct/str/enum rows, a
  failing row failing alone, row-level skip, the empty table), the
  full static-contract error matrix, the table runtime errors
  (panics decoded, void tables, duplicate and invalid case names),
  the store key grammar and its helpers, the per-row store semantics
  (record, verify, diff, drop-prune, stale-shape both directions),
  the `--grep` selection matrix, parallel `-u` without
  cross-contamination, JUnit rows, the interpreter/native
  differential over the fixture, and the fixed-point no-op.

### 23.6. `hls-dap` — the debug adapter

The editor stops reading the program and starts stepping through it.
`tools/hls-dap.py` is a Debug Adapter Protocol server over stdio (the
same Content-Length framing the language server uses), so VS Code —
via the extension's `halis` debugger contribution — and any other DAP
client debug a Halis program through the Stage-0 interpreter, the same
reference implementation boot.py runs. One launch, one program, one
session; the adapter exits with the session.

- **The program is compiled before it is debugged.** The launch
  request runs the real loader and the real checker first; a program
  they reject never starts, and the launch fails with the checker's
  own diagnostic text. There is no second, looser parser for
  debugging — the debugger and the compiler cannot disagree about
  what a program is.
- **The interpreter is untouched.** Execution runs in a session
  thread under two hook functions wrapped AROUND `exec_stmt` and
  `call_fn`; no boot/ file changes, so differential behaviour,
  bootstrap, and every suite are exactly what they were. A stop is a
  real pause: the interpreter thread blocks on a condition variable
  and nothing of the program mutates while the variables view reads
  it.
- **Breakpoints are verified against the real AST.** The statement
  lines of every file in the import tree are collected from the
  parser; a breakpoint on a statement line verifies in place, a
  breakpoint on a line without a statement snaps DOWN to the nearest
  following statement (the response says so), a line past the end is
  refused, and a file the program does not contain is refused —
  statement-to-file attribution is exact (resolved per function
  through the same import resolver boot.py uses), so a line number in
  one file can never stop another file's execution. Breakpoints are
  hot: they may be set, replaced, or cleared while the program runs.
- **Stepping has one checkpoint and three verbs.** Every executed
  statement passes one stop checkpoint BEFORE it runs (a stop shows
  the line that is about to execute). `next` stops at the next
  statement at or above the resumed depth, `stepIn` stops at the next
  statement at any depth (through user calls and impl methods), and
  `stepOut` stops at the next statement strictly above — with the
  interpreter's own frame stack as the depth, so the verbs mean
  exactly what the stack shows. `stopOnEntry` breaks at main's first
  statement before it runs, and `pause` stops a running program at
  its next statement.
- **The variables view reads the real frame.** Locals lists every
  visible binding from the paused environment chain (innermost scope
  first; block scopes are respected — a loop body's binding is not
  visible after the loop), annotated with the DECLARED type from the
  source when one exists. Structs expand to their declared fields in
  declaration order, enums render `Variant(payload)` with indexed
  payload children, lists index 0..n-1, and a struct whose declared
  type is not visible resolves by an EXACT unique field-set match
  against the program's structs — otherwise it says map, never a
  guess.
- **The console evaluates by the same rules.** A REPL/hover/watch
  expression is parsed by the real parser, annotated with the
  dispatch the checker would have added (user fns before builtins,
  `Enum.Variant(...)` constructors recognised only when the base name
  is an enum type and not a binding, methods through the declared
  type when it is visible — otherwise as builtin methods), and
  evaluated in the paused frame's real environment with stepping
  suppressed while it runs. A panic inside the expression is an error
  result, never a dead session, and the program's state is untouched
  afterwards.
- **Panics are first-class stops.** With the default `panics`
  exception filter on, a panicking program parks DEAD at the panic
  site: the stopped event carries the real message, the stack shows
  the frames at the raise (the deepest frame first, at the panic
  line), the stderr echo reaches the console, and continue ends the
  session with exit 101. With the filter off the same program simply
  exits 101 with the same stderr — no stop, no event.
- **Program output is forwarded, not swallowed.** Program stdout
  streams to the console as output events and is byte-identical with
  boot.py's stdout; interpreter panic reports reach the console as
  stderr events AND the real stderr (the adapter is transparent,
  never lossy).
- **Robustness is part of the contract.** A malformed frame earns a
  parse-error response and the session continues; an invalid JSON
  body likewise; an unknown request is refused by name; a handler
  failure is an error response, never a dead pipe; and requests that
  need a pause while the program runs (stack, scopes, variables,
  evaluate) are refused with "program is running" instead of racing
  the interpreter.
- **Tasks appear as threads.** main is thread 1; every spawned task
  that has executed Halis code appears as `task-N` with its own frame
  stack (a task blocked inside a channel builtin reports the line of
  its last executed statement). `continue` resumes EVERY paused
  thread — the tasks are one program, and a selective continue is how
  a debugger manufactures the very deadlock the program was written
  not to have.
- **The editor side ships with the stage.** The extension contributes
  the `halis` debugger type with launch attributes (`program`,
  `args`, `stopOnEntry`, `noDebug`), launch.json snippets, breakpoints
  for the language, a `Halis: Debug Program` command (active file or
  a workspace quick-pick), and a descriptor factory that launches the
  adapter with the configured Python — `DebugAdapterExecutable` is a
  built-in API, so the extension still ships with zero npm
  dependencies.
- **The gate** (`make dap-acceptance`, 9 sections, 84 checks) drives
  the real adapter subprocess over stdio DAP: the protocol lifecycle
  (capabilities, launch refusals with the real diagnostic, clean
  exit), breakpoint verification/snapping/refusal and per-iteration
  hits, stdout parity with boot.py byte for byte, stack shape
  (innermost first, real files, stopped lines), the full stepping
  matrix (entry, next, stepIn through two calls into an impl method,
  stepOut), the variables view (visibility, declared types, struct
  and enum and list children), console evaluation (arithmetic over
  real locals, field chains, builtins, the error matrix), panic stops
  with and without the filter, protocol robustness under garbage
  input, and the editor contributions plus corpus hygiene.

### 23.7. `hls-repl` — the interactive REPL

The prompt stops reading the program and starts growing it.
`tools/hls-repl.hls` (built as `bin/hls-repl`) is an interactive
REPL where the session IS a Halis program: definitions (`fn` /
`struct` / `enum` / `impl` / `import` / `extern`) extend the program
at the top level, statements (`let` / assignment / `if` / `while` /
`for`) join the session block, and bare expressions evaluate
immediately and print `= <value>`. It runs on the Stage-0 evaluator
linked as a library (`tools/hlboot_eval.hls` — the same tree-walker
`bin/hlboot` runs programs with; one evaluator, two front doors)
with the real loader and the real checker on every single input.

- **Every input is compiled before anything runs.** The session
  source is synthesized (your definitions, then the session block as
  `fn main()`), loaded by the same loader boot.py uses — so
  `import "std.str"` at the prompt resolves exactly where it resolves
  for a file — and checked by the real checker. The compile runs in
  a probe child of the REPL binary itself (Halis has no exceptions,
  and the front-end reports a bad program by dying; a probe's death
  is the Python years' caught `HLError`), then is re-derived in
  process once the probe has passed it. An input the checker rejects
  never touches the session: no half-typed definitions, no
  half-bound variables, and the diagnostic's line number is
  relocated to the input that caused it.
- **Nothing is ever re-run behind your back.** One live evaluator
  follows the session: each committed input extends its program
  tables and executes only the new statements. A `println` you typed
  once is not repeated by the next input, a `write_file` runs once,
  and the RNG/clock state marches forward exactly as a program's
  would. Statement inputs run in a scratch scope that is merged into
  the session only when the whole input has run to completion — a
  runtime panic mid-input reports, commits nothing, and discards the
  bindings the input made (mutations of OLDER values are real
  effects that already happened; the panic message says where).
  Call-shaped expressions (calls, methods, match, `?`) join the
  session block after they run — their effects are real and the
  session's audit must see them; value expressions (`1 + 1`, `a3`)
  are queries and never join the state.
- **Types and effects come from the checker, never a
  re-implementation.** `:type <expr>` reports the type the checker
  just wrote on the expression's AST node — generics instantiated,
  method dispatch resolved — for an expression evaluated in session
  context. `:effects <expr>` reports the effect fixpoint's computed
  set for the session block WITH the expression appended, relative to
  what the session already holds: `(none - pure)`, a set with
  `(new: ...)` naming what the expression adds, or `none beyond the
  session's (...)` when the expression needs nothing the session has
  not already declared. `:audit` prints the very table `hlboot
  --audit` prints for the session program — four columns, the status
  verdict, the summary — same code, same bytes.
- **The session block is the REPL's own `main`.** Its `uses` clause
  grows by itself, from the checker's own missing-effect diagnostic,
  and ONLY for the session block: a definition of yours that lacks a
  needed effect is reported exactly as boot.py would report it, not
  silently repaired. `main` cannot be redefined (the duplicate-name
  error names the fix); a bare `return`, `exit(...)`, and stray
  `break`/`continue` are refused at the prompt with the reason —
  the session block is not callable and not a process.
- **Session commands.** `:env` lists the session bindings with their
  DECLARED types and current values (moved values marked); `:load
  <file.hls>` loads a module-style file — one that defines no `main`
  — into the session (std./core. imports resolve from the
  repository); `:reset` clears everything; `:help` lists the
  commands; `:quit` (also `:q`) leaves the REPL. Unknown commands are
  refused by name. The reserved `__repl_` name prefix cannot be
  bound.
- **Values print the way Halis means them**: bools as the HLS
  literals, strings decoded and quoted, lists with length, structs in
  declared field order, enums as `Variant(payload)`, taint visible,
  maps as maps. A `void` (or `never`) expression prints nothing —
  its side effect is the answer.
- **Multi-line input is bracket-honest**: an input with an open
  brace, parenthesis or bracket (string literals and comments are
  the real lexer's judgment) continues on a `...>` prompt until the
  brackets close. Unterminated strings do not continue — the error
  is the answer, not an invitation to keep reading.
- The interpreter itself is untouched: no boot/ file changes, so
  differential behaviour, bootstrap, and every suite are exactly
  what they were. Known limits are the Stage-0 interpreter's own
  (`asm!` cannot execute) plus the honest ones named above.

### 23.8. `hls-bench` — the criterion-style micro-benchmark runner

The benchmark stops being a stopwatch in a shell loop and becomes a
measured, compared, classified number. `tools/hls-bench.py` is a
micro-benchmark runner with criterion's shape — warmup, adaptive batch
sizing, seeded bootstrap confidence intervals, Tukey outlier counts,
baseline comparison with a Welch t-test — driven over benchmarks
written in Halis itself. The convention follows the established
pattern (no attributes, no closures: naming plus data, zero checker
or codegen edits — Stage 119's snapshot assertion and Stage 120's case
tables set the form): a benchmark SUITE is a `.hls` file that defines
no `main` (the runner is its program), a BENCHMARK is a top-level
`fn bench_<name>()` taking no parameters, and an optional companion
`fn units_<name>() -> int` declares the work units one iteration
consumes (elements hashed, bytes produced) — present, the report gains
a `thrpt:` line in units per second. `std.bench.mark_skip(reason)`
skips a bench with the reserved `__HLBENCH_SKIP__:` panic prefix (the
`std.test.mark_skip` discipline); a suite that defines `main`, a
stray `units_` fn with no bench beside it (the typo case), a units fn
with parameters or the wrong declared return, and a benchmark with
parameters all fail — with the fix in the message — exactly the way
Stage 120 fails a malformed table.

- **The driver, and why there is one.** For every selected bench the
  runner synthesizes a small Halis driver program NEXT TO the suite
  file (so the suite's relative imports resolve exactly where they
  resolve for any other importer) and runs it — in-process on the
  Stage-0 interpreter (real loader, real checker, one fresh Interp per
  bench, hltest's execution model) or, with `--native`, through
  `bin/hlc` + gcc. ONE driver source serves BOTH backends: the plan
  constants are baked into the driver as literals, and the wire
  records are ordinary stdout, whose byte-parity between the backends
  is a standing invariant — so with `--fixed-iters` the interpreter
  and the native binary emit the SAME (bench, iters) plan and only the
  clock readings differ, which is exactly what must differ. Before any
  driver runs, a PROBE driver (a main declaring the full effect
  universe, importing the suite) gives the real checker a program to
  accept — a suite is a module and the checker refuses a headless one
  — so the runner reads the checker's OWN computed effects (never a
  re-implementation) for the driver's `uses` clause, and a suite with
  a type error fails once, as a file-level `<check>` result.
- **The measurement is honest about what a backend can take away.**
  The measured loop binds the bench's return value into a type-shaped
  sink (the Stage 32 driver's discipline) that itself escapes through
  an unreachable branch — a backend free to dead-code-eliminate a pure
  unused call would measure nothing, and this one cannot. After the
  samples the driver times ONE batch of the empty harness loop at the
  same size and prints it: the loop cost is inside every sample (as it
  is in criterion), the report SURFACES it (`harness: 1.2 µs/iter`)
  instead of hiding it, and nothing is subtracted — the number a
  backend earns is the number it keeps.
- **The plan is criterion's routine, sized for a self-hosted
  toolchain.** Warmup runs doubling batches until the warmup budget is
  spent; the last (largest) batch estimates the per-iteration cost;
  SAMPLES samples each run about the target sample time (clamped to
  min/max iters). Defaults: 30 samples, 30 ms warmup, 15 ms per
  sample — a bench costs about half a second, not criterion's eight,
  because the Stage-0 interpreter is four orders of magnitude slower
  than the native backend and both must stay practical. Every knob is
  a flag; `--fixed-iters K` replaces the whole routine with a
  deterministic plan (no warmup, K iterations per sample) — the
  differential mode.
- **The wire protocol is line-oriented, with the snapshot stream's
  reserved-prefix discipline.** Three records:
  `__HLBENCH_UNITS__ <bench> <units>` (zero or one),
  `__HLBENCH__ <bench> <iters> <elapsed_ns>` (exactly SAMPLES),
  `__HLBENCH_HARNESS__ <iters> <elapsed_ns>` (exactly one). A line
  STARTING with a prefix must parse exactly; a line merely CONTAINING
  the reserved stem that is not a record is a protocol error (a bench
  that prints look-alikes corrupts the stream — it fails loudly, no
  record is silently dropped); any other output the bench prints is
  skipped, because a benchmark with `uses IO` may print and the
  measurement must survive it. Sample counts and the harness record
  are validated per run — a driver whose plan and output disagree
  fails, it does not average over a shortfall.
- **The statistics are criterion's, seeded and byte-stable.** Each
  sample yields a per-iteration estimate elapsed/iters; the report
  shows the median with a percentile-bootstrap confidence interval
  (the `time:` bracket), the mean with sample standard deviation, the
  median absolute deviation, Tukey-fence outlier counts in criterion's
  four cells (low/high × mild/severe), and — when units are declared —
  the slope-based throughput with its own bootstrap CI. The bootstrap
  is seeded from the bench name (zlib.crc32): the SAME data always
  yields the SAME report bytes, so a `--json` report is diffable and
  the confidence interval is reproducible, not a mood.
- **Baselines make the number comparable across time.** `--save NAME`
  writes one JSON record per measured bench under
  `.hlbench/<suite-stem>/` beside the suite — the raw estimates, the
  sample pairs, the backend, the totals; sorted keys, fixed floats, no
  timestamps, so the file is byte-stable by construction (and
  machine-local by nature — timings are a property of the machine that
  measured them, which is why the directory is a dot-directory and not
  a committed artifact). `--baseline NAME` compares: the relative
  change of the median with a bootstrap CI of the difference and a
  Welch t-test p-value (regularized incomplete beta, Lentz's continued
  fraction — no approximations), classified the way criterion
  classifies it: "No change in performance detected." (p ≥ 0.05),
  "Change within noise threshold.", "Performance has improved." /
  "Performance has regressed." (CI clear of the --noise threshold,
  default 5%). An unrecorded baseline name is refused BEFORE any
  measurement runs (exit 2 — a typo should not cost ten minutes of
  benchmarking); a corrupt record is a failing result naming the file
  (exit 1, the snapshot-store discipline); a baseline recorded with
  the OTHER backend cannot serve this run — interpreter and native
  timings are different instruments, and the refusal says so.
- **The exit-code contract is the runner's honesty**: 0 when every
  selected bench measured (skips allowed and reported with their
  reason), 1 when any bench or file failed (a panicking bench fails
  with its decoded panic, never a b'...' repr), 2 for usage errors
  (no suites, an unrecorded baseline). `--json` writes the machine
  report (config, per-bench estimates, raw samples, change blocks);
  `--list` shows what would run; `-j` parallelizes across suite files
  (default 1 — benches are timing-sensitive, parallelism is for
  throughput, not for quiet numbers). The Stage 32 zero-cost-
  abstractions audit gate — the tool that previously carried the
  hls-bench name — is now `hls-bench-stdlib` (`make
  bench-stdlib` unchanged), and this tool is the user-facing runner
  the roadmap's Stage 124 names.
- **The gate** (`make bench-acceptance`, 8 sections, 84 checks)
  drives the real CLI over the bench lib (`tests/bench_libs/
  arith_bench.hls`) and temp probes: the convention and its refusal
  matrix, the fixed-plan protocol shape (units record, sample count,
  harness record, look-alike rejection, print-noise tolerance, temp
  hygiene), the statistics against hand-computed values (quantiles,
  MAD, the four outlier cells, bootstrap determinism and collapse, the
  slope identity, Welch on constructed vectors), the report layout and
  the full change-classification matrix via crafted baselines, the
  baseline store (byte-stability, pre-flight refusal, corruption,
  cross-backend refusal, compare-then-overwrite), exit codes and the
  CLI matrix (`--json` payload, `-j 2`), the fixed-plan differential
  (the SAME (bench, iters) plan on interpreter and native, units
  equal, native decisively faster, the ok fixture byte-identical), and
  the corpus hygiene (hlfmt-canonical, hllint-clean, boot --check
  green, no temp litter).

### 23.9. `hls-rss` — the RSS-stability verifier

Stage 8 made the runtime garbage-collector-free: every heap object is
reference-counted and freed exactly at scope exit. Stage 125 makes
that claim verified instead of believed: under a steady-state
workload, resident memory must not grow with the amount of work
performed. The before/after page reading that `tests/memcheck/
stress_leak.hls` prints (Stage 8-beta, suite section 3b) is a
two-point check; `tools/hls-rss.hls` (compiled to
bin/hls-rss) is the two-instrument,
statistical version of it, drivable over ANY Halis program.

- **The two instruments.** The TIMELINE is the OS-level truth: the
  workload is compiled natively (bin/hlc + gcc -O2, the exact recipe
  every other gate uses) and launched with its stdout on a pty (glibc
  line-buffers a tty, so each println reaches the parent the moment
  it is written — the alignment the instrument depends on); a ticker
  thread samples `/proc/<pid>/statm` every `--interval` ms for the
  continuous trace (start, end, high-water — the peaks BETWEEN
  markers included), and a reader thread takes its own reading the
  instant it sees a cycle marker — cycle-aligned `(cycle, t, rss)`
  points with no timer skew in the x coordinate. The RETAINED SET is
  the deterministic truth: when the workload cooperates with the
  plan, the tool runs it a second time at the warmup-only cycle
  count and compares what each process still holds at exit through
  the link-time interposer `tools/rss_parts/malloc_balance_wrap.c`
  (`-Wl,--wrap=malloc/calloc/realloc/free`): malloc/calloc/realloc/
  free events are counted (C11 atomics — the runtime spawns real
  pthreads) and the LIVE balance is printed at exit. A leak retains
  an object per cycle, so live grows with the work volume; a clean
  exact-free runtime ends both runs at the same small constant. RSS
  page granularity cannot hide a single retained object from this
  instrument — and the interposer, in turn, cannot see address-space
  effects, which is what the RSS high-water comparison beside it is
  for.
- **The convention** (the established one — no attributes, no
  closures: naming plus data, zero checker or codegen edits): the
  workload is an ordinary Halis program; a CYCLE MARKER is a line it
  prints once per steady-state cycle, `__HLRSS_CYCLE__ <i>` with i
  strictly increasing from 0 (the Stage 119/124 reserved-prefix
  discipline: a record line must parse exactly, a line merely
  CONTAINING `__HLRSS_` that is not a record is a loud protocol
  error, any other output is ordinary and survives); the plan is
  driven through argv[1] — a COOPERATIVE workload reads its cycle
  count from `args().get(1)` with an in-code default when absent. A
  workload that prints no markers at all is analysed against
  wall-clock time instead (a weaker, honestly-labelled mode), and a
  workload that ignores argv gets the timeline verdict with the
  retained instrument skipped and the reason printed — an instrument
  that measured nothing says so.
- **The statistics.** The slope of resident pages against cycle
  index is Theil-Sen — the median of pairwise slopes, robust to the
  page-step jumps an allocator's heap-top growth inserts into an
  otherwise flat trace — with a percentile-bootstrap CI seeded from
  the workload's name (the same data always yields the same
  interval; only the analysis is deterministic, a re-run of the
  workload of course produces new samples). Verdicts per instrument:
  STABLE when the CI lies entirely under `--threshold`
  pages/cycle (default 0.25 — one leaked KiB per cycle, comfortably
  above RSS page noise after the median), LEAK when it lies entirely
  above, INCONCLUSIVE when it straddles (a verifier must be able to
  say "cannot certify", and saying it is a failure for CI). The
  retained instrument is STABLE when the live delta is within
  `--live-slack` (default 0 — the balance is exact) and the
  high-water delta within `--rss-slack` pages (default 256); a live
  delta is a LEAK, a high-water-only breach is INCONCLUSIVE
  (page-level growth with a balanced ledger — not a proven leak, not
  a certification). The composition is the strictest voice: any LEAK
  is LEAK, else any INCONCLUSIVE is INCONCLUSIVE, else STABLE. Exit
  0 certifies; 1 is not-certified (leak, inconclusive, program
  failure, protocol error); 2 is usage/environment.
- **Native only, on purpose.** The GC-free claim is about the runtime
  the compiler EMITS; the Stage-0 interpreter's RSS is the Python
  process's RSS, so the tool has no interpreter mode at all. The
  sampler is `/proc/<pid>/statm` and the interposer needs GNU ld's
  `--wrap` (probed once per run; unsupported -> the retained
  instrument skips itself honestly unless `--malloc-count` forces
  it). The pre-exec fork window (the child is briefly a copy of the
  Python interpreter) never enters the trace: `/proc/<pid>/exe` must
  resolve to the workload binary before a sample is recorded.
- **What the first run of the tool found.** The flagship workload
  (`tests/rss_libs/server_rss.hls`, a JSON request-parse-respond
  loop) LEAKED on its first measurement: 576,000 live objects for a
  250-cycle run. Two pre-existing native-only bug classes were
  found, fixed and pinned in this stage's gate. (1) Seven builtins
  that return FRESH heap values (`join` since Stage 19;
  `sys_hostname`, `read_line`, `proc_child_read`; `env_get`,
  `cwd_get` since Stage 48; `fs_read_dir` since Stage 36) were
  missing from `call_result_fresh`'s whitelist, so every binding of
  their result was emitted as `hl_retain(<fresh>)` and the cleanup
  released only the extra retain — one leaked heap object per call,
  on every loop iteration, through 80+ `join` call sites across the
  stdlib (url, log, io, session, sse, json, ...). The interpreter is
  GC-ed and the differential suite compares output, so nothing could
  see it. (2) The `return` statement path never ran
  `collect_hoist`/`hoist_all` on its value expression (every other
  value-bearing statement kind does), so fresh values consumed in
  borrowed positions inside a return expression leaked — the "{"/"}"
  literals, the inner concat and the join result of
  `json_stringify`'s object branch, four leaked `hl_str` per call.
  And (3), found while re-running the suite: `hoist_all`'s
  single-phase loop (generate a node's expression, then set its
  temp name) admitted an infinite mutual recursion with `gen_expr`
  through nested hoisting passes (a `match` inside a concat inside a
  call argument — the Stage 121 corpus shape — segfaulted the
  native compiler and panicked the interpreter at every release back
  to v0.140.0-alpha). Stage 125's `hoist_all` names every reserved
  node BEFORE generating any of them (two phases, with an in-flight
  guard so a node's own initializer renders its body, never its temp
  name), breaking the cycle structurally.
- **The interposer's own honesty.** `--wrap` intercepts only calls
  from the program's own object files, so an allocation performed
  INSIDE libc (getcwd's buffer, stdio internals) never appears as an
  allocation — but the runtime handing such a buffer back to
  `free()` would appear as an unbalanced free if frees were counted
  blindly (the counting-only draft of the interposer read LIVE =
  -1994 for 2000 `cwd_get()` calls). Only frees of pointers the
  interposer allocated count; the rest pass through uncounted as
  FOREIGN_FREE. And the tracking table is grown through
  `__real_malloc` directly (invisible to the counters, no
  re-entrancy) so the instrument's own footprint stays proportional
  to the LIVE set — the first draft's static 32 MiB table
  hash-spread one pointer per page and added ~7500 resident pages to
  a 250-page program: the verifier spent its run measuring the
  measurement.
- **The gate** (`make rss-acceptance`, 8 sections, 71 checks) drives
  the real CLI over the fixture (`tests/ok/feat_stage125_rss.hls`)
  and the workload libs (`tests/rss_libs/`: `churn_rss.hls` the
  every-heap-shape churn, `server_rss.hls` the JSON request loop,
  `leak_canary.hls` the deliberate leak — the control sample that
  proves the verifier can fail: 64 KiB retained per cycle, an
  in-scope `exit(0)` so the balance sees the payloads, and BOTH
  instruments firing): the convention and refusal matrix, the
  sampler and protocol shape, the statistics against hand-computed
  values, the interposer census (every fresh-result builtin
  balances; cwd_get's libc buffers are FOREIGN_FREE; an in-scope
  exit(0) holds exactly its payloads), the report and `--json`
  layout, the two-run comparison and the honest skips, the
  differential and the leak matrix (churn and server certify
  STABLE, the canary earns LEAK exit 1, the match-in-concat
  hoisting-cycle regression compiles, runs and leaks nothing), and
  the corpus hygiene.

## 24. Safe C FFI

A new `extern "C" { ... }` block declares external C functions. The
checker enforces that every extern fn declares `uses IO` (or `pure`) —
the safe default for FFI is to assume side effects. The interpreter
calls the C function via ctypes.

### 24.1. Syntax

```hls
extern "C" {
    fn abs(n: int) -> int pure
    fn strlen(s: str) -> int uses IO
}
```

### 24.2. Type mapping (interpreter)

| HLS type | ctypes |
|----------|--------|
| `int` | `c_int64` |
| `float` | `c_double` |
| `bool` | `c_bool` |
| `str` | `c_char_p` (null-terminated; caller must ensure no embedded NULs) |
| `void` | no return |
| other | `c_void_p` (opaque pointer) |

### 24.3. `hlbindgen` — C header → HLS extern generator

`bin/hlbindgen` (the full Halis port of the Python years): parses C
function declarations, struct definitions (multi-declarator lines,
nested struct/enum field types, array fields as `list[T]`) and enum
definitions, resolves `#include "..."` through `--include` search
paths, strips the qualifier list (`const`/`volatile`/`restrict`/
`static`/`register`/`inline`/`_Noreturn`/`extern` + the GCC
`__extension__`/`__inline`/`__restrict` spellings), maps C types to
HLS types, and emits the struct/enum definitions plus an
`extern "C" { ... }` block with `uses IO` on every function (`--pure`
FN marks exceptions). `--abi-header PATH` emits the C
ABI-compatibility header: shadow structs with HLS-ABI types,
`_Static_assert` on sizes and `offsetof`, and `__attribute__((used))`
function-pointer definitions that force the linker to resolve every
extern.

### 24.4. Limitations

- Ownership rules across the FFI boundary are not enforced.
- Macro expansion is not performed.
- Variadic declarations are skipped (the `...` token is dropped;
  HLS callers cannot pass varargs).
- Function-pointer parameters synthesize an opaque `int` parameter
  (with a warning).



---

## 25. Concurrency & async

Stage 16 adds multi-core parallelism **with data-race freedom proven by
the type system**. The design principle: *no value may be simultaneously
owned by two threads*. Ownership crosses task boundaries only by
transfer; sharing happens only through channels (the one deliberately
shared, internally synchronized object).

### 25.1. Types & builtins

| Construct | Type | Effect | Meaning |
|-----------|------|--------|---------|
| `chan_new() -> Chan[T]` | builtin | Conc | a fresh, empty channel (contextual typing like `map_new`) |
| `chan_new_bounded(cap: int) -> Chan[T]` | builtin | Conc | a fresh **bounded** channel (v0.29.0-alpha): `send` blocks while `cap` messages are pending (backpressure); a literal `cap < 1` is a compile error, a dynamic one a clean panic |
| `spawn(f, a1..aN) -> Task[R]` | builtin | Conc | start a task running `f(a1..aN)`; `R = f`'s return type (`Task[void]` allowed) |
| `select(list[Chan[T]]) -> int` | builtin | Conc | block until any channel is ready; return its index (list order) |
| `ch.send(v: T) -> void` | method | Conc | enqueue `v` (FIFO; on a bounded channel this BLOCKS while the channel holds `cap` messages) |
| `ch.try_send(v: T) -> bool` | method | Conc | non-blocking enqueue (v0.29.0-alpha): `false` iff a bounded channel is full (the value is NOT enqueued); `true` otherwise |
| `ch.recv() -> T` | method | Conc | block while empty; transfers the message's ownership to the receiver |
| `ch.recv_or(default: T) -> T` | method | Conc | non-blocking recv (v0.29.0-alpha): the pending message if one exists, else `default` (the default never crosses a task boundary) |
| `ch.len() -> int` | method | Conc | pending message count |
| `t.join() -> R` | method | Conc | wait for the task; return its result; **join exactly once** (a second join is a runtime panic) |

`Conc` is a NEW effect, independent of the IO family — a program must
declare `uses Conc` explicitly. Every function without a `uses` clause
stays pure AND **deterministic** (spawn introduces observable scheduling
nondeterminism, which is exactly why it is an effect).

### 25.2. The Send rule set (the Send/Sync equivalent)

A type is **Send** iff its values may cross a task boundary:

- `int`, `float`, `bool`, `str`: Send.
- `Chan[T]`: Send iff T is Send (channels are the sharing primitive).
- **`Task[R]`: NOT Send** — a join handle must stay with its spawner.
- `list[T]` / `map[str, T]` / `tainted[T]`: Send iff the element is.
- struct/enum: Send iff every field/payload type is Send (recursive
  types are handled coinductively).

Passing a non-Send value to `spawn`/`send`/`select` is a compile error.

### 25.3. Data-race freedom (the Stage 16 acceptance criterion)

**A program that tries to share a variable with a task outside a
channel is a COMPILE ERROR.** Concretely, every `spawn(...)` argument
and every `ch.send(...)` value of an owned type must be a *fresh*
expression — a literal, a call result, a composite literal, `clone(x)`
or `take(x)`. A bare variable / field / index read is rejected:

```hls
let s: str = "hello"
spawn(worker, s)        # compile error: cannot share variable 's'
spawn(worker, clone(s)) # OK — the task gets a private deep copy
spawn(worker, take(s))  # OK — ownership transfers; s is moved
```

At runtime the boundary hardens this further: owned values that are not
provably private (`clone(...)` results, str literals) are **deep-copied
at the task/channel boundary**, because a value returned by a user
function may alias a binding still live in the sender's thread (HLS
assignment is reference semantics). The result: no non-atomic refcount
is ever touched by two threads.

The refcount model under concurrency:

| Object | Refcount discipline |
|--------|--------------------|
| `Chan[T]` | **atomic** (channels are shared on purpose — `clone(ch)` shares with +1) |
| `Task[R]` | guarded by the runtime mutex |
| everything else | non-atomic, **single-threaded by construction** (ownership transfer only) |

### 25.4. Runtime semantics

- One global mutex + condition variable guard all channel/task state
  (simple, correct; sharding is future work).
- **Bounded channels (v0.29.0-alpha)**: `chan_new_bounded(cap)` makes
  `send` wait while the channel holds `cap` messages — a dequeue
  broadcasts and wakes the blocked senders, so producers are paced by
  their consumers (backpressure). Unbounded channels never block a
  sender. Every value crossing the boundary still obeys the privacy
  rule of §25.3.
- **Deadlock detection (perfected in v0.29.0-alpha)**: the detector
  fires when every thread that could produce work is blocked (in
  `recv`/`select`/`join` — and now also in a full-channel `send`) AND
  no channel has a progress opportunity: a pending message with a
  receiver waiting on it, or free capacity with a sender waiting on
  it. The waiter counters are what make this sound — a woken-but-not-
  yet-scheduled thread is still counted as blocked (its counter only
  drops after the wait re-acquires the lock), so a naive
  "all blocked = deadlock" test can fire while a consumer's message is
  already pending. The pre-v0.29 guard (`no messages pending
  anywhere`) missed real cycles — e.g. a producer blocked sending to a
  full channel nobody consumes hung forever; the program now halts
  with `panic: deadlock: ...` (exit 101). A thread between two
  operations counts as alive, so the detector cannot fire spuriously.
- **Safe-halt**: a `panic` or `exit()` in ANY task halts the whole
  process (tasks share the process fate).
- `spawn` restrictions (v0.27.0-alpha): the target must be a
  non-generic, non-method, non-extern function. Generic targets: wrap
  them in a non-generic function. (No closures exist in HLS, so `spawn`
  takes a function name plus explicit arguments — there is no implicit
  capture, which is precisely what makes the sharing rule enforceable.)
- Interpreter ↔ native parity: the interpreter uses real Python threads
  with the same global-lock design and the same (waiter-aware)
  deadlock detector, so differential testing holds (all `feat_conc_*`
  tests compare outputs).

### 25.5. Determinism guidance

A channel is FIFO and MPMC. Programs are deterministic when each
channel has a single logical consumer (request/reply pairs, actor
mailboxes, fan-in of results in order). Multiple competing receivers on
one channel introduce message-grab races — legal, but nondeterministic
(and hence un-testable differentially).

### 25.6. Actor model

The idiomatic shared-state pattern: a task + a mailbox channel + an
enum-typed message protocol dispatched with `match` (see
`examples/actor_demo.hls`, `tests/ok/feat_conc_actor.hls`). The actor
owns its state exclusively; the mailbox is the only interface. No
locks exist in the language.

### 25.7. Deliberate scope decisions

| Deferred | Rationale |
|----------|-----------|
| `async`/`await` syntax | without closures, async/await is `spawn`+`join` under another name; the explicit form exists today. Deferred until closures (post-v1.0 discussion). |
| Work-stealing scheduler | `spawn` = one OS thread per task (pthread); scaling is demonstrated by `benchmarks/conc_bench.hls`. A user-level scheduler over the channel primitives is the natural Stage 18+ refinement — the worker-pool shape over a BOUNDED channel (`examples/bounded_chan_demo.hls`) is the idiomatic pattern today. |
| LLVM backend / HLIR | `--emit llvm` / `--emit ir` reject concurrency programs with a clean error (the C backend and interpreter are the Stage 16 deliverables). |
| Spawn of generic fns | wrap in a non-generic fn (clear error message). |

Shipped in v0.29.0-alpha (previously deferred): **bounded channels**
(`chan_new_bounded`, blocking send, backpressure) plus the non-blocking
pair `try_send` / `recv_or`, and the waiter-aware deadlock detector
above. The "capacity limits: future stdlib" note from v0.27.0 is
resolved.

---

## 26. Contracts & formal verification

"Extremely high security" moves from *claimed* to *proven*: functions
declare preconditions (`requires`) and postconditions (`ensures`); the
compiler checks what it can prove, guards what it elides, and the tooling
(`hlprove`, `hlmodel`) turns the contracts into reports, SMT queries, and
exhaustive model checks.

### 26.1. Syntax

Zero or more `requires` clauses followed by zero or more `ensures`
clauses, after the effects clause, before the body:

```hls
fn div(a: int, b: int) -> int
    requires b != 0
{
    return a / b
}

fn add_pos(a: int, b: int) -> int
    requires a >= 0
    requires b >= 0
    ensures result >= a
{
    return a + b
}
```

- Multiple clauses of one kind are combined with `&&`.
- Contract expressions are **pure** and see **only the parameters**
  (plus `result` — the return value — inside `ensures`). Literals,
  arithmetic, comparisons, `len(x)` / `x.len()` and field reads of
  parameters are allowed; calling functions is a compile error.
- `requires` must be `bool`-typed; `ensures` must be `bool`-typed and
  is rejected on `void` functions.
- Extern (FFI) functions may carry `requires` (it documents the C side's
  precondition and is checked at literal call sites).

### 26.2. Static checking (always on)

1. **Validation** — type + purity + scope (above) at definition time.
2. **Call-site constant evaluation** — when every argument is a
   literal, the `requires` is evaluated at compile time; a provably
   FALSE precondition is a **compile error** at the call site
   (`div(10, 0)` never compiles). Unknown (non-literal) arguments
   defer to runtime.

### 26.3. Runtime checking (`--contracts`)

`boot.py --contracts` (interpreter) asserts `requires` at every
contracted fn entry and `ensures` at every return — violations are
clean panics (exit 101). The native backend emits the same entry
assertions under `--contracts`; under `-O fast` it emits them for the
functions that need them (see 26.4).

### 26.4. The interval proof engine & `-O fast`

For every function with a `requires`, the checker seeds integer
interval facts from the conjuncts and propagates them through the body:

- recognised seeds: `x >= k`, `x <= k`, `x > k`, `x < k`, `k <= x`,
  `k >= x`, `x == k`, `x != 0`, `x < s.len()` (symbolic length bound),
  `s.len() >= k` (a MINIMUM LENGTH fact — `s` provably has at least k
  bytes, which proves indices below k in bounds);
- propagation: `let`/`assign` arithmetic (int only), if/else joins
  (interval union), `for i in range(0, K)` with constant K
  (`i in [0, K-1]`), while widening (conservative);
- soundness: variables assigned inside a loop body are widened to TOP
  for that body (loop-carried facts are not assumed).

A check is annotated **PROVEN** only when the interval arithmetic
discharges it exactly:

| Annotation | Meaning | `-O fast` codegen |
|------------|---------|-------------------|
| `ovf_safe` | `a + b` / `a - b` / `a * b` cannot overflow int64 | raw C operator |
| `div_safe` | `a / b` / `a % b`: divisor excludes 0 (and not the INT64_MIN/-1 corner) | raw C operator |
| `bnd_safe` | `xs[i]` / `s.byte_at(i)` / `s.slice(a,b)` provably in bounds | unchecked accessors |

**Elision soundness rule**: a function whose body contains elided
operations ALWAYS emits its `requires` assertion at entry under `-O
fast` — an elided check is only sound when the precondition that proved
it is enforced. The fast path is therefore *guarded* by the proof
obligations, never unconditionally unchecked. Anything the prover
cannot prove keeps its runtime panic check.

Differential testing enforces semantics preservation: every
`feat_contract_*` / `feat_proof_elide` test compares the `-O fast`
native output against the interpreter, byte for byte.

### 26.5. `hlprove` — proof reports, the z3 bridge, invariant suggestions

```
python3 tools/hlprove.py file.hls [--smt] [--z3] [--cvc5]
                                  [--suggest-invariants]
```

- **Default**: per-function proof report — the seeded facts and the
  count of overflow / division / bounds checks proven elidable (the
  same annotations the codegen honours under `-O fast`).
- `--smt`: writes one `.smt2` (QF_LIA; string lengths abstracted to
  Int) per contracted function with two queries: `requires`
  satisfiability (unsat => the contract is vacuous) and
  `requires && !ensures` (unsat => the ensures is implied). This is
  the roadmap's "SMT solver z3 via a bridge GENERATED FROM HLS";
  `--z3` runs external z3 on the files when it is on PATH; `--cvc5`
  (section 53) runs CVC5 on the SAME files instead.
- `--suggest-invariants`: for every loop — exact bounds for const
  `for i in range(a, b)` loops, the while condition as a candidate
  invariant, and the mutated-variable set. The automatic inference
  rule set from the roadmap. (Textual hints only; for solver-VERIFIED
  invariants see `--infer-invariants`, section 51.)

### 26.6. `hlmodel` — exhaustive finite-state model checking

```
bin/hlboot --model file.hls --fn step --invariant is_valid --init State.Start
```

For a transition function `fn step(s: State, e: Event) -> State` over
payload-less enums, the model checker (a mode of the Stage-0
evaluator) enumerates EVERY (state, event) pair and EXECUTES the
function — the full finite domain, no abstraction:

- every transition must terminate without panic;
- `requires`/`ensures` (if declared) are evaluated per pair;
- with `--invariant fn` and `--init Variant`: BFS over the reachable
  state graph verifies the predicate on every reachable state and
  reports dead (unreachable) states.

### 26.7. The acceptance example — `examples/hmac_proven.hls`

An HMAC-style envelope (ipad/opad block construction with a modular
mixer) whose hot path is **fully proven**: under `-O fast` every
integer multiply in the mixer and every byte access in the block
processors is proven overflow-free / in-bounds and elided (verified:
the fast binary and the interpreter produce identical output). The
only branches left in the hot path are the precondition assertions
guarding the elided operations — the panic checks themselves are gone,
exactly the acceptance criterion: *a core crypto module fully proven
by HLS contracts, no panic checks needed*.

### 26.8. Deliberate scope decisions

| Deferred | Rationale |
|----------|-----------|
| Full SMT encoding of function bodies | the bridge encodes contract queries (satisfiability / implication), not whole-program semantics; the built-in interval prover handles body-level elision. |
| Loop invariant PRECISION beyond widening | v0.30.0-alpha closed the first gap (two Kleene rounds + the standard widening operator + a post-fixpoint verification pass, see 26.4); Stage 97 closed the NON-interval half: `hlprove --infer-invariants` discovers modular/relational/overshoot bounds by SMT-checked candidate templates (see 51) — tool-side, z3-verified, codegen untouched. What remains future work is a whole-body SMT encoding (the row above). |
| Contracts on generics | contracts are checked per-declaration; instantiation-specific bounds (generic `requires`) are future work. |

Shipped in v0.30.0-alpha (previously deferred): **`ensures` runtime
checks in native** — the native `--contracts` build now asserts the
postcondition at EVERY return with `result` bound to the returned value
(the interpreter already checked both clauses; the native backend
checked `requires` only). A violated postcondition panics identically
in both implementations (same message, exit 101 — differentially
tested).

### 26.9. v0.30.0-alpha — the proof-engine soundness overhaul

Deep code review found the interval engine could annotate checks as
PROVEN when they were NOT — each a memory-safety hole under `-O fast`
(some confirmed to SIGSEGV or wrap natively). All of the following are
fixed in BOTH engines (boot/proof.py and the hlc.hls mirror), with
differential regressions (`tests/ok/feat_proof_sound_*.hls`):

| Hole | Old behaviour | Fix |
|------|---------------|-----|
| TOP "fits" int64 | `x + y` with unbounded `y` was `ovf_safe` (native UB wrap) | `fits` requires both bounds KNOWN |
| while-condition facts | annotated with loop-ENTRY facts (false `bnd_safe` at loop-modified indices) | conditions annotated with the loop INVARIANT |
| `for i in range(a, b)` | seeded `i` in `[0, count-1]` (both bounds wrong when `a != 0`) | seeds `[a, b-1]`; non-const iterables seed TOP |
| `i <= s.len()` | proved `xs[i]` (the strict/non-strict delta was ignored) | only the strict `<` (delta -1) proves an index; `<=` is a slice-end bound only |
| stale `len() >= k` | survived reassignment of the owner (`xs = [1]` kept `len >= 3`) | every binding write invalidates minlen / symbolic-len / nz facts |
| stale loop facts | `for` never widened post-loop; stale `!= 0` kept `div_safe` after `y = 0` | post-loop joins; nz invalidation on write |
| slice `a <= b` | granted when `a`'s upper bound was unknown | `a <= b` is a PROVEN obligation |
| INT64_MIN / -1 | skipped when the dividend's lower bound was unknown | unbounded-below counts as possibly INT64_MIN |
| symbolic len arithmetic | `x < s.len()` then `x + 1` crashed the compiler (tuple + int) | symbolic bounds collapse to numeric TOP in arithmetic |
| native symbolic route | looked up the wrong map key — never elided (engine divergence) | lookups resolve the index VARIABLE |
| multi-pass staleness | a `True` from an intermediate analysis pass survived the final pass | every verdict is reset each pass |
| internal fact keys | a variable literally named `__nz__`/`__minlen__` crashed the engine | NUL-prefixed / `~ml~` keys (cannot be identifiers) |
| `const_eval` division | int `/` evaluated in floating point (false call-site violations) | C-style truncated division/remainder |
| SMT `/` `%` | encoded with SMT-LIB Euclidean semantics (wrong z3 verdicts) | `cdiv`/`cmod` helpers encode the C-truncated semantics |

The loop analysis itself was upgraded to the standard abstract-
interpretation shape: two Kleene rounds, the widening operator
(growth → infinity, which PREServes e.g. `i >= 0` across `i = i + 1`),
and a post-fixpoint verification pass (any variable whose body outcome
escapes the invariant goes TOP — the verification is what makes a
bounded number of rounds sound).

---

## 27. Stack-frame layout control

Stage 28 introduces three new function attributes for kernel /
bare-metal code that needs precise control over its stack frame:

```hls
#[stack_size(N)]   # assert the fn's frame is <= N bytes (compile error if exceeded)
#[no_red_zone]     # disable the x86-64 red zone (required for interrupt handlers)
#[irq_handler]     # emit an IRET-compatible frame (gcc's __attribute__((interrupt)))
```

### 27.1. Attribute syntax

Attributes use the `#[...]` syntax (modelled on Rust's attributes).
The lexer special-cases `#[` (vs `#` for line comments): when `#`
is followed by `[`, the `#` is emitted as a sym token (followed by
the normal `[` sym); otherwise it remains a line comment as before.

Multiple `#[...]` lists may precede a single `fn` (each accumulates):

```hls
#[no_red_zone]
#[irq_handler, stack_size(256)]
fn handle_irq(frame: IrqFrame) -> void { ... }
```

is equivalent to:

```hls
#[no_red_zone, irq_handler, stack_size(256)]
fn handle_irq(frame: IrqFrame) -> void { ... }
```

Within a single list, items are comma-separated. Each `attr` is one
of:

| Attribute                | Stage | Effect                                              |
|--------------------------|-------|-----------------------------------------------------|
| `#[stack_size(N)]`       | 28    | assert the fn's frame is <= N bytes (compile error) |
| `#[no_red_zone]`        | 28    | disable the x86-64 red zone                          |
| `#[irq_handler]`        | 28    | emit an IRET-compatible frame                        |
| `#[inline(always)]`      | 29    | force inline at every call site                     |
| `#[inline(never)]`       | 29    | forbid inlining at every call site                   |
| `#[hot]`                 | 29    | mark the function hot (overrides PGO)                |
| `#[cold]`                | 29    | mark the function cold (overrides PGO)              |
| `#[tail_call]`           | 31    | assert every recursive call is in verified tail     |
|                          |       | position; the codegen emits a parameter-rebinding   |
|                          |       | goto (constant stack at any recursion depth)        |

Mutual exclusivity (compile error if violated):
- `#[hot]` and `#[cold]` cannot both appear on the same function.
- `#[inline(always)]` and `#[inline(never)]` cannot both appear on
  the same function.
- `#[tail_call]` cannot be combined with `#[irq_handler]` (an
  interrupt frame must return via IRETQ, never jump) or with
  `#[inline(always)]` (a tail-call loop cannot also be inlined at
  every call site). Both conflicts are detected at parse time, in
  either attribute order.

Unknown attribute names raise a clear compile error.

### 27.2. `#[stack_size(N)]` — static frame-size bound

The checker runs a static analysis pass on the function body and
estimates the stack frame size in bytes. The estimate is an UPPER
BOUND: it counts every `let` binding (8 bytes — every HLS type lowers
to a C scalar of 8 bytes: int64_t / double / pointer), every `for`
loop (16 bytes — iter variable + index temp + iterator handle), every
call site (16 bytes — gcc's call-frame overhead: return-address slot
+ caller-saved register spills), plus 32 bytes base overhead (saved
RBP / RBX / alignment). The actual frame is always <= the estimate
because gcc may reuse slots across sibling scopes.

If the estimate exceeds N, the checker raises a compile error:

```
#[stack_size(8)]
fn too_big(x: int) -> int {
    let a: int = x + 1
    let b: int = a + 2
    let c: int = b + 3
    return a + b + c
}
```

```
panic: type error: #[stack_size(8)] violated by function 'too_big':
estimated frame size is 64 bytes (the body declares too many locals or
nests too many call sites for the bound). Reduce locals or raise the
bound. (line 2)
```

This makes `#[stack_size(N)]` a SOUND guarantee: if the estimate <= N
then the emitted assembly's frame is also <= N. The acceptance gate
verifies this by compiling the C source with `-ffreestanding
-mgeneral-regs-only -mno-red-zone` and checking the resulting `.o`
file's stack frame size (a defensive check — the compile error in
the checker is the primary guarantee).

### 27.3. `#[no_red_zone]` — disable the x86-64 red zone

The x86-64 System V ABI reserves a 128-byte "red zone" below RSP that
leaf functions may use without decrementing RSP. The CPU may push an
exception or interrupt frame at any point inside the red zone,
corrupting it — interrupt handlers and signal-handler trampolines
MUST disable the red zone.

The codegen emits `__attribute__((optimize("no-red-zone")))` on the
function signature. gcc accepts this attribute (it emits a `-Wattributes`
warning that the attribute "may be ineffective" — a limitation of
gcc's per-function optimise-attribute machinery; the actual codegen
DOES apply the flag). The acceptance gate compiles with
`-Wno-attributes` to suppress the warning.

When `#[irq_handler]` is also set, the `optimize("no-red-zone")`
attribute is omitted (the interrupt attribute automatically disables
the red zone — IRETQ semantics forbid red-zone use).

### 27.4. `#[irq_handler]` — emit an IRET-compatible frame

The codegen emits `__attribute__((interrupt))` on the function
signature. gcc's x86-64 interrupt attribute makes the function:

1. Save every caller-saved register (RAX, RCX, RDX, RSI, RDI, R8-R11,
   XMM0-15) at function entry.
2. Restore them at function exit.
3. Return via `IRETQ` instead of `RET` (the IRETQ instruction pops
   the saved RIP, CS, RFLAGS, RSP from the stack — the same frame
   the CPU pushed when the interrupt was taken).

The checker validates the function signature:
- The function MUST return `void` (gcc's interrupt attribute
  requires this).
- The function MUST take exactly ONE parameter, and that parameter
  MUST be a pointer-typed HLS value (str / list[T] / map[...] /
  tainted[T]-of-pointer / Chan[T] / Task[T] / any user struct —
  these all lower to C pointers). `int`/`float`/`bool` lower to C
  scalars and are rejected (gcc's interrupt attribute would refuse
  the signature).

```hls
struct IrqFrame {
    vector: int,
    error_code: int,
    rip: int
}

#[no_red_zone, irq_handler, stack_size(256)]
fn handle_irq(frame: IrqFrame) -> void {
    let v: int = frame.vector
    let _ack: int = v  # dead, but proves the frame stays small
}
```

The emitted C signature is:

```c
__attribute__((interrupt)) void usf_handle_irq(IrqFrame* u_frame_p) { ... }
```

### 27.5. Freestanding build environment

The Stage 28 acceptance gate compiles the C source under the
freestanding build environment for kernel code:

```bash
gcc -O2 -Wno-attributes -ffreestanding -mgeneral-regs-only \
    -mno-red-zone -fno-stack-protector -fno-pic -c \
    -o kernel_irq.o kernel_irq.c
```

- `-ffreestanding`: no libc, no `main` required (the program may
  define its own entry point; the interrupt handlers are freestanding
  C functions that the kernel registers).
- `-mgeneral-regs-only`: forbid SSE / MMX / AVX instructions (the
  IRETQ frame doesn't save XMM registers, so the function body must
  not use them). This means the body cannot call libc functions
  (which use SSE); the body must be pure arithmetic + struct field
  access.
- `-mno-red-zone`: disable the red zone for the entire translation
  unit (defensive — the per-function `optimize("no-red-zone")`
  attribute is the primary mechanism).
- `-fno-stack-protector`: no stack canaries (kernel code typically
  uses its own stack-protector scheme).
- `-fno-pic`: position-dependent code (kernel code is loaded at a
  fixed address; PIC adds an indirection that slows interrupt entry).

### 27.6. Acceptance

The Stage 28 acceptance criterion: a kernel's interrupt handler
compiles with `#[irq_handler] #[no_red_zone] #[stack_size(256)]` and
the emitted assembly uses <= 256 bytes of stack.

The acceptance gate (`make stack-acceptance`) verifies:

1. The HLS file parses with all three attributes (via the Stage-0
   evaluator `bin/hlboot` and via the native `bin/hlc`).
2. The C source contains `__attribute__((interrupt))` on the
   `handle_irq` and `handle_irq_minimal` functions.
3. The C source compiles cleanly under the freestanding build
   environment for kernel code.
4. The static stack-size estimate is within the declared bound (no
   `#[stack_size(N)] violated` compile error).

See `examples/kernel_irq_demo.hls` for the full example.

---

## 28. Inline / hot / cold attributes

Stage 29 introduces four new function attributes that give the
programmer explicit control over the optimiser's inline / hot / cold
decisions. These override the PGO-derived heuristics (Stage 19) and
the LTO inliner's budget-based decisions (Stage 20):

```hls
#[inline(always)]   # force inline at every call site
#[inline(never)]    # forbid inlining at every call site
#[hot]              # mark the function hot (overrides PGO)
#[cold]             # mark the function cold (overrides PGO)
```

### 28.1. `#[inline(always)]` — force inline at every call site

The codegen emits `static inline __attribute__((always_inline))` on
the function signature. gcc requires BOTH the `inline` keyword AND
the `__attribute__((always_inline))` attribute for the hint to take
effect (a lone `__attribute__((always_inline))` without `inline`
is silently ignored).

The LTO inliner (`lto_can_inline`) honours `#[inline(always)]` by
bypassing:

1. The per-callee statement budget (`LTO_INLINE_MAX_STMTS`, default
   30, tunable via `--lto-threshold`).
2. The per-program inline-site cap (`LTO_INLINE_MAX_SITES`, default
   100).

The recursion check STAYS (inlining a recursive function would loop
forever), and so does the never-return check.

```hls
#[inline(always)]
fn small_hot_helper(x: int) -> int {
    return x + 1
}
```

Emitted C:

```c
static inline __attribute__((always_inline)) int64_t usf_small_hot_helper(int64_t u_x_p) {
    return u_x_p + 1;
}
```

### 28.2. `#[inline(never)]` — forbid inlining at every call site

The codegen emits `__attribute__((noinline))` on the function
signature. The LTO inliner returns false IMMEDIATELY for
`#[inline(never)]` functions (before any other check). The
`__attribute__((noinline))` is a SECOND layer of defence — gcc will
refuse to inline even if the LTO inliner missed it.

```hls
#[inline(never)]
fn big_rare_path(x: int) -> int {
    let mut s: int = 0
    let mut i: int = 0
    while i < x {
        s = s + i * 2
        i = i + 1
    }
    return s
}
```

Emitted C:

```c
__attribute__((noinline)) int64_t usf_big_rare_path(int64_t u_x_p) {
    int64_t u_s = 0;
    int64_t u_i = 0;
    while (u_i < u_x_p) {
        u_s = u_s + u_i * 2;
        u_i = u_i + 1;
    }
    return u_s;
}
```

### 28.3. `#[hot]` — mark the function hot (overrides PGO)

The codegen emits `__attribute__((hot))` on the function signature.
gcc's hot attribute:

1. Hints gcc to inline-aggressively at every call site (the gcc
   inliner respects the hot attribute as a strong hint).
2. Lays out the function near other hot code (improves I-cache
   locality).
3. Applies hot-path optimisations (more aggressive inlining,
   unrolling, vectorisation).

When `--pgo-use` is active, `#[hot]` OVERRIDES the PGO profile's
hot/cold classification — the user's explicit annotation wins.

```hls
#[hot]
fn hot_loop(n: int) -> int {
    let mut i: int = 0
    let mut s: int = 0
    while i < n {
        s = s + i
        i = i + 1
    }
    return s
}
```

Emitted C:

```c
__attribute__((hot)) int64_t usf_hot_loop(int64_t u_n_p) { ... }
```

`#[hot]` is mutually exclusive with `#[cold]` (compile error if both
appear on the same function).

### 28.4. `#[cold]` — mark the function cold (overrides PGO)

The codegen emits `__attribute__((cold))` on the function signature.
gcc's cold attribute:

1. Lays out the function away from hot code (improving I-cache
   locality of the hot path).
2. Applies cold-path optimisations (smaller code, more sharing
   between cold paths — gcc merges cold paths aggressively).

When `--pgo-use` is active, `#[cold]` OVERRIDES the PGO profile's
hot/cold classification.

```hls
#[cold]
fn cold_path(x: int) -> int {
    if x < 0 {
        return 0
    }
    return x
}
```

Emitted C:

```c
__attribute__((cold)) int64_t usf_cold_path(int64_t u_x_p) { ... }
```

`#[cold]` is mutually exclusive with `#[hot]`.

### 28.5. `--opt-stats` — per-function optimisation-decision report

The new `--opt-stats` CLI flag prints a per-function optimisation-
decision report to stdout after codegen (after the C source is
written to the output file). The report covers:

1. A tally of each annotation kind present in the program
   (`#[inline(always)]`, `#[inline(never)]`, `#[hot]`, `#[cold]`,
   `#[irq_handler]`, `#[no_red_zone]`, `#[stack_size(N)]`).
2. The PGO-derived decisions when no annotation overrides (PGO-derived
   hot, cold, static-inline).
3. The LTO inline stats (sites + distinct callees + bodies dropped)
   when `--lto` is active.
4. A per-function table:

```
=== opt-stats ===
  functions in program          : 5
  #[inline(always)] annotations: 1
  #[inline(never)]  annotations: 1
  #[hot]             annotations: 1
  #[cold]            annotations: 1
  PGO profile: (none loaded; --pgo-use <file> to enable)
  LTO: (disabled; --lto to enable)

  per-function decisions:
    name                          inline      hot/cold    frame                source
    ----                          ------      ---------   -----                ------
    small_hot_helper                ALWAYS       -            -                     annotated
    rare_path                       NEVER        COLD         -                     annotated
    hot_loop                        auto         HOT          -                     annotated
    cold_path                       auto         -            -                     annotated
    main                            auto         -            -                     heuristic
```

Columns:
- **inline**: `ALWAYS` (#[inline(always)]), `NEVER`
  (#[inline(never)]), `PGO-inline` (PGO-derived static-inline hint
  for hot small functions), or `auto` (heuristic — gcc decides).
- **hot/cold**: `HOT` (#[hot]), `COLD` (#[cold]), `PGO-hot`
  (PGO-derived hot), `PGO-cold` (PGO-derived cold), or `-` (none).
- **frame**: the Stage 28 frame attributes (`irq`, `no-red-zone`,
  `stack<=N`) or `-` (none).
- **source**: `annotated` (any Stage 28/29 attribute is set),
  `PGO` (PGO-derived without user annotation), or `heuristic`
  (no annotation, no PGO).

### 28.6. `hllint` L011 — inline-always-large

The new `hllint` rule `L011 inline-always-large` warns when
`#[inline(always)]` is on a function whose body exceeds 50
statements:

```
$ hllint big_inline.hls
big_inline.hls:2: warning [L011] function 'big_inline' has #[inline(always)] but 54 statements (>50 — likely a mistake; consider removing the annotation or using #[hot])
```

The threshold (50 statements) mirrors gcc's `-Winline` warning. The
user's intent is almost certainly to use `#[hot]` (let the optimiser
decide based on the profile) or remove the annotation entirely.

### 28.7. Acceptance

The Stage 29 acceptance criterion: the optimiser's inline decisions
match the annotations 100% (verified via `--opt-stats`).

The acceptance gate (`make inline-acceptance`) verifies:

1. The HLS file parses with all four attributes (`#[inline(always)]`,
   `#[inline(never)]`, `#[hot]`, `#[cold]`).
2. The C source contains the right `__attribute__` on each function
   (always_inline on small_hot_helper, noinline on big_rare_path,
   hot on hot_loop, cold on cold_path).
3. `--opt-stats` prints the per-function table with the right
   decisions (ALWAYS / NEVER / HOT / COLD).
4. `--lto` honours the annotations:
   - `#[inline(always)]` => the function is inlined at every call
     site (0 out-of-line calls in the C source).
   - `#[inline(never)]` => the function is NOT inlined (1+ out-of-
     line calls in the C source).
5. `hllint L011` warns on `#[inline(always)]` > 50 statements.

See `examples/inline_attrs_demo.hls` for the full example.

---

## 29. Boxed-vs-stack layout analysis

Stage 30 introduces **escape analysis** for `list[T]` bindings: a
list that does not escape its creating function is allocated on the
C **stack** as a typed array — zero heap objects, zero refcount
traffic — while a list that does escape keeps the ordinary
reference-counted heap layout ("boxed"). The analysis is automatic
(no annotation needed) and *proven*: the checker classifies every
use of every candidate binding, and a binding is stack-allocated
only when every use is **borrow-safe**.

```hls
fn fib_loop(n: int) -> int {
    #[stack]                        # force the stack layout (checked!)
    let window: list[int] = [0, 1]  # capacity 2, fixed at compile time
    let mut i: int = 0
    while i < n {
        let next: int = window.get(0) + window.get(1)
        window.set(0, window.get(1))
        window.set(1, next)
        i = i + 1
    }
    return window.get(0)            # zero heap objects in this loop
}
```

### 29.1. Candidates

A `let` binding is a layout candidate when ALL of these hold:

1. The type is `list[int]`, `list[float]` or `list[bool]`
   (primitive elements — no per-element refcounting).
2. The initialiser is a NON-EMPTY list literal (the capacity is
   fixed at compile time by the literal length).
3. The enclosing function is non-generic (generic instantiations
   are generated under mangled keys; layout there would be
   instantiation-dependent — a documented Stage 30 limitation).

`mut` bindings are eligible (reassignment is classified as an
escape, see 29.2).

### 29.2. Borrow-safe uses vs escapes

Every occurrence of a candidate binding is classified by the
checker:

**Borrow-safe (the list itself stays in the frame):**

| Use | Example |
|-----|---------|
| `.get(i)` / `.set(i, v)` / `.len()` receiver | `window.get(0)` |
| index base (read or write) | `xs[1]`, `xs[i] = v` |
| for-in iterable | `for v: int in xs { ... }` |

Note the receiver of `.get()` is safe even when the RESULT escapes:
`sum(xs.get(0))` passes an int copy, not the list.

**Escapes (the binding keeps the heap layout):** return value, call
argument, method argument, user-method receiver, struct literal
field, list/map literal element, `clone`/`take`/`drop` argument,
assignment source, operator operand (`xs == ys`), match scrutinee,
whole-binding reassignment (`xs = ...`), and `push`/`pop` receivers
(a fixed-capacity array cannot grow or shrink).

### 29.3. `#[stack]` — force the stack layout (the proof)

`#[stack]` (placed directly before the `let` statement) forces the
stack layout. The checker then REQUIRES the escape analysis to
succeed — any escaping use is a compile error naming the class and
line:

```
#[stack] violated: 'xs' escapes its creating frame — return value
(line 42). A stack-allocated value can NEVER outlive the function
that created it: remove the escaping use or drop the attribute.
```

`push`/`pop` on a `#[stack]` list, non-primitive element types
(`list[str]`), non-literal initialisers, empty literals and generic
enclosing functions are all rejected with precise messages. This is
the roadmap's soundness guarantee, enforced by BOTH the self-hosted
checker and the Stage-0 boot checker.

### 29.4. `#[boxed]` — force the heap layout

`#[boxed]` opts the binding out of the automatic analysis: it keeps
the ordinary reference-counted heap layout even when escape-free
(e.g. when the list will later be returned or grown by design).
`#[stack]` and `#[boxed]` are mutually exclusive. Both are
**let-binding attributes** — placing them before a `fn` (or a fn
attribute such as `#[inline]` before a `let`) is a parse error with
a message pointing at the correct position.

### 29.5. Generated C

A stack-allocated binding becomes a typed array in the creating
frame, with elements emitted as separate sequenced assignments
(preserving the interpreter's left-to-right evaluation and panic
order):

```c
int64_t u_window[2];
u_window[0] = 0;
u_window[1] = 1;
```

`.get`/`.set`/`.len`/`xs[i]`/for-in lower to bounds-checked typed
accessors (`hlc_sg_i64`, `hlc_ss_i64`, `hlc_sg_f64`, ... — emitted
once per program) whose panic message is IDENTICAL to the boxed
runtime's (`"array access out of bounds"`), so the two layouts are
observably indistinguishable: the differential suite (interpreter ↔
native) stays byte-identical, including under `--lto`, `-O fast`,
`--pgo-generate` and `--pgo-use`. Under LTO, inlined callee bodies
fall back to the heap layout (layout keys are per source function).

### 29.6. `--opt-stats` layout report

`--opt-stats` (Stage 29) gains a layout section: a summary
(stack-allocated / boxed / heap-escape / heap-push / tracked) and a
per-binding decision table:

```
list layout decisions (Stage 30):
  binding                              layout     cap   reason
  ------                              ------     ---   ------
  fib_stack::window                     stack      2      #[stack] forced (escape-free)
  poly_eval::coeffs                     stack      3      escape-free (auto)
  make_table::xs                        heap       3      escapes: return value (line 62)
  boxed_demo::xs                        boxed      3      #[boxed] forced heap layout
```

`make layout-report F=<file.hls>` prints it.

### 29.7. Acceptance

The Stage 30 acceptance criterion: `examples/fibonacci.hls`'s inner
loop allocates zero heap objects. The gate
(`make escape-acceptance`) verifies:

1. The C source lays the `#[stack]` window out as a frame array
   (`int64_t u_window[2]`), and `usf_fib_loop` / `usf_spin_fib`
   contain zero `hl_list_new` calls.
2. The deterministic malloc-count gate: the workload spins the
   inner loop 20,000 times; with the stack layout the program
   performs a CONSTANT ≤128 heap allocations total (measured: 90 —
   startup + prints only), while the `#[boxed]` twin of the same
   program performs 1,280,234 — proving both the zero-allocation
   claim and that the counter catches heap traffic.
3. `valgrind --tool=massif` runs too when valgrind is installed
   (the roadmap's literal wording); the malloc interposer is its
   exact-count equivalent where valgrind is absent.
4. Interpreter and native outputs are byte-identical (the layout is
   unobservable).

See `examples/stack_layout_demo.hls` for the full example and
`examples/fibonacci.hls` for the acceptance target.

## 30. Verified tail-call optimisation

`#[tail_call]` on a function asserts that every recursive call to it
is in VERIFIED tail position. "Verified" is a concrete, mechanical
claim — the compiler proves two properties and then lowers the
recursion to a jump that is sound BY CONSTRUCTION:

```hls
#[tail_call]
fn fib_tail(n: int, a: int, b: int) -> int {
    if n == 0 {
        return a
    }
    return fib_tail(n - 1, b, (a + b) % 1000000007)
}
```

### 30.1. The two verified properties

**Position.** Every self-call must be the ENTIRE return expression
(`return f(...)`), never nested inside an operator, an argument, a
`let` binding or a discarded expression statement. Anything else is
a compile error naming the line:

```
#[tail_call]
fn f(n: int) -> int {
    return f(n - 1) + 1        # NOT tail: the result feeds an operator
}
```

```
panic: type error: #[tail_call] violated: the recursive call to 'f'
at line 3 is not in tail position — every recursive call must be the
entire return expression (`return f(...)`) (line 3)
```

**No cleanup.** Nothing needing release may be created between the
(transformed) call and the function entry. The codegen lowers the
tail call to a `goto` back to the function entry; a `goto` skips
every `__attribute__((cleanup))` variable declared in the body — so
the verifier PROVES the body cannot contain one:

- every parameter, the return type and every `let` binding must be
  `int` / `float` / `bool` (never refcounted);
- every expression in the body must be primitive-typed. The ONE
  exception: a string LITERAL passed directly to `panic` / `print` /
  `println` — consume-builtins in both backends (the argument is
  transferred and released by the callee, never hoisted into a
  cleanup temp, never bound).

```hls
#[tail_call]
fn f(n: int) -> int {
    let s: str = "x"          # REJECTED: refcounted binding
    return f(n - 1)
}
```

```
panic: type error: #[tail_call] violated: 'f' cannot bind non-primitive
values — `let s: str` at line 3. A refcounted binding would need
release at the loop jump, which the verified transform forbids (keep
the body to int / float / bool) (line 3)
```

### 30.2. Scope restrictions (compile errors)

- the function must be a plain `fn` — not generic (the codegen emits
  per-instantiation bodies; the loop keying is per source fn), not a
  method (`self` is a refcounted receiver);
- no `requires` / `ensures` contracts (the postcondition check would
  interpose cleanup between the tail call and the jump);
- the return type must be `int` / `float` / `bool` (the loop feeds a
  value back; `void` has nothing to feed);
- `#[tail_call]` + `#[irq_handler]` or `#[inline(always)]` are
  mutually exclusive (parse-time, either attribute order);
- the function must actually call itself (a `#[tail_call]` fn with
  zero self-calls is a pointless assertion — compile error).

### 30.3. The native transform (C backend)

`gen_fn_body` emits a label after the parameter locals:

```c
int64_t usf_fib_tail(int64_t u_n_p, int64_t u_a_p, int64_t u_b_p) {
    int64_t u_n = u_n_p;
    int64_t u_a = u_a_p;
    int64_t u_b = u_b_p;
hl_tail_restart:;
    if ((u_n == 0)) {
        return u_a;
    }
    {
        int64_t hlc_tc_1 = hl_sub_i64(u_n, 1);      /* args first,  */
        int64_t hlc_tc_2 = u_b;                     /* left->right  */
        int64_t hlc_tc_3 = hl_mod_i64(hl_add_i64(u_a, u_b), 1000000007);
        u_n = hlc_tc_1;                             /* then rebind  */
        u_a = hlc_tc_2;
        u_b = hlc_tc_3;
        goto hl_tail_restart;                       /* a jmp, not   */
    }                                               /* a call       */
}
```

The argument expressions are evaluated into fresh temps FIRST (a
call's exact evaluation order — side effects and panics happen in
source order), then the parameter locals are rebound (plain copies:
no refcounts, no aliasing — the verifier guarantees it), then the
jump. The frame never grows: `fib_tail(1_000_000)` uses the same
stack as `fib_tail(1)`.

PGO / LTO interactions:
- the PGO entry counter sits BEFORE the label, so it counts real
  function entries (one per call, not one per loop iteration);
- `lto_can_inline` never inlines a `#[tail_call]` fn: the label
  would be duplicated across inline clones, and the constant-stack
  loop would become call machinery again. Every call site stays
  out-of-line, which also keeps `lto_calls[key] >= 1`, so phase-B
  DCE can never drop the standalone body containing the loop.

### 30.4. The interpreter mirror (trampoline)

The Stage-0 interpreter implements the same transform as a
trampoline: a verified tail `return f(...)` raises `TailCallSig`
carrying the evaluated arguments; `call_fn` rebinds the parameters
and re-runs the body in the SAME Python frame. `fib_tail(1_000_000)`
needs zero Python recursion (no `RecursionError`). The current-fn
key lives on the same thread-local storage as the panic `line`
number (task threads get it lazily — concurrency is unaffected).

### 30.5. `--opt-stats`

```
#[tail_call]       annotations: 1 (verified sites: 1, stack O(1))
...
  verified tail calls (Stage 31):
    name                          sites   params  ret      stack
    ----                          -----   ------  ---      -----
    fib_tail                       1      3       int      constant
```

`make tail-report F=<file.hls>` prints it.

### 30.6. Acceptance

The Stage 31 acceptance criterion: `examples/fibonacci.hls` rewritten
with `#[tail_call]` runs `fib(1_000_000)` without stack overflow. The
gate (`make tail-acceptance`) verifies:

1. The C source contains the loop label and the parameter-rebinding
   `goto`, and `usf_fib_tail`'s body contains ZERO recursive calls
   (the tail call is a jmp, not a call).
2. Native `fib_tail(1_000_000)` equals the value computed
   independently (Python fast-doubling): 918091266 (mod 1e9+7).
3. The same 1M-deep run succeeds under `ulimit -s 1024` — a 1 MB
   stack. A 1M-deep real call chain at ~48 bytes/frame would need
   ~48 MB; the loop fits in kilobytes. This PROVES the stack usage is
   constant regardless of recursion depth.
4. The interpreter runs the same depth with no `RecursionError`
   (the trampoline), producing byte-identical output (differential).

See `examples/fibonacci.hls` for the acceptance target and
`tests/ok/feat_stage31_tail.hls` for the feature matrix (multiple
tail sites, float / bool accumulators, a `while` loop coexisting
with the tail loop, a panic-literal guard, 50,000-deep runs through
both backends).

---

## 31. Freestanding mode

`#![freestanding]` turns the whole program into a freestanding crate:
no libc, no OS calls, no `std`, entry `_start`. This is the first
stage of Phase VI (OS development foundation) — the language gains
the capabilities OS authors need, while the hosted language is
unchanged.

```hls
#![freestanding]

fn fib(n: int) -> int {
    if n < 2 {
        return n
    }
    return fib(n - 1) + fib(n - 2)
}

fn main() -> int {
    return fib(10)   # the exit code IS the output (no I/O exists here)
}
```

### 31.1. The three boundaries (all enforced statically)

**Module boundary.** `import "std.*"` is rejected — only `core.*`
(Stage 78) and relative imports are allowed. Rationale: every
`std` module may assume a host; `core` modules are audited to
assume nothing.

**Host boundary.** `extern "C"` / `extern "js"` blocks are rejected —
freestanding code cannot call into a host that does not exist.

**Capability boundary.** Any `uses` clause is rejected — every
function must be pure. Effectful builtins (`println`, `read_file`,
`clock_ms`, `rand_int`, `spawn`, ...) are additionally unreachable:
without a declared capability the existing subset test rejects
every call site.

### 31.2. The float-library denylist

The freestanding C prelude provides no snprintf, no strtod, no
libm — so the builtins that lower to them are rejected at check
time (in BOTH compilers, with the same message):

- the 24 libm-backed `math_*` builtins (`math_sin` … `math_lgamma`);
- `float(s: str)`, `str.to_float()`, `str(float)`, `float.to_str()`;
- `float % float` (lowers to `fmod`).

Everything else float stays available: `+ - * /`, comparisons,
`int`↔`float` casts, `float.to_int()`, `int.to_str()` (hand-rolled
`%lld`, exact for every int64), and the four predicates
`math_isnan` / `math_isinf` / `math_isfinite` / `math_signbit`
(exact bit tests in the prelude, no libm).

### 31.3. The freestanding runtime contract

The C backend emits a freestanding translation unit instead of the
hosted one:

- **Headers:** only `<stdint.h>`, `<stdbool.h>`, `<stddef.h>` (all
  freestanding per C11 §4). No `<stdio.h>`, no `<stdlib.h>`, no
  `<pthread.h>`.
- **Heap:** a static 1 MiB bump arena backs `malloc`/`calloc`/
  `realloc` (`free` is a no-op). Allocation sizes ride in an 8-byte
  header so `realloc` copies the old contents; OOM and size
  overflow trap. Reclamation is deferred to `core.alloc`
  (Stage 79) — a freestanding program that outgrows 1 MiB today
  must be restructured, loudly (a trap) rather than silently.
- **Panics:** `hl_die` / `hl_die_at` / `hl_panic` trap
  (`__builtin_trap`) — there is no stderr and no `exit(101)`
  without an OS. Stage 81 (`#[panic_handler]`) makes this
  user-overridable.
- **Entry:** `void _start(void)` calls the HLS `main`, then exits
  via a raw syscall (x86-64: `rax=60`; AArch64: `x8=93`; RISC-V:
  `a7=93`; other arches trap after main returns).
- **Link recipe:** `gcc -O2 -ffreestanding -nostdlib
  -ffunction-sections -fno-stack-protector -Wl,--gc-sections`.
  Section garbage-collection drops the dead hosted-only runtime
  functions (file IO, sockets, pthreads, libm wrappers) before
  undefined-symbol resolution — only the reached pure functions
  must resolve, and they do via the prelude.

`--pgo-generate` is rejected in freestanding mode (no
atexit/file-IO for the profile).

### 31.4. Attribute rules (shared with §32)

- `#![freestanding]` / `#![no_std]` are the only crate attributes.
  Unknown names, duplicates, and placement after any item are
  compile errors (in both compilers, byte-identical messages
  modulo formatting).
- Crate attributes are honoured ONLY from the entry file — a
  dependency declaring one is rejected.
- `#![freestanding]` implies `#![no_std]`.

`boot.py --audit` reports the crate mode (`std` /
`#![no_std]` / `#![freestanding]`).

---

## 32. `no_std` + the `core` module family

`#![no_std]` disables `std` exactly like `#![freestanding]`, but
keeps hosted libc: the C backend still emits `main` and links
normally. It is the mode for programs that must not DEPEND on the
hosted standard library (kernels, bootloaders, UEFI apps link this
form) while still running on a host for testing.

```hls
#![no_std]

import "core.option"
import "core.result"

fn parse_port(s: str) -> Result[int, str] {
    let r: Result[int, str] = parse_int(s)
    if result_is_err(r) {
        return Result.Err(result_unwrap_err(r))
    }
    return Result.Ok(result_unwrap(r))
}

fn main() -> int {
    return result_unwrap_or(parse_port("8080"), 1)
}
```

### 32.1. The `core` modules

| Module | Contents |
|--------|----------|
| `core.option` | `enum Option[T]` + `option_unwrap` / `unwrap_or` / `is_some` / `is_none` |
| `core.result` | `enum Result[T, E]` + `unwrap` / `unwrap_or` / `unwrap_err` / `is_ok` / `is_err` + `parse_int` (no-panic integer parsing) |
| `core.iter` | `struct ListIter[T]` + `list_iter` / `iter_next` / `iter_has_next` / `iter_remaining` / `iter_count` / `iter_sum_int` |
| `core.clone` | `clone_list_of` / `clone_some` / `clone_map_of` + the `clone_of` method convention |
| `core.eq` | `eq_list_int` / `eq_list_str` / `eq_list_bool` / `eq_option_int` / `eq_option_str` / `eq_map_str_int` + the `eq_of` method convention |

Every module is pure HLS (`no_std`-clean: no `uses`, no `std`
imports, no `extern`). `core.iter` imports only `core.option`;
`core.clone` / `core.eq` import only `core.option`.

### 32.2. Conventions, not yet traits

HLS has no trait dispatch yet (`trait` is still reserved) and
generic `impl` blocks are not supported yet — so `Iterator`,
`Clone` and `Eq` ship as documented conventions over free generic
functions and concrete methods (the same "monomorphic helpers"
convention `std.tui` uses for `Widget`):

- **Iterator:** an iterator is a struct holding its cursor;
  `iter_next` yields `Option[T]` (`None` = exhausted).
- **Clone:** a type with value-copy semantics provides
  `fn clone_of(self: T) -> T` on its concrete struct.
- **Eq:** a comparable type provides
  `fn eq_of(self: T, other: T) -> bool`. Generic `==` on a type
  parameter is rejected (a `T` may not support comparison), hence
  the concrete `eq_*` helpers.

When dispatch arrives, each convention maps to a trait unchanged
in spirit.

### 32.3. `core` vs `std` duality

`core.option` / `core.result` and `std.option` / `std.result`
declare DIFFERENT `Option` / `Result` types (HLS has no re-export
mechanism) with intentionally identical APIs — porting is a
one-line import change, except `float_parse` (absent from
`core.result`: `str→float` has no freestanding lowering, §31.2).
Never import both spellings into one program (duplicate-type
error, by design — the boundary must stay visible).

`float %`, `str(float)`, `float.to_str()`, `str.to_float()` and
the 24 libm builtins are rejected in `#![freestanding]` mode
(§31.2) but ALLOWED in `#![no_std]` mode (libc is present).


## 33. `core.alloc` — the Alloc protocol

`core.alloc` is the pluggable allocator protocol. The roadmap's
signature is `trait Alloc { fn alloc(layout: Layout) ->
Result[Ptr, AllocError]; fn dealloc(ptr: Ptr, layout: Layout) ->
void; }`. HLS has no trait dispatch yet (§32.2), so the protocol
ships as FREE functions per concrete allocator type — the same
"monomorphic helpers" convention `core.iter` / `core.clone` /
`core.eq` already use. When `impl` blocks gain type parameters,
each `<type>_alloc` below becomes `impl <Type> { fn alloc(...) }`
unchanged in spirit.

The module is pure HLS, `no_std`-clean: imports only
`core.option` + `core.result`, no `uses`, no `extern`, no
`std.*`. It is importable from `#![no_std]` and `#![freestanding]`
crates identically (no resolver changes — the `core.` prefix is
already uniform since Stage 78).

```hls
#![no_std]

import "core.alloc"
import "core.result"

fn main() -> int {
    let a: BumpAlloc = bump_new(128)
    let l: Layout = result_unwrap(layout_new(16, 8))
    let p1: int = result_unwrap(bump_alloc(a, l))  # 0
    let p2: int = result_unwrap(bump_alloc(a, l))  # 16
    bump_reset(a)                                  # reclaim all
    if bump_used(a) != 0 { return 1 }
    if bump_peak(a) != 32 { return 2 }             # preserved
    return 0
}
```

### 33.1. The Alloc protocol surface

| Type | Role |
|------|------|
| `struct Layout { size, align }` | allocation request (size in bytes, alignment in bytes — a positive power of two ≤ 4096) |
| `enum AllocError { OutOfMemory, BadLayout, DoubleFree, OutOfRange }` | the error set |
| `struct BumpAlloc { capacity, offset, peak, allocations }` | fast, monotonic, no individual reclaim |
| `struct PoolAlloc { block_size, block_count, free_list, in_use, allocations, peak }` | fixed-size block pool with LIFO free list + O(1) double-free detection |
| `struct NullAlloc { _marker }` | sentinel: always `Err(OutOfMemory)` (the placeholder field is required by the grammar) |
| `struct AllocStats { bytes_alloc, bytes_dealloc, allocations, deallocations, peak }` | accounting helper (NOT an allocator) |

Layout helpers: `layout_new` (validates), `layout_for_words`
(convenience for 8-byte-aligned int64/pointer slots),
`layout_pad_to` (the stride the bump allocator advances),
`layout_align_up` (rounds any int up to an alignment),
`layout_resize` (grows the size in place), `layout_size` /
`layout_align` (accessors), `layout_is_power_of_two` (the
validator primitive).

BumpAlloc: `bump_new(capacity)` constructs, `bump_alloc(a, l)`
returns the aligned offset (the cursor rounds up to `l.align`
before recording, then advances by the padded size),
`bump_dealloc` is a no-op (Ok(0) for protocol parity),
`bump_reset` reclaims the whole region in one shot,
`bump_peak` and `bump_allocations` survive the reset (high-water
mark + count across cycles), `bump_full` reports capacity
exhaustion.

PoolAlloc: `pool_new(block_size, count)` initialises the free
list so the FIRST allocation returns offset 0 (then
`block_size`, `2*block_size`, ...), `pool_alloc` pops a block
offset from the free list, `pool_dealloc` validates the offset
is in range, block-aligned, and currently live (else
`Err(OutOfRange)` / `Err(DoubleFree)`) and returns it to the
free list. Layout-size-larger-than-block and
align-larger-than-block requests return `Err(OutOfMemory)`.

NullAlloc: `null_alloc_new()` constructs the sentinel,
`null_alloc_alloc` always returns `Err(OutOfMemory)`,
`null_alloc_dealloc` always returns `Err(OutOfRange)`. The
sentinel is the verifier's hook for Stage 91 (verified
interrupt-safety): an IRQ handler takes a `NullAlloc` and the
checker rejects any code path that calls `*_alloc` on it
(because the result is always `Err` and the user must match).

AllocStats: `stats_record_alloc(size)` updates the cumulative
counter, increments the allocation count, and bumps the peak
if the current in-use byte count exceeds it.
`stats_record_dealloc(size)` updates the cumulative
deallocation counter; the peak is NOT lowered (it records the
high-water mark). `stats_current` is `bytes_alloc -
bytes_dealloc` (a negative value is a leak indicator).

### 33.2. On "pointers"

HLS has no raw pointer type yet. The `int` returned by `*_alloc`
is a LOGICAL ADDRESS — a byte offset into a backing region the
user owns (typically a `list[int]` sized to the allocator's
capacity, or a side table indexed by the returned offset). The
allocator is a pure bookkeeping abstraction: it hands out
offsets, tracks which are live, and (for reclaiming allocators)
returns them on `*_dealloc`. The soundness invariants (no
use-after-free, no double-free) are enforced at the allocator
level, not the pointer level. A future stage adds `Ptr[T]`
raw-pointer types once the verifier can prove the lifetime
invariants; until then, the logical-address contract is the
same one a kernel's pre-paging bump allocator honours.

### 33.3. On `void` dealloc

The roadmap's signature is `fn dealloc(...) -> void`. This
module returns `Result[int, AllocError]` from `*_dealloc`
instead, because the pool allocator can DETECT a double-free or
an out-of-range pointer at dealloc time — silently dropping
that information would be a soundness hole (a kernel that
double-frees a page frame must panic, not continue). The
`Ok(0)` success value mirrors the `void` return; users who
don't care about the error case can `let _ = pool_dealloc(a,
ptr, l)` and ignore it.

### 33.4. Bit operations via builtins, not operators

HLS has no bitwise operators (`&`, `|`, `^`, `~`, `<<`, `>>`)
in its grammar (the language core treats `int` as a
mathematical int64 with checked arithmetic only, §7). The
`layout_is_power_of_two` and `layout_align_up` helpers use the
`int_and` and `int_not` builtins, which compile to a single C
operation (no libc required — they are pure and
freestanding-safe). The bit trick
`n > 0 && int_and(n, n - 1) == 0` works because a power of two
in two's complement has exactly one bit set; subtracting 1
clears that bit and sets all the lower ones, so AND-ing the two
yields zero.

### 33.5. Runtime integration (future)

The roadmap's promise is that `core` uses the user-supplied
allocator for `list[T]` and `map[K, V]`. This is a LATER stage:
it requires a `global_alloc` registration that the language
cannot express yet without traits or a `register_alloc`
builtin. What `core.alloc` PROVES here is that the protocol
itself composes — any user-defined data structure that takes
an allocator can swap bump / pool / null behind the same call
sites. The `examples/alloc_demo.hls` "request router" (a
`BumpAlloc`-backed scratch scope + a `PoolAlloc`-backed route
table with LIFO recycle and double-free detection) is the shape
of the future: user-owned data structures that compose with
any allocator.

## 34. `core.mem` — the physical-page allocator + page tables

`core.mem` is the memory-management substrate: the two structures
every kernel builds before it can map its first virtual byte. The
module is pure HLS — 95 functions, 3 structs (`FrameAlloc`,
`PageTable`, `AddressSpace`), 1 enum (`MemError`), importing only
`core.option` + `core.result` — so it is `no_std`-clean and
importable from `#![freestanding]` crates identically. As with
`core.alloc` (§33), the module is a faithful BOOKKEEPING MODEL: it
performs the same arithmetic, validation and accounting as the
hardware, but never dereferences an address (HLS has no raw
pointers yet). The `AddressSpace.tables` pool stands in for the
direct map a real kernel uses to touch its own page tables —
`space_table_index(space, base)` finds a table by the physical
address of its frame.

### 34.1. Page geometry and canonical addresses

`mem_page_size()` is 4096, `mem_huge_page_size()` is 2 MiB (the
coverage of one full PT, 512 pages), and the helpers
`mem_is_page_aligned` / `mem_is_huge_aligned` /
`mem_page_align_up` / `mem_page_count` /
`mem_pages_to_bytes` express the usual arithmetic. Alignment is a
LOW-BIT property: high-half canonical virtual addresses are
negative int64s (the kernel text base `0xFFFFFFFF80000000` is
`-2147483648` as an int64) and are legitimately page-aligned, so
the alignment helpers mask bits without a sign check. Callers that
handle PHYSICAL addresses add the explicit `>= 0` check
(`frame_new`, `pte_new`).

The virtual-address decomposition follows x86-64 four-level paging:
`vaddr_pml4_index` / `vaddr_pdpt_index` / `vaddr_pd_index` /
`vaddr_pt_index` extract the four 9-bit index fields with the
LOGICAL right shift `int_shr` (which operates on the unsigned bit
pattern, so negative high-half addresses decompose correctly), and
`vaddr_page_offset` / `vaddr_huge_offset` extract the 12- and
21-bit in-page offsets. `vaddr_is_canonical` implements the full
canonical-form rule — bits 63..48 must equal bit 47 — with one
arithmetic shift: `int_sar(v, 47)` is `0` for the low half, `-1`
for the high half, and neither for an address in the 2^47 canonical
hole. Every mapping entry point rejects non-canonical addresses
exactly where the CPU would raise.

### 34.2. The PTE format

Entries use the real x86-64 layout: flag bits 0..8 (PRESENT,
WRITABLE, USER, PWT, PCD, ACCESSED, DIRTY, HUGE/PS, GLOBAL), the
physical (or next-table) address in bits 12..51 — the full 52-bit
architectural physical address width, enforced by `pte_new` against
`pte_addr_limit()` — and NO_EXECUTE in bit 63. Because bit 63 is
the sign bit of an int64, `pte_flag_no_execute()` is INT64_MIN and
every NX-carrying entry is a NEGATIVE int64; the accessors treat
entries as unsigned bit patterns (`int_and` / `int_shr`), so NX
round-trips on both backends. Two consequences are tested
explicitly (§34.5): `pte_address` is a pure mask (addresses are
stored unshifted, low 12 bits zero by the alignment rule), and no
internal walk may use a negative-entry sentinel (see §34.4).

HLS has no module-level constants, so each flag is a pure function
(`pte_flag_present()`, `pte_flag_writable()`, ...) — the same
convention `std.bits` uses for `bits_pow2`. `pte_new(paddr, flags)`
validates alignment, the 2^52 limit, and that `flags` stays inside
`pte_flags_known_mask()` (bits 0..8 plus 63), returning
`MemError.BadAlignment` / `OutOfRange` / `BadFlags` respectively.
`pte_set_flags` / `pte_clear_flags` compose and strip flags without
touching the address field.

### 34.3. FrameAlloc — the physical-page allocator

A bitmap allocator over ONE physical region
`[base, base + frame_count * 4096)`; `used[i]` is true while frame
i is allocated or reserved. The policies are deterministic (and
therefore differential-testable):

- `frame_alloc_one` — first-fit scan from frame 0.
- `frame_alloc_run(count)` — first-fit CONTIGUOUS free run
  (DMA-style adjacency).
- `frame_alloc_huge` — first-fit 512-frame run whose PHYSICAL
  ADDRESS is 2-MiB aligned. The alignment that matters is the
  address, not the frame index: with a region base of 0x100000 the
  first candidate is frame index 256, because the CPU requires the
  huge-page physical base itself to be 2-MiB aligned. This is where
  `core/alloc.hls`'s Stage 80 note ("larger alignments belong to
  huge pages") lands.
- `frame_free(addr, count)` — every failure mode is a distinct
  kernel bug: `BadRange` (count <= 0), `BadAlignment`
  (misaligned address), `OutOfRange` (outside the region or
  crossing its end), `DoubleFree` (any frame in the run already
  free).
- `frame_reserve(addr, count)` — marks firmware/ACPI/MMIO holes in
  use before any allocation; double reservations fail with
  `InUse`. Reservations raise `peak` (they pin real memory) but not
  `allocations`.

The accounting mirrors `core.alloc`'s `AllocStats`:
`allocations`/`frees` count successful operations, `peak` records
the high-water mark of used frames.

### 34.4. AddressSpace — the 4-level walk

`PageTable` is 512 int64 entries plus the physical `base` of its
frame; `AddressSpace` holds the root PML4 (registered by
`space_new(root_base)`) and the pool `tables: list[PageTable]`.
The pool is the model's direct map: walks resolve a child pointer
by looking up `pte_address(entry)` in the pool.

`space_map(fa, space, vaddr, paddr, pages, flags)` maps 4-KiB
pages, creating intermediate tables on demand — the same
walk-and-create a kernel's early boot mapper performs, with the
table frames allocated FROM the FrameAlloc so the caller sees the
true cost of the map (`frame_used_count` after a fresh-region map
is root + 3 tables). The install has two passes, and the
difference is the safety story:

1. **Prepare** — validate every page (canonical, no present leaf,
   no huge leaf in the way) and COUNT the missing intermediate
   tables exactly. Because pages advance sequentially, the table
   keys `(a)`, `(a,b)`, `(a,b,c)` are lexicographically
   non-decreasing, so each key can only repeat contiguously —
   counting "on key change, if absent" counts every missing table
   exactly once, and a missing ancestor automatically cascades
   into the descendant counts (the walk only reports levels whose
   ancestors are present).
2. **Install** — re-walk and create (`space_ensure_table`), then
   write leaves as `pte_new(paddr + i*4096, flags | PRESENT)`.

If the counted tables exceed `frame_free_count(fa)`, the map fails
with `OutOfFrames` BEFORE pass two touches anything: **failure is
atomic** — an OOM map leaves the address space and the allocator
exactly as they started (probed explicitly by the acceptance
suite). Intermediate tables are linked PRESENT|WRITABLE (plus USER
when the leaf flags request user access — stripping the user bit
mid-path would fault at the missing level) and never NX.

`space_translate(space, vaddr) -> Option[int]` is the pure lookup:
physical address including the in-page or in-huge-page offset, or
`None` when any level is absent. One model subtlety: the walk's
out-pattern keeps leaf presence in a SEPARATE slot
(`found[4]`) because a "-1 means absent" sentinel would be
indistinguishable from a legitimate leaf carrying NX (negative
entry) — table bases are physical and non-negative, so the
sentinel stays safe for them. `space_unmap` /
`space_unmap_huge` are strictly paired with their map APIs
(crossing small/huge is `NotMapped`), zero entries Linux-style,
and keep table frames allocated (reclaiming them needs the
Stage 82+ lifetime story). `space_protect` re-flags existing small
leaves (mprotect semantics: address preserved, flags rebuilt,
PRESENT forced) — the W^X primitive. `mem_identity_map` and
`mem_map_bytes` wrap `space_map` for the two boot idioms
(virtual == physical, and byte-sized regions rounded up to whole
pages).

### 34.5. What the tests prove

`tests/ok/feat_stage80_mem.hls` runs 161 numbered assertions on the
interpreter AND as a native binary (hosted and `-nostdlib` — the
exit codes must match, per the differential convention):
canonical-hole rejection at ±2^47, the KT decompose
(PML4[511]/PDPT[510]), flag-bit values including NX as INT64_MIN,
double-free and reservation misuse detection, first-fit reuse of a
freed frame, huge-frame address alignment against a shifted region
base, the atomic-OOM invariant, translate/unmap/protect round
trips, and huge-page offsets. `examples/mem_demo.hls` composes the
whole surface into a boot story — claim region, reserve the
firmware hole, identity-map the low kernel, higher-half read-only
text, direct-map W^X data window, a 2-MiB device window, lockdown
— and asserts the final accounting: 1 reserved + 1 root + 9 table
frames + 512 huge = 523 frames used, 4 maps, 1 unmap, 0 failures.
## 35. `core.panic` + `#[panic_handler]`

Stage 81 gives kernels their panic strategy: what runs when
everything else has failed. It has two halves — a pure-HLS library
(`core/panic.hls`: `PanicInfo`, `PanicAction`, `PanicLog`,
`panic_check`) and a language hook (the `#[panic_handler]`
function attribute) that routes every runtime panic through
user code before the default action. The module is `no_std`-clean
(zero imports — only the core language) and importable from
`#![freestanding]` crates identically.

```hls
#[panic_handler]
fn panic_handler(msg: str) -> void uses IO {
    println("kernel panic: " + msg)   # hosted: log over IO
}

fn main() -> int uses IO {
    let _: int = panic("demo fault")  # handler runs, then exit 101
    return 0
}
```

### 35.1. The handler contract

`#[panic_handler]` marks the program's single panic handler:

- Exactly one per program (a duplicate is a compile error naming
  both functions — the native hook is a single function pointer).
- A top-level, non-generic, non-extern `fn` with exactly one `str`
  parameter (the panic message) returning `void`. Methods,
  generics, wrong arity, non-`str` parameters and non-`void`
  returns are all compile errors, in both compilers with
  byte-identical messages modulo formatting.
- `#[panic_handler]` and `#[irq_handler]` are mutually exclusive
  (a handler must return normally; an interrupt frame returns via
  IRETQ).
- Effects are governed by the crate mode, not by Stage 81: a
  hosted handler may declare `uses IO` / `uses Exit` (log the
  fault, choose the halt action); a `#![no_std]` /
  `#![freestanding]` handler is effect-free by the existing mode
  bans and records into a `PanicLog`.

Invocation: the handler runs ONCE per panic with the panic
message, then the default action still proceeds (hosted: report
on stderr + `exit(101)`; freestanding: `__builtin_trap`). A
handler that wants a different halt action calls `exit(code)`
itself (hosted) — the exit propagates and wins. The handler
receives the bare message in every mode (uniform across hosted /
freestanding, so the same handler observes the same input on both
backends); the source location stays in the default report.

### 35.2. Reentrancy and ownership

Two hazards, both closed:

- **Reentrancy.** The handler runs while the runtime is already
  mid-panic (the allocator may be broken). A nested panic inside
  the handler — including OOM while wrapping the message — falls
  straight through to the default action instead of recursing
  (native: the `hl_in_panic` guard, raised BEFORE the message is
  wrapped; interpreter: the `_in_panic_hook` flag with the same
  discipline). A buggy handler can never mask the original fault.
- **Ownership.** The compiled handler takes ownership of its `str`
  parameter (cleanup attribute releases it on return). The native
  hook therefore always passes a COPY (`hl_str_from(msg->data,
  msg->len)`); the caller's string — which the default report
  prints afterwards — is untouched. (The interpreter needs no
  copy: Python strings are garbage-collected.)

Background-task panics (stream combinators on worker threads)
bypass the hook and halt directly, like interrupts arriving in a
context the handler cannot own. The LLVM and wasm backends keep
the default action in this stage; the override wires the C
backend (native + freestanding).

### 35.3. The `core.panic` surface

| Item | Role |
|------|------|
| `struct PanicInfo { message, file, line }` | the fault report (empty `file` or non-positive `line` = no location; negative lines rejected) |
| `panic_format(info)` | renders `"msg (at file:line)"` with a location, else the bare message |
| `enum PanicAction { Trap, Exit, Reboot }` | the halt policy, with `panic_action_name` + `panic_action_code` (Trap/Exit → 101, Reboot → 0 so a supervisor restarts the image) |
| `panic_default_code()` | 101 — the runtime's default halt code |
| `struct PanicLog { entries, capacity, dropped }` | bounded post-mortem ring: full pushes evict the oldest (FIFO) and count the loss in `dropped`; OOB reads panic; `panic_log_clear` keeps the capacity |
| `panic_check(cond, msg)` | the invariant helper (`if !cond { panic(msg) }`) |

Under `--lto` the handler is rooted explicitly (`lto_reachable`):
it is only ever reached via the `hl_panic_hook` pointer, which
the checker's call graph cannot see — without the root, phase A
would drop the body of a handler that is never called directly.
The entry points (`_start` / `main`) arm the hook before any user
code runs; programs without a handler leave it NULL and behave
exactly as before.

### 35.4. What the tests prove

`tests/ok/feat_stage81_panic.hls` runs 58 numbered assertions on
the interpreter AND as a native binary (hosted and `-nostdlib`):
info geometry, format strings, action codes, log eviction order,
drop counting, clear-and-reuse, and the passing side of
`panic_check` — plus the attribute itself (an effect-free handler
the checker accepts and both backends wire). `make
panic-acceptance` (7 sections) proves the firing paths:
interpreter and native binaries print the handler marker BEFORE
the default report (exit 101), an `exit(42)` handler wins on both
backends, a nested handler panic still reports the original fault,
and the three fail programs (`dup`, `bad_sig`, `bad_ret`) are
rejected by boot AND the self-hosted checker with the same
`panic_handler` message.

## 36. Deterministic stack size + guard pages

Stage 82 gives kernels their stack discipline: how big the stack is,
why it cannot grow, and what happens when a task touches the page
below it. It has three halves — a pure-HLS library (`core/stack.hls`)
that models the region a kernel sets up, a language guarantee (the
`#![stack_size(N)]` crate attribute) that makes the whole program's
worst-case stack chain a checked fact, and a runtime wiring (the C
backend's task stacks) that pins real thread stacks to a
deterministic size with a real guard page. The module is
import-free — zero `core.*` dependencies, like `core/panic.hls` — so
it is importable from `#![no_std]` and `#![freestanding]` crates
identically, and its guard failures panic through the Stage 81 path
(a `#[panic_handler]` observes a guard hit like any other fault).

```hls
#![stack_size(4096)]   # the whole-program budget, verified statically

import "core.stack"

fn main() -> int uses IO {
    # Plan a task stack from the workload: 64-byte worst frame,
    # depth 1, one page of slack, one guard page, top at 1 MiB.
    let cfg: StackConfig = stack_plan_new(64, 1, 1, 1048576)
    println("usable: " + stack_usable_bytes(cfg).to_str())
    let last: int = stack_probe(cfg, stack_usable_bytes(cfg))  # ok
    let _: int = stack_probe(cfg, stack_usable_bytes(cfg) + 1) # guard page hit
    return 0
}
```

### 36.1. The static budget: `#![stack_size(N)]`

The crate-level attribute (parsed only at the top of the entry
file, at most once, like `#![freestanding]`/`#![no_std]`) declares
the program's deterministic stack budget in bytes. The checker —
both compilers, with byte-identical messages — then proves it:

- **Frame estimate.** Every function's worst-case frame is a
  conservative upper bound on what gcc can emit for the
  type-correct source: 32 bytes of base overhead, 8 bytes per
  parameter and per `let` slot, 16 bytes per call site (caller-saved
  spills + return address), 16 bytes per `for` loop — the same
  estimator the per-fn `#[stack_size(N)]` attribute (section 27)
  has used since Stage 28. `asm!` operands are not modeled
  (register-resident per the ABI).
- **Call graph.** The analysis walks the same edges the effects
  fixpoint consumes: user functions and methods, plus the synthetic
  `@default.<Struct>` nodes whose default expressions evaluate
  inside the constructing frame (their own cost is 0, their callees
  continue the chain). Extern functions contribute 0 — the C
  callee's stack is the C world's business; the caller's 16-byte
  call-site term already covers the transition. Generic functions
  keep one node per declared key: every type lowers to an 8-byte
  scalar, so a frame never depends on the substitution.
- **Recursion is rejected.** A cycle in the call graph means the
  chain depth depends on the input — no static budget can bound it,
  so any cycle is a compile error naming the cycle
  (`a -> b -> a`). `#[tail_call]` fns compile to loops, but the
  budget is a plain-call analysis: a tail-recursive fn still forms a
  cycle here. Bound the recursion or drop the budget.
- **The worst chain must fit.** The longest chain (memoized DFS,
  sorted iteration so the reported path is deterministic — the
  bootstrap self-compilation must stay byte-identical) is compared
  against N; over-budget programs name the chain and the excess.
  `--audit` (boot) and the `-O` stats report (hlc) print the
  verified worst chain for the crate.

Because the estimator is an upper bound, `estimate <= chain <= N`
is transitive: the compiled program's stack use is bounded by N on
every execution path that terminates. That is what "deterministic
stack size" means here — the same source always allocates the same
stack, and no input can push it further.

Per-fn `#[stack_size(N)]` validation is now enforced by BOTH
compilers. Stage 28 shipped it native-only; boot parsed the
attribute and silently ignored the bound (a program boot accepted,
hlc rejected). Stage 82 ports the estimator to the boot checker and
closes the gap.

### 36.2. The `core.stack` surface

| Item | Role |
|------|------|
| `stack_page_size()` / `stack_page_align` / `stack_page_align_up` / `stack_pages_for` | the 4-KiB page arithmetic (negative inputs panic — there is no aligned form of a negative address) |
| `struct StackConfig { top, size, guard_pages }` | the region picture: page-aligned usable bytes growing down from `top`, guard pages below; `stack_config_new` validates all three invariants (positive aligned size, ≥ 1 guard page, aligned top high enough) |
| `stack_usable_bytes` / `stack_guard_bytes` / `stack_total_footprint` / `stack_bottom` / `stack_guard_base` | the geometry (guard base = the lowest mapped address) |
| `enum StackFault { None, GuardPage, BadOffset }` | the probe verdict, with `stack_fault_name` (serial logs) and `stack_fault_code` (0/1/2, declaration order — enums are matched, not compared) |
| `stack_offset_valid` / `stack_classify_offset` | the non-panicking classification (offset in [1..size] usable; size < offset ≤ size + guard = the guard page) |
| `stack_probe` / `stack_try_probe` | the write model: the address, or the guard-page panic ("stack overflow: guard page hit at offset N"); the try form returns -1 instead of panicking |
| `stack_remaining` / `stack_has_overflow` | the high-water predicates (remaining refuses offsets past the region) |
| `stack_frame_cost` / `stack_chain_bytes` / `stack_max_depth` / `stack_chain_fits` | the cost model, mirroring the checker's estimator constants exactly, so plans and proofs agree |
| `stack_plan_new` | workload → config: chain + one unconditional slack page (interrupt frames, ABI padding), rounded to pages |
| `stack_canary_value` / `stack_canary_ok` | the 0x5A5A..A5 canary (6510615555426900570): a disturbed slot is caught before the corrupted value matters |

The probe functions are the software twin of the MMU: a write at
`top - offset` is classified the same way hardware classifies the
address, and the guard verdict panics with the message a fault
handler would print — routed through the Stage 81 panic path, so a
`#[panic_handler]` sees "stack overflow: guard page hit at offset N"
like any other kernel fault.

### 36.3. The runtime: deterministic task stacks + a real guard page

In the C backend, every spawned task thread (`spawn`,
`async_spawn`, `async_spawn_stream`, `async_spawn_take`,
`stream_merge`) is created through `hl_thread_start`, which pins
`pthread_attr_setstacksize` to `HL_TASK_STACK_BYTES` (1 MiB usable)
and `pthread_attr_setguardsize` to `HL_TASK_GUARD_BYTES` (4 KiB) —
glibc maps the guard PROT_NONE, so the first overflowing write takes
a fault on the guard instead of silently corrupting whatever mapping
the allocator placed next to the stack. Two properties fall out:

- **Determinism.** The glibc default stack varies with
  `ulimit -s`, the ABI, and the machine; N tasks now occupy exactly
  N × (1 MiB + 4 KiB) of stack on every host, so task memory
  footprint is reproducible.
- **Containment.** An overflow is a fault at a known address (the
  guard page), not a write into a neighbor — the runtime twin of
  the `stack_probe` contract, and the same shape a kernel gives an
  IRQ stack.

A task whose Halis-level crate passed `#![stack_size(N)]` for
N ≤ 1 MiB cannot reach the guard through HLS code (its worst chain
is proven smaller than the budget, which is smaller than the
stack); the guard therefore guards against the things the static
analysis does not model — a C-library call's internal recursion,
an FFI callee's frames, a broken `asm!` block. On hosted x86-64
Linux the runtime also installs a fault handler: a kernel-raised fault
within 64 KiB of the faulting thread's stack pointer — the stack's end,
whether the guard page or the main thread's stack limit — becomes the
§11 `panic: stack overflow`, exit 101, and any other fault is handed
back to the previous disposition. The handler runs on an alternate
signal stack: a static block for the main thread, and for each task a
32 KiB block taken from a process-wide free list at task entry and
returned at task exit, so the task stack keeps its full
`HL_TASK_STACK_BYTES`.
The freestanding
backend keeps the Stage 77 `__builtin_trap` panic semantics: the
bootloader owns the boot stack, and placing a task's guard pages is
exactly the kernel work `core.stack` lets its author plan.

### 36.4. What the tests prove

`tests/ok/feat_stage82_stack.hls` runs 69 numbered assertions on the
interpreter AND as a native binary (hosted and `-nostdlib`): page
arithmetic, config geometry + the passing side of every validation,
offset classification (including the boundaries 1 / size / size+1 /
guard end), probes and predicates, the frame-cost and chain math,
planning (including depth 0), fault names + codes, the canary pair,
and a stack plan feeding a Stage 81 `PanicLog`. `make
stackguard-acceptance` (7 sections) proves the enforcement paths:
the hosted demo hits the guard on both backends (marker, exit 101),
the ok-test is clean in `no_std` / `freestanding` / bare-hosted
modes, `--audit` reports the verified worst chain, the three fail
programs (over-budget, recursion cycle, per-fn frame bound) are
rejected by boot AND the self-hosted checker with the same messages,
and a spawn-using program's emitted C carries
`hl_thread_start` / `HL_TASK_STACK_BYTES` /
`pthread_attr_setguardsize` (the guard, really there).

## 37. Inline-asm register constraints: clobber, input, output

Stage 83 makes every `asm!` register binding honest. Stage 27 shipped
the four operand forms (`in` / `out` / `inout` / `late_out`) and the
option list; what it did NOT own was the register file. A named
register was a string that mostly translated to a GCC constraint
letter, sub-registers were accepted and silently widened, `r8`–`r15`
reached GCC as an invalid constraint string, floats lowered to the
general-purpose class, and there was no way to say which registers an
asm block destroys beyond the blanket `cc`/`memory` defaults. Kernels
are written at exactly this boundary — a syscall stub that forgets
`rcx`/`r11` is a miscompile the linker will never catch — so the
register file is now a checked fact, enforced identically by both
compilers, and modelled as a pure-HLS library (`core/asm.hls`) that
kernel build tooling can query at plan time.

### 37.1. The language: explicit clobbers + exact register bindings

The `clobber(...)` clause joins the operand list (anywhere in it,
like `options`, at most once per `asm!`):

```hls
# The x86-64 write(1, buf, n) syscall, register-exact:
let mut ret: int = 1                  # SYS_write, seeded into rax
asm!("syscall",
     in("rdi") fd, in("rsi") buf_addr, in("rdx") n,
     inout("rax") ret,
     clobber("rcx", "r11"),           # the syscall instruction's destroys
     options(nomem))                  # "cc" stays: syscall rewrites RFLAGS
```

The rules, each a compile error with the same message from both
compilers:

- **A named register binds exactly that register.** `int` and `bool`
  operands require a 64-bit general-purpose name (`rax`..`r15`);
  `in("eax") x` is rejected — `asm! register 'eax' is 32-bit; an int
  operand needs a 64-bit register — use 'rax'` — instead of silently
  widening to GCC's `a` class (which binds RAX for a 64-bit operand,
  so the source lied about the hardware). `float` operands require
  SSE: the bare `reg` class lowers to the `x` class, or a specific
  `xmm0..xmm15` name pins the register. x87/MMX classes (`f`, `t`,
  `u`, `y`) and GP classes for floats, SSE names/classes for ints,
  and integer-immediate classes for float immediates are all rejected
  with the class named.
- **The compiler owns `rsp` and `rbp`.** Neither the stack pointer
  nor the frame pointer — in any spelling (`esp`, `sp`, `spl`, `ebp`,
  `bp`, `bpl`) — can be bound to an operand or named as a clobber.
  An asm block that moves `rsp` must restore it before falling
  through; declaring the clobber is a lie the compiler would believe
  at the cost of every stack reference it emits.
- **One register, one operand.** Two operands bound to the same
  physical register are rejected — GCC would conflate them into one
  allocation slot and the template would read/write a single
  register while the source named two values.
- **The clobber list may not overlap a bound operand.** A clobber
  entry says "this register is destroyed and holds nothing of
  yours"; rebinding it as an input would read a destroyed value, as
  an output would be overwritten. The analysis runs on physical
  identity (rax/eax/ax/al/ah are one register — deliberately
  conservative, `al`+`ah` overlaps too) and on the six fixed
  single-register GCC letters (`a`/`b`/`c`/`d`/`S`/`D` →
  rax/rbx/rcx/rdx/rsi/rdi). The message quotes the operand:
  `asm! clobber 'rax' overlaps operand 0 (in "rax") — a clobbered
  register cannot also be bound to an operand`.
- **The list itself must be well-formed.** Every entry is a full
  64-bit GP or SSE name (narrow spellings are rejected — GCC treats
  a sub-register clobber as clobbering the whole register and newer
  GCC rejects the narrow form), duplicates are rejected (exact or
  alias), and `cc`/`memory` are banned outright: flag and memory
  effects are controlled by `options(preserves_flags)` /
  `options(nomem)`, the default list always contains both, so an
  explicit entry is either redundant or contradictory. (Banning them
  also kills a real miscompile shape: `clobber("memory")` without
  `nomem` emitted `"memory", "memory"`.)

### 37.2. The lowering: local register variables

Three operand shapes cannot be expressed as a GCC constraint letter,
and all three now lower through GCC **local register variables**:

- `r8`–`r15`: GCC has no single-letter constraint for the extended
  registers (Stage 27 passed the string `"r8"` into the constraint
  position, which GCC rejects as an unknown constraint — extended
  registers were unusable).
- Pinned `xmm0..xmm15`: floats bound to a specific SSE register.
- Every `bool` operand bound to a named register: the C `bool` is
  one byte wide, so the letter path (`"a"` with a bool operand)
  would bind AL — the byte form — instead of the named 64-bit
  register.

The emitted shape:

```c
register int64_t hl_asm_r_1 __asm__("r10") = (int64_t)(u_a);
__asm__ __volatile__("add %1, %0" : "+r"(hl_asm_r_1) : "r"(hl_asm_r_7) : "cc", "rcx");
u_a = hl_asm_r_1;    /* writeback — automatic, any lvalue form */
```

Outputs write back through ident lvalues (`x = t;`), field lvalues
(the base expression is materialised once into a C temp so a call in
the base cannot double-evaluate), and list-index lvalues — the typed
stack-list setter (`hlc_ss_*`) for stack-allocated lists, which also
fixes the Stage 27 index path panicking on
"stack-allocated list used as a value", and `hl_list_set` + boxing
otherwise. Bool writebacks convert (`u_hit = (t != 0);`).

### 37.3. The `core.asm` surface

| Item | Role |
|------|------|
| `asm64_gp_regs()` / `asm64_sse_regs()` | the 16 GP names in canonical order, the 16 SSE names |
| `asm_reg_width(name)` | 8/16/32/64 for every x86-64 spelling (`r9d` = 32, `ah` = 8), 0 for unknown names |
| `asm_reg_base(name)` | physical identity: `"eax"` → `"rax"`, `"r9d"` → `"r9"`, `"ah"` → `"rax"`, `""` for non-registers |
| `asm_regs_overlap(a, b)` | same physical register (conservative: `al`+`ah` overlaps) |
| `asm_valid_clobber(name)` | a full 64-bit GP/SSE name; never sp/bp; never `cc`/`memory` (option-controlled) |
| `enum AsmFault { None, BadName, SubRegister, StackPointer, FramePointer, DuplicateClobber, OverlapsOperand, ReservedClobber }` | the validator's verdict, with `asm_fault_name`/`asm_fault_code` (the core.stack convention) |
| `asm_clobber_fault(cs)` / `asm_operand_conflict(reg, cs)` | the compiler's clobber rules as a pure query — first fault wins in the compiler's check order; the conflict lookup returns the offending entry |
| `asm_sysv_arg_reg(n)` / `asm_sysv_ret_reg()` / `asm_sysv_fp_ret_reg()` | the SysV call ABI: rdi rsi rdx rcx r8 r9; rax; xmm0 |
| `asm_syscall_arg_reg(n)` | the syscall ABI — argument 4 is **r10**, not rcx (rcx is destroyed by the instruction) |
| `asm_syscall_clobbers()` | `["rcx", "r11"]` — the architecture-defined destroys of `syscall` |
| `asm_caller_saved()` / `asm_callee_saved()` | the preservation sets (9 / 6 registers) |
| `asm_regs_to_save(used)` | what an ISR/trampoline stub must push (callee-saved ∩ used, deterministic order) |
| `asm_scratch_reg(avoid)` | the first caller-saved GP register not spoken for — the safe scratch for a stub whose clobbers are fixed |
| `asm_check_invariants()` | a boot-time self-test of the whole module (0 = self-consistent) |

The module is import-free — zero `core.*` dependencies, like
`core/stack.hls` — so it is importable from `#![no_std]` and
`#![freestanding]` crates identically. It exists so the register
facts the compiler enforces are queryable where kernels plan:
a test can assert a stub's clobber list equals
`asm_syscall_clobbers()` before the kernel ever boots.

### 37.4. What the tests prove

`tests/ok/feat_stage83_asmreg.hls` runs 67 numbered assertions on
the interpreter AND as a native binary (hosted and `-nostdlib`):
width and base lookup for every spelling class, overlap analysis,
the SSE classification, the clobber validator (every fault plus the
clean list), operand conflicts, the SysV-vs-syscall ABI tables
(including the rcx→r10 argument-4 move), the preservation sets, the
stub helpers, and the module self-check — while declaring (never
executing) asm blocks with clobber lists, 64-bit names, an extended
register, a pinned XMM operand and a bool through a named register.
`make asmreg-acceptance` (7 sections) proves the enforcement paths:
valid syscall-shaped/xmm/bool programs are accepted by both
checkers; every diagnostic class (width, SSE/GP mismatch, x87,
immediate-float, sp/bp, operand overlap, alias duplicate, stack-
pointer clobber, sub-register clobber, reserved `cc`/`memory`,
double clause, non-string entry) fires with its exact message from
boot AND the self-hosted compiler; the demo compiles `-Werror`,
runs `DEMO OK` with the register-variable lowering visible in the
emitted C (`__asm__("r10")`, `"+a"` on the syscall stub, explicit
clobber lists); and `--audit` reports every `core.asm` function
pure. Bootstrap self-compilation remains byte-identical.

---

## 38. Linker-script integration + custom sections

A kernel is not just code: it is a *placement*. The boot stub has to
sit where the firmware will jump, the hot ISR path wants its own cache
line, the device window must be non-executable, and the image needs a
`.bss` the loader knows to zero. The Halis C backend already emits
`__attribute__((section(...)))`; Stage 84 lets a Halis program *say
so*, and — the part that actually matters — proves the linker will
honour it.

### 38.1. `#[section("NAME")]` and `#[align(N)]`

```halis
#![freestanding]
#![link_script("link.ld")]

#[section(".text.boot_stub")]
#[align(4096)]
fn boot_stub() -> int { ... }          # the firmware jumps here

#[section(".text.isr_stub")]
fn isr_stub(frame: list[int]) -> void { ... }   # IRET-compatible

#[section(".device.rng")]
fn rng_read() -> int { ... }            # mapped NX, page-aligned
```

The lowering is one C attribute, on the prototype and the definition:

```c
__attribute__((aligned(4096))) __attribute__((section(".text.boot_stub"), used)) int64_t usf_boot_stub(void);
```

`used` is load-bearing, not decoration. A function parked in a section
of its own is usually one nothing in the image *calls* yet — a boot
stub, a trap handler, a cold path only hardware reaches — and
`--gc-sections` (which every freestanding link in this repo uses)
would drop exactly the code the author went out of their way to place.

**The name rules.** A section name is 1..=64 bytes; the first byte is
`.`, `_` or a letter; the rest are letters, digits, `.`, `_`, `$`; `..`
is rejected; and the six compiler-owned output sections (`.text`,
`.rodata`, `.data`, `.bss`, `.halis.metadata`, `.halis.sections`) may
not be named. The character class is deliberately tiny: it makes the
name safe to splice into a C string literal — no quote, no backslash,
no newline, no control byte — and safe to hand to a linker as an
input-section wildcard. A digit may not lead, because `0text` reads as
a linker expression rather than a section name.

**The alignment rules.** `#[align(N)]` takes a power of two in
`1..=65536`, once per function. gcc's `aligned` attribute silently
*rounds* a non-power-of-two up, so accepting one would place the
function at an alignment the author never asked for. The rule is
stated, not approximated.

**Conflicts.** `#[section]` and `#[inline(always)]` are mutually
exclusive in either order — an always-inlined function emits no body to
place. A second `#[section]` or a second `#[align]` on one function is
a merge mistake, not a second placement. The argument must be a string
*LITERAL*: the linker needs the name long before any runtime value
exists, so a computed name is meaningless rather than merely
unsupported at run time.

### 38.2. `#![link_script("link.ld")]` — and what it proves

Naming the script turns two silent failures into compile errors:

1. **A section the script never places.** `ld` treats the function as
   an orphan input section, parks it at an address the author never
   asked for, or — with `--gc-sections` and no `KEEP` — drops it.
2. **A script that is not there**, or has no `SECTIONS` block, so the
   whole `-T script` link silently does not happen.

The path resolves relative to the *entry file's* directory, not the
process cwd. The compiler reads the script at check time, extracts
every output-section name and every input-section pattern inside its
`SECTIONS` block, and requires each `#[section]` to be covered under
GNU ld's matching rule: a pattern ending in `*` matches by **prefix**,
anything else matches exactly. So `KEEP(*(.text .text.*))` covers
`.text.boot_stub` and `.text.isr_stub`; an output section named
`.device` covers `.device` but not `.device.rng`.

```halis
#[section(".elsewhere.thing")] on function 'elsewhere' is not placed
by the linker script place.ld — the linker would discard the function.
Add an output section that matches it (e.g. `.elsewhere.thing : {
KEEP(*(.elsewhere.thing)) }`).
```

Without `#![link_script]` the attribute is still emitted and a
`#[section]` still works — the placement is simply gcc's default
script's, not yours. `--audit` says which of the two you have.

### 38.3. The `core.section` module

The rules above, plus the layout arithmetic, as values a kernel author
can call at build time (`core/section.hls`, pure, `no_std`- and
freestanding-clean):

| Surface | What it answers |
|---|---|
| `section_check` / `section_check_why` | the `#[section]` name verdict, as a stable `SectionFault` lattice (None/Empty/TooLong/BadStart/BadChar/DoubleDot/Reserved) — the compilers reject the same inputs with the same reasons |
| `section_align_ok` | the `#[align(N)]` rule |
| `section_kind` + `section_kind_{has_bytes,writable,executable}` | what a name implies about page flags: `.text.boot` is executable and never writable; `.bss` occupies a real VMA but contributes no file bytes |
| `parse_link_script` | the output sections of a script, in order, with their `ALIGN`, `(NOLOAD)`, pinned address and input patterns |
| `script_covers` / `script_placed_patterns` | which output section swallows a given input section |
| `layout_image` | the placement solver: honour `ALIGN`, jump to a pinned `. = addr`, advance the counter, and return `Err(Overlap)` when two sections claim the same bytes |
| `layout_load_end` / `layout_file_bytes` | what the image costs, versus where the loadable part ends |
| `layout_contains` / `layout_section_at` | "is this pointer inside my image, and in which section" — the check a kernel makes before honouring one a bootloader handed it |
| `layout_render` | an `ld -Map`-shaped report |

Two properties worth stating. First, a `NOLOAD` section may share
bytes with its neighbour on purpose — a guard page is carved out of the
space after `.bss` — so the overlap check only compares file-bearing
sections. Second, the scanner is **comment-aware in place**, not
strip-then-scan: HLS strings are immutable, so building a second copy
by appending one character at a time copies the whole prefix each time
and reading a 1-KiB script that way allocates on the order of a
megabyte — more than the entire 1-MiB freestanding bump arena. A
kernel author reading its own script in early boot would trap.

The compilers carry the same reader: `boot/linkerscript.py` for Stage-0
and `src/hlc/linkerscript.hls` for the self-hosted compiler, both
answering "is this section placed?" identically.

### 38.4. What the tests prove

`tests/ok/feat_stage84_section.hls` runs 114 numbered assertions on the
interpreter AND as a native binary (hosted and `-nostdlib`): the whole
name/alignment validator including the 64-byte boundary, the section
kinds and their flag predicates, the script reader (order, `ALIGN`,
`(NOLOAD)`, a pinned address, input patterns, comments, an unterminated
comment, a script with no `SECTIONS`), GNU ld prefix matching, the
placement solver including a pinned jump and a 4-KiB `ALIGN` round-up,
and every fault it can report (`Overlap`, `BadAlign`, `NegativeSize`).

`make link-acceptance` (7 sections) proves the enforcement paths: both
compilers reject all 13 fail programs with *byte-identical*
diagnostics; the C carries `section(..., used)` and `aligned(N)` on
both the prototype and the definition and still links `-Werror`; a
covered `#[section]` compiles, links and runs under the shipped
`link.ld`; the freestanding reader links `-nostdlib` inside the 1-MiB
arena; `hlfmt` round-trips both attributes and `hllint` stays clean;
and `--audit` / `--opt-stats` report the script, the named sections and
the annotation counts. Bootstrap self-compilation remains
byte-identical.

---

## 39. Multiboot2 + Limine boot protocol headers

A firmware finds a kernel the same way it finds any other kernel: it
scans the loaded image for a known byte pattern. Multiboot2 looks for
the 32-bit magic `0xE85250D6` on an 8-byte boundary; Limine looks for a
request list delimited by its own two-word end marker. Neither is
reachable by a call, and neither is produced by "just writing the
struct" — so Stage 85 adds both halves: the crate attribute that makes
the C backend emit the header, and `core/boot.hls`, the shapes a kernel
*receives*, as values.

### 39.1. `#![boot_header(multiboot2 | limine)]`

```halis
#![freestanding]
#![link_script("link.ld")]
#![boot_header(limine)]

fn main() -> int { ... }      // the C backend synthesises `_start`
```

The attribute takes a bare **protocol identifier** (not a string — a
protocol is a name, not a path), may appear **once** per crate, is
**entry-file-only** like every other crate attribute, and **requires
`#![freestanding]`**: a hosted image is linked with a libc that owns
`_start`, so a boot header in it is decoration rather than something a
firmware could ever load.

**Multiboot2.** A `const volatile` blob in `.multiboot_header`:

```c
__attribute__((section(".multiboot_header"), used, aligned(8)))
const volatile hl_mb2_hdr hl_mb2_header = { 0xE85250D6u, 0u, 40u, 397258498u };
/* the module tag (type 3, size 16, start = end = 0) and the end tag */
```

The length is fixed at 40 bytes (16 fixed + 16 module + 8 end), and
the checksum is the negated 32-bit sum of magic + architecture +
length, so **all four fields sum to zero** — which is the entire
validity test, and is why the compiler computes the value rather than
asking you to. The module tag carries `start == end == 0`: the
standard way to say "the kernel is not itself a module", with the image
bounds read from the ELF program headers instead.

**Limine.** A `const volatile uint64_t hl_limine_reqs[]` in
`.limine_requests`: the start delimiter, a base-revision-3 tag, the
five requests a kernel asks for (memory map, framebuffer, RSDP, HHDM,
stack size), and the end delimiter. Every request ID is four 64-bit
words whose first two are common to the protocol, and **more than half
the remaining words are above 2^63** — hence the `UL` suffix on every
literal in the emitted C. A typo in an ID is the worst kind of boot
bug: the bootloader silently ignores the request and the kernel comes
up with no memory map.

`const volatile` and `used` are both load-bearing. `const` because the
firmware never writes it; `volatile` so the compiler does not elide the
loads as dead stores to a const object; `used` because **nothing in the
image calls it** — under `--gc-sections`, which every freestanding link
in this repo uses, an un-`used` header is simply gone.

### 39.2. The Stage 84 integration

The header is just another output section, and it is the one section a
firmware will not find unless the script KEEPs it — a bootloader that
scans the image and finds nothing refuses to boot, with no diagnostic
anywhere. So the Stage 84 placement check is pointed at it: a crate
that declares both `#![link_script]` and `#![boot_header]` and whose
script does not place the header's section is a **compile error**
naming the section and the output section to add. The shipped
`link.ld` places (and KEEPs) both `.multiboot_header` and
`.limine_requests`.

### 39.3. `core/boot.hls` — the received side

Pure HLS, `core.*` imports only, no effects. A boot protocol is
exactly where a kernel is most likely to be wrong and least likely to
find out, so every constant and every predicate is callable from a
test.

**Multiboot2.** `mb2_magic()`, `mb2_arch_i386()`, the tag-type
lattice with `mb2_tag_name`, `mb2_tag_is_information` (the header is
what the loader scans for; the information structure is what EBX points
at — conflating them is a classic early-boot bug), `mb2_field32` /
`mb2_sum32` / `mb2_checksum` (the 32-bit rule), `mb2_header_ok`,
`mb2_header_new` (which appends the mandatory end tag itself),
`mb2_tag_at` / `mb2_tag_count` / `mb2_tag_present`, and
`mb2_header_well_formed` (the end tag is present, every tag's size
covers its prefix, and the declared length equals the sum of the parts).

**Limine.** Every request ID as a `list[int]` of four words
(`limine_id_memmap`, `..._framebuffer`, `..._rsdp`, `..._hhdm`,
`..._stack_size`, `..._bootloader_info`), the start and end
delimiters, `limine_base_revision` / `limine_base_revision_honoured`
(the loader zeroes the third word when it honoured the request and
leaves it when it did not — the spec says the *executable* is the one
that must notice), `limine_id_is` (exact four-word comparison: a
prefix match would collide with every feature a future loader adds),
`limine_feature_find` / `_requested` / `limine_features_unique` (a
loader must REFUSE an image carrying two of the same request) and
`limine_features_terminated` (the end marker counts only in the last
two words).

**One memory-map model for two wire encodings.** E820 numbers
"available" as 1; Limine numbers "usable" as 0. `mem_kind_from_e820`
and `mem_kind_from_limine` are the only two functions that know that,
and both land in the same `MemKind` — so a physical-memory manager
never sees a wire value. The predicates are the ones a kernel actually
asks: `mem_usable_bytes`, `mem_reclaimable_bytes`, `mem_largest_usable`,
`mem_find_usable` (the first region that **satisfies** the request, or
`-1` — never the best partial fit), `mem_count_usable` (zero means the
map was misparsed, and is the single most useful assertion a kernel can
make about its boot information), `mem_contains`, `mem_sorted` (both
protocols *guarantee* sorted order, which is what licenses a binary
search), `mem_sort` for a firmware that breaks it, and
`mem_no_overlaps` — which compares only **file-bearing** regions,
because a framebuffer sharing a page with a usable region is normal
while two usable regions sharing a byte is a double allocation waiting
to happen.

`mem_kind_reclaimable` is *ordered*: `Usable` is free now;
`BootloaderReclaimable` and `AcpiReclaimable` only after the loader and
ACPI are done (taking the former on day one overwrites the page tables
the kernel is running on); `AcpiNvs` is battery-backed settings the
user expects to survive a reboot and is never reclaimable; `BadMemory`
is unreliable; and `Unknown` — an E820 type above 5 — is never
reclaimable, because a kernel that guessed would hand the firmware's
own scratch to its page allocator.

**The framebuffer.** `fb_new` is the **checked** constructor (for a
mode you programmed or a test built — a pitch narrower than one line
panics); `fb_raw` is the **unchecked** one, for firmware bytes a parser
must not die on, and `fb_geometry_ok` is what rejects them. `fb_size`
is `pitch * height`, never `width * height * bpp / 8`, because a mode
may pad every line — a kernel that computed the stride from the width
would shear the whole image.

**The report.** `boot_report(protocol, regions, framebuffer, fb_ok)`
is what a kernel prints once, at entry: the protocol, the usable-region
count, the largest usable region, the full map, the framebuffer
geometry — and a `WARNING:` line for each way the map can be unusable
(unsorted, overlapping usable regions, no usable memory at all).

### 39.4. `hex64` renders a word, not a number

`core.section`'s `hex64` prints a signed int64 as **16 hex digits**,
always. A boot protocol is full of unsigned 64-bit words, and more than
half the Limine request IDs are above 2^63 — so they arrive in an
`int` as negative numbers, and printing them signed would send the
reader looking for a word the spec says is `0xe304...`. The nibbles
are read out of the bit pattern with `int_shr` (a logical shift, so the
walk terminates after exactly 16 steps for a negative value too) rather
than by negating and complementing: a value of int64's *minimum* cannot
be negated at all, and complement-then-increment is two ways to get the
same answer wrong.

### 39.5. What the tests prove

`tests/ok/feat_stage85_boot.hls` runs 157 numbered assertions on the
interpreter AND as a native binary (hosted and `-nostdlib`): the
Multiboot2 constants and the 32-bit checksum rule, header construction
and the mandatory end tag, tag walking and the malformed-tag cases, all
six Limine request IDs and both delimiters with their exact-match
semantics, the base-revision round trip, both memory-map wire encodings,
reclaimability, every physical-memory-manager question, the sorted /
overlapping / repair paths, the framebuffer (checked and unchecked),
`hex64`'s full-width rendering, and the boot report's warnings.

`make boot-acceptance` (7 sections) proves the enforcement paths: both
compilers reject all five fail programs with *byte-identical*
diagnostics; the emitted C carries the magic, architecture, 40-byte
length, checksum, module and end tags, and both Limine delimiters and
request IDs; a **real `-T link.ld` link** is inspected with `objdump`
and the header really is in its section, really is 8-byte aligned, and
really starts with the protocol's own bytes; a linker script that drops
the header section is a compile error while the shipped one is
accepted; the four checked constructors are *accepted* by the checker
and panic at run time; `boot_demo` runs identically on the interpreter
and natively; `boot_kernel` links as a freestanding image carrying
`.limine_requests`; and `--audit` names the header and its section on
both front-ends. Bootstrap self-compilation remains byte-identical.

---

## 40. `core.interrupt` — IDT/GDT declaration

A kernel enters a handler through an IDT gate, and a gate holds a
**32-bit offset**. That single fact shapes this stage: an IDT cannot be
a static initialiser, because a handler's address is not a constant
expression — which is why every kernel in every language fills its IDT
by hand at boot. Stage 86 moves the *declaration* into the source and
the *arithmetic* into a testable module.

### 40.1. `#[irq_handler(N)]`

```halis
#[irq_handler(14)]
fn on_page_fault(frame: list[int]) -> void { ... }

#[irq_handler(8)]
fn on_double_fault(frame: list[int]) -> void { ... }
```

The bare `#[irq_handler]` (Stage 28) still declares only "this is an
interrupt handler" and is unchanged. The vector form additionally
declares **which** vector, and the compiler then does three things it
could not do before:

* **Checks the declaration.** `N` must be 0..255 (an IDT has 256
  entries; a loader that clamped it would install the handler somewhere
  nobody expected). A function may carry one, and **no two functions may
  claim the same vector** — two handlers for 14 means one of them is
  never entered, and the CPU's gate table can hold only one.
* **Emits a save/restore stub per vector.** `hl_irq_stub_14` is a naked
  function whose body is the classic push-all / call / pop-all:

  ```asm
  pushq rax rbx rcx rdx rsi rdi rbp r8 r9 r10 r11     ; 88 bytes
  movl  $14, %eax            ; the vector, for the error-code cases
  movq  %rsp, %rdi           ; the saved frame, as the one parameter
  call  usf_on_page_fault
  popq  r11 r10 r9 r8 rbp rdi rsi rdx rcx rbx rax     ; reverse of the push
  iretq
  ```

  Nine of the eleven saved registers are caller-saved (rax, rcx, rdx,
  rsi, rdi, r8-r11) — the SysV ABI lets the C handler clobber any of
  them, so the stub MUST pop the saved copies back before returning;
  an early revision discarded them with `add $88, %rsp`, and the
  interrupted context resumed with whatever the handler had left in
  those registers. rbx and rbp are callee-saved (the handler preserves
  them) but ride along for a uniform sequence. After the pops, RSP
  points at the CPU-pushed frame again and `iretq` consumes
  RIP/CS/RFLAGS from there.
* **Emits the binding table**, so a kernel calls one function at boot
  instead of writing a descriptor by hand:

  ```c
  const struct hl_irq_binding hl_idt_bindings[] = {
      { 14u, 0u, hl_irq_stub_14 },
      { 8u,  0u, hl_irq_stub_8  },
      { 0u,  0u, NULL }        /* terminator */
  };
  void hl_idt_install(const struct hl_irq_binding *b, uint32_t n, uint16_t cs);
  ```

  The installer builds the 256-entry table, loads the IDTR with `lidt`,
  and skips a row whose handler is NULL — so a reserved vector stays
  reserved. The gate's `cs` is a parameter, not a constant: the
  8259-era `0x08` is right only if the kernel's GDT says so.

### 40.2. Why a stub, and not gcc's `interrupt` attribute

gcc's `__attribute__((interrupt))` is the obvious way to express an ISR
and the wrong one for a compiler-generated body. It **rejects SSE
anywhere inside the function**, and a Halis body always uses it: the
frame arrives in a vector register, and the cleanup machinery spills
with aligned moves. A Stage 28 `#[irq_handler]` taking a `list[int]`
therefore failed to compile with

```
error: sorry, unimplemented: SSE instructions aren't allowed in an
interrupt service routine
```

So the vector form does **not** carry the attribute: the save/restore
lives in asm, where it belongs, and the Halis function is an ordinary C
function the stub *calls*. The **bare** form keeps gcc's attribute,
because a kernel that assigns no vector also supplies no stub, and has
no other way to get one.

### 40.3. The IST is its own byte

The gate's layout has a field that is easy to put in the wrong place:

```
 0-1  offset low      4     IST index (bits 0-2) + reserved
 2-3  code selector   5     gate type (0-3), zero, DPL, P
 6-7  offset mid      8-11  offset high
12-15 reserved
```

The IST lives in the gate's **own byte at offset 4**, not in the low
nibble of the type/attribute byte at offset 5 — packing it there
overwrites the **gate type**, producing a perfectly well-formed
interrupt gate that is not an interrupt gate. `core.interrupt`'s
`idt_ist_pack` / `idt_ist_unpack` / `idt_ist_byte_ok` therefore take and
return the IST byte, and the upper five bits of it are RESERVED: an IST
above 7 is undefined behaviour, not "clamped to 7".

### 40.4. `core/interrupt.hls` — the descriptor arithmetic

Pure HLS, one `core` import, no effects. A descriptor is not four
equal fields, and a kernel that encodes it wrong gets a table that
*loads* and then faults at the first far jump:

```
byte 0-1  limit[15:0]        hi bits  0-7   base[23:16]
byte 2-3  base[15:0]         hi bits  8-11  limit[19:16]
byte 4    base[23:16]        hi bits 12-15  flags nibble (AVL/L/DB/G)
byte 5    flags + limit[19:16]   hi bits 16-23  access
byte 6    access             hi bits 24-31  base[31:24]
byte 7    base[31:24]
```

Three errors the module makes impossible and the tests prove:

* **The limit's top nibble shares a byte with the flags.** Putting it at
  bits 0-3 instead of 8-11 truncates every limit above 64 KiB to
  `0xFFFF` — which still looks like a perfectly valid 64-KiB segment.
* **L is bit 6 of the flags byte** (bit 2 of its nibble), *not* bit 3,
  which is `limit[19:16]`. Reading L as bit 3 makes every 64-bit
  segment behave as 16-bit while the table still loads.
* **The class bit is `0x08` and the S bit is `0x10`.** Reading one as
  the other makes every data descriptor look like code and every code
  descriptor look like a TSS.

`gdt_check` reports all of that as a stable `GdtFault` lattice —
`NotPresent` (a `P=0` descriptor #GPs on load), `SystemSegment`,
`ClassMismatch`, `LongWithDb` (architecturally invalid), `LongWithoutCode`,
`DplOutOfRange` — so a kernel validates a table it did not build
(a firmware- or bootloader-supplied one) before loading it.

**Selectors.** `gdt_selector(index, rpl)` is `index << 3 | rpl` — the
index occupies bits 3..15, so the largest well-formed GDT selector is
`(1023 << 3) | 3 = 8187`, **not** 8191, which has the TI bit set and
therefore addresses an LDT that does not exist. `gdt_selector_ok`
rejects a TI'd selector.

**The TSS.** The packed Limine handoff form is 108 bytes plus a 16-byte
descriptor, whose bit 4 of the second byte is the **busy** bit — set by
the CPU when a task is active, and which a kernel must preserve across
a task switch or the CPU refuses the next switch. `tss_is_busy` /
`tss_set_busy` read and write exactly that bit and nothing else.

**The page-fault error code**, decoded by bit rather than by a
hand-written table: bit 0 `P`, bit 1 `W/R`, bit 2 `U/S`, bit 3 reserved,
bit 4 `I/D`. The reserved bit is checked **first**, because every other
answer is meaningless once it is set. `page_fault_is_present` is the
predicate that decides whether a fault is a first touch (handle it) or a
permissions bug (panic) — getting it backwards turns every first touch
into a bug report.

**The exception vectors** — 32 names, which of them push an error code
(8, 10-14, 17, 21; getting that wrong is not a crash, it is a handler
reading its fault address from the wrong stack slot), which are faults
and which are traps, and the convention that the **double fault's
handler runs on IST 1** because it happened when the kernel could not
even push a frame.

**The 8259 PIC.** Remap bases 0x20 / 0x28, IRQ numbering, the EOI each
interrupt needs (and that an *exception* never does), and the
`pic_remap_ok` test that catches a base inside the exception range or a
pair that overlaps.

### 40.5. What the tests prove

`tests/ok/feat_stage86_interrupt.hls` runs 159 numbered assertions on
the interpreter AND as a native binary (hosted and `-nostdlib`): every
selector bound, the access byte's class and S bits, the flags nibble,
the full descriptor round trip including a TSS base in the high byte
and a limit above 64 KiB, `gdt_check`'s six faults, the TSS busy bit
round trip, the IST field and its limit, the gate types, the 32-bit
offset split and the reachability rule, the whole page-fault decode
table, the exception vectors, and the 8259 remap.

`make idt-acceptance` (7 sections) proves the language half: the bare
form still compiles and still gets gcc's attribute, the vector form
compiles and gets a stub instead; the emitted C carries one naked stub
per vector, the push/`add $88`/`iretq` sequence, `movl $N, %eax` for
the error-code vectors, and `hl_idt_install` with its `lidt`; the
compiled object links `-Werror` and `nm` finds `hl_irq_stub_14`,
`hl_idt_bindings`, `hl_idt_install`, `hl_idt` and `hl_idtr`; all six
fail programs are rejected by both compilers with identical text; and
`interrupt_demo` produces byte-identical output on the interpreter and
natively. Bootstrap self-compilation remains byte-identical.

---

## 41. `core.mmio` — memory-mapped I/O

A device register is memory you may not cache, may not reorder, and
may not read twice. Halis has no raw pointer type, so the language half
of Stage 87 is *not* a new type: it is the observation that `asm!` is
already emitted `__asm__ __volatile__` (unless `options(pure)`), which
is exactly the volatility a device access needs. This section is about
making that pattern safe, and about the arithmetic around it.

### 41.1. The pattern

```halis
let mut v: int = 0
asm!("movq ({1}), {0}", out("rax") v, in("rcx") addr)
```

Two things about `asm!` matter for MMIO, and both come free:

* it is `__volatile__`, so the compiler may not cache the value, move
  the access past another, or drop it as a dead store;
* the **default clobber list includes `"memory"`**, so the compiler
  will not move a memory access across it. `options(nomem)` is the
  option that gives that up — and a driver that passes it on a device
  access has asked for exactly the reordering that corrupts a register.

**Operand numbering.** `asm!` uses GCC's numbering, where *outputs come
first* and inputs follow in source order. A read therefore has `{0}` =
the destination and `{1}` = the address — the reverse of the order they
are written in. That inversion is the single easiest mistake to make
here, and Stage 84's asm rework made the compiler's numbering
(GCC's) rather than the source's.

**Why there is no pointer.** A Halis program cannot take the address of
its own variable, so a *hosted* process has no writable address it can
hand to a device access. A hosted program can still read a real device
register through this path — the timestamp counter is readable from
ring 3 — and that is enough to prove the read is not folded: a
compiler that cached the second `rdtsc` would return a value that does
not advance across a million iterations of real work. The round trip
through a location the program *owns* belongs in a freestanding image.

### 41.2. Access widths, and the mask a driver forgets

A `movl` into a 64-bit destination **leaves the upper 32 bits alone** —
it does not zero them. A driver that reads a 32-bit register into an
`int` and uses the value directly reads whatever the register happened
to hold. `core.mmio`'s `mmio_read` is that mask written as a function,
so it can be tested against a register full of poison:

```halis
let poisoned: int = 1311768467463791224
mmio_read(poisoned, MmioWidth.Dword)   # 2596070008 — the low half only
mmio_read(poisoned, MmioWidth.Qword)   # the value itself
```

`mmio_read_signed` is the other half of the same trap: a temperature of
-5 in a byte is 251 unsigned, and a plausible-looking wrong number is
worse than a obviously-wrong one. Sign extension fills bits *n..63* —
the complement of `(2^n - 1)`, not of the sign bit alone, which fills
nothing and makes every negative field read as -1.

### 41.3. A 32-bit register, and a narrow instruction

Stage 83 required a 64-bit register name for an `int` operand, because
a 64-bit *instruction* on a 32-bit register silently truncates. That
rule made a 32-bit device register unreachable: `movl %eax, (%ecx)` is
the only correct spelling, and it needs `eax`.

Stage 87 relaxes the rule exactly as far as it is safe: a 32-bit
register is accepted **when the template's first mnemonic carries a
sub-64-bit operand-size suffix** (`movb`/`movw`/`movl`). A `movq` on
`eax` is still rejected — that is the Stage 83 bug, and it stays
caught. The codegen lowers such an operand to a GCC local register
variable of type `int32_t`, which is what makes GCC print `%eax` rather
than `%rax` (a single-letter constraint prints the full register name
for the operand's type, so a 64-bit `int64_t` behind `"a"` becomes
`%rax` and `movl %rax` does not assemble).

There is deliberately **no 16- or 8-bit-SPECIFIC helper**: a `movw` /
`movb` needs an `int16_t`/`int8_t` register variable, and the lowering
builds `int32_t` ones. A driver reaching a byte-wide register uses a
32-bit access plus a mask today, and `mmio_access_ok` is what makes it
notice at build time rather than on the bus.

### 41.4. Device windows

A driver that gets a base wrong is the most damaging kind of bug,
and the cheapest to catch: `mmio_region_new` rejects a base that is not
page-aligned and a negative size outright. `mmio_access_ok` then answers
the whole question — is this access legal? — as one predicate:

* it must **start** inside the window (`mmio_region_contains`);
* it must **fit**: `addr + bytes <= end`. An access that starts inside
  and runs off the end reads the *next* device, or, at the top of
  physical memory, whatever is there. A window whose *size* is not a
  multiple of the access width is the case that catches a driver which
  assumed it was rounded up;
* it must be **naturally aligned**, unless the region is marked
  byte-addressable (many legacy controllers are). An unaligned device
  access is not "slow" on a bus — it is undefined, and on some
  controllers it takes the link down.

`mmio_region_find` returns -1 for an address no window claims, so a
driver that gets its base wrong *knows* instead of writing somewhere
and finding out later. `mmio_regions_disjoint` and
`mmio_regions_total` cover the two window-set mistakes worth catching:
two windows claiming the same bytes (a base or size off by a power of
ten), and a total nobody expected.

### 41.5. Bit fields

`mmio_read_field` / `mmio_write_field` / `_set_` / `_clear_` / `_toggle_`
are the read-modify-write arithmetic, with the mask built from the
**field** and never from the value — so a value wider than the field
cannot leak into its neighbours. Two cases are called out by name:

* a field that **straddles a 32-bit boundary** is real hardware, and a
  32-bit access cannot update it in one operation. `mmio_field_write_ok`
  answers the question, and the answer is "use a 64-bit access".
* a field **wider than the access** cannot be updated by it at all: the
  read-modify-write keeps only the part the narrow access covered.

A 64-bit field has no mask, and `-1` is the right answer rather than a
bug — the one case where the mask function returns a negative.

### 41.6. Barriers, memory domains, and the LAPIC map

`asm!("mfence")` plus the default `"memory"` clobber is a full fence;
`mmio_barrier_name` and `mmio_is_fence` state the three levels
(compiler / CPU / full) as data. A device access gets the **CPU**
clause: device space is not shared with another core the way a
lock-protected structure is, so a full fence on every register write
costs far more than it buys.

`mmio_domain` carries the difference that is not cosmetic: x86 device
space is **uncacheable**, so a driver needs no cache maintenance, while
an aarch64 `Device-nGnRnE` mapping requires the barriers a kernel must
not skip — and code written on x86 without them is wrong there.
(DMA coherence is a different question, and Stage 89's.)

The LAPIC register map is concrete and checkable: one page, a 0x10
stride, and the ids as `offset / 4` — which is why the ID (2) and
VERSION (3) registers are as valid as the rest, and why a driver that
requires a multiple of four rejects the two registers it needs first.
`lapic_map_valid` checks the whole set, `lapic_encode_delivery` /
`_decode_delivery` place the delivery mode in bits 3..6 of a LVT, and
`lapic_svr_encode` / `_svr_vector` hold the two fields an SVR write
sets — there is no separate spurious-vector register, the vector is
the SVR's low byte. A LVT must be **masked** before its source is
enabled, or the CPU takes a spurious interrupt with vector 0 and dies
at a reserved-vector #GP.

### 41.7. What the tests prove

`tests/ok/feat_stage87_mmio.hls` runs 123 numbered assertions on the
interpreter AND as a native binary (hosted and `-nostdlib`): every
width, the mask and sign-extension rules, alignment, window
containment / fit / alignment, disjointness, the whole bit-field model
(including the straddle and over-width cases), the barrier and domain
tables, and the LAPIC map.

`make mmio-acceptance` additionally proves the **pattern**: the demo's
`asm!` accesses compile `-Werror` and run, `examples/mmio_demo.hls`
demonstrates that a volatile device read is not folded (two `rdtsc`
reads with a million iterations between them), the four checked
constructors panic at run time, and `hlfmt`/`hllint` stay clean.

---

## 42. `core.port` — typesafe x86 I/O ports

A port number is a 16-bit quantity, the data is 8, 16 or 32 bits, and
`outb %al, %dx` moves one through the other. The language half of
Stage 88 is therefore not a new type but a relaxation with a proof: a
sub-64 register may bind an `int` operand **when the template's
instruction is that narrow**, and the two widths one port instruction
needs each get their own carrier.

### 42.1. The carrier rule

```halis
fn out8(p: int, v: int) -> void {
    asm!("outb {0}, {1}", in("a") v, in("dx") p)
    return
}

fn in8(p: int) -> int {
    let mut v: int = 0
    asm!("inb {1}, {0}", out("al") v, in("dx") p)
    return v
}
```

The first operand is a **letter** constraint: its width cannot come
from the letter (`"a"` is the whole accumulator family), so it comes
from the template's `b` suffix and the codegen casts the C operand to
`int8_t`. GCC then prints `%al`. The second operand is a **named**
register: `dx` says its own width, and the codegen gives it an
`int16_t` register variable so GCC prints `%dx`. A single carrier type
cannot express both, which is exactly why the rule is per-operand.

The output is a named **sub-register** (`out("al")`), because there is
no constraint letter for AL: a register *variable* of type `int8_t`
named `al` carries the value, the asm uses `"=r"`, and the writeback
restores the 64-bit binding.

What stays rejected: a **64-bit instruction on a narrow register**.
`movq` with `eax` binds `%rax` under a letter constraint and silently
truncates — that is Stage 83's bug, and relaxing the rule this far did
not touch it.

The disassembly is the proof, and the gate checks it:

```
ee      out    %al,(%dx)
ec      in     (%dx),%al
66 ef   out    %ax,(%dx)
66 ed   in     (%dx),%ax
ef      out    %eax,(%dx)
ed      in     (%dx),%eax
```

### 42.2. The image runs, and cannot touch a port

A port access is **privileged**. An image run by a host with IOPL clear
faults on the first `in` or `out` whether it reads or writes — which is
correct hardware behaviour, and the reason `examples/port_demo.hls`
declares the six instructions and calls none of them from `main`. The
demo runs its 46 model assertions; the gate disassembly-checks the real
instructions. That is the same shape as the Stage 83 demo: the stub is
declared, checked and lowered, and the thing that runs is the part that
is safe to run.

### 42.3. `core/port.hls` — the port map

Pure HLS, one `core` import, no effects. The half a driver actually
gets wrong:

* **A port number is 16 bits.** `port_is_legal` bounds it, and
  `port_has_immediate` / `port_imm_ok` record that the 8-bit *immediate*
  form — `outb %al, %imm8` — is a different encoding of the same
  instruction and exists only below 256. Mixing the two is how a driver
  talks to a port that does not exist.
* **The data width is the template's suffix**, and an 8-bit `inb` puts
  its byte in AL and **leaves the rest of the accumulator alone** — so
  `port_read` is that mask written as a function, and `port_write` is
  its dual (truncation is the device's business, not the driver's).
* **The 8259 PIC.** `pic_icw1` (0x11: begin the init sequence, ICW4
  expected), `pic_icw4_8086` — the bit a PIC left clear does not
  deliver an interrupt to a protected-mode kernel, and the machine runs
  until something else faults. `pic_ocw2_eoi` is the bare 0x20, because
  a non-specific EOI is a control word with no other bits set. And
  `pic_eoi_order_is_slave_first`: for IRQ 8..15 the **slave's** EOI
  goes first, then the master's. Master-first is the classic mistake,
  and the symptom is an interrupt that occasionally never retires.
* **The 8253/8254 PIT.** `pit_divisor` is the reload for a frequency
  from the fixed 1193182 Hz input, and a divisor of **0 means 65536** —
  the counter is 16-bit and wraps, which every "my timer runs 256 times
  too fast" bug has to know. The two bytes go **low first**; that is not
  a convention.
* **PCI.** The address port (0xCF8) and the data port (0xCFC) are both
  32-bit, while the bus is 8 bits, the device 5, the function 3 and the
  register 4. `pci_config_address` packs them, and `pci_field_fits`
  refuses a field wider than its field — the check that catches an
  8-bit computation silently wrapping into a different device. Each
  field must also be **masked** before it is compared, because a bare
  shift reads the enable bit above it too.
* **ACPI PM1 status is write-1-to-clear.** Writing zero clears nothing,
  and a driver that does that waits forever for a bit it has already
  acknowledged. The rule is `pm1_status_write1_to_clear() == true`
  because the failure mode is a hang, not a wrong number.
* **The serialisation delay.** On a modern CPU an `out` to a legacy
  device posts a buffer-full, and the device samples the data bus up
  to ~50 microseconds later; a driver that polls a status register
  straight after a command must wait, and the wait is invisible in the
  source. `port_delay_cycles` and `port_access_cost_cycles` make it a
  **value** — and a MODEL, so a test asserts the arithmetic rather than
  a timing, because a timing test is a flaky test.

### 42.4. What the tests prove

`tests/ok/feat_stage88_port.hls` runs the model on the interpreter AND
as a native binary (hosted and `-nostdlib`).

`make port-acceptance` (7 sections) proves the pattern: both port forms
compile, the two widths of one instruction get two carriers, the 8-bit
output is an `int8_t` register variable named `al`, a 64-bit template
on a narrow register is still rejected, the demo's six instructions
link `-Werror` and the disassembly really contains all six, `main`
issues no port access at all, the demo image runs, and five behaviour
probes pass on all three execution paths.

---

## 43. DMA-safe buffers

A device that can DMA does not care where your data is. It cares
about exactly two things, and a kernel that gets either wrong loses
data in a way that is very hard to see:

1. the buffer must be **PHYSICAL**. A descriptor names a physical
   address; the device has no page tables. On a system where the kernel
   lives in the higher half, a descriptor built from a virtual address
   points a bus master at nothing.
2. the buffer must not **MOVE**. A relocating collector hands the
   device a descriptor for bytes that are no longer there, and the
   corruption surfaces later, in unrelated code.

Neither failure is a fault. Both are silent, which is why Stage 89 puts
them in a place a driver can check.

### 43.1. `core/dma.hls`

Pure HLS, one `core` import, no effects — so every rule below is
asserted identically on the interpreter, on a hosted binary and on a
`-nostdlib` one.

**The two requirements, as a testable pair.** `dma_alignment_ok` (a
power of two in 1..=4096) and `dma_is_aligned` are what a device states
about its buffers; `dma_size_ok` rejects a zero length, which is a bug
rather than a no-op (the device treats it as "nothing to do", not as an
error), and a length that is not a multiple of the device's unit.
`dma_alignment_class` names the usual tiers — 4, 8, 64 (a cache line),
256 (a descriptor engine's natural unit), 4096 (a page, which is what
makes a physical address usable without a bounce copy).

**Coherency follows from the direction.** This is the rule with the
worst failure mode:

| Direction | The CPU must | Skipping it looks like |
|---|---|---|
| `ToDevice` | **flush** its written lines | the device gets stale bytes — a "device bug" |
| `FromDevice` | **invalidate** its cached lines | the CPU reads its own cache and never sees the data arrive — "the transfer always returns zeros" |
| `Both` | invalidate *first*, then flush after | a torn value that passes every length check |

`dma_needs_flush` / `dma_needs_invalidate` / `dma_needs_both` state it,
and the ORDER matters in the third case: the stale line is dropped
before the device writes, and the CPU's own later writes are written
back after.

**The descriptor.** A `DmaDesc` holds a *physical* address, a length, a
direction, the address width and the alignment — and every field is a
way to be wrong:

* `dma_addr_ok(addr, bits)` refuses an address a 32-bit descriptor
  cannot hold. That is the truncation that hands a device a pointer
  into a **different physical page**, and it is why a 64-bit descriptor
  is still not a virtual one.
* `dma_desc_covers` is the short-descriptor check — the most common
  cause of "the device wrote less than I expected", and a silent
  success on the device side.
* `dma_desc_one_page` / `dma_desc_pages` answer "does this cross a page
  boundary", which a bus master has to be told about. Note the
  `page_shift` parameter: it is a **logarithm**. Taking the page *size*
  and shifting by it is a silent no-op that makes every answer 1 —
  `dma_page_shift` is the named conversion.
* `dma_desc_new` is the CHECKED constructor: a zero length, a
  misaligned address, an address that does not fit the width, and a
  non-power-of-two alignment all panic rather than becoming a
  descriptor the device will interpret.

**The device-visible window.** A `DmaWindow` is what a driver hands an
IOMMU: a physical range, the live mapping count, and the device id.
The bookkeeping is the point — a buffer must be **unmapped before its
pages are freed**, or the IOMMU keeps translating a page the kernel has
already handed back to the allocator. So `dma_all_unmapped` is the
precondition and it is a value a driver can assert. `dma_map` refuses
past the window end (the way an IOMMU ends up covering memory the
device has no business touching), and `dma_unmap` **clamps** at zero
rather than wrapping — a wrapped counter is a huge unsigned count and
an entry that never goes away.

**Bounce buffers.** The fallback that makes a DMA-capable device usable
with no physical buffer at all: copy in, DMA the bounce buffer, copy
back. The size is the point, and it is why a bounce buffer cannot be a
stack local: it must hold the **largest transfer the device can
attempt**, and that is only known *after* the device has accepted the
request. `bounce_begin` / `bounce_end` carry an `in_flight` flag
because a driver that starts a second transfer while one is running
has handed the device one buffer for two transfers, and the corruption
lands in whichever finished second. `bounce_cost_bytes` is the price —
two copies per byte — and it is a **model**, so a test asserts the
arithmetic rather than a timing.

### 43.2. What the tests prove

`tests/ok/feat_stage89_dma.hls` runs 49 numbered assertions on the
interpreter AND as a native binary (hosted and `-nostdlib`): the
alignment and size rules, the three coherency cases, the descriptor
(address width, coverage, page containment, the logarithm trap), the
window and the map/unmap arithmetic, and the bounce discipline.

`make dma-acceptance` (6 sections) proves the constructors are checked
(five run-time panics, each accepted by the checker first), runs five
behaviour probes and the ok-test on all three execution paths, runs the
demo, checks the tools, and asserts the **six properties a driver
actually relies on** explicitly — so a later change to the module
cannot quietly drop one.

---

## 44. `core.sync.nolock` — lock-free primitives

Everything lock-free rests on which reordering is permitted, and the
four memory orders are not interchangeable. Stage 90 ships them as a
**model**: the memory orders, the read-modify-write combinations, the
sequential lock, RCU and the hazard-pointer variant, all as values. A
model is what makes the rules that matter — a reader's retry, a
reclaim's precondition, a CAS loop's give-up — *answers* rather than
races, and therefore testable.

### 44.1. The memory orders

| Order | Permits | Used by |
|---|---|---|
| `Relaxed` | no ordering at all | a counter nobody else reads |
| `Acquire` | nothing **after** this load hoisted above it | the second read of a seqlock; taking an RCU pointer |
| `Release` | nothing **before** this store sunk below it | publishing; ending a write section |
| `AcqRel` | both — what a compare-exchange needs | a CAS that succeeded |

`mem_order_has_acquire` / `_release` are the two bits, and they are the
distinction every seqlock and every RCU publish turns on: a `Release`
does **not** acquire, and an `Acquire` does **not** release.
`mem_order_stronger` is the check that catches "this one needed a
release and someone wrote relaxed" — replacing a release with a
relaxed order silently weakens the guarantee, and the check is a value.

A store cannot carry `Acquire`, and `mem_order_store_legal` says so:
acquire is about what a *load* must not be hoisted above, and a store
hoists nothing. (A `Release` *load* is legal but only gives the release
half, which is why the two questions are separate rather than one "is
this order legal" check.)

### 44.2. Read-modify-write

`atomic_fetch_add` / `_sub` / `_and` / `_or` / `_xor` and `atomic_cas`,
as values. Two rules the tests pin:

* A compare-exchange **always** uses `AcqRel` on success. A CAS that
  succeeded has both published (release) and consumed (acquire)
  something; a kernel that makes either conditional on a flag is a
  kernel that will one day run with the flag off.
* `atomic_cas_loop` returns `(ok, iterations)`, and
  `atomic_cas_loop_gave_up` is the half that matters: **giving up is
  not success**. A driver that treats it as success has a lost update.
  The loop is bounded, and `atomic_cas_budget_ok` is the reminder that
  an *unbounded* CAS loop in a kernel is a livelock waiting to happen.

One trap the test walks into on purpose: each RMW takes the **updated**
value. Chaining from the original silently computes the update that
never happened.

### 44.3. The sequential lock

A seqlock protects a read-mostly structure. The writer bumps the
counter **even → odd**, writes, then **odd → even** with a release so
the data writes are visible before the counter says so. The reader
reads the counter, reads the data, reads the counter again, and retries
unless `seqlock_read_ok` says otherwise.

`seqlock_read_ok(s1, s2)` is the whole rule, and it has one subtle
half: **odd and unchanged is not safe**. A writer that is inside has
not yet bumped the counter past the value the reader saw, so the two
reads *agree* while the data is being torn. A reader that tests only
"same value" accepts the torn data; a reader that tests only "even"
spins on a slow writer forever. The function requires even **and**
unchanged, and the test asserts the odd-and-unchanged case is refused.

`seqlock_begin_write` also panics on an odd counter: starting a write
then means two writers overlapped, and the second one's data is what
readers will see.

### 44.4. RCU

Publish / read / retire / reclaim, with the two rules that make it safe
and that are easy to state wrongly:

* A reader may hold a pointer to a published object **only** for as
  long as it is inside a read-side critical section.
* A retired object may be freed **only** once no reader can still be
  inside one.

`rcu_try_reclaim` frees everything retired and returns the state
unchanged when `readers > 0` — that is the entire correctness
argument, and it is a value a test can assert. The `rcu_unsafe` /
`rcu_safe` counter is the same window for a reader that cannot wrap
its access.

### 44.5. Hazard pointers

For a reader that cannot hold a critical section around the whole
dereference. `hazard_acquire` publishes the pointer and then
**re-reads the location**, comparing the re-read against what the
reader loaded; a difference means a writer moved the pointer in
between, and the reader must start over. Without that re-read a retire
between the load and the publish is missed entirely, and the pointer is
freed under the reader. `hazard_release` drops the hazard, and a
leaked hazard costs memory rather than safety — every non-zero hazard
count defers every reclaim, which is the asymmetry that makes the
protocol's failure mode cheap.

### 44.6. The lowering, and a known gap

`asm!` is what a lock-free primitive lowers to (Stage 83 gave the
register and clobber rules a kernel needs), and the gate checks what
the compiler owns: the **memory-operand class** (`in(mem) x` → `"m"`,
which is the location half of a read-modify-write) and the **default
`"cc"` and `"memory"` clobbers** that make an access a fence the
compiler will not move memory across.

**The gap, stated rather than papered over:** a *locked*
read-modify-write needs a **memory destination**, and HLS's `asm!` has no
`"+m"` write constraint. The assembler correctly refuses a locked
*register* destination, so `lock addq %rcx, %rax` does not assemble.
`lock cmpxchgq` — the canonical CAS-loop primitive — does, because it
names a memory operand in the template. The gate **pins this gap**: it
asserts the compiler accepts a locked-add source and that the
assembler then rejects it with its memory-destination rule, so a later
release that closes the gap turns this check red instead of silently
leaving the docs wrong.

### 44.7. What the tests prove

`tests/ok/feat_stage90_atomics.hls` runs 54 numbered assertions on the
interpreter AND as a native binary (hosted and `-nostdlib`): the four
orders and both bits, the store rule, the order-strengthening check, the
RMW chain, the CAS success/failure/give-up cases, the seqlock even-odd
protocol and the reader's rule (including odd-and-unchanged), RCU's
reclaim precondition with and without a reader inside, and the hazard
re-check.

`make atomics-acceptance` (6 sections) runs those on all three
execution paths, checks the lowering's memory class and clobbers, pins
the locked-RMW gap described above, and runs the demo and the tools.

## 45. Verified interrupt-safety — no allocation in IRQ context

An interrupt handler runs on the interrupted context's stack while that
context may be anywhere — including inside `malloc`, holding the
allocator's own lock. One allocation in IRQ context is a deadlock or a
corrupted heap, and neither shows up in tests; both show up at 3 a.m.
on hardware. Stage 91 makes the property **proved, not hoped**: the
compiler rejects any `#[irq_handler]` that can reach an allocation,
transitively through its whole call graph, with a witness chain naming
the path — and it does so with the same words from BOTH front-ends
(`boot.py --check` and `hlc --audit`).

### 45.1. The property

For every function marked `#[irq_handler]` or `#[irq_handler(N)]`, the
checker walks the call graph breadth-first from the handler (including
the handler itself and the synthetic `@default.<Struct>` nodes a
construction can pull in). If ANY reached node contains a may-allocate
construct, the program is rejected:

```
#[irq_handler(32)] on 'kbd_isr' is not interrupt-safe: an allocation
may be reached through kbd_isr -> enqueue — 'enqueue' calls the builtin
'read_file'. An interrupt handler runs while the interrupted code may
hold the allocator lock; it must not allocate.
```

The witness chain is the SHORTEST path (breadth-first, sorted enqueue),
so it is deterministic: the bootstrap re-compilation stays
byte-identical, and both front-ends print the same words. A bare
`#[irq_handler]` reports without the vector number; the audit publishes
one line per proved handler:

```
  Interrupt safety (Stage 91): every #[irq_handler] is proved to reach no allocation:
    IRQ vector 32: 'kbd_isr' — allocation-free (proved over 2 call-graph nodes)
```

### 45.2. The conservative classification

"May allocate" wins every tie. The verifier reasons about the
LANGUAGE, not about one layout decision: a list the escape analysis
WOULD place on the stack still counts, because an IRQ handler has no
business building lists at all — the refinement is deliberately not
wired. The may-allocate constructs, each with the phrase the
diagnostic uses:

| Construct | Why it allocates | Diagnostic phrase |
|---|---|---|
| `[a, b, ...]` | `hl_list_new` + element boxes | `builds a list` |
| `map_new()` | `hl_map_new` (calloc'd slots) | `calls the builtin 'map_new'` |
| `s + t` on `str` | `hl_str_concat` | `concatenates strings` |
| `str(x)` on int/float/bool, the `to_str()` methods | `hl_str_from_*` | `converts a value to its text form` |
| `list.push(v)` | `hl_list_push` reallocs (the array MOVES) | `calls 'list.push' on a heap list` |
| `map.set(k, v)` | may grow (`hl_map_grow`) | `calls 'map.set' on a heap map` |
| `map.keys()` | builds a fresh list | `calls 'map.keys' on a heap map` |
| `s.slice/split/trim` | fresh heap strings | `calls 'str.slice' on a string` (etc.) |
| `chan.send / try_send` | message nodes malloc | `sends on a channel` |
| `clone(x)` | argument is an owned heap type by rule | `clones a heap value` |
| builtins returning a fresh heap value (`read_file`, `args`, `range`, `join`, `chr`, `env_get`, `fs_read_dir`, the spawn/stream family, ...) | fresh `str`/`list`/`map`/handles | `calls the builtin 'NAME'` |
| an `extern "C"` call | opaque to this proof — the C side can malloc | `calls the extern fn 'NAME' (a C call this proof cannot see into)` |

NOT may-allocate: scalar arithmetic and comparisons, indexing and
`.get/.set/.pop/.len/.has/.get_or` (within capacity), `str.find /
contains / starts_with / ends_with / byte_at / to_int`, enum and struct
construction (plain C structs; a building field default is caught
through its own `@default` node — `the field default of struct 'X'
builds a list`), `panic`, `print`, and the effectful-but-flat builtins
(`write_file`, the `net_*` fd operations, the `math_*` family, the
`int_*` bitwise family, `clock_ms`, the thread family).

### 45.3. The two documented trust decisions

**`asm!` is not an allocation.** Its operands are register-resident by
the Stage 83 contract, and the template carries no call the compiler
could mis-pick. Trusting the template is the same trust the ABI
already gets — an MMIO EOI write or a TSC stamp inside a handler is
normal IRQ work, and rejecting it would make the mmio/port/atomics
handlers of Stages 87–90 unusable. The contract is: an `asm!` template
must not transfer control to an allocator, exactly as it must not
clobber a compiler-owned register.

**An `extern "C"` call IS an allocation.** The proof cannot see into
C, so the conservative classification treats the call site as
allocating. A handler that must reach C should wrap the call behind a
pure Halis function that the kernel controls — or the C side should be
allocation-free by its own discipline; the verifier refuses to guess.

### 45.4. Ordering and parity

The pass runs after the effects fixpoint (the call graph must be
complete; the alloc sites the body checks recorded must all exist) and
before the Stage 82 stack budget, in both front-ends. The
classification tables live once per front-end — `ALLOC_BUILTINS` /
`ALLOC_METHOD_OPS` in `boot/checking/helpers.py`, mirrored verbatim as
`alloc_builtin_reason` / `alloc_method_reason` in `src/hlc/checker.hls`
— and the gate proves the two reject the same programs with the same
words, per the Stage 86 parity protocol.

### 45.5. What the tests prove

Eight fail programs pin the rejected shapes (a list literal in the
handler itself, a concatenating helper, a file-reading helper, a
`clone`, an extern call, a map construction, a building field default,
`str(int)`), each rejected IDENTICALLY by both front-ends. Nine
synthesized probes cover the rest of the may-allocate table; a safe
probe (reads, compares, `to_int`, a pure helper, the frame's fields)
is accepted on both. The witness-chain section proves the transitive
shape and the shortest-path rule. `tests/ok/feat_stage91_irqsafe.hls`
runs the accepted world on the interpreter, natively, and as a
`-nostdlib` image: handlers that account ticks, stamp through `asm!`,
and never touch the heap.

`make irqsafe-acceptance` (7 sections) runs all of it plus the audit
lines, the demo, and the tools.

## 46. Cross-bootstrappable build — interpreter to freestanding hlc

The bootstrap ladder used to end at a hosted compiler: Stage-0 (the
Python interpreter running `hlc.hls`) builds `hlc.c`, gcc links it
against libc, and the native `hlc` re-compiles its own source
byte-identically. Stage 92 extends the ladder one rung further:

```
Stage-0  ->  hosted hlc  ->  freestanding hlc (bin/hlc-fs)
```

`bin/hlc-fs` is the compiler compiled WITH NO LIBC: linked
`-ffreestanding -nostdlib`, zero undefined libc symbols, entering
through its own crt0. It compiles programs — and recompiles the
compiler itself — byte-identically to the hosted compiler. The
property the ladder proves: **the last stage is the same source as the
first, however it was built**.

### 46.1. The flag

`hlc --no-libc` compiles a HOSTED source (a crate with `main`, OS
effects allowed) against the no-libc runtime instead of libc. The
emitted TU differs from the hosted one in exactly four ways:

* the no-libc prelude replaces the libc includes (`HL_NO_LIBC 1`,
  three freestanding headers + stdarg, zero libc headers);
* `main` takes the ABI's third argument and captures it:
  `int main(int argc, char** argv, char** envp) { hl_environ = envp; ... }`;
* a crt0 follows main: a NAKED `_start` (naked for the same reason the
  freestanding entry is — the prologue must not move RSP before the
  realignment) that reads argc/argv/envp off the initial stack,
  realigns, calls main, and exits via a raw `exit_group` with main's
  return value;
* the runtime's libc-name shims (`#define fopen hl_nl_fopen`, ...)
  route the reached libc calls to syscall-backed definitions.

`--no-libc` on a `#![freestanding]` crate is rejected with its own
diagnostic — a freestanding crate already emits its own `_start` and
its own runtime; the flag is the HOSTED-source build mode, and the
combination is a contradiction the compiler states plainly.

### 46.2. The no-libc runtime

The prelude shares the freestanding prelude's extracted blocks (the
hand-rolled memory/string primitives, the dead hosted-runtime
declarations, the exact-bit float predicates) and adds:

* **the raw syscall layer** — one inline-asm block per architecture
  (x86-64 native; aarch64 and riscv64 numbers carried for same-arch
  cross builds): `read/write/close/openat/mmap/getcwd/newfstatat/
  exit_group`;
* **the mmap-backed arena** — same shape as the freestanding bump
  arena (8-byte size header, realloc copies), but the backing store is
  1 GiB of RESERVED virtual address space committed by touching,
  because a self-hosting compile allocates far beyond a static 1 MiB
  (RSS grows only for the pages actually touched);
* **fd-backed std streams** — `FILE` is `{ int fd; }`, `stdout`/`
  stderr` are fds 1 and 2, and `fopen/fread/fwrite/fclose/fputc/
  fflush` are real definitions over `openat`/`read`/`write`;
* **the shims the compiler reaches** — `fprintf`/`snprintf` (a bounded
  formatter: `%s %c %% %d %u %ld %lld %f/%.Nf`; unknown specifiers
  pass through literally), `exit`, `atexit` (no-op — the PGO dump
  never runs in a no-libc build), `getenv` (scans the captured
  environ; understands the glibc `getcwd(NULL, 0)` convention),
  `getchar`, `strtod` (long-double accumulation, correctly rounded for
  every input with up to 17 significant digits; exponents clamp at
  ±400), `realpath` (TEXTUAL canonicalization — it resolves `.` and
  `..` and collapses separators but does not follow symlinks, which
  would need readlink loops), `strncpy`, `getcwd`, and `stat` — a
  static function literally named `stat` (a macro would mangle the
  `struct stat st` declarations), backed by `newfstatat` into the real
  144-byte kernel layout, so `file_exists` / `fs_size` / `fs_is_dir`
  answer with real data;
* **`simd_cpu_supports`** probes the same feature bits with a raw
  CPUID instead of `__builtin_cpu_supports`, which would drag in GCC's
  `__cpu_model` from libgcc.

### 46.3. The honest gaps

A no-libc TU must COMPILE even where it cannot RUN (the same rule the
freestanding prelude established: dead sections compile,
`-Wl,--gc-sections` drops them). But the line is drawn at the LINK:
the concurrency runtime's pthread *types* are declared so its sections
compile, while the pthread *functions* stay undeclared — a `--no-libc`
program that reaches `spawn()` fails the link on `pthread_create`;
one that reaches `fs_read_dir` fails on `opendir`; libm users fail on
the math names. The gate pins this: the gap is a named undefined
symbol, not a silent misbehavior. (Threads need a libc or a runtime
nobody has written for this mode; pretending otherwise would hide the
fact.)

### 46.4. What the gate proves

`make xbootstrap-acceptance` (7 sections): the flag and its conflict
rule; the runtime shape (syscall layer, 1 GiB arena, fd streams, zero
libc headers); the full ladder (`make bootstrap-nolibc` — the
freestanding compiler recompiles the compiler byte-identically and
agrees with the hosted compiler byte-for-byte); the binary's honesty
(`ldd`: not a dynamic executable; `nm -u`: no libc symbols); parity —
hosted and `no_std` programs compile byte-identically and `--audit`
agrees word for word; a real no-libc program (file write/read, env,
cwd, float and int conversions) running to the interpreter's exit
code; and the pinned gaps (spawn → `pthread_create`, directory listing
→ `opendir`, each a named link failure).

## 47. Bare-metal targets — `x86_64-unknown-none` first

Stage 92 ended the bootstrap ladder at a freestanding compiler. Stage
93 turns to the images that compiler BUILDS: `--target <triple>` names
the bare-metal machine the C is meant for, and the first three triples
are the roadmap's Stages 93–95 — `x86_64-unknown-none` (this stage),
`aarch64-unknown-none` (Stage 94) and `riscv64-unknown-none`
(Stage 95). `-none` is the ABI: no OS, no libc, no hosted runtime —
the machine the C backend has been able to describe since Stage 77,
now named as a first-class build.

### 47.1. The flag

`hlc --target x86_64-unknown-none` (and the same flag on `boot.py`)
does three things:

* **it implies `#![freestanding]`** — a bare-metal image has no OS to
  host it. The implication is applied after the parse (an explicit
  `#![freestanding]` in the source must not trip the duplicate-
  attribute guard) and before the check, so the whole freestanding
  boundary — std banned, extern banned, effects banned — travels with
  the triple. The `--audit` output states both facts, identically
  from both front-ends:
  `Crate mode: #![freestanding] ...` and
  `Target: x86_64-unknown-none (bare-metal, integer-only)`;
* **it enforces the integer-only discipline** (§47.2);
* **it stamps the C** with
  `// target: x86_64-unknown-none (bare-metal, integer-only, freestanding)`
  so the image's provenance survives into the artifact.

Two flag combinations are refused, with the same words from both
front-ends: `--no-libc` (the HOSTED no-libc mode — its crt0 captures
argc/argv/envp and calls main, the exact opposite of a bare-metal
image whose `_start` IS the program) and `--target-feature` (every
SIMD ISA the fast paths know computes in floating-point registers the
kernel has not saved). An unknown triple is refused with the registry
in the message.

### 47.2. The integer-only discipline

A kernel may not touch the FPU before it has saved the FP state — and
on the bare-metal toolchains the hardware or the compiler refuses
outright (`-mgeneral-regs-only` on x86-64 and AArch64; rv64imac has no
float registers at all, so a float operation lowers to a soft-float
libgcc call that `-nostdlib` cannot resolve). Halis refuses it FIRST,
at compile time, at the two places a float value can be born:

* a **float literal** — `float literals are not available on target
  <triple> (bare-metal targets are integer-only)`;
* a **float type annotation** — struct fields, enum payloads,
  parameters, let bindings and return types all funnel through
  `require_type` (plus the return check, which has its own diagnostic
  and is hooked separately): `the type '<T>' is not available on
  target <triple> (bare-metal targets are integer-only)`.

There are no other births. With no float literal and no float
annotation in the crate, no float-typed value can exist, so no float
arithmetic can type-check — the discipline is closed, not heuristic.
Both front-ends implement the same hooks and emit byte-identical
messages; the gate compares them word for word.

### 47.3. The image

The C backend's naked `_start` (Stage 77) already carries all three
architectures' raw-syscall exit behind `#if defined(__x86_64__) /
__aarch64__ / __riscv`; a bare-metal build changes the RUNTIME around
it, not the entry:

```
hlc --target x86_64-unknown-none prog.hls prog.c
gcc -O2 -mgeneral-regs-only -ffreestanding -nostdlib -nostartfiles \
    -fno-stack-protector -fno-pie -no-pie -ffunction-sections \
    -Wl,--gc-sections,-T,targets/x86_64-unknown-none.ld \
    -o prog prog.c
```

`targets/x86_64-unknown-none.ld` places the image at **1 MiB** (where
a Multiboot2 bootloader or `qemu-system-x86_64 -kernel` puts it), and
`-ffunction-sections` gives `_start` its own input section so the
script's `KEEP(*(.text._start))` pins it to the base — the first
instruction of the image IS the entry, which is what a loader that
jumps to the base address (rather than to the ELF entry point)
requires. The Stage 84 metadata sections and the Stage 85 boot-header
keeps carry over from `link.ld`, so a `#![boot_header(multiboot2)]`
crate links unchanged; `.eh_frame` is discarded (no unwinder, no
unwind tables), `.bss` is `NOLOAD`. The image runs on any x86-64 host:
a freestanding image needs no OS cooperation beyond the raw exit
syscall.

`hlcross --target` drives the whole pipeline (hlc `--target` + the
freestanding link + the script), and refuses `--target-feature` on
bare-metal triples for the same reason the compiler does.

### 47.4. What the gate proves

`make triple-x86_64-acceptance` (8 sections): the CLI surface (the
registry, and the refused combinations — same words from both
front-ends); the integer-only rejects (eight probes — a literal, a
parameter, a return, a struct field, an enum payload, a let, a
`list[float]` element, a `Cell[float]` argument — each rejected by
both compilers with the same words, and each still a LEGAL hosted
crate, which is why they live in `tests/bare/` and not
`tests/fail/`); the freestanding implication (audit parity on a crate
that never declared it, std refused); the emission shape (the stamp,
the 3-header TU, the x86-64 exit branch); the image (ELF64 LE,
EM_X86_64, entry 0x100000, `_start` the lowest symbol, zero undefined
symbols, the probe runs on the host and exits 42); the orchestrator
(hlcross builds the working image end to end); the linker script's
shape; and the tools.

## 48. Bare-metal ARM — `aarch64-unknown-none`

Stage 94 extends `--target` to the ARM triple: `hlc --target
aarch64-unknown-none` is the x86-64 contract (§47) on AArch64 —
freestanding implied, integer-only enforced, C stamped — plus the
parts that could not be proven until a cross toolchain entered the
gates:

* **the Stage 77 entry branch now assembles.** The naked `_start`'s
  `#elif defined(__aarch64__)` branch was written in Stage 77 but
  never ASSEMBLED (no gate had an AArch64 toolchain). Its first
  instruction was x86's `call` — dead on arrival on ARM. Stage 94
  fixes it to `bl hl_boot` (hl_boot's return value arrives in x0, the
  exit_group syscall's argument; `mov x0, x0` remains the explicit
  no-op it always was) and the gate pins the branch shape;
* **the entry arms its own stack.** No loader on the virt boards
  hands the image an SP (QEMU's direct entry arrives with SP=0, and
  hl_boot's first push faulted at 0xffff...ff0 before any user code
  ran), so both non-x86 branches load `__stack_top` — 64 KiB
  reserved by the linker scripts, NOLOAD, 16-aligned — before the
  call. x86-64 keeps its handoff: firmware there hands `_start` a
  usable RSP;
* **`hl_boot` is `__attribute__((used))`.** The definition is
  referenced ONLY from the entry's inline-asm string, invisible to the
  C compiler. Clang driving `-c` and the link in one step (zig cc)
  optimizes the unreferenced definition away and the link dies on
  `undefined symbol: hl_boot`. The attribute pins it into the object
  (SHF_GNU_RETAIN, honored by `--gc-sections`); it sits on its own
  line so the Stage 77 gate's function splitter still sees the
  `T name(...) {` shape;
* **the reference board is QEMU's `virt` machine**: DRAM base
  0x40000000 (the linker script's `. = 0x40000000;`), the PL011
  console at 0x09000000, plain `-kernel image.elf` for the boot (the
  ARM boards have no `none` firmware spelling — `-bios none` reads
  as a ROM filename and dies — and they ship no default firmware
  either, so the direct `-kernel` path is the whole story). Every
  allocatable note has an explicit home after `.text` in the script:
  the cross-gcc's `--build-id` orphan, placed at the image base on
  binutils < 2.44, used to push the entry 0x30 past the DRAM base.
  `targets/aarch64-unknown-none.ld` places `_start` first, so the
  base address IS the entry for loaders that jump there rather than
  to the ELF entry point;
* **the device demo writes the PL011 through ONE self-contained
  `asm!` template** — no operands, no clobber list. The template saves
  and restores the two temporary registers it uses (x9/x10), so the
  Stage 83 contract ("asm! touches no registers" — whose
  named-register model is x86-64 today) stays true, and the default
  memory clobber covers the device store. The interpreter CHECKS the
  demo and refuses to EXECUTE it (the documented asm! boundary).

`hlcross --target aarch64-unknown-none` finds the bare-metal
toolchains first (`aarch64-none-elf-gcc`, `aarch64-elf-gcc`), then the
Linux cross-compiler (`aarch64-linux-gnu-gcc` — a no-libc link simply
never requests libc), then zig cc. One toolchain subtlety is pinned:
zig spells the bare-metal OS `freestanding`, and rejects the
Rust-style `-unknown-none` only at LINK time — the orchestrator
translates the triple for zig (`-unknown-none` → `-freestanding-none`)
and passes every hosted triple through unchanged.

The gate (`make triple-aarch64-acceptance`, 8 sections) runs the
Stage 93 shape under the AArch64 triple and adds the two new proofs:
the entry branch assembles (cross-linked image: ELF64 AArch64,
EM_AARCH64=183, entry 0x40000000, zero undefined symbols; without a
toolchain the SKIP keeps the C and names the triple), and the
documented boundaries (the interpreter's asm! refusal; the QEMU virt
boot prints `bare aarch64 OK` wherever QEMU exists).

## 49. Bare-metal RISC-V — `riscv64-unknown-none`, the trio complete

Stage 95 completes the bare-metal trio: `hlc --target
riscv64-unknown-none` is the §47 contract on RISC-V, with the parts
that make it the most self-evidently integer-only of the three:

* **rv64imac has no float registers.** The bare-metal ISA (base
  integer + multiply/divide + atomics + compressed) is the hardware
  backstop behind the compiler's discipline: a float operation has
  nowhere to go — GCC-style toolchains lower it to soft-float libgcc
  calls a `-nostdlib` link cannot resolve, and the gate verifies the
  DISASSEMBLY carries zero FP instructions (`fld/fsd/fmv.x/fcvt...`);
* **the reference board is QEMU's riscv64 `virt` machine**: DRAM at
  0x80000000 (the script's base; the `-bios none` reset vector enters
  there, which is why `_start` is pinned first — and enters with SP=0,
  so the riscv entry loads `__stack_top` before `call hl_boot`, the
  same 64 KiB the aarch64 script reserves), the NS16550A UART at
  0x10000000, and — the RISC-V bonus — the **SiFive test finisher** at
  0x100000: writing `0x3333 | (code << 16)` makes QEMU exit with
  `code`, the one bare-metal run with a REAL exit code without a
  semihosting harness. The demo's finisher write carries 42, the same
  number all three probes close at;
* **the toolchain surface is pinned where it surprised**: GCC-style
  `-march=rv64imac -mabi=lp64` drives gcc-flavoured cross-linkers;
  zig cc rejects GCC's `-march` ("unknown CPU"), so for zig the
  orchestrator drops it and keeps `-mabi=lp64` — the soft-float ABI is
  what matters, and integer-only code brings no FP instructions.

`hlcross --target riscv64-unknown-none` keeps Stage 26's detection
order (`riscv64-unknown-elf-gcc`, `riscv64-elf-gcc`,
`riscv64-none-elf-gcc`, then the Linux cross-compiler with the
freestanding flags) plus zig cc from step 1. The Stage 26 gate now
runs an integer-only probe through the bare pipeline (and asserts the
hosted riscv demo is REFUSED — the discipline travels with the
triple).

The gate (`make triple-riscv64-acceptance`, 8 sections) runs the trio
shape under the RISC-V triple: the CLI refusals, the eight probes at
byte parity, the audit parity, the `call`/`ecall` entry branch, the
image (ELF64 RISC-V, EM_RISCV=243, entry 0x80000000, zero undefined
symbols, zero FP instructions), the optional QEMU boot (banner AND
exit 42), the script shape, and the completed registry — all three
bare-metal triples named by `--list-targets`.

## 50. ELF symbol-table emission + debug-info — DWARF 5

Stage 96 closes Phase VI with the image describing itself: `hlc
--debug` maps the generated C back to the Halis source (so the C
compiler's `-g -gdwarf-5` produces DWARF 5 that names `.hls` files and
lines), and `hlc --symbols <manifest>` writes the symbol table of
every definition the compiler emits. A kernel built with the Stage
93–95 triples can now be debugged where kernels are debugged — gdb,
addr2line, `objdump -S` — and the image's symbol table can be checked
against what the compiler says it emitted.

**The mapping (`--debug`).** The lowered C carries `#line` directives
at statement granularity: the function's `fn` line before its
signature, each statement's line through the one dispatcher every
statement flows through, and a closing directive that hands the
numbering back to the generated C file between bodies (the output
file's basename — which is why `--debug` refuses a stdout build: the
markers must name the file). The rules are exact:

* every non-generic user function maps to the `.hls` file it was
  parsed from (the entry path as given, or an imported module's
  resolved path) — `FnInfo` carries it from the parser;
* everything the COMPILER generates maps to the generated C: the
  runtime prelude, the struct/enum/clone helpers, the generic
  specialisations, the spawn trampolines, the entry. Machine code with
  no Halis statement behind it does not claim one;
* the granularity is the statement: the lines a statement lowers to
  all carry that statement's line, which is what a debugger stepping
  Halis source wants. Expression-level granularity would claim
  precision the lowering does not preserve;
* DWARF 5 itself is the driver's choice — the C is compiled with
  `-g -gdwarf-5` (or `hlcross --debug`, which passes both to the C
  compile). The mapping is versionless; the gate pins 5.

**The manifest (`--symbols`).** One post-pass over the assembled C
records every column-0 definition the compiler emitted:
`<binding> <section> <symbol> [<source>]`, where binding is
`global|static`, section is `text|rodata|data|bss` (the declaration's
class: a body is text, `const` is rodata, an initializer is data, a
bare object is bss), and a user function's row carries its
`<file>:<line>`. The scanner is exact where the compiler is exact —
function signatures end in ` {`, objects in `;` — and the gate holds
it to the claim both ways: in the freestanding image (no libc), every
symbol `nm` reports that is not the linker script's own or one of
GCC's `.part.N` partial-inline clones must be in the manifest; in the
hosted image, every `hl_*`/`usf_*`/`main` symbol must be. A definition
the scanner misses turns the gate red instead of the kernel's debug
session. The manifest classifies DECLARATIONS; the C ABI's placement
of a zero-initialized object in `.bss` is the image's business, and
the gate checks classes only where the two accounts cannot disagree
(text, and bss for bare objects).

**Both flags are emission-level**: they compose with `--target` (a
bare-metal image with DWARF naming kernel source), with `--no-libc`,
and with every optimisation flag; they change no check, no diagnostic,
and no default output byte. The acceptance gate (`make
debuginfo-acceptance`, 7 sections) runs the CLI refusals, the marker
and reset shapes, the DWARF version + decoded line table + addr2line
answers, the manifest shape, the image-vs-nm completeness both ways,
the orchestrator, and the no-libc mode + tools — plus the demo
`examples/dbg_demo.hls`, three functions on stable lines whose truth
the gate pins line by line.


## 51. SMT-based loop-invariant inference

The interval engine (26.4) proves bounds by OVER-approximating loops
with widening; Stage 97 discovers invariants EXACTLY. `hlprove
--infer-invariants` summarises every loop, generates candidate
invariants from templates, and lets an SMT solver decide — only
solver-verified facts are reported as inferred. The stage closes the
"non-interval facts" row that 26.8 deferred: congruence classes and
relational bounds are now machine-checked, not widener guesswork.

### 51.1. The pipeline

```
python3 tools/hlprove.py file.hls [--infer-invariants] [--smt]
make infer F=file.hls        # the same, make-native
make infer-smt F=file.hls    # also writes the obligation files
```

For every loop of every (non-extern) function the engine builds:

1. **Entry facts** — the interval engine's state at the loop head,
   snapshotted through a hook in `propagate_stmts` (a deep copy taken
   BEFORE the loop is processed; for-ranges snapshot before the loop
   variable is bound). Numeric bounds become SMT assertions; symbolic
   length bounds have no QF_LIA encoding and are skipped.
2. **The transition relation** — for every loop-carried int variable,
   an affine summary `x' = a·x + Σ ±y (or ±y') + c` with at most two
   variable terms, `x' =` literal, or **UNMODELED**. Statement order is
   respected: a right-hand side referencing a variable assigned earlier
   ON THE SAME PATH reads the NEW value (the primed one); branches walk
   their own path-order copy. A conditional update becomes a
   DISJUNCTION of branch transitions plus the identity step for the
   fall-through path. An unmodeled variable is encoded as a FREE primed
   constant — the standard over-approximation — so anything the
   summariser does not understand (non-affine arithmetic, a nested
   loop writing the variable, a second assignment needing composition,
   return/break/continue escapes) loses precision, never soundness: a
   free x' refutes any candidate that is not genuinely inductive.
3. **The condition** — `while v op (literal | variable)` shapes are
   encoded; anything else contributes no condition assertion (a
   stronger preservation requirement — acceptance stays sound, some
   valid candidates are lost).

### 51.2. Candidate templates

| Tag | Template | Note |
|-----|----------|------|
| `entry-bound` | `lo <= x`, `x <= hi` from the entry interval | refused automatically when the step crosses them |
| `cond-bound` | while `x < e` step c>0 gives `x <= e + c - 1`; the four comparison shapes analogously | the OVERSHOOT-WEAKENED bound: `while i < n { i = i + 2 }` yields `i <= n + 1`, not `i <= n` |
| `range` | `i >= a`, `i <= b` for `for i in range(a, b)` | the loop variable is fresh-bound from the start and steps by 1 |
| `modular` | `x ≡ x0 (mod \|c\|)` for a constant step with an exactly-known start | the non-interval family: `x' = x + 4` keeps `x ≡ 0 (mod 4)` forever |

### 51.3. The obligations and the strengthening loop

Each candidate is decided by TWO QF_LIA queries:

- **initiation**: `entry-facts ∧ entry-eq ∧ (a < b) ∧ ¬cand` is UNSAT.
  The `a < b` guard is for-range only — a for-variable is bound only
  when an iteration runs, so an empty range vacuously satisfies every
  candidate; a while head state exists from the entry on, so its
  initiation has no guard.
- **preservation**: `cand ∧ accepted ∧ env-facts ∧ cond ∧ transition ∧
  ¬cand'` is UNSAT. `accepted` is the candidates already verified in
  THIS loop (the classic strengthening: `s >= 0` for `s' = s + i` is
  inductive only together with `i >= 0`), which is why candidates on
  variables READ by other transitions are verified first. `env-facts`
  are the entry facts about NON-carried variables — a parameter's
  requires-bound holds at every head state (`while i < n { i = i +
  step }` with `requires step >= 1` keeps `i >= 0`; without the
  environment a free `step` could be negative).

Verdict order and honesty: a candidate failing initiation is refused
as `initiation`; failing preservation as `preservation`; a solver
verdict of `unknown`/timeout refuses too. NOTHING is reported as
inferred without an unsat verdict — and with no z3 binary and no
z3-solver module the mode reports the candidates as UNVERIFIED and
claims nothing (install one: `pip install z3-solver`).

### 51.4. What inference is NOT

- **No codegen dependency.** Inference is analysis-only: `-O fast`
  elision is still decided solely by the interval engine (26.4), whose
  annotations never consult an external solver. A tool-side SMT fact
  cannot change a binary — the differential suite is unaffected by
  construction, and `make invariant-acceptance` re-proves the demo's
  native output identical to the interpreter's.
- **Not a whole-body SMT encoding.** The transition language is the
  affine fragment above; the deferred row in 26.8 about full function-
  body encoding stays deferred.
- **Loop-head convention.** An invariant is claimed at the loop HEAD
  (before the condition evaluation), the Hoare-style point: it holds
  on entry, is preserved by every iteration, and `invariant ∧ ¬cond`
  describes the exit state. For-range vacuity is handled by the
  runs-guard, not by weakening the convention.

### 51.5. The gate

`make invariant-acceptance` (six sections, requires a decider — the
gate says which to install when neither exists): the engine battery
(strengthening, entry equations, range bounds, disjunctive
transitions, congruence), the soundness flips (the step-2 overshoot
must refuse `i <= n` while keeping `i <= n + 1`; the `-2` skipper must
refuse `i >= 0` while discovering the true floor `i >= -1`; the
shrinking counter under `i < n`; the unmodeled and escaping bodies
claim NOTHING), the obligations (every verified segment re-decides
unsat from its dumped `.smt2` — `<fn>__L<line>.smt2`, reset-separated
like the contract bridge), the CLI surface, the demo (`examples/
invariant_demo.hls`, interpreter vs native identical), and the tools.

---

## 52. Refinement types — the lightweight fragment

Types can now carry their own invariant: `T where <pred>` attaches a
pure boolean predicate over the reserved binder `self` to a primitive
type. The declaration is the documentation, the checker validates it,
and the runtime enforces it at every boundary the value crosses.

```hls
struct Ledger {
    id: str where self.len() > 0,
    funds: int where self >= 0
}

fn apply(l: Ledger, amount: int where self != 0) -> Ledger
fn square_diff(a: int, b: int) -> int where self >= 0
let den: int where self != 0 = after_gift.funds
```

### 52.1. The lightweight fragment (what `where` attaches to)

| Position | Accepted | Rejected with |
|----------|----------|---------------|
| fn parameter types | yes (`amt: int where self > 0`) | — |
| fn return types | yes (`-> int where self >= 0`); NOT on generic fns | "lightweight fragment" error on generics |
| `let` annotations | yes (`let x: int where self >= 0 = ...`) | — |
| struct field types | yes (`funds: int where self >= 0`) | — |
| container elements / type arguments / enum payloads / loop variables | no | "refinements are not supported in this position" |
| extern declarations | no (C cannot enforce the invariant) | "extern declarations" |
| non-primitive bases | no (`T{...}` on structs, enums, type params) | "only supported on primitive types" |

Base types: `int`, `float`, `bool`, `str`. The predicate grammar is
exactly the contract-expression grammar (26.1) restricted to the
binder: literals, `self`, arithmetic, comparisons, `&&`/`||`/`!`,
`len(self)` / `self.len()`. No other identifiers (cross-value
constraints belong in a `requires` clause), no calls. The predicate's
canonical text — the whitespace-collapsed source slice — is its
identity: two slots with the same text share one parsed predicate and
flow between them without re-checking.

`where` is a new reserved keyword (grep-audited like `extern`,
`requires`, `ensures`, `asm` before it).

### 52.2. Runtime guards — every boundary checks

A value enters a refined slot only through the guard:

| Boundary | Guard site | Panic message |
|----------|-----------|---------------|
| refined parameter | fn entry (callee side), before `requires`, before the `#[tail_call]` label — a tail rebind re-runs it, matching the interpreter's re-check | `parameter 'amt' of 'apply'` |
| refined return type | every `return`, on the same temp the `ensures` check uses | `return value of 'apply'` |
| refined `let` | the value lands in a temp, the pred reads the temp, the binding takes the temp (single evaluation guaranteed) | `variable 'x'` |
| assignment to a refined binding or refined field | same temp discipline | `variable 'x'` / `field 'Ledger.funds'` |
| struct construction | inside the generated constructor — provided values AND defaults | `field 'Ledger.funds'` |

A violation is a clean panic (exit 101), word-for-word the same
sentence in the interpreter and the native build. Refinement guards
are **always-on semantics**: unlike `--contracts` (26.3) they are not
gated by a flag, and they are emitted in both default and `-O fast`
builds. What changes between builds is only the PROOF side below.

### 52.3. The proof side — proven sites run guard-free

The checker and the interval engine (26.4) discharge guard obligations
statically; a PROVEN site emits no check:

1. **Constant values** — a compile-time-constant value (integer
   literals and const-foldable integer arithmetic) is evaluated
   against the predicate at the site: provably FALSE is a compile
   error (`half(0)` against `x: int where self > 0` never compiles —
   the same call-site discipline as `requires`, 26.2), provably TRUE
   elides the guard. Non-constant forms defer to runtime.
2. **Same-predicate flow** — assigning a binding whose predicate text
   is IDENTICAL to the target's needs no re-check (`let b = a` where
   both are `int where self >= 0`).
3. **Interval proof** — the proof pass computes the interval of the
   value expression from the current facts; if the interval implies
   the predicate, the guard is elided and the target's facts tighten
   to the post-guard interval (sound: execution only reaches past the
   guard when the predicate held). This is the bridge to `-O fast`:
   `d: int where self != 0` makes `n / d` `div_safe` inside the body,
   exactly like `requires d != 0` — and a post-guard `!= 0` fact
   elides divisions LATER in the same body too.

Elisions are proof-based, not mode-based: a proven site is guard-free
in default and `-O fast` builds alike (the guard count per program is
mode-independent, pinned by the gate). The elision soundness rules of
26.4/26.9 apply unchanged: loop-carried facts are widened, killed
facts stay killed, and the INT64_MIN/-1 dividend corner still blocks
`div_safe` unless the dividend's lower bound is known.

Refined parameters seed interval facts at fn entry (before the body
pass), so refinements feed the existing elision machinery with zero
new codegen rules. Functions with refined signatures keep their
standalone bodies under `--lto` (the same rationale as contracted
fns: the entry guard must run exactly once per real call).

### 52.4. Composition — refinements compose into proofs

The acceptance example demonstrates the intended style:

```hls
fn ratio(num: int where self >= 0, den: int where self != 0) -> int {
    return num / den
}
```

Two refinements on two parameters make the division provable: `num >= 0`
bounds the dividend away from INT64_MIN, `den != 0` proves the divisor.
Under `-O fast` the emitted body is `return (u_num / u_den);` — no
panic check in the hot path — while the fn entry still guards both
parameters. Data invariants stated once on the type replace scattered
`requires` clauses at every consumer.

### 52.5. Deliberate scope decisions

| Deferred | Rationale |
|----------|-----------|
| Refinements inside containers (`list[int where ...]`) | element-level guards need per-store checks and read-side certification; not lightweight. Rejected at parse with a directed error. |
| Struct-type refinements (`Point where self.x > 0`) | cross-field invariants change move/clone semantics; refine the FIELDS individually instead. |
| Refinements on generic fn return types | the instantiation path would need per-instance return guards (the documented `ensures` gap); rejected at parse for now. |
| Predicate implication between DIFFERENT preds (`int{self > 0}` → `int{self > 5}`) | sub-refinement ordering needs an implication solver; such conversions simply re-guard, which is sound and cheap. |
| Float/str constant folding parity | integer constants fold on both implementations; float and `len()`-in-comparison constants defer to the runtime guard on the native (matching the `args_are_const` float rule of Stage 53). |

### 52.6. The gate

`make refine-acceptance` (seven sections): the parser (every accepted
and every rejected position), the checker (predicate validation +
constant violations at lets / args / returns / fields / defaults /
assigns), the guards (each runtime boundary present in the generated
C), the proof (proven sites elided in BOTH builds, unprovable sites
kept, the composition example's division elided under `-O fast` while
its entry guards stay), the differential (four programs × default and
`-O fast`, including the runtime-violation panics at exit 101), the
demo (`examples/refine_demo.hls`), and the tools.

## 53. The CVC5 SMT backend — `hlprove --cvc5`

Phase VII wants its verdicts independent. z3 has decided every
obligation the bridge ever posed — the vacuity and ensures queries of
the contract bridge (26.5), the initiation and preservation queries of
the invariant inference (51) — and a single solver deciding alone is a
single point of failure: an encoding bug that z3 happens to forgive is
invisible forever. Stage 99 adds the second decider. `hlprove --cvc5`
runs the SAME bridge files through CVC5 — a different engine, a
different codebase, the same SMT-LIB2 semantics — so a disagreement is
now a REPORTED EVENT instead of a silent assumption, and agreement is
evidence the obligations, not one solver's quirks, decide the
verdicts.

### 53.1. The surface

```
python3 tools/hlprove.py file.hls --cvc5
make cvc5 F=file.hls          # the same, make-native
make cvc5-acceptance          # the Stage 99 gate
```

- `--cvc5` implies `--smt` (the obligation files are the interface;
  the same reason `--z3` implies it) and is mutually exclusive with
  `--z3`: one backend decides per run, and a run asking for both is
  refused with `hlprove: --z3 and --cvc5 name different backends —
  pick one` (exit 2). Silently picking one would make the report's
  solver column a coin flip.
- The bridge files are UNCHANGED — byte for byte the files z3 runs.
  CVC5 accepts them as-is: `(declare-const)`, `(define-fun)`, the
  cdiv/cmod C-truncated-division helpers, `(reset)`-separated segments
  are all standard SMT-LIB 2.6. The no-`set-logic` convention stands
  (26.5: a variable divisor makes the files QF_NIA, so the logic is
  inferred) — CVC5 makes all theories available with a notice, the
  binary's `-q` keeps it out of the way, and the bridge stays runnable
  by both engines from one artifact.

### 53.2. The plumbing — the z3 pattern, mirrored

Both backends follow the SAME availability ladder, and neither mode
ever claims a verdict it does not have:

1. the binary first (`cvc5 --lang smt2 -q <file>` — verdicts one per
   check-sat on stdout; a temp file for single obligations, the ported
   `-`-stdin convention being not portable across builds);
2. then the cvc5 python module (`pip install cvc5`). The module ships
   no file runner, so a segment is executed command by command: an
   InputParser parses each command, every command is invoked on the
   solver AND the parser's symbol manager (the declared constants and
   the defined helpers must be visible to everything parsed after
   them), and the result of the final check-sat is the verdict. The
   module path parks fd 2 while it runs — the C++ core writes its
   notices straight to the file descriptor, past every Python-level
   redirect, and hlprove's stderr stays reserved for its own
   diagnostics;
3. neither exists → the honest report: `neither the cvc5 binary nor
   the cvc5 python package is available (install one, or use --smt
   and inspect the .smt2 yourself)`. NOTHING is decided, NOTHING is
   claimed — the same discipline as 51.3.

Inference under `--cvc5` runs the identical pipeline with the cvc5
decider in place of the z3 one, and says so: the report reads
`cvc5-checked` and `inferred (cvc5-verified inductive)`. The decider
and its printed name are parameters of the inference, so the two
backends cannot drift apart in what they report — only in the name.

### 53.3. What the gate pins

`make cvc5-acceptance` (six sections; requires the cvc5 backend AND
the z3 backend — the point of the stage is that they agree):

- **the backend** — binary and module each answer a trivial probe;
  the decider exists; a trivial contradiction decides unsat through
  it.
- **the bridge** — three contracts built to force three different
  verdicts: an ensures IMPLIED by its requires (unsat — `requires
  x >= 2, y >= 3 ensures x + y >= 5`), an ensures NOT implied (sat —
  `>= 6`: a solver that rubber-stamps unsat fails here), and a
  vacuous contract (`requires n > 0 requires n < 0` — unsat vacuity).
  Plus: the header says cvc5-ready, and `--cvc5` implies `--smt`.
- **the inference battery** — the Stage 97 battery re-decided by
  cvc5: the strengthened accumulator, the step-2 overshoot flip
  (`i <= n` refused, `i <= n + 1` kept), the skipper's true floor
  (`i >= -1`), the mod-4 congruence, and the unmodeled/escaping
  bodies claiming NOTHING.
- **cross-solver parity** — every obligation segment of the demo is
  certified unsat by cvc5 AND by z3; every verdict-bearing bridge
  segment of the HMAC example pairs up across the two engines; and
  the full CLI reports are byte-identical modulo the solver's name.
- **the CLI** — the labels, the refusal of `--z3 --cvc5`, and the
  honesty of a missing backend (a decider with no engine behind it
  cannot exist).
- **the dump** — the obligation files written under `--cvc5`
  re-decide unsat from the file alone.

The suite keeps a two-tier smoke block: the `--cvc5` run must be
clean with or without cvc5 installed (the honest-missing report is
itself output), and wherever a cvc5 binary exists the verdict lines
must appear.

### 53.4. What the backend is NOT

- **Not a new encoding.** The bridge emits one artifact; there is no
  cvc5-specific code path in `boot/proof.py`. Whatever cvc5 decides,
  it decides from the z3-ready files.
- **Not a codegen dependency.** As in 51.4: inference is analysis-
  only, `-O fast` elision belongs to the interval engine alone, and
  a tool-side solver verdict cannot change a binary.
- **Not a tie-breaker.** A disagreement between the backends is a
  gate failure to investigate, never a vote — soundness rests on
  unsat verdicts, and an unsat only one engine certifies is not
  soundness, it is a bug report.


---

## 54. The separation-logic fragment — heap shapes

Stages 17/97 gave the prover SCALARS: interval bounds and affine
invariant templates over Ints. Neither says anything about the heap —
the lists a program allocates, aliases and writes through. Stage 100
adds the fragment that can, as `hlprove --shapes`: a per-function heap
analysis whose every verdict is either proven from explicit evidence or
refused with its reason. The fragment is deliberately small — lists
only, top-level bindings only, straight-line walking loops only — and
that smallness is what makes every claim checkable.

### 54.1. Alias classes — the heap's shape at a program point

Halis values are references (SPEC 16): assignment aliases, and mutation
is visible through every reference. The experiment that pins the
design: `f(xs, xs)` is LEGAL and the two parameters ARE the same list.
So "distinct parameters never alias" is FALSE in Halis, and separation
is never assumed — it is proven from explicit freshness evidence.

Every list-typed binding belongs to exactly one alias class:

- **fresh** — bound to a list literal or `clone(..)`: allocated inside
  the function, provably disjoint from every object that existed
  before the allocation;
- **caller-owned** — a parameter, or an alias chain into one
  (`let ys = xs` merges `ys` into `xs`'s class);
- **the wildcard class** — unknown provenance (`grid.get(0)`, a call
  result): it may alias anything, so any write through it refuses
  separation and frames alike.

Re-binding updates membership in statement order (a fresh rebind
detaches a binding from its old class); the class state is snapshotted
at every loop head — that snapshot is the frame's world.

### 54.2. Footprints and separation verdicts

Per function, writes through each class classify it W (written), R
(read-only) or untouched. The fragment's separation statement, decided
per pair of written classes:

- `own(a) * own(b)` **PROVEN** — at least one side is fresh: a fresh
  allocation is disjoint from every pre-existing object (and from
  every other fresh allocation).
- **REFUSED** — two caller-owned classes: a caller may pass the same
  list to both (`f(xs, xs)`), and no in-body evidence can rule that
  out; or any pair involving the wildcard class: unknown provenance
  may reach anything.

A single written class is *trivially separated*; a function with no
heap writes has a read-only frame. The verdict line carries its reason
word for word — the report is the proof obligation's outcome, not a
score.

### 54.3. Cursor-loop shape triples

The classic separation-logic proof for a list walk, recognised where
the loop is anchored DIRECTLY on the heap:

- a while condition of the form `<cursor> op <root>.len()` (the
  flipped and `len(root)` spellings included; a captured
  `let n = xs.len()` is an Int copy with no heap link and never
  anchors);
- a for over `range(a, <root>.len())` with `a` an int literal or plain
  binding;
- a cursor that steps by an affine literal self-step `i' = i + c`
  (conditionally identity — `if flag { i = i + 1 }` yields
  `i' = i | i + 1`), never referencing other variables;
- a FRAME with teeth: every write through the anchor's alias class
  anywhere in the body must be exactly the cursor cell
  (`xs[i] = ..` / `xs.set(i, ..)`), no push/pop may touch the class,
  no member rebound, no through-alias or wildcard write, no
  return/break/continue escapes.

The shape claim at every loop head is

```
lseg(xs, 0, i) * cell(xs, i) * lseg(xs, i+1, xs.len())
```

formalised as `0 <= i /\ i <= xs_len` with `xs_len` a loop-invariant
Int — the frame check is the syntactic justification for that
abstraction (writes stay in the cursor cell; the extent cannot move).
Two obligations per candidate, decided by the same backend as the
invariants (z3, cvc5 under `--cvc5`):

- **initiation** — the entry state satisfies the shape: the cursor's
  interval facts at the loop head (seeded by `requires` when the range
  start is a binding), plus the runs-guard `a < len(xs)` that makes
  empty ranges vacuous;
- **preservation** — `shape(i) ∧ cond(i) ∧ trans ∧ cond(i') ⊫
  shape(i')`. The next head exists only while the condition still
  holds, so the exit iteration is excluded — a conditional bump keeps
  the shape, and `while i <= xs.len()` walks are provable.

No solver installed → candidates are reported unverified and nothing
is claimed; a sat obligation refuses the shape and the report says
which obligation failed.

### 54.4. Access-in-bounds by shape

Where the shape is proven, cursor accesses (`xs[i]`, `xs.get(i)`,
`xs.set(i, ..)`) are in bounds by shape — the payoff the interval
engine cannot reach (widening loses `i < xs.len()` across the loop).
The claim is counted and honestly bounded: only accesses PRECEDING the
cursor update are head-state (after a bump the cursor may sit at
`len`), and only strict conditions (`<`, or for-range by construction)
give `i < len` at the head; `<=` shapes are proven but claim no
accesses. The `condbump` case in `examples/heap_demo.hls` is the
demonstration: shape PROVEN, the post-bump access refused, and the
refusal names a real out-of-bounds the loop would hit.

### 54.5. What the fragment is NOT

- **Not a language change.** No new syntax, no attributes, no contract
  clauses; the fragment reads what is already there.
- **Not a codegen dependency.** Analysis-only like 51.4: `-O fast`
  elision belongs to the interval engine alone; a shape verdict cannot
  change a binary, and the demo and ok-test run identically interpreted
  and native.
- **Not a whole-heap prover.** Nested lists are wildcard-class by
  construction, structs carrying lists are out of scope, and multi-
  cursor or conjunction-anchored loops are refused — where the
  fragment refuses, Stage 97's arithmetic invariants may still apply.
- **Not separation by fiat.** `own(a) * own(b)` between two parameters
  is refused by design in Halis, because the language's call semantics
  make it false. The fragment claims exactly what the alias evidence
  supports — nothing more.

### 54.6. The gate

`make shapes-acceptance` (six sections; requires a decider — a z3
binary or `pip install z3-solver`):

- **the engine** — the battery with pinned verdicts and access counts:
  the for-range flagship, the `len()/set()/get()` while walk, the
  conditional bump (shape proven, post-bump access blocked), two walks
  over two roots, the `requires`-pinned var range start, and the four
  separation stories (fresh, clone, caller-owned refusal, alias-merge
  single-writer);
- **the soundness flips** — descending steps, off-cursor writes,
  pushes inside the loop, captured lengths, through-alias writes,
  escaping bodies, unseeded var starts: every one refused with its
  pinned reason;
- **the obligations** — every verified segment z3-unsat; the
  `.shape.smt2` dumps re-decided unsat from their files;
- **the CLI** — the report lines, the totals, the no-solver honesty
  (candidates, never proofs), `--z3 --cvc5` still exit 2;
- **the demo** — `examples/heap_demo.hls` and
  `tests/ok/feat_stage100_heaps.hls`, interpreter vs native under
  `cc -O2 -Werror`, byte for byte;
- **the tools** — hlfmt stable, hllint clean.

The suite keeps the two-tier smoke block (the `suite_02_differential`
gate): the
`--shapes` run must be clean with or without a solver installed, and
wherever a decider exists the proven/refusal lines must appear.

## 55. The cryptographic side-channel analysis

### 55.1. The marking

`#[secrets(name, ...)]` on a `fn` names the parameters that carry
cryptographic secrets. The names must be parameters of the fn they
annotate — a typo'd name would mark nothing and the audit would
silently report a clean function, so both checkers refuse it (the
diagnostic lists the fn's actual parameters). One attribute per fn
(two lists are refused — merge the names), at least one name (an
empty list marks nothing, which hides the hazard the attribute exists
to name), and no attribute lists inside `extern` blocks (unchanged
Stage-15 rule — the marking cannot cross the FFI boundary anyway).
The marking is audit-only: the codegen of both front-ends ignores it,
`--fast` emits the same C with or without it, and the interpreter
runs the program identically.

The `--audit` of both front-ends states the marking word-for-word
identically (the gate compares the blocks):

```
  #[secrets(...)] annotations: 6
    ct_pick: mask
    table_lookup: b
    ...
```

### 55.2. The sources and the sinks

The marked parameters are the taint ROOTS. The pass tracks the
marking through assignment, arithmetic (a secret operand makes the
result secret — comparisons included, so a secret-derived `bool` is
secret), field and container access, calls (interprocedurally — see
55.4), and the literal/aggregate forms (a list literal or enum
payload with a secret part is secret). The `qmark` propagation keeps
the marking; `asm!` operands are out of the fragment (register-
resident per the Stage-83 ABI; the analysis does not pretend to read
assembly).

A secret becomes OBSERVABLE at exactly four kinds of sink, and the
report names each with its line and the construct as written:

- **BRANCH** — an `if` / `while` condition or a `match` scrutinee
  that is secret-derived (in any position: statement, return value,
  `let` value). The branch predictor's history follows the secret
  bit. A `while` whose condition is secret is reported once at the
  loop head (every iteration re-tests it — the trip count leaks with
  it).
- **INDEX** — a memory access whose ADDRESS depends on a secret:
  `xs[i]`, `list.get` / `list.set`, `str.byte_at`, `str.slice`
  (either bound), and the map family (`get` / `get_or` / `has` /
  `set` — the key decides the hash probing). The fetched cache line
  follows the secret byte. NOTE the direction: a PUBLIC index into a
  SECRET container is data flow (only the value is secret); a SECRET
  index into a PUBLIC table is the leak. Both kinds of container end
  up marked; only the second kind is a finding.
- **LOOP-BOUND** — a `for` over `range(a, b)` with a secret bound:
  the total iteration count follows the secret. The loop VARIABLE is
  then secret-derived too, so a downstream `xs[i]` under it is
  reported as its own INDEX sink — two sinks, one source, both named.
- **DIVISION** — a `/` or `%` with a secret operand: division latency
  is data-dependent on several microarchitectures. Multiplication is
  NOT a sink (single-latency on every core the runtime targets),
  which is what makes the branch-free selection idiom
  `a * mask + b * (1 - mask)` provably CLEAN under this fragment.

Data-only flow — storing, returning, passing to a call that keeps the
value internal — is never a leak. That is the point of the sink list:
the pass reports where a secret escapes into an observable, not where
it merely travels.

### 55.3. The one policy decision: `len()` is public

`.len()` on a secret str / list / map / chan is PUBLIC by policy —
standard constant-time guidance treats buffer lengths as public
unless a protocol says otherwise. The analysis states the assumption
instead of hiding it: every such use is counted and printed
(`.len() on a secret value: 1 use(s) — public by policy`), so a
reviewer sees exactly where the audit leaned on it. Branching on a
secret's length is therefore CLEAN by policy and NOT a leak report.

### 55.4. Interprocedural propagation

The pass runs as a fixpoint over the whole program. When a caller
passes a secret argument, the callee's parameter becomes a secret
root on the next round — for plain calls and for method receivers
(the receiver is parameter 0 of the underlying fn) — and the callee's
return secretness feeds back into the callers. The report shows the
propagation honestly: the callee's line says

```
    secret by propagation: x
    incoming: 'x' passes a secret 'x' from schedule_step (line 84)
```

so a leak three helpers deep is found at the deepest fn's own line
with the chain printed at every level. The fixpoint is monotone (the
parameter sets only grow, bounded by the parameter names) and
therefore terminates; recursion is handled by the same monotonicity.
There is deliberately NO way to launder a marking inside the
analysis — an explicit launder would be a lie the audit signs; if a
value truly stops being secret, the code should say so by construction
(not by annotation), which is Stage 102's subject.

### 55.5. Flow sensitivity

The per-fn walk carries the environment through the statements: a
`let`/assignment sets the marking from the right-hand side (an
assignment of a PUBLIC value KILLS the marking — a variable that
carried a secret and was overwritten is public afterwards), `if`/
`else` joins by union (secret on either path stays secret), and
loops widen (a variable that becomes secret inside the body is secret
for every later iteration and after the loop — the body is walked
against its own widened environment). Statement-position method calls
can taint their receiver (`xs.push(secret)` makes `xs` secret; a user
method conservatively taints its receiver when any argument or the
receiver itself is secret, because the callee may store its arguments
in its own fields).

### 55.6. The report and the gate

`hlprove --sidechannel <file>` (analysis-only — no solver, no codegen
change, exit 0 either way) prints, per involved function: the roots,
the propagated parameters, the incoming flows, every finding
(`line N: KIND — \`construct\``) with its one-line why, the len()
policy notes, and CLEAN for the functions with no findings; the
totals line counts every sink kind across the program. Programs with
no markings get an honest "nothing to audit" line.

`make sidechannel F=examples/sidechannel_demo.hls` runs the report;
`make sidechannel-acceptance` runs the eight-section gate:

- **the engine** — the sink battery pinned exactly: the INDEX on
  `sbox.get(b)`, the BRANCH on the byte compare (the walk's condition
  staying public), LOOP-BOUND + DIVISION on the secret-bounded loop,
  the CLEAN branch-free selection with its secret return, and the
  match-in-return-position scrutinee;
- **the soundness flips** — the cases a naive source-taint pass gets
  wrong: a public index into a secret list (data flow), a secret
  index into a public table (the leak), the flow-sensitive kill (an
  overwritten marking), the loop widening, the `push` receiver taint,
  and the if/else join;
- **the propagation** — the three-level chain (the leak at the
  deepest line, the incoming edges at every level) and a recursive fn
  terminating the fixpoint;
- **the CLI** — the demo's four sink kinds, the incoming chain, the
  policy note, the totals, the ok-test auditing CLEAN, and the
  no-marking honesty;
- **the demo** — `examples/sidechannel_demo.hls`, interpreter vs
  native under `cc -O2 -Werror`, byte for byte;
- **the audit parity** — `boot.py --audit` and `hlc --audit` print
  the same `#[secrets(...)]` block, word for word;
- **the fail tests** — the malformed markings (unknown name,
  duplicate attribute, empty list) rejected by BOTH front-ends with
  the same words;
- **the tools** — hlfmt stable, hllint clean.

## 56. The constant-time verifier

### 56.1. The claim

`#[ct]` on a `fn` is a CLAIM: this function is constant-time over
every secret that reaches it — no secret-derived branch, no
secret-dependent address, no secret-decided loop bound, no secret
division, in the fn's own body NOR in any fn its secrets flow into,
transitively. The claim is proven, not trusted: `hlprove --consttime`
discharges it, and a claim it cannot discharge is a failed
verification (exit 1), not a note.

The claim must name what it covers: every `#[ct]` fn also carries
`#[secrets(...)]` on the same fn (the checker refuses the bare claim
— a claim over nothing verifies nothing, yet still reads as a
guarantee). One `#[ct]` per fn (a second is refused — the claim is
per-function), and no `#[ct]` inside `extern` blocks (the Stage-15
rule stands: a constant-time promise about code the toolchain cannot
see would be a lie). Secrets arriving by propagation are covered too
— the verifier tracks them through the call graph — but the claim
anchors on the fn's own marking. The attribute is verification-only:
the codegen of both front-ends ignores it, `--fast` emits the same C
with or without it, and the interpreter runs the program identically.

The `--audit` of both front-ends states the claims word-for-word
identically (the gate compares the blocks):

```
  #[ct] claims: 3
    ct_pick: ct over mask
    ct_fold: ct over acc, k
    ct_expand: ct over master
```

### 56.2. The taint universes

The verifier's one semantic decision is the difference between
auditing a program and verifying a promise: each claim is discharged
in its OWN taint universe — a re-run of the Stage 101 fixpoint in
which only THAT fn's `#[secrets(...)]` parameters are roots, and
every other fn in the program starts public. The consequences:

- an unrelated `#[secrets]` fn can branch on its own secret three
  lines away — its leak is real (the Stage 101 audit reports it) but
  it cannot violate a claim it has no part in;
- two `#[ct]` claims in one program are judged independently — one
  may verify while the other dies;
- what the claim PASSES DOWN is the claim's business: a secret
  argument marks the callee's parameter inside the claim's universe,
  so a sink in a helper the claim feeds is the claim's violation,
  found at the helper's own line;
- the fixpoint's return-secreteness imprecision (a per-fn boolean
  cannot distinguish "returns a secret" from "returned a secret once
  fed one") can produce sinks no parameter flow explains — a finding
  without a flow path FROM the claim is not charged to it. A
  violation must be a flow the report can actually draw; everything
  else stays the audit's business.

### 56.3. The verdict and the chain

`hlprove --consttime <file>` prints, per claim: the covered secrets,
the secret reach (every fn the secrets touched, the claim first), the
len() policy notes counted where they apply, and the verdict:

- **VERIFIED** — no sink anywhere the secrets reach. The run exits 0.
- **VIOLATED** — one line per reachable sink (`line N: KIND —
  \`construct\`` — inside the claimed body or naming the fn it sits
  in), each with its one-line why and the CHAIN: the path the secret
  travels, hop by hop (`chain: top -> mid (k, line 19) -> deep (x,
  line 13)`); a sink in the claimed body itself says so (`chain: gate
  (the claim's own body)`). Any violated claim makes the run exit 1
  after the full report — the verifier has teeth the Stage 101
  analysis deliberately lacks, and that difference is the point: the
  audit explores, the claim gates.

The exit contract: 0 when every claim verifies (or when there are no
claims — stated honestly), 1 when at least one claim is violated,
2 for usage errors. A claim-free program gets the honest "(no #[ct]
claims — nothing to verify)" line.

### 56.4. The gate

`make ct F=examples/consttime_demo.hls` runs the verifier;
`make ct-acceptance` runs the eight-section gate:

- **the engine** — the verdict battery pinned exactly: the VERIFIED
  branch-free selection (reach = the claim alone, the return still
  secret), the VIOLATED own-body branch (chain = the claim's own
  body), the VIOLATED transitive branch with the two-hop chain pinned,
  the callee's LOOP-BOUND + DIVISION sinks killing the claim, and the
  VERIFIED MAC whose len() use rides along as a policy note;
- **the universes** — the precision flips: an unrelated #[secrets]
  leak cannot violate the claim, two claims judged independently in
  one run, the propagated callee inside the reach (clean and leaky
  shapes), and the return-secreteness imprecision NOT charged without
  a flow;
- **the chains** — a clean recursive claim verifying, a violated
  recursive claim pinning its own branch;
- **the CLI** — the demo's three claims (exit 0, the totals line),
  the ok-test's claims, the violated scratch program (exit 1 with the
  chain), the claim-free honesty;
- **the demo** — `examples/consttime_demo.hls`, interpreter vs native
  under `cc -O2 -Werror`, byte for byte;
- **the audit parity** — `boot.py --audit` and `hlc --audit` print
  the same `#[ct] claims` block, word for word;
- **the fail tests** — the malformed claims (duplicate attribute,
  no `#[secrets(...)]`) rejected by BOTH front-ends with the same
  words;
- **the tools** — hlfmt stable, hllint clean.


## 57. `hls-audit` — the transitive supply-chain effect report

### 57.1. The question the tool answers

A Halis program is a supply chain. Every `import` is an edge of
trust; every dependency package is code somebody else wrote, doing
who-knows-what. The language's effect algebra already answers "what
does THIS program do" — `boot.py --audit` prints the per-function
capability tree, `hls-pkg lock` enforces a manifest's
`[effects].allowed` over its TOP-LEVEL dependencies. Neither answers
the supply-chain question: **where does each effect enter my tree,
and through which chain of trust?** `hls-audit` answers it,
transitively, in two modes over one report shape:

```
hls-audit <entry.hls> [--allow IO,Fs] [--json]
hls-audit --pkg [DIR]  [--allow IO,Fs] [--json]
```

The tool is analysis-only: it loads and checks programs (the real
`load_program` + `check` — the SAME fixpoint the compiler runs), it
compiles nothing, emits nothing, changes nothing. A dependency
cannot detect that it was audited.

### 57.2. Source mode — the import tree

`hls-audit <entry.hls>` walks the transitive import graph with
boot.py's OWN resolver (`_resolve_import` — `std.`/`core.`
prefixes, relative paths, the `HLS_PKG_DEPS` fallback), so the walk
cannot disagree with the loader about what the tree is. Each module
is classified: **toolchain** (this repo's `std/` + `core/` —
versioned with the compiler), **dependency** (resolved through
`HLS_PKG_DEPS`, the `.hls-pkg-deps` farm `hls-pkg build` installs),
or **workspace** (everything else — the code in your own tree).

Every function is attributed to the module that defines it (each
module is parsed separately; the merged program flattens this away,
and duplicate fn names across modules are a compile error anyway).
The checker's fixpoint then runs ONCE over the merged program — the
authoritative `computed_effects` — and the report splits each
module's numbers into two columns:

- **intrinsic** — the effects the module's OWN bodies perform: the
  builtin calls in its functions (`println` → IO, `clock_ms` →
  Clock, `net_lookup` → Net, ...) plus the DECLARED effects of the
  externs those functions call. This is where effects are BORN.
- **reachable (surface)** — the fixpoint set: intrinsic plus
  everything that flows in through its imports. This is what the
  module hands its consumers.

The attribution section names, for EVERY effect in the program
surface, EVERY module that introduces it intrinsically, with the
shortest import chain from the entry (`via: audit_demo.hls ->
netcheck.hls -> geo.hls`). One effect, two introduction points, two
lines — the report never hides a second origin behind the first.
The FFI surface is named separately (`extern "C" { abs } declared
(none)`) — an extern is code the toolchain cannot see (the Stage-15
rule); the report shows the trust boundary, it does not judge it.

### 57.3. Package mode — the manifest tree

`hls-audit --pkg [DIR]` walks the transitive PACKAGE tree: the root
manifest's `[dependencies]`, then each dependency's OWN
`hls-pkg.toml`, then its dependencies. This is the walk `hls-pkg
audit` never takes — it prints the top level flat, and a nested
manifest's effects were invisible to every report the package
manager could draw. Deps resolve through hls-pkg's own validated
code (`parse_manifest`, `resolve_dependency`), package-relative
FIRST (a manifest inside a package is that package's root view),
repo-root-relative second (the documented hls-pkg contract); every
path is confined — absolute paths and `..` segments are refused,
matching `_confine`. A cycle is refused with the chain that closes
it (`circular package dependency: cyc_a -> cyc_b -> cyc_a`). Each
dep edge instantiates its own subtree (a diamond prints both paths
— that is what the chain attribution needs); the audit result is
cached per directory so a shared package is checked once.

Each package's entry (the manifest's `[package].entry`, default
`main.hls`) is audited through the real checker. A library entry
(no main) goes through the wrapper contract `hls-pkg lock` itself
uses: a generated wrapper next to the entry imports it and declares
a pure main — the checker needs an entry, the wrapper contributes
nothing. A package's INTRINSIC effects count only functions defined
in package-local files; the toolchain modules it pulls in are
visible in its surface, not charged to it as introductions.

### 57.4. Drift, and the lockfile's meaning

When a lockfile exists, the audit recomputes every TOP-LEVEL
dependency's sha256 — the same content hash `hls-pkg lock` recorded
(the dep's FILE for a single-file path dep, the deterministic
directory hash otherwise; drift must compare the bytes the lock
actually hashed) — and a mismatch is **DRIFT**:

```
drift:
  drift_dep: locked sha256 9db8002ac40a but the tree now hashes
             7e35394ce984 — re-lock
```

Drift fails the run (exit 1), because an audit of drifted content
describes a tree the lock no longer names. A dep in the manifest
but not in the lockfile is drift too. The rule is the supply-chain
discipline in one line: `hls-pkg verify` tells you the lock is
stale; `hls-audit` refuses to hand you a report that LOOKS like it
describes the locked tree when it does not.

### 57.5. The policy gate, and where the root stands

`--allow IO,Fs` (source mode) or the root manifest's
`[effects].allowed` (package mode; `--allow` overrides) must cover
every effect the SUPPLY CHAIN introduces. **The root is not supply
chain** — the entry file's own intrinsic effects and the root
package's surface are reported in full, never gated. This is the
same division `hls-pkg lock` draws (it checks deps against
`allowed`, never the package's own code, which the checker already
holds to its own declarations). The gate covers the chain: in
source mode, every introduction outside the entry file; in package
mode, every non-root package's surface. A violation names the
effect, the introducer, and the chain from the root; a violated
policy exits 1 after the full report. No policy at all is stated
honestly (`policy: (none — report only)`) and exits 0 — the report
explores, the policy gates, and neither pretends to be the other.

### 57.6. Fail-closed, or the report is a lie

The one unforgivable failure mode for an audit tool is the silent
skip: a node it could not read, recorded as if it were pure. The
tool inherits hls-pkg's fail-closed rule and tightens it:

- **a broken source tree** (parse error, missing module, check
  error) is a broken BUILD, not a supply-chain finding — source
  mode says so and exits 1;
- **a broken package** (its entry cannot be loaded or checked) is a
  fail-closed NODE: reported `UNAUDITABLE — fail closed`, its
  surface recorded as the FULL effect set (never pure, never
  guessed), the run fails with or without a policy — the synthetic
  surface is the audit's admission that it knows nothing, and
  admitting that is the opposite of skipping.

Exit contract: 0 when the report is produced and nothing violates
the policy; 1 on a policy violation, drift, a cycle, an unauditable
package, or an unauditable source tree; 2 for usage errors (no
mode, both modes, an unknown effect in `--allow`). `--json` emits
the same report as a machine-readable object (schema
`hls-audit/v1`) — the gate parses it for exactness, and a CI pipeline
can gate on the same fields the human report prints.

### 57.7. The gate

`make supply F=<entry>` / `make supply-pkg D=<dir>` run the tool;
`make supply-acceptance` runs the eight-section gate
(`tests/acc/audit_acceptance.hls`, 71 checks):

- **the engine** — the demo's report pinned line for line: the
  module census (4 modules — 1 toolchain, 3 workspace), the
  intrinsic/reachable split (geo: Clock intrinsic; netcheck: IO+Net
  intrinsic with geo's Clock only reachable; std.str: pure), the
  attribution with BOTH IO introduction points and the three-hop
  Clock chain, the extern surface, the totals, exit 0;
- **the policy** — the violated run (exit 1, chain drawn), the
  clean run, the root-exemption flip (the entry's own IO is never a
  violation; netcheck's IO is), `--json` machine-exact, the
  unknown-effect refusal (exit 2);
- **fail-closed** — the broken tree (exit 1, "parse error"), the
  missing module, the broken PACKAGE (full effect set, UNAUDITABLE
  line, exit 1), the cycle refusal with the closing chain, the
  usage errors;
- **the package tree** — the in-tree demo: the walk reaches
  audit_lib_b through audit_lib_a's OWN manifest (depth 2, the two
  chains, the manifest policy violated, exit 1), `--allow` clean,
  post-order JSON with depths;
- **the drift** — a fresh lock audits clean; content changed under
  the lock is DRIFT (exit 1); an unlocked dep is drift; the lock
  scratch is cleaned out of the tree;
- **the parity** — the two modes agree on the root: the root
  package's surface from `--pkg` equals the source-mode surface of
  its `main.hls`;
- **the demos** — the demo and the ok-test run; interpreter and
  native agree byte for byte (the native half only when `bin/hlc`
  exists — the gate stays hermetic);
- **the tools** — hlfmt stable, hllint clean, and the demo
  manifests round-trip through hls-pkg's own `parse_manifest`.

---

## 58. `hls-sbom` — the CycloneDX + SPDX bill of materials

### 58.1. What a release owes its consumers

A release is a list of parts. Everything before this stage could TELL
you about the tree — `hls-pkg lock` pinned it, `hls-pkg verify` proved
it, `hls-audit` explained it — but the artifact a release actually
SHIPS to the parties who ask "what is inside?" did not exist. The
software supply chain has converged on two interchange formats for
that question, and `tools/hls-sbom.hls` (compiled to
`bin/hls-sbom`) speaks both:

```
bin/hls-sbom <entry.hls> [--format cdx|spdx|both]
                                    [--stdout] [--out DIR]
bin/hls-sbom --pkg [DIR]  [--format cdx|spdx|both]
                                    [--stdout] [--out DIR] [--release]
```

CycloneDX 1.5 (JSON) and SPDX 2.3 (JSON, `dataLicense: CC0-1.0` —
the spec's own convention for documents). The tool is analysis-only:
it reads the tree with hls-audit's OWN walkers — the import graph for
an entry file, the manifest tree for a package — so the SBOM cannot
disagree with the audit about what the tree is, and it compiles
nothing, emits nothing, changes nothing (unless `--out` or `--release`
says otherwise).

### 58.2. Source mode — the modules are the components

`hls-sbom <entry.hls>` lists the import tree. The entry file is the
document's root (`metadata.component`, type `application`); every
module underneath it is a component (type `file`) with:

- a **SHA-256 over its own bytes** — not a label, a fingerprint;
- the audit's **classification** as `hls:kind` (toolchain /
  dependency / workspace), toolchain components versioned with the
  compiler (the toolchain is versioned AS PART of the compiler);
- the audit's **effect split** as `hls:effects:intrinsic` and
  `hls:effects:surface` properties — the bill of materials carries
  not just WHAT the parts are but WHAT THEY DO, the same numbers
  `hls-audit` prints, produced by the same walker in the same run.

The graph rides in `dependencies`: one entry per component, its
direct imports as `dependsOn` — the import tree, leaf to root.

### 58.3. Package mode — the lockfile's hashes, stamped

`hls-sbom --pkg [DIR]` lists the package tree. The root package is
the metadata component (type `application`, version from its
manifest, a `purl` of `pkg:generic/halis/<name>@<version>` when the
name is purl-safe); every dependency is a `library` component. A
diamond — one package reached through two chains — is ONE component
and two edges in the graph, because a part reached twice is still
one part.

The hashes are **hls-pkg's own**: the dep's FILE hash for a
single-file path dep, the deterministic directory hash otherwise —
exactly the bytes `hls-pkg lock` records. When a lockfile exists its
hashes are the stamped ones (the tree was just proven to match), so
a released SBOM's component hashes are the lockfile's, byte for
byte. Per-package `hls:depth` and `hls:effects:surface` properties
carry the walk's findings.

### 58.4. The two documents cannot disagree

CycloneDX and SPDX render the SAME component set: same names, same
hashes (`hashes` in one, `checksums` in the other), same edges
(`dependsOn` in one, `DEPENDS_ON` relationships in the other),
`APPLICATION`/`LIBRARY` purposes in SPDX mirroring the component
types. Where the formats demand a field the tool genuinely does not
know — `downloadLocation`, `licenseConcluded`, `licenseDeclared`,
`copyrightText` — the answer is `NOASSERTION`. An SBOM that guesses
in a legal field is worse than one that refuses to answer.

### 58.5. Determinism — the document is addressed by its content

The CycloneDX `serialNumber` is a UUID **derived from the component
set**: one SHA-256 over every component's ref and content hash (in
sorted order), shaped into 8-4-4-4-12 with the version and variant
nibbles forced. The SPDX `documentNamespace` carries the same
digest. Change one byte in one component — the serial and the
namespace both move; re-run over an unchanged tree — nothing moves,
the clock included (the serial never depended on it).

The `timestamp` (and SPDX `creationInfo.created`) honors
`SOURCE_DATE_EPOCH` when the environment names one — the
reproducible-builds convention — and falls back to the current UTC
time otherwise. Two runs over the same tree with the same
SOURCE_DATE_EPOCH produce **byte-identical documents**: a release's
SBOM can be REBUILT, not just re-emitted — the on-ramp to Stage 105
(reproducible-build verification across distros).

### 58.6. `--release` — the shipping gate

`--release` is where "per release" stops being a policy and becomes
a contract. A release:

1. **ships pinned content** — no lockfile next to the manifest, no
   release (`a release ships pinned content — run hls-pkg lock
   first`);
2. **describes a tree the lock names** — the audit's drift check
   runs first, and a mismatch refuses (`an SBOM of drifted content
   is a lie`) — with nothing written and nothing logged;
3. **fails closed** — a package the checker could not audit refuses
   the release outright (`no SBOM stamps a package nobody could
   check`); there is no "unauditable" stamp on a shipped document;
4. **writes `hls-sbom-<name>-<version>.cdx.json` and
   `hls-sbom-<name>-<version>.spdx.json`** — the release's name and
   version in the documents' filenames;
5. **chains itself into the transparency log** — ONE record (kind
   `sbom`) with the root's content hash, the component count, and
   the two documents' OWN SHA-256s, in the same tamper-evident
   ledger `hls-pkg lock` and `hls-pkg publish` append to. The
   release's list of parts is as publicly auditable as the parts —
   and `hls-pkg log --verify` covers it with the rest of the chain.

Without `--release` the run never touches the log; `--json` never
writes artifacts at all (CI reads trees, it does not stamp them).

Exit contract: 0 when the documents are produced; 1 on drift, an
unauditable package, a missing lockfile under `--release`, an
unwritable output directory, or a broken source tree; 2 for usage
errors (no mode, both modes, `--stdout` with both formats,
`--release` without `--pkg`). `--json` prints the internal report
(schema `hls-sbom/v1`) with the component set, the graph, and the
documents' own hashes for CI consumption.

### 58.7. The gate

`make sbom F=<entry>` / `make sbom-pkg D=<dir>` /
`make sbom-release D=<dir>` run the tool; `make sbom-acceptance`
runs the eight-section gate (`tests/acc/sbom_acceptance.hls`, 69 checks):

- **the engine** — the demo's CycloneDX document pinned: bomFormat,
  specVersion 1.5, the content-derived serial, the metadata
  component (application, hashed over the entry's real bytes), the
  three file components (toolchain versioned with the compiler,
  workspace not), every hash verified against the file, the
  classification and effect properties, and the graph exact;
- **the SPDX twin** — SPDX-2.3 under CC0-1.0, DESCRIBES the root,
  every CycloneDX edge matched by its SPDX twin (by element id),
  the same checksums, APPLICATION/LIBRARY purposes, NOASSERTION
  where the tool does not know;
- **determinism** — byte-identical documents across runs under
  SOURCE_DATE_EPOCH; the serial proven to be the shaped digest; one
  appended byte in one component moves the serial; the serial
  survives a changing clock;
- **the package tree** — the diamond as ONE component, purls, the
  directory hashes equal to hls-pkg's own `_sha256_directory`,
  depth and surface properties, SPDX/CDX hash agreement;
- **the lock** — no lockfile, no release; a fresh lock releases
  (versioned files, the log record with the documents' hashes, the
  chain still verifying); content changed under the lock refuses
  with the log untouched;
- **the parity** — every module's `hls:effects:surface` property
  equals hls-audit's per-module surface on the same tree, the root's
  equals the program surface, and the deep package's equals the
  audit's package report;
- **the demos** — the demo and the ok-test run; interpreter and
  native agree byte for byte (the native half only when `bin/hlc`
  exists — the gate stays hermetic);
- **the tools** — hlfmt stable, hllint clean on the new entry
  sources.

## 59. `hls-repro` — reproducible-build verification across distros

### 59.1. The claim the toolchain owed

Lock pinned the inputs, verify proved them, audit explained them,
the SBOM listed them for the parties who ask — and none of it said
the BYTES come back. `tools/hls-repro.hls` (compiled to bin/hls-repro)
closes the loop: build the
same tree N times in N isolated build roots under N deliberately
different environments and require the artifacts to come back
byte-identical. Not "should reproduce" — did.

```
bin/hls-repro <entry.hls> [--builds N]
                                       [--engine auto|boot|native]
                                       [--cc CMD] [--cflags STR]
                                       [--epoch N] [--out DIR]
                                       [--scratch DIR] [--json]
                                       [--no-smoke]
bin/hls-repro --pkg [DIR]  [the same] [--release]
bin/hls-repro --verify FILE [--in DIR] [--json]
```

### 59.2. Across distros, honestly

One machine cannot literally run five distros, so the tool does what
is TRUE on one machine: it varies every environmental input a distro
build daemon varies — the build-root path (length and letters), the
locale set, the timezone, the umask, the Python hash seed, and the
breadth of the environment itself (each build starts from a MINIMAL
env: `PATH` plus the recipe, not your shell). Five named profiles —
`baseline`, `glibc-debian`, `musl-alpine`, `bsd-sandbox`, `nix-long`
— rotate over the builds (`--builds N`, 2..5, default 2); the
buildinfo records which ran and their exact deltas, so the claim is
scoped: byte-identical under THIS environment matrix. The full
cross-distro answer is one command away ON the other distro:
`--verify` there.

### 59.3. The recipe — everything pinned, nothing inherited

The tree is staged HERMETICALLY into each build root: exactly the
modules hls-audit's own walkers name (one definition of the tree,
shared with the audit and the SBOM), laid out the way the import
resolver will re-derive it — repo-relative keys for an in-repo
entry, entry-relative paths for a detached one, the package dir
plus a flat `.hls-pkg-deps/` laid out exactly as `hls-pkg build`
does for package mode. Then:

- the intermediate C is ALWAYS `build/hl_repro.c`. This is the
  stage's founding lesson: gcc records the intermediate C's NAME in
  the ELF symbol table (the STT_FILE symbol), so two builds over
  byte-identical C differed in exactly one symbol-table byte when
  the name differed — found in Stage 105's own first experiment;
  the recipe names the C so the artifact never sees your
  filesystem;
- the cc invocation is fixed: recorded flags, `-lm -pthread`
  appended, cwd = the build root, relative paths only;
- `SOURCE_DATE_EPOCH` is honored when `--epoch` or the environment
  names one and DERIVED from the tree digest otherwise — the epoch
  is content, not clock: `int(tree_digest[:8], 16) % 2**31`.

The smoke runs each artifact once under its own profile's env (stdin
closed, a timeout); when all builds agree on exit code and stdout
the buildinfo records the stdout hash — the artifacts not only ARE
the same bytes, they DO the same thing. A program that needs
arguments simply fails to run consistently; the smoke is then
`skipped`, and never gates.

### 59.4. The buildinfo — the carrier of the claim

The report IS the artifact: schema `hls-buildinfo/v1`, deterministic
(two runs over an unchanged tree with the same engine produce
byte-identical files — the content-addressing the SBOM documents
already hold to). It names the mode, the resolved engine, the tree
digest and every input with its hash, the epoch and its source, the
toolchain (hlc fingerprint over `src/hlc.hls`, `cc --version`,
python), the recipe (names, flags, libs), the matrix (profiles,
root patterns, umasks, env deltas), the smoke verdict, and the
outputs' hashes and size. Source mode names the entry and the
layout (`repo` / `detached`); package mode names the package, the
version, the entry, and hashes the deps as the units the lock pins.

### 59.5. The diagnosis — WHY the bytes differ

A mismatch is not just "failed". The diagnoser finds the first
differing byte, counts the differing bytes, and hunts the classic
leak classes: the build-root path embedded in an artifact, the
intermediate C's name reaching the symbol table (a single differing
byte in an otherwise identical binary IS that signature — the
finding says so, and names the canonical recipe), and the timestamp
macros (`__DATE__`, `__TIME__`, `__TIMESTAMP__`) in the generated
C. When the C stage is identical but the binary is not, the report
says the divergence is downstream of the compiler, with the
printable strings around the first difference as evidence. The
build roots are kept on disk for the post-mortem; on success they
are deleted.

### 59.6. `--verify` — the cross-environment answer

`--verify FILE` re-runs the recipe on the current tree, in a
contract's order: the document's shape first; the TREE second (the
input hashes are re-derived and a mismatch refuses BEFORE anything
is built — `the tree is not what the buildinfo describes`); the
ENGINE third (a boot-built buildinfo is not verified by a native
build — fail-closed); then the fresh builds under a SHIFTED profile
rotation, so the fresh slice shares no environment with the
original two-build window. The fresh hashes must equal the recorded
ones; when both runs smoked consistently the stdout hashes must
agree too. Exit 0 is the cross-distro sentence: another environment
rebuilt your bytes.

### 59.7. `--release` — the shipping gate, continued

Package mode's `--release` carries hls-sbom's contract over: a
lockfile must exist (`a release ships pinned content — run hls-pkg
lock first`), the audit's drift check refuses a tree the lock no
longer names (drift FIRST, then unauditable — the SBOM's documented
order), an unauditable package refuses outright, and on success the
versioned buildinfo `hls-repro-<name>-<version>.buildinfo.json` is
written and ONE record (kind `repro`) — the tree digest, the C and
binary hashes, the buildinfo's own hash, the matrix size — is
chained into the same transparency ledger lock, publish and the
SBOM append to. `hls-pkg log --verify` covers it with the rest of
the chain. Without `--release` the log is never touched; `--json`
never writes files at all.

Exit contract: 0 when the builds agree (or `--verify` reproduced);
1 on any mismatch, input drift, an unauditable package, a missing
lockfile under `--release`, an unwritable output location, or a
refused verify; 2 for usage errors (no mode, several modes,
`--verify` with recipe overrides, `--builds` out of range).

### 59.8. The gate

`make repro F=<entry> [BUILDS=N] [ENGINE=...]` /
`make repro-pkg D=<dir>` / `make repro-release D=<dir>` /
`make repro-verify BINFO=<file> [IN=<root>]` run the tool;
`make repro-acceptance` runs the nine-section gate
(`tests/acc/repro_acceptance.hls`, 57 checks):

- **the recipe** — two profiles, byte-identical C and binary, the
  buildinfo pinned field by field, the written file equal to the
  `--json` report;
- **the diagnoser** — the STT_FILE lesson reproduced in miniature
  (byte-identical C, one letter apart, one differing byte), the
  signature named, the timestamp macros named;
- **the epoch** — `--epoch`, then the environment, then the
  derivation; one flipped source byte moves the digest and the
  epoch; the SBOM bridge — the Stage 104 documents rebuild byte for
  byte under the repro epoch;
- **the matrix** — three builds, three profiles, one verdict; the
  staged root proven to hold exactly the audit's module set;
- **the drift** — a detached fixture (outside the repo — inside it
  the keys are repo-relative); a changed module refuses the verify
  before anything is built;
- **the verify** — fresh (exit 0), engine-mismatch refused,
  tampered outputs refused, a foreign document refused;
- **the package** — no lockfile, no release; a fresh lock releases
  (versioned buildinfo, one `repro` record, the chain still
  verifying); content changed under the lock refuses with the log
  untouched;
- **the demos** — the demo and the ok-test run; interpreter and
  native agree byte for byte (the native half only when `bin/hlc`
  exists — the gate stays hermetic);
- **the tools** — hlfmt stable, hllint clean on the new entry
  sources.


## 60. `hls-sign` — signed packages, minisign + Ed25519

### 60.1. The name behind the claim

Every release record the toolchain writes is a claim — `publish`
claims the content, the SBOM claims the parts, repro claims the
bytes — and a claim without a name behind it is worth the paper it
is printed on. `tools/hls-sign.py` puts a NAME behind the release:
an Ed25519 keypair generated and stored the minisign way, a detached
signature over a deterministic release statement, and a verify path
that refuses anything the signer did not sign.

```
python3 tools/hls-sign.py keygen [-f SECRET] [-p PUBLIC] [-c COMMENT]
                                 [--password-env VAR] [--iterations N]
                                 [--force]
python3 tools/hls-sign.py sign [-s SECRET] FILE [--sig-out PATH]
                               [--trusted-comment STR] [--json]
python3 tools/hls-sign.py verify [-p PUB | -P HEX] FILE [SIG] [--json]
python3 tools/hls-sign.py release DIR [--key SECRET] [--out DIR]
                              [--trusted-comment STR] [--json]
python3 tools/hls-sign.py verify-release DIR [-p PUB | -P HEX] [--json]
python3 tools/hls-sign.py selftest
```

Paths and passphrases resolve in one order everywhere: the explicit
flag, then the environment (`HLS_SIGN_KEY`, `HLS_SIGN_PUB`,
`HLS_SIGN_PASSWORD`, or the variable `--password-env` names), then
the terminal — a CI run never hangs on a hidden prompt, an
interactive run never needs flags.

### 60.2. The crypto is RFC-pinned, not folklore

The toolchain is stdlib-only, so Stage 106 carries its own Ed25519
(`hlsign_parts/hlsign_ed25519.py`): the Edwards25519 curve in
extended homogeneous coordinates, the RFC 8032 formulas verbatim,
SHA-512 for the hashing, the standard clamping — and `selftest()`
pins it to the RFC's own section 7.1 vectors, all four, EXACT
signature bytes (TEST 1, TEST 2, TEST 3, TEST SHA(abc)); Ed25519
signing is deterministic — the nonce is derived from the message and
the seed prefix, never from an RNG — so signing the same bytes twice
produces the same signature, a property the gate leans on and the
files honor. The secret-key box
(`hlsign_parts/hlsign_aead.py`) is ChaCha20-Poly1305 composed
exactly as RFC 8439's AEAD composes it, pinned to the RFC's vectors
(the §2.3.2 block, the §2.5.2 Poly1305 example, the §2.6.2 one-time
key, the §2.8.2 sunscreen ciphertext and tag, byte for byte) plus
the tamper refusals: a flipped ciphertext byte or AAD byte fails the
MAC, never silently decrypts. The passphrase stretches through
PBKDF2-HMAC-SHA256 (default 200000 iterations, `--iterations` to
change).

Honest limits, stated where they belong: pure Python is not
constant-time; the module is for signing and verifying on a
developer's machine and in CI — the same trust boundary the rest of
the Python toolchain assumes — not for a network service holding
keys against a timing adversary.

### 60.3. The files — minisign where it counts, honest where it must

The PUBLIC key file is minisign-compatible byte for byte: an
`untrusted comment: minisign public key <keyid>` line, then
base64 of `Ed` (2) || key id (8) || public key (32) — 42 bytes, 56
base64 characters. The key id is not random: it is
SHA-256(public key)[:8], self-deriving, so a ledger record or a
statement can NAME the key without shipping the key file, and two
blobs claiming the same id cannot disagree about the key.

The SIGNATURE file is minisign's four-line contract:

```
untrusted comment: signature from hls-sign key <keyid>
<base64 of Ed(2) || signature over the payload>          # 88 chars
trusted comment: timestamp:<unix>       file:<name>
<base64 of Ed(2) || signature over (raw sig || trusted comment)>
```

TWO signatures: one over the payload, one over the payload signature
CONCATENATED WITH the trusted comment — rewriting the human-readable
line after the fact breaks the file. The trusted comment is signed
but not trusted-by-default; the verdict is about the payload.

The SECRET key file is the honest divergence: minisign encrypts its
key with libsodium (scrypt + XSalsa20-Poly1305); the toolchain has
no libsodium, so the box is the Stage 106 construction, documented
in full in the module — `"hs"` marker, `"PD"` KDF id, the iteration
count, the salt, the nonce, then ChaCha20-Poly1305 over
`Ed || keyid || seed || public key || SHA-256(seed || pk)[:8]` with
the AAD `hls-sign-key`. The AEAD refuses a wrong passphrase; the
checksum catches corruption; the re-derived public key must equal
the stored one before the key is used; the file is 0600, always.

### 60.4. The release statement — the deterministic claim

Package mode signs a statement, not a tarball: schema
`hls-release-statement/v1`, canonical JSON (sorted keys, two-space
indent, trailing newline), content-addressed like every Stage
103–105 document — no timestamp inside the signed bytes (the trusted
comment carries the wall clock, the ledger record carries the unix
second). The fields: the schema and kind, the package name and
version, `content_sha256` (the digest `hls-pkg publish` computes —
the SAME sorted walk, rel-path \0 bytes \0, so a signed statement
and a publish record can never disagree about what a package's
content hash is), the file count, `lockfile_sha256` (the lockfile
bytes the release ships with), the algorithm and the key id, the
tool and its version.

### 60.5. The release gate, the signature bolted in front

`release DIR` follows the contract the SBOM established, in the
SBOM's order: the manifest must exist; the audit passes fail-closed
(drift FIRST, then unauditable); the lockfile must exist (a release
ships pinned content — no lock, no release); the statement is built,
signed twice, and written as
`hls-sign-<name>-<version>.release.json` plus
`hls-sign-<name>-<version>.minisig`; ONE record (kind `sign`) — the
content hash, the key id, the statement's and the signature's own
SHA-256s — is chained into the same transparency ledger lock,
publish, the SBOM and repro append to. `hls-pkg log --verify`
covers it with the rest of the chain.

`verify-release DIR` is the counterparty's side, in order: the
signature over the statement bytes against the trust anchor (`-p`
file or `-P` raw hex — verification verifies AGAINST something, it
never falls back to a default key); the statement's shape; the
lockfile bytes; the audit's drift check (the same fail-closed walk
the signer ran — a lockfile the tree no longer matches is drift,
even when its bytes are the pinned ones); the content digest
re-derived from the CURRENT tree. Exit 0 means: the signer signed
exactly these bytes, and this tree is still those bytes.

Exit contract: 0 verified/released; 1 on any refusal (bad signature,
tamper, drift, missing lockfile, missing key, an unreadable box); 2
for usage errors. Verify modes are read-only end to end; `--json`
prints the machine report.

### 60.6. The gate

`make sign-keygen [COMMENT=...]` / `make sign F=<file>` /
`make sign-verify F=<file> [SIG=...] [PUB=...]` /
`make sign-release D=<dir> [OUT=...]` /
`make sign-verify-release D=<dir> [PUB=...]` /
`make sign-selftest` run the tool; `make sign-acceptance` runs the
nine-section gate (`tests/acc/signed_acceptance.hls`, 68 checks):

- **the primitives** — the RFC 8032 vectors with the exact signature
  bytes, determinism pinned, the RFC 8439 vectors through the
  module, the CLI selftest reporting all ten groups, the PBKDF2
  standard vectors;
- **the keys** — both files written, the minisign blob's 42 bytes /
  56 characters, the self-derived key id, the 0600 secret, the box
  round trip, the wrong passphrase refused, no plaintext key
  material on disk, the overwrite refusal;
- **the signature** — the four-line contract, the 88-character
  lines, verify ok, the tampered payload / rewritten trusted
  comment / foreign key / wrong raw-hex anchor / missing pieces all
  refuse, re-signing is byte-identical;
- **the contract** — the primitives layer and the CLI agree; the
  global signature really covers the comment; an empty payload
  signs and verifies;
- **the statement** — every field pinned, canonical bytes,
  re-release is byte-identical, and `content_sha256` IS the
  `hls-pkg publish` digest (one definition of the number);
- **the release** — no lockfile, no release (nothing written); a
  fresh lock releases; verify-release fresh / another key / tampered
  statement / tampered content / tampered lockfile (and restored
  bytes verify again);
- **the ledger** — the sign record chains the content, statement and
  signature hashes; the chain still verifies; a drifted tree refuses
  the release AND the verify with NOTHING appended;
- **the demos** — the demo and the ok-test run; interpreter and
  native agree byte for byte (the native half only when `bin/hlc`
  exists — the gate stays hermetic);
- **the tools** — hlfmt stable, hllint clean on the new entry
  sources.

## 61. `hls-tlog` — the transparency-log gossip protocol

### 61.1. One copy of the evidence is one point of failure

Every claim the toolchain writes — `publish`, the SBOM, repro, sign
— chains into one local ledger, and until now that ledger was the
only witness of its own history. `tools/hls-tlog.py` gives the ledger
the Certificate Transparency property that makes a log trustworthy
despite its operator: everyone keeps a view, and views are compared.

```
python3 tools/hls-tlog.py verify [LOG] [--json]
python3 tools/hls-tlog.py summary [LOG] [--json]
python3 tools/hls-tlog.py gossip SOURCE... [--timeout S] [--max-bytes N]
                           [--max-lag N] [--require N] [--json]
python3 tools/hls-tlog.py witness [LOG] --sign SECRET
                           [--password-env VAR] [--out DIR]
                           [--trusted-comment STR] [--force] [--json]
python3 tools/hls-tlog.py witness-verify WITNESS [-p PUB | -P HEX]
                           [--against LOG] [--json]
python3 tools/hls-tlog.py prove NAME [VERSION] [--log LOG] [--seq N]
                           [--out DIR] [--json]
python3 tools/hls-tlog.py prove-verify PROOF [--log LOG] [--json]
python3 tools/hls-tlog.py selftest
```

A SOURCE is a log file, a directory (its ledger is
`DIR/.hls-pkg-transparency.log` — the name every checkout shares), or
an http(s) URL served as JSON-lines (stdlib urllib, a per-source
`--timeout`, a `--max-bytes` read cap — default 64 MB; nothing is
executed and nothing is written: gossip is read-only end to end). A
refused source is REPORTED, never fatal — the verdict says what the
surviving conversation proves, and `--require N` (default 2, because
gossip alone is not gossip) says when it is not enough.

### 61.2. The chain — one definition, honestly shaped

The chain hash is `sha256(prev_hash + canonical_json(record minus
chain_hash))`, canonical = sorted keys, no whitespace — byte-identical
to hpkg_log's own record writer since Stage 13. The acceptance gate
pushes a record through the writer and re-verifies it under the gossip
tool's arithmetic; it also runs `hls-pkg log --verify` and
`hls-tlog verify` on the same file and refuses if they disagree.

The record shape is what the chain arithmetic needs and nothing
more: `seq` (int >= 1), `timestamp` (int >= 0), `prev_hash` and
`chain_hash` (64 hex each) are mandatory; `kind` is OPTIONAL —
Stage 13's own lock records predate the kind convention and carry
none (they name the dependency, its hash and its commit directly).
A view counts such records as `untyped` instead of refusing a ledger
the toolchain itself wrote. Verification is the replay: record 1
chains from `0`*64, every record chains from the one before it, the
seqs count 1..N with no gaps — a linear chain has no Merkle shortcut,
and the replay is cheap.

### 61.3. The view and the gossip classification

A view (`hls-tlog-view/v1`) is deterministic over an unchanged log:
`length`, `head` (the last record's chain hash, `0`*64 for an empty
log), `log_sha256` (the raw bytes' digest), `kinds`, `first_seq`,
`last_seq`. Two views compare in exactly one way:

    same length, same head                 -> agree
    same length, different head            -> fork
    shorter's head == the longer's chain
      hash at the shorter's length         -> lag  (a mirror behind)
    the head elsewhere in the longer log   -> fork (renumbered)
    the head nowhere in the longer log     -> diverged

Lag is the healthy answer for mirrors: byte the lag is, the shorter's
whole history is still inside the longer's. Any single fork or
diverged pair flips the whole verdict — a quorum cannot outvote
evidence — and `--max-lag` turns excessive lag into a refusal without
ever downgrading a fork into a lag complaint. A source whose chain
does not replay is a reported refusal; the healthy sources keep
talking. (The renumbered branch is unreachable between two SOUND
logs — the chain hash binds the seq — and exists as defense for
callers that pass unverified maps; the selftest pins it at the unit
level.)

### 61.4. Witnesses — a view with a name behind it

A view is a claim, and Stage 106 taught the toolchain what a claim
without a name is worth. `witness LOG --sign SECRET` signs the view
with the Stage 106 Ed25519 keys — the same minisign file contract,
no new crypto, one keypair across the whole supply chain. The wall
clock rides the SIGNED trusted comment (`timestamp:<unix>`), never
the signed bytes: like every Stage 103–106 document, the witness
(`hls-tlog-witness/v1`) is deterministic over an unchanged log, and
the file pair is content-named —
`hls-tlog-witness-<length>-<head16>.witness.json` plus `.minisig`.

The witness is what makes ROLLBACK visible — the one attack plain
gossip cannot see, because a mirror missing the newest records is
indistinguishable from a lagging mirror until someone SAW the longer
history and signed it. `witness-verify --against LOG` draws exactly
that line:

    byte-identical — the log IS the witnessed bytes
    held           — the witnessed history is a prefix (it grew)
    rewritten      — a seq the witness signed carries another hash
    rollback       — the log holds fewer records than a signed view
                     promised (the gone range is named)

Verification verifies AGAINST something: `-p FILE` or `-P HEX`, an
explicit anchor or a refusal — the hls-sign discipline. Signing
refuses a broken chain (verify-before-sign) and refuses to overwrite
an existing witness without `--force`.

### 61.5. Inclusion proofs — a record carried home

A linear chain makes inclusion a replay, so the proof
(`hls-tlog-proof/v1`) carries the record, every record after it (the
tail), and the head they chain to. `prove NAME [VERSION]` (or
`--seq N`) finds the record in a VERIFIED log — the newest match
wins, the log is append-only. Offline verification recomputes the
record's chain hash, replays the tail to the head, and checks the
position law (`length == seq + tail`). Live verification (`--log`)
replays from genesis and requires the record byte-equal at its seq
and the head still a prefix of the live log: a proof stays valid over
a GROWN log and dies on a rewritten one.

### 61.6. The gate

`make tlog` / `tlog-verify` / `tlog-gossip SOURCES="..."`
/ `tlog-witness LOG=... KEY=...` / `tlog-witness-verify WITNESS=...`
/ `tlog-prove NAME=...` / `tlog-prove-verify PROOF=...` /
`tlog-selftest` run the tool; `make tlog-acceptance` runs the
nine-section gate (`tests/tlog_acceptance.py`, 76 checks):

- **the primitives** — the fifteen in-memory selftest vectors, the
  SHA-256 standard vectors, the ONE DEFINITION against hpkg_log's
  own writer;
- **the views** — the fields, determinism, the empty log, verify and
  summary exits with the refusal wording (a grafted record, a
  non-JSON line, a shapeless record);
- **the sources** — file, directory, a live local HTTP server (and
  its garbage / 404 / size-cap refusals), the missing file, the
  directory without a ledger;
- **the gossip** — consensus, lag, fork (including with a quorum on
  one side, and never downgraded by `--max-lag`), diverged,
  insufficient, isolated, stale, the refused source that does not
  kill the conversation, the usage error;
- **the witnesses** — the versioned pair, the overwrite refusal,
  byte-identical re-witnessing, verify against the same log / a
  grown log / a truncated log (rollback) / a well-formed fork
  (rewritten), the tampered witness, the foreign key, the missing
  signature, no witness over a broken chain;
- **the proofs** — by name, name+version, seq; offline, live, grown,
  rewritten-at-the-record; the tampered record and tail; the
  shapeless proof; the absent record;
- **the ledger** — a real package through `hls-pkg lock` +
  `publish`; the repo ledger replays soundly and agrees with
  `hls-pkg log --verify`; the summary head IS the last chain hash;
  gossip over the ledger and a copy; the publish record proves by
  name and verifies live;
- **the demos** — the demo and the ok-test run; interpreter and
  native agree byte for byte (the native half only when `bin/hlc`
  exists — the gate stays hermetic);
- **the tools** — hlfmt stable, hllint clean on the new entry
  sources.

Exit contract: 0 verified / consensus / held; 1 on any refusal (a
fork, a rollback, a rewritten history, a broken chain, a bad
signature, an insufficient source count); 2 for usage errors.
Gossip, verify, witness-verify and prove-verify are read-only end to
end.

## 62. `hls-reverify` — memory-safety re-verification under `-O fast`

### 62.1. A proof must survive its own transformations

Under `-O fast` the compiler ELIDES runtime memory-safety checks —
bounds (`xs[i]`, `byte_at`, `slice`), division-by-zero (including the
`INT64_MIN / -1` corner), int64 overflow — wherever the interval
prover PROVED them dead. The proofs are computed once, on the checked
AST (`boot/proof.py` seeding `src/hlc/proof.hls`'s native mirror).
Everything downstream — the HLIR optimiser (constant folding, copy
propagation, DCE, inlining, LICM), every backend — is trusted to
preserve them. Stage 108 closes that hole: the tool re-derives every
elided check's proof on the TRANSFORMED program and reconciles it with
the original evidence under a fail-closed law. The optimiser is no
longer trusted; it is audited.

```
python3 tools/hls-reverify.py FILE [--lto] [--json] [--out DIR]
python3 tools/hls-reverify.py selftest
```

### 62.2. The pipeline — baseline, transform, replay

1. **BASELINE** — the checked program's memory-safety evidence:
   every check site (kind `ovf` / `div` / `bnd`, with source line)
   with the interval prover's verdict. Proven sites are the claims
   `-O fast` may elide; checked sites keep their runtime check.
   Sites the prover never visited (non-contracted functions) carry
   no claim and are outside the law.
2. **TRANSFORM** — the program is lowered to HLIR twice: `IR0`
   (pre-optimisation) and `IR1`, run through the optimiser with
   `fast=True` (`--lto` raises the cross-crate inline threshold),
   exactly as a fast build would. The IR instructions now carry the
   checker's result type (`attrs["ty"]`) — the verifier needs types
   the bare IR never had (a `binop +` overflows on ints, not on
   floats or strings).
3. **REPLAY** — an independent abstract interpreter re-derives a
   verdict for every check site `IR1` still contains: the same seeds
   (`seed_from_requires` over the `requires` clauses and `where`
   refinements), the same interval arithmetic (`boot.proof` is
   IMPORTED, never re-implemented — one definition), the same
   precision discipline (straight-line propagation, joins at merge
   points, widening at loop headers via dominator back-edges, a
   post-fixpoint containment verification that sends any still-
   growing variable to TOP). Plus the integrity of the transformed
   IR itself: every operand resolves to a live definition, every
   label resolves, every def precedes its use.

### 62.3. The law — fail-closed

A proven claim is DISCHARGED by the transformed program when:

  - the site survives and the replay re-proves it (REPLAYED), or
  - the optimiser eliminated the site — folded to a constant or
    dead-code eliminated (ELIMINATED: no runtime operation remains,
    the claim is vacuous), or
  - the site was never lowered — it sat after a `return` / `break` /
    `continue` (UNREACHABLE: the interpreter never executed it either).

A proven claim whose site SURVIVES but no longer re-proves is a
**LOST-PROOF** — the verdict fails, exit 1. Counted conservatively
over sites sharing one source line: `lost = max(0, P - R -
eliminated)` (P proven claims, R re-proven survivors, eliminated =
IR0 count minus IR1 count, after attributing the inliner's copies of
callee bodies — which keep the callee's line numbers — back to the
callee). The symmetric classes are informational: a checked claim
whose site survives checked (REPLAYED-CHECKED); a survivor proving
beyond the proven claims (NEW-PROOF — the optimiser created knowledge
the seed prover lacked: inlining plus folding); the inliner's copies
themselves (INLINE-DERIVED), measured but never judged.

The lowering is audited too: an IR holding MORE sites than the AST
had at the same key is a duplicated-site failure; the for-loop's
generated element read (`v_X = list_get _, v_X__i`) is excluded by
structure, and the exclusion is cross-checked by the count law.

### 62.4. The annotation audit — two certificate classes

Under `fast=True` the optimiser annotates binops it believes
overflow-free (`attrs["safe_overflow"]`, today the algebraic
identities `x+0`, `0+x`, `x-0`, `x*0`, `0*x`, `x*1`, `1*x`). The
replay accepts an annotation only under an explicit certificate:

  - an INTERVAL proof at that program point (the operands' intervals
    fit int64 by `add_fits` / `sub_fits` / `mul_fits`), or
  - a PINNED ALGEBRAIC IDENTITY — the whitelist lives in
    `hlrev_common.ALGEBRAIC_IDENTITIES`; adding zero or multiplying
    by zero or one cannot overflow regardless of the operand's
    bounds, because the result IS the other operand, already a legal
    int64.

Anything else is a **FORGED ANNOTATION** — exit 1. A future optimiser
grant that outgrows the whitelist cannot slip past the audit: it
fails until the whitelist (or the prover) grows to cover it, with
evidence.

### 62.5. The report

`hls-reverify-report/v1`: schema, tool version, entry, lto, verdict
(`REPLAY-OK` / `REPLAY-FAILED`), the baseline counts (sites, proven,
checked), the replay counts (sites, proven, functions, blocks), the
per-class table, named findings, the failure classes that fired, and
a per-function site table (baseline proven/checked, IR0/IR1 counts,
inline-derived, eliminated, replay proven/failed, class). Serialised
canonically (sorted keys, no whitespace) — byte-identical over an
unchanged tree, the Stage 103–107 document discipline. `--out DIR`
writes `hls-reverify-<entry>.report.json`.

Exit contract: 0 REPLAY-OK; 1 REPLAY-FAILED or a compile refusal;
2 usage errors. The tool is read-only end to end — it writes only
when `--out` names a report directory. The selftest carries the
stage's pinned numbers: 40 vectors over the interval corners (TOP
never fits; the MIN/-1 corner; the nz set with a bounded dividend),
the certificate whitelist, the generated-get discriminator, widening
convergence, the integrity refusals, the replay-law classification
table and the seed mapping.

### 62.6. The gate

`make reverify F=...` / `reverify-json F=...` / `reverify-lto F=...`
/ `reverify-report F=... OUT=...` / `reverify-selftest` /
`reverify-acceptance` run the pipeline. The acceptance gate
(`tests/acc/reverify_acceptance.hls`, nine sections, 44 checks):

- **the one definition** — the replay's arithmetic IS `boot.proof`'s
  (function-identity pins); the certificate whitelist is pinned; the
  selftest is green;
- **the baseline** — the AST harvest sees exactly what the prover
  annotated on the canonical shapes (ovf, div, bnd, slice) and
  nothing where the prover never ran;
- **the transform** — the site multiset is comparable across the
  optimiser, the ty stamps ride inlining, the for-get discriminator
  holds;
- **the replay** — the seeded divisor re-proves; the unbounded
  dividend, the delta-0 index bound and the MIN/-1 corner stay
  refused on both sides; the const-range loop re-proves through the
  IR's range container;
- **the law** — the whole positive corpus (examples, tests/ok,
  benchmarks) replays OK; the class table lands; re-runs are
  byte-identical; the forged annotation and the dangling operand
  FAIL as designed;
- **the refusals** — type errors, missing files, negative tests and
  IR-unsupported constructs refuse cleanly (no tracebacks); usage
  errors exit 2;
- **the demos** — `examples/reverify_demo.hls` (the replay's
  arithmetic as checkable numbers) and
  `tests/ok/feat_stage108_reverify.hls` run; interpreter and native
  agree byte for byte (native half only when `bin/hlc` exists — the
  gate stays hermetic);
- **the report** — the schema, the sections, the versioned file;
- **the tools** — hlfmt stable and already-formatted, hllint clean
  on the new sources.

---

## 63. Taint-tracking through FFI boundaries

### 63.1. The blind spot and the closing

Since Stage 10 the taint lattice has tracked untrusted data with a
simple, sound rule: a `tainted[T]` value may not reach a sink, and
three built-in sources (`tainted_args`, `read_file_tainted`,
`read_line`) create it. But the lattice had a blind spot exactly where
untrusted data is born most often: the FFI boundary. An extern call's
return value was TRUSTED unconditionally — a `getenv`, a `recv`, a
`fgets` result flowed into the program with the type system's full
endorsement, and the sink rules never fired. Stage 109 closes the
boundary: the marking of an extern as a taint source or a sink is now
part of the language, enforced by both front-ends, auditable by a
report, and visible in the audit.

### 63.2. The two attributes

Both are extern-block-only (the parser rejects them on normal
functions with a message that names the placement rule; the codegen
attributes belong to the C side and cannot annotate a declaration):

```
extern "C" {
    #[taint_source]
    fn getenv(name: str) -> str uses IO

    #[taint_sink(cmd)]
    fn system(cmd: str) -> int uses IO
}
```

- **`#[taint_source]`** — the C side returns UNTRUSTED data. Every
  call site's result is typed `tainted[ret]`: the ordinary taint
  lattice takes over from there, and the value reaches a sink only
  after a sanitizer (`std.sanitize`) or the explicit hatch
  (`taint_unwrap`). A `void` return is refused (there is no value for
  the lattice to carry — the marking would read as a guarantee the
  type system cannot hold). The C type of `tainted[T]` is the same as
  `T`, so the emitted call code is byte-identical: the wrap is a
  check-time property, the same trick the built-in sources use. The
  interpreter's ctypes path wraps the raw result in the taint wrapper
  dict, so check and execution agree on the representation.
- **`#[taint_sink(p, ...)]`** — the named parameters are DECLARED
  sinks. The Stage 15 soundness rule already rejects every tainted
  argument at every extern call (a C function like `system()` turns a
  `tainted[str]` into a shell-injection vector); the marking gives
  the named parameters the dedicated taint-sink diagnostic — with the
  sanitizer guidance — instead of the generic boundary refusal, and
  lists them in the census. Every name must resolve to the extern's
  own parameters (a typo'd name would sink nothing and hide the
  hazard it exists to name).

Both front-ends enforce the same rules with the same words: the boot
checker's signature pass (`check_ffi_taint_attrs`) mirrors the
self-hosted checker's, and the call-site diagnostics are identical.

### 63.3. The census — `--audit`

Both `--audit` implementations print a Stage 109 census of every
extern boundary, word for word the same (the gate compares them):

```
  FFI taint marking (Stage 109):
    #[taint_source] externs (returns untrusted, typed tainted[ret]): 1
    - dirname: -> str
    #[taint_sink(...)] externs (declared sinks): 1
    - system: cmd
    Unmarked externs (returns TRUSTED by the taint lattice): 0
```

An unmarked extern is listed as returning data the lattice TRUSTS —
the auditor's reminder that an unmarked boundary is a decision, not
an absence.

### 63.4. The report — `hlprove --taint`

```
python3 tools/hlprove.py FILE --taint
```

The checker polices the boundary statically; the report answers the
auditor's question the type system deliberately does not decide:
WHICH data escaped through the hatch, FROM WHERE, and did it ever get
near a sink. First the census (every extern: `SOURCE` / `SINK` /
`unmarked`, with its signature). Then, per function:

- **SOURCE** — every `#[taint_source]` call site and every builtin
  source call, with the provenance label (`ffi:getenv`,
  `builtin:tainted_args`);
- **UNWRAP** — every `taint_unwrap` site whose inner value carries
  provenance (the accepted-risk escapes);
- **SANITISED** — every sanitizer call that cuts a chain;
- **SINK-REACH** — every sink an unwrapped value reaches (a builtin
  sink position, or a `#[taint_sink(...)]` parameter), with the flow's
  provenance.

Provenance is tracked flow-sensitively over two environments
(`tainted` and `escaped`, unwrapped-data-that-carried-taint) with
branch joins and loop widening, and interprocedurally by a monotone
fixpoint over the call graph (a user function called with untrusted
data marks its parameter; its report lists the incoming chains).
Argument provenance stops at an extern boundary — an extern's return
semantics are the C side's, untrusted only when marked. The total
line pins the shape:

```
  FFI TAINT TOTAL: 1 source sites, 4 unwrap escapes, 1 sink-reaching
  flows, 1 sanitised cuts
```

Analysis-only (exit 0 either way): the checker's rules are the teeth,
the report is the map.

### 63.5. The gate

`make ffi-taint F=...` prints the report; `ffi-taint-acceptance` runs
`tests/acc/ffi_taint_acceptance.hls` (seven sections, 42 checks): the
parser batteries (the placement rule, the mini-grammar refusals), the
checker rules (the wrap, the sink diagnostic, the void-source and
unknown-name refusals, the blanket Stage 15 rule intact), the
interpreter runtime over the wrapper dict, the census parity between
the front-ends, the pinned report lines, the demo and ok-test (the
native half only when `bin/hlc` exists — `dirname`'s `libgen.h`
declaration is not pulled in by the runtime prologue, so the emitted
forward declaration conflicts with nothing), and the tools.

## 64. Sandboxed execution — the seccomp-bpf filter

### 64.1. The gap between the declaration and the kernel

The effect system (Stage 9) says what a program may do at the
language level; the audit (Stage 103) says what the supply chain
declares; taint tracking (Stages 10 and 109) says where untrusted
data may not flow. All of it is compile-time truth — and none of it
survives contact with a machine that did not compile the program. A
compromised dependency, an exploited parser, a plain lie in a
manifest: on the running host, the artifact could call any syscall
it pleased, and every claim the toolchain made about it was
archaeology. Stage 110 closes the gap in the only place a running
program cannot negotiate with: the kernel. `hls-sandbox` derives a
seccomp-bpf syscall filter from the same effect vocabulary the audit
reports, installs it (`PR_SET_NO_NEW_PRIVS` +
`SECCOMP_SET_MODE_FILTER`), and executes the artifact inside it.
The declaration becomes enforcement: a program whose surface is
`IO, Fs(read)` can read and print, but an open-for-write returns
`EPERM`, a `socket` returns `EPERM`, an `execve` the filter denies
returns `EPERM` — the kernel itself refuses, and no amount of
memory corruption in the artifact widens the hole, because the
allowlist lives in the kernel, not in the process.

Two earlier "sandboxes" in the tree are related but distinct, and
the distinction matters. The Stage 10 `--sandbox DIR` confines the
fs BUILTINS to a directory root — a language-level promise about
paths, enforced by the runtime's own check, worthless the moment
the runtime's memory is subverted. The wasm target confines the
whole process inside the browser's sandbox — an accident of
platform, not a policy. The Stage 110 sandbox is neither: it is a
policy, derived from the program's own checked semantics, enforced
below the process.

### 64.2. The derivation — the checker is the oracle

A profile is derived, never guessed. Source mode walks the entry's
import tree with the audit's own helpers (`_walk_import_graph`,
`_check_merged`, `_fn_keys_per_module` — imported, not re-implemented:
one definition of the walk), and asks the checker two questions.

The first is WHAT RUNS: `computed_effects` of `main` — the checker's
fixpoint over the call graph, i.e. precisely what executing the
entry can perform. A library entry with no main falls back to the
union over every function — the tightest statement a library
admits, and the report says so.

The second is HOW PRECISE the filesystem layer can be. The effect
vocabulary is coarse (`Fs`), but the reachable builtin census is
not: a tree whose reachable code calls only the read side
(`read_file`, `file_exists`, `fs_read_dir`, `fs_size`, `fs_is_dir`)
arms `open` and `openat` under a WRITE-INTENT ARGUMENT MASK — the
kernel itself refuses to open for writing. One write-side builtin
(`write_file`, `fs_set_perms`) and the derived mode is honestly
`rw`. And an `extern` block declaring `uses Fs` surrenders the
split outright: the C side is invisible, so its Fs is read-write —
the split is claimed only where the toolchain can SEE the calls.
The derivation is static and conservative by the same token: a
reachable write builtin is a write capability whether or not this
run uses it (`examples/sandbox_demo.hls` derives `rw` for exactly
this reason — the tool refuses to under-sandbox on "probably
won't").

### 64.3. The filter — one program, auditable shape

The compiled filter is a classic-BPF program over `struct
seccomp_data`, and its shape is fixed so that a human can read what
the kernel will be told:

```
    ld      arch
    jeq     AUDIT_ARCH       -> nr        (the numbers mean
                                           nothing on the wrong ABI)
    ld      nr
    jeq     N1               -> block_N1  (dispatch, ascending nr)
    ...
    ret     <default>                     (nothing matched)
  block_N1:
    [argument constraint checks -> deny]  (the write-intent mask)
    ret     ALLOW
```

Every jump is forward (classic BPF has no backward edges), every
label is resolved before the program is handed to anyone, and an
out-of-range jump (the `jt`/`jf` fields are 8-bit relative) is
REFUSED at assembly time — never truncated, never wrapped. The
arch guard is instruction one because the syscall NUMBERS are
per-ABI facts: the tool carries the x86_64 table and the
asm-generic numbering aarch64 and riscv64 share (the toolchain's
three triples), every layer entry must resolve on all three or
carry a recorded reason (plain `stat` does not exist on
asm-generic; `newfstatat` answers the same question there), and the
selftest plus the gate machine-check the invariant — the gate
additionally re-checks the x86_64 numbers against the local kernel
headers when they exist.

The write-intent mask is `0x410643` — `O_WRONLY | O_RDWR |
O_CREAT | O_TRUNC | O_APPEND | O_TMPFILE` — identical on x86_64 and
asm-generic. The flags' ARGUMENT POSITION is not: `open(path,
flags, ...)` puts them in `args[1]`, `openat(dfd, path, flags,
...)` in `args[2]`. The mask must read each at its own position —
masking the wrong slot tests a POINTER against the mask and denies
every open (a lesson this stage learned the honest way, and pinned
as a selftest vector). Both opens are masked in the BASELINE too:
the loader and libc open READ-ONLY, and a baseline that allowed
write-opens would hollow out every `fs=ro` profile.

The default action is the posture, and there are four: `errno`
(`SECCOMP_RET_ERRNO | EPERM` — the denied syscall returns `-1` and
`errno` is set, exactly as if the kernel itself had refused; a
denial the language can OBSERVE as a value — a `Result`, a panic
with a cause — instead of a corpse), `kill`
(`SECCOMP_RET_KILL_PROCESS` — the kernel ends the process AT the
denied call; the shell observes `159 = 128 + 31`, SIGSYS), `trap`
(SIGSYS delivered — a handler answers), and `log` (the audit
posture, not the enforcement posture). `execve` is baseline and the
reason is structural: the launcher installs the filter and then
must EXEC the artifact, so the filter has to let that crossing
through — and because a filter installed under `NO_NEW_PRIVS` is
INHERITED across `execve`, the exec'd image runs under the same
program. `execve` is an entrance, never an exit. Denying it is
still possible — for self-armed binaries built with the emitted
shim; the launcher refuses that profile at run time with the
reason. `exit`, `exit_group` and `brk` are not deniable at all: a
sandbox the program cannot leave is not a sandbox, it is a hang.

Two baselines carry the artifact's own prologue. `minimal` is the
static flavor — termination, the heap, the exec crossing, TLS
setup (`arch_prctl`, `set_tid_address`), the robust list, `rseq`,
`prlimit64`, `mprotect` (the static loader's RELRO pass). `hosted`
adds the dynamic loader and libc startup (both read-only-masked
opens, the stat family, `getrandom` for the canary, the signal
calls). `--baseline auto` reads the target ELF: no `PT_INTERP`
means static, and the minimal set carries it; anything unparseable
gets `hosted`, because the safe default is the wider baseline,
never the one that would `EPERM` the loader mid-flight.

### 64.4. Two delivery modes — the launcher and the shim

`run` forks, arms the CHILD, and execs the artifact: `prctl`, the
`seccomp(2)` syscall (with the `prctl(PR_SET_SECCOMP)` fallback
for kernels without it), then `execvp`. The parent only waits and
reports — the only process confined is the one that volunteered,
and the launcher's own work stays honest. The exit contract
extends the shell's: the artifact's own codes pass through (a
panic is 101), 125 the sandbox could not be armed, 126 cannot
execute, 127 not found — and a dynamic loader refused by a too-thin
baseline also prints its own 127 with the reason on stderr.

`emit` writes the other half: a standalone C translation unit that
arms the binary ITSELF, in a `constructor(101)` that runs before
`main` — `cc -O2 -o prog prog.c shim.c` and the artifact carries
its policy with it, no launcher in sight. The shim is silent on
success (a printing constructor would break byte-parity with the
interpreter); the evidence it is armed is behavioral — the first
denied syscall surfaces as `EPERM` or `SIGSYS`, which is the
point. Cross-arch is why `emit` exists separately: `emit --arch
riscv64` writes the NUMBERS for riscv64, the filter compiles into
the artifact on the target, and this tool never needs to exist on
that machine. The emitted header names the profile that produced
it (effects, fs mode, default action, baseline) so the artifact is
auditable years later without the tree it came from.

### 64.5. Package mode, the [sandbox] section, and the gate

Package mode follows the family contract. The profile is derived
from the root package's entry (the checker's surface, exactly what
runs — the [effects] contract gates the CHAIN, the sandbox arms
the RUN), and the optional manifest section shapes it:

```toml
[sandbox]
default = "errno"            # errno | kill | trap | log
fs = "ro"                    # ro | rw (absent: derive)
allow = ["clock_nanosleep"]  # extra syscalls, by name
deny = ["clone", "fork", "vfork"]
```

Every knob is validated fail-closed: an unknown syscall name, an
unknown action, a deny on an undeniable — fatal with the fix in
the message. A sandbox configured by guessing is not a sandbox.

The gate is the audit's, in the family's order: drift first, then
unauditable, then the [effects] policy — a tree that fails its own
audit does not get armed. `--effects E1,E2` overrides the gate's
YARDSTICK (the `hls-audit --allow` spelling) for local triage;
`--no-gate` skips it entirely. The audit is the gate; the sandbox
is the enforcement — and the two are deliberately not merged,
because a refusal to arm and a refusal to exist are different
facts.

### 64.6. The statement and the ledger record

The SBOM claims the parts, repro claims the bytes, sign claims the
author — the sandbox statement (schema
`hls-sandbox-statement/v1`) claims the POSTURE: which syscall
allowlist this package version was shipped to run under. It is
arch-INDEPENDENT by design — it pins the POLICY (effects, fs mode,
default action, baseline, the sorted syscall names and the two
constrained ones), not the BPF bytes; the numbers are the
assembler's business, and the assembler is versioned with the
toolchain. `content_sha256` is the digest `hls-pkg publish`
computes (the same sorted walk, one definition), the lockfile's
bytes are pinned beside it, and the release gate follows the
family: manifest, fail-closed audit, lockfile required, versioned
statement, ONE record (kind `sandbox`) chained into the same
transparency ledger lock, publish, the SBOM, repro and sign append
to. `verify-release` is the counterparty's side: the ledger record
against these exact bytes, the lockfile bytes, the content digest
re-derived from the CURRENT tree, and the posture RE-DERIVED and
compared field by field — the pinned profile must still describe
this package, or the answer is a refusal that names the drifted
field.

### 64.7. The gate

`make sandbox F=...` prints the profile (`--bpf` adds the filter
listing — the disassembly annotates the dispatch with syscall
names so the listing reads as policy, not numbers); `sandbox-run`
confines a command; `sandbox-emit` writes the shim;
`sandbox-release` / `sandbox-verify-release` pin and check the
posture; `sandbox-selftest` runs the 37 pinned vectors. The
acceptance gate (`make sandbox-acceptance`) is nine sections, 72
checks: the one definition, the assembler, the policy, the
derivation, the enforcement — the kernel half, compiled native and
actually confined (the read/write matrix, the kill mode's SIGSYS,
the loader line, the static line, the net probe whose declaration
lied and whose kernel did not), the shim, the statement and the
ledger, the demos with interpreter/native byte parity, and the
tools. The enforcement sections need Linux seccomp and a C
compiler, and say so when a host has neither; on this machine they
run for real.

## 65. Capability tokens — `Cap[Net]` as a value

Until Stage 111 the only authorization an effect had was the word
`uses Net` on a signature — a static claim checked against the call-graph
fixpoint, invisible to the value level. Stage 111 gives the effect a
FIRST-CLASS value: `Cap[E]`, a capability token whose bracket names one
of the nine effects (`IO, Fs, Clock, Args, Exit, Net, Rand, Proc, Conc`
— the same vocabulary `uses`, the audit and the sandbox speak). A token
is a plain value: it can be bound, passed, returned, and stored in a
struct field, and it is opaque — no fields, no printing (the `str`-typed
sinks reject it by type), no equality; `cap_effect_name(c) -> str` reads
its static identity back, on both front-ends, byte for byte.

### 65.1. Minting — where authority comes from

Tokens are minted by `cap_take("Net") -> Cap[Net]`. The argument must be
a string literal naming an effect (capabilities are static; the token's
type carries the effect), and the caller must already hold the
authority: `main` — the process entry, which holds every effect
ambiently — or a function that itself declares `uses E`. Anywhere else
the checker refuses: *cap_take('Net') may only be called from 'main' or
a function declaring 'uses Net' (capabilities originate at the process
entry or an explicit grant)*. There is no literal, no constructor, and
no `taint_mark`-style generic wrapper that could forge one; a
capability exists only where the checker watched it come into being.

### 65.2. The grant rule — signatures carry authority

A function's body is GRANTED an effect exactly when one of these holds:
(1) the function is `main`; (2) it declares a direct parameter of type
`Cap[E]` — the family form `Cap[IO]` confers the whole hosted family
`{IO, Fs, Clock, Args, Exit}`, mirroring the parse-time `uses IO`
blanket, while the four independent effects confer themselves; (3) its
body called `cap_take("E")`. At enforcement time the fixpoint is
untouched — the requirement still propagates through every edge, so
`hls-audit`'s `computed_effects` and the Stage-110 sandbox derivation
stay honest — and the per-function check becomes
`missing = computed − declared − grants`. Two consequences the tests
pin: a caller of a capability-using function still sees the requirement
(authority does not leak transitively — it must be explicit at every
signature it crosses), and a capability stored DEEPER (a struct field, a
list element) is plumbing: it travels, but it confers nothing — the
body that acts through one must also take it as a direct parameter,
which keeps the exact audit statement that a signature names all the
authority its body can exercise.

### 65.3. Move-only, no duplication, no authority in pure code

Cloning a token would mint authority, so `clone()` rejects it — and
rejects every composite containing one (a struct with a `Cap` field, a
`list[Cap[Net]]`), the same struct-aware recursion that protects Task
join handles: *capabilities, and composites containing them cannot be
cloned*. Tokens are Send (authority may cross a `spawn`, freshly minted
at the call site and granted through the worker's parameter). A `pure`
function holds no authority: Cap parameters are rejected at the
signature, and `cap_take` cannot fire inside one — so the pure
contract's empty-computed-set rule is unchanged. In `#![no_std]` and
`#![freestanding]` crates the whole mechanism is unavailable — a
freestanding image has no OS behind it, so there is no authority to
hold — with dedicated messages for the type, the mint, and the `uses`
clause it would replace.

### 65.4. The runtime and the gates

The C representation is one pointer-sized scalar: `hl_cap_t` is the
static string of the effect name the token carries — no allocation, no
refcount, no block-exit cleanup, `hl_cap_name` wraps it into an `hl_str`
for `cap_effect_name`. Boxed into containers, a capability behaves like
a boxed primitive (single-owner, freed, never released). The
interpreter mints a `{"cap": True, "effect": name}` wrapper; the
differential gates require byte-identical output. The Stage 111
acceptance gate (`make cap-acceptance`, seven sections, 34 checks)
covers the parse matrix (nine effects, the refusals, the shadowing
ban), the mint rules, the grant rule (including the transitive and
struct-field holes), the opaqueness, the crate modes, the
interpreter/native differential for the five `feat_stage111` programs
and the demo under both `-O` modes, and the `--audit` Capability
tokens section — word-for-word on both front-ends.


## 66. Soft-real-time mode — bounded allocation per cycle

Stage 125 verified that a steady-state workload's resident memory does
not grow with the work performed. Stage 126 adds the discipline a
soft-real-time workload asks for next: a per-cycle BUDGET. The mode
bounds every cycle's allocation traffic — allocation COUNT, allocation
BYTES, and (optionally) wall-clock time — and the first cycle that
closes over its budget dies in-process through the Stage 81 panic path
with the canonical message, before the overrun can become a latency
tail. Like Stage 82 it lands as three agreeing halves: a pure-HLS
model library (`core/rt.hls`), a runtime wiring in the hosted C
backend, and a verifier (`tools/hls-rt.hls`, compiled to bin/hls-rt, + the ledger instrument
`tools/rt_parts/hlrt_budget_wrap.c`) that certifies — or refuses to
certify — a whole run.

The convention is the established one — naming plus data, zero checker
or codegen edits. A workload is an ordinary program; a CYCLE is what
the workload says is a cycle: it prints one marker line per
steady-state cycle,

    __HLRT_CYCLE__ <i>

with `i` strictly increasing from 0, at the END of each cycle. The
prefix is a deliberate sibling of the hls-rss marker (`__HLRSS_CYCLE__`,
Stage 125) with its own reserved stem, so one workload can serve both
verifiers without either instrument mis-reading the other's records;
the same reserved-prefix discipline applies (a record line must parse
exactly, a stray stem is a loud protocol error, ordinary output
survives — a workload may talk).

### 66.1. The runtime wiring — where enforcement lives

The hosted C runtime arms the mode in `main` (`hl_srt_init`, before
any user code) and recognises markers where they are BORN: a
fifteen-byte prefix comparison inside `hl_println`. Arming requires
the hls-rt instrument to be linked — the instrument's entry points
(`hlrt_cycle_mark` / `hlrt_cycle_allocs` / `hlrt_cycle_bytes`) are
weakly DEFINED in the emitted runtime and overridden strongly when
the instrument is linked (weak *references* would be a Mach-O link
error; the fallbacks keep the plain `cc prog.c -lm -pthread` link
green on every platform), and presence is told by the same trade:
`hlrt_cycle_hooked` is 0 in the fallback and 1 in the instrument,
so `hl_srt_init` sees the instrument before it touches the
environment — and at least one budget axis or the report switch:

| Env var | Meaning |
|---------|---------|
| `HLRT_BUDGET_ALLOCS=N` | max heap allocations per cycle (0/absent = unchecked) |
| `HLRT_BUDGET_BYTES=B` | max allocated bytes per cycle (0/absent = unchecked) |
| `HLRT_BUDGET_NANOS=T` | max wall-clock nanoseconds per cycle (0/absent = unchecked) |
| `HLRT_WARMUP=K` | the first K cycles are measured but not enforced |
| `HLRT_REPORT=1` | the instrument prints its per-cycle ledger at exit |

At each mark the runtime rolls the instrument (the just-closed cycle
is snapshotted into the ledger BEFORE anything can die), stamps its
own monotonic clock for the time axis, and — when a budget is set and
the cycle is past the warmup — checks the closed cycle in the
canonical axis order (allocs, bytes, nanos). The first violation dies
through `hl_die`, so a `#[panic_handler]` observes a soft-real-time
miss like any other fault, with the message `core.rt`'s
`rt_violation_message` renders:

    soft real-time violation: cycle 7 made 1200 allocations (budget 1000)
    soft real-time violation: cycle 7 allocated 9500 bytes (budget 8192)
    soft real-time violation: cycle 7 took 1500000 ns (deadline 1000000 ns)

A program built without the instrument returns from `hl_srt_init`
before ONE getenv — the mode costs one flag test per process and a
fifteen-byte comparison per println is never reached. A `--no-libc` or
`#![freestanding]` emission carries none of the mode at all (the
no-libc prelude's honest "not available", kept for a hosted-only
feature): the function, the hooks, the scan and the main-line call are
all omitted together.

### 66.2. The instrument — a ledger, never a judge

The instrument is a link-time interposer in the Stage 125 mold
(`-Wl,--wrap=malloc/calloc/realloc/free`), and the division of labour
is its contract: it counts every allocation into the OPEN cycle, and
on `hlrt_cycle_mark(idx)` it snapshots the just-closed cycle into the
ledger and opens the next. It does not read the budget variables, it
does not enforce, it cannot end the program — which is exactly what
makes measure-only runs honest. The pointer table tracks (ptr -> size)
— mutex-guarded, dynamically grown through `__real_malloc` directly,
the Stage 125 lessons inherited whole (only frees of pointers the
interposer itself allocated count; the table's own memory is invisible
to the counters; the report survives the exit(101) panic path via
atexit). Realloc is classified — in-place growth adds the DELTA to the
cycle's bytes, a move is a remove+insert — so the BYTES axis measures
the window's cumulative ask, not its final size. The exit report is a
fenced block on stderr:

    HLRT_REPORT_BEGIN
    HLRT_CYCLE=<i> ALLOCS=<n> BYTES=<b> LIVE=<lb> FREES=<f> NANOS=<ns>
    ...
    HLRT_TAIL ALLOCS=<n> BYTES=<b>
    HLRT_TOTAL ALLOCS=<n> BYTES=<b> FREES=<f>
    HLRT_LIVE_EXIT=<n>
    HLRT_OVERFLOW=<0|1>
    HLRT_REPORT_END

The fence keeps a chatty program's stderr from injecting records, and
the verifier re-derives the totals from the per-cycle lines before
trusting any of it: a report whose summary disagrees with its own
ledger is refused whole.

### 66.3. The `core.rt` surface

| Item | Role |
|------|------|
| `struct RtBudget { max_allocs, max_bytes, max_nanos }` | the per-cycle ceiling; 0 = unchecked; `rt_budget_new` refuses negatives and the all-zero budget (nothing bounded = not a mode) |
| `struct RtCycle { index, allocs, bytes, live_bytes, nanos }` | one measured cycle — the ledger line the runtime's instrument produces |
| `enum RtVerdict { Within, OverAllocs, OverBytes, OverTime }` | the enforcement decision as data, with `rt_verdict_name` / `rt_verdict_code` (0..3, declaration order) |
| `rt_cycle_classify` | the canonical axis order (allocs, bytes, nanos); an unchecked axis never binds; exactly AT a ceiling is Within |
| `rt_cycle_overrun` | the overshoot in units of the NAMED axis (0 when within) |
| `rt_violation_message` | the canonical strings — the model, the runtime's `hl_die` and the verifier quote one shape |
| `rt_cycle_enforce` | the panicking primitive: within returns, over panics through the Stage 81 path with the canonical message |
| `rt_utilisation_pct` | the binding axis' whole percent, unclamped (over 100 is reported, not hidden); refuses the all-unchecked budget |
| `rt_cycle_live_growth` | the ledger-level leak indicator: a positive CONSTANT per cycle is the retained-object shape Stage 125 certifies from outside; zero is exact-free seen from inside |
| `rt_window_max/min/median/jitter` | the planner's numbers over a `list[RtCycle]` (integer median: odd takes the middle, even floors the pair average) |
| `rt_window_over_count` / `rt_window_classify` / `rt_window_worst_cycle` | the window verdict: worst axis any cycle earned, in canonical order; the WITNESS cycle a refusal names |

The module is import-free (no `uses`, no std imports, no extern) —
importable from `#![no_std]` and `#![freestanding]` crates
identically, like `core.stack` — and its arithmetic runs on the same
checked int64 every Halis program gets: a budget or a ledger that
overflows panics instead of wrapping.

### 66.4. The verifier — `hls-rt`

`bin/hls-rt [--budget-allocs N] [--budget-bytes B]
[--budget-ms MS] [--warmup K] [--min-cycles N] [--no-enforce]
[--json PATH] workload.hls [args...]` compiles the workload natively
(bin/hlc + gcc -O2, the exact recipe every gate uses) with the
instrument linked, runs it once under the plan (budgets in the
environment unless `--no-enforce` keeps them out), and judges:

- **the two legs.** In-process enforcement (the program's own death:
  exit 101 with the canonical line on stderr) and the ledger verdict
  (every measured cycle inside the plan, judged by the same axis
  order). Either leg alone can refuse; certification needs both —
  enforcement armed AND the ledger clean. `--no-enforce` runs the same
  canary to completion and still refuses from the ledger alone.
- **the honesty gates.** A marker-free program is RT INCONCLUSIVE (a
  bound claimed over zero observed cycles is a rumour); fewer than
  `--min-cycles` (default 3) measured cycles is INCONCLUSIVE; an exit
  tail that out-allocates the biggest measured cycle is INCONCLUSIVE
  ("the markers do not cover the work"); a table overflow, a protocol
  look-alike, a malformed or non-advancing marker, a timeout and a
  non-violation panic are refusals with the reason named. Never a
  silent pass.
- **the report.** The plan, the per-cycle ledger, the window stats
  (per-axis max/median, the time p95 and jitter — a workload whose
  median is well under the deadline but whose jitter crosses it is
  NOT real-time, and the median alone would hide that), the coverage
  line, and the verdict pair (`RT BOUNDED` / `RT REFUSED` /
  `RT INCONCLUSIVE`). `--json` carries the config, the full ledger and
  the stats. Exit 0 certifies, 1 is not-certified, 2 is usage.

Native only, on purpose (the budgeted runtime is the runtime the
compiler EMITS; the interpreter's allocations are Python's — Stage
125's rule, inherited), and GNU-ld `--wrap` is probed per run and
refused honestly (exit 2) where unsupported.

### 66.5. What the tests prove

`tests/ok/feat_stage126_rt.hls` runs 62 numbered assertions on the
interpreter AND as a native binary, byte-identical: names/codes,
budget validation, the classify order and the unchecked-axis rule,
overrun amounts, the three canonical messages byte for byte,
enforce-within, utilisation (binding axis, unclamped, at-ceiling),
the leak indicator, and the window analytics over a simulated ledger
including the witness cycle. `tests/ok/panic_stage126_rt.hls` dies
101 on both backends with the same canonical line (the model and the
runtime cannot disagree about what a violation looks like). The
workloads in `tests/rt_libs/` cover the live behaviours: `steady_rt`
(the constant ledger line — max allocs == median allocs, live bytes
flat), `over_allocs_rt` / `over_bytes_rt` / `deadline_rt` (each axis'
canary, dying in-process on its own axis), `warmup_rt` (exactly one
fat first cycle: refused without warmup, certified with `--warmup
1`), `no_cycles_rt` and `late_work_rt` (the two honest
INCONCLUSIVEs). `make rt-acceptance` (8 sections, 80+ checks) drives
the real CLI, the instrument's own C harness under the exact `--wrap`
recipe, the emitted-C wiring (hosted carries it, `--no-libc` and
freestanding do not, an uninstrumented binary ignores its own
markers), the enforcement matrix, the honesty gates, the report and
its hand-computed statistics, the differential and the corpus
hygiene.


---

## 67. The deterministic scheduler

Stage 16's task model is data-race-free: no mutable value is visible
to two threads at once, every crossing is a transfer or a channel.
What it never fixed is the INTERLEAVING — which task runs when is the
OS's business, so a concurrent program's output order is a coin the
scheduler flips, and a test that observes it is flaky by
construction. Stage 127 makes the interleaving a language-level,
testable property: an option that replaces the preemptive scheduling
with a deterministic rotation, so a concurrent program's output and
interleaving are identical on every run.

### 67.1. Arming

The mode is environmental — one variable, no compile flag, no checker
or codegen semantics change:

| Where | Arming | Trace |
|---|---|---|
| native binary | `HL_DET_SCHED=1` (non-empty) | `HL_DET_TRACE=1` |
| Stage-0 interpreter | `boot.py --det` or the same env | the same env |
| `hltest` | `--det` (arms the env for the pool) | the same env |
| `hls-det` (the verifier) | arms both, always | arms both, always |

The SAME native binary runs either way, which is what makes the mode a
TESTING option rather than a build mode. An unarmed program pays one
global test per communicating op; a `--no-libc` or freestanding
emission carries none of the mode (opaque fields + stub macros that
expand to exactly the statements the preemptive runtime always used —
byte-for-byte the old behaviour). Hosted-libc only, like every
env-driven mode before it.

### 67.2. The rotation

At most ONE thread runs user code at any instant — the baton holder.
The ready queue is FIFO; a task holds the baton for exactly one
scheduling point's segment (the op plus the user code up to its next
op), then requeues itself at the tail and parks until its turn comes
round again.

**Scheduling points.** The communicating operations are the yield
points: `spawn`, `send`, `try_send`, `recv`, `recv_or`, `select`,
`join`, `finish`. Quiet operations (`chan_new`, `chan.len()`, channel
`clone()`/release) never touch the rotation — they run inside the
owner's segment (strict serialisation makes them safe) and cannot
affect another task's progress.

**Wake order.** When an op satisfies parked waiters — a send makes
receivers runnable, a dequeue frees bounded capacity for a parked
sender, a `finish` releases join waiters — the woken nodes join the
ready queue in their park order and BEFORE the waker requeues itself:
the wakee runs ahead of the waker.

**Child order.** A spawned task's node is enqueued by the SPAWNER,
before the spawner requeues itself: the child's first turn comes
before the parent's next, whatever the OS does with the underlying
thread (the rotation order is fixed by the program text, not by
thread startup timing).

**Retire.** A finished task leaves the rotation for good (it does not
requeue) and releases its join waiters. Async tasks and stream
workers (which have no join handle) retire at their trampoline's end
without a `finish` op.

**Parking.** A blocking op parks in the wait list of what it waits
on: a `recv` on the channel's receiver list, a full-bounded `send` on
the channel's sender list, a `join` on the task's joiner list, a
`select` on EVERY listed channel's receiver list (the wake dedups
through the queued flag; a stale cell on an unfed channel is skipped
as dead and drained by that channel's next wake). A parked sender
that wakes to find the slot taken re-parks — the race loser is
rotated, not dropped.

### 67.3. Deadlock

When a task leaves the rotation and the ready queue is EMPTY, every
remaining thread is parked on a channel or a join; the leaving owner
runs the det scan:

- a pending message with a parked receiver, or free bounded capacity
  with a parked sender, is a **missed wake** — a scheduler bug, dying
  loudly as `det scheduler bug: missed wake (...)`, never papered
  over as a deadlock;
- otherwise, any live waiter means the canonical Stage 16 verdict —
  `deadlock: all tasks are blocked on channel operations (no possible
  progress)`, exit 101 — the SAME message the preemptive scan gives;
- no waiter at all is a program simply finishing (the last runnable
  thread exiting with nothing parked).

### 67.4. The trace

`HL_DET_TRACE=1` writes one line per scheduling point to stderr, at
the moment the op's turn begins:

    __HLDET_STEP__ <seq> t<task> <op>[ <detail>]

- `seq` is dense from 0;
- `t<task>`: task ids by spawn order, main = `t0`, first spawn `t1`;
- `<op>` is one of `spawn send try_send recv recv_or select join
  finish`;
- `<detail>`: `t<n>` for `spawn` (the child) and `join` (the target),
  `ch<n>[,ch<m>...]` for `select` (list order), `ch<n>` for the
  channel ops, absent for `finish`;
- channel ids are by creation order (`ch0`..), minted at
  `chan_new`/`chan_new_bounded`.

The reserved-prefix discipline (Stage 119/124/125/126): a stderr line
starting with `__HLDET_STEP__ ` must parse exactly and continue the
dense sequence; a line merely containing `__HLDET_` — on either
stream — is a protocol error. Program chatter on stderr is fine; it
is kept out of every comparison. The interpreter and the native
runtime emit byte-identical traces for the same program — the
acceptance's Section 2 asserts the traces of three fixtures
line-by-line against HAND-COMPUTED policy derivations, on both
backends.

### 67.5. `hls-det` — the verifier

`tools/hls-det.hls` (the native twin, `bin/hls-det`) certifies
instead of believing:

1. the NATIVE leg — the house recipe (bin/hlc + gcc -O2 -lm -pthread),
   `--runs` times (default 5) under the mode with the trace on;
   stdout, trace and exit must be byte-identical across runs. A
   deterministic panic certifies (the exit code is named: "the
   interleaving is certified, not the health").
2. the PARITY leg — `boot.py --det` on the same workload; the
   interpreter must agree on stdout, trace and exit. `--no-parity`
   skips it and says so; a skipped leg is never a pass.

Honesty gates: a clock-reading workload is NOT DETERMINISTIC (exit 1 —
the comparison is real); a forged step line is a loud protocol error;
`--observe-preemptive` reports what unarmed runs did as an
OBSERVATION, never a certificate (preemptive stability over N runs is
evidence, not proof — that asymmetry is the mode's reason to exist).
`--json` carries the config, per-run digests, the parity leg and the
stats (steps, task count, op histogram). Exit 0 certifies, 1 is
not-certified with the reason named, 2 is usage (`--runs < 2` is
refused: a determinism claim needs at least two runs).

### 67.6. Boundaries

The mode covers the TASK MODEL — spawn/chan/select/join and the async
and stream workers built on them. It does not schedule: the wall
clock or any other external input (a clock-reading program stays
nondeterministic however it is scheduled — `hls-det` refuses it); the
LLVM/wasm backends' own runtimes (the C backend is the reference);
and a `--no-libc` or freestanding build carries none of it. A channel
operation from a thread the scheduler does not know dies loudly (the
defensive refusal — unreachable from user code today, since every
user-facing thread is a task) rather than letting an unscheduled
interleaving silently void the certificate.

### 67.7. What the tests prove

`tests/ok/feat_stage127_det.hls` is deterministic BY DESIGN and BY
ROTATION — the same output preemptive and det, the same trace every
det run, both backends. `tests/ok/panic_stage127_det.hls` pins the
deadlock verdict: exit 101, the canonical message, both schedulers,
both backends, both modes. `tests/det_libs/` carries the witnesses:
`rotation` / `park_wake` / `bounded_wake` (the hand-computed traces —
the FIFO queue, the wakee ahead of the waker, the bounded re-park),
`select_rotation` (the multi-channel park and the stale-cell dedup),
`fairness_poll` (the recv_or loop's exact rotation answer — the
fairness a cooperative scheduler must prove), `deadlock`, the
`nondet_source` honesty fixture (refused), the `lookalike` protocol
forgery (refused), and `rotation_test` (the hltest witness, green
armed and unarmed). `make det-acceptance` (8 sections, 90 checks)
drives the real CLI, both real runtimes and the verifier's own
validator: the refusals, the hand-computed policy traces on both
backends, the emitted-C wiring (hosted carries the region and the arm
call; `--no-libc` carries the stubs and none of the mode; unarmed
parity holds), the certification matrix, the fairness matrix, the
deadlock and panic parity, the honesty gates, and the differential +
corpus hygiene (stdout, trace and exit identical across backends for
the whole fixture set).

## 68. The backwards-compatibility suite

Stages 1–127 shipped 170 releases, each carrying an `tests/ok/`
acceptance corpus that was green the day it was cut. Stage 128's
question is the one every growing language eventually has to answer
honestly: does a program that compiled and ran green on release vN
still compile and run green TODAY? The answer is measured, not
believed. `tools/hls-compat.py` replays every prior version's ok
corpus against the current toolchain, diffs every failure against a
ledger of sanctioned drifts, and — in its strongest leg — runs each
sampled release's own interpreter beside today's to verify that the
ledger's claims about history are true statements, not today's
excuses.

### 68.1. The census

Release tags are `v<major>.<minor>[.<patch>][-suffix]`, sorted by
version (9 < 10 < 100, never alphabetically); non-release tags are
counted and named, never silently dropped. Each release's `tests/ok`
corpus is extracted with `git archive` — no worktree checkout, no
dirty tree — and every top-level `.hls` fixture (the suite_01
convention; `modules/` holds imported siblings, not entries) runs
through today's Stage-0 interpreter with stdin from `/dev/null` and a
clean environment (no `HL_*` mode variables leak into a compat run).
`std.`/`core.` imports resolve to the CURRENT repo (today's stdlib —
the compat claim itself); relative imports resolve inside the
extracted historical tree, so a fixture runs with the siblings it
shipped with.

The corpus is content-addressed: a fixture that never changed between
two releases is ONE program, verified once. Its identity is its own
content hash plus, when it has relative imports, the hash of its
import closure (the closure paths are taken relative to the extracted
tree, so the temp directory's name cannot leak into the identity; an
import that escapes the tree falls back to the whole-tree manifest).
170 releases collapse 24,591 file-instances into 326 unique programs —
a dedup of 75x — and the whole history replays in under two minutes,
which is what makes the suite per-commit runnable. The bar is the
suite's own convention since v0.1.0: exit 0, or exit 101 for the
expected-panic fixtures. Anything else is a failure, named with its
first error line.

### 68.2. The verdict lattice

| verdict | meaning |
|---|---|
| COMPATIBLE | exit 0 on today's interpreter |
| COMPATIBLE-PANIC | exit 101 — the expected-panic convention's green |
| WAIVED | a failure the ledger names (a sanctioned break) |
| REGRESSION | a failure the ledger does not name — the alarm |
| RECONCILED | a ledgered break that runs green again — the waiver is stale |

A failure the ledger does not name is the regression this stage
exists to catch. The diff is two-way: a ledgered program that runs
green again is RECONCILED (the entry must be trimmed), and an entry
that matches no historical content is STALE. On a restricted
`--tags` run, entries outside the sampled range are reported as NOTEs,
not failures — the full run is the certificate, the restricted run a
probe. `--update-ledger` drafts the current failing set for review;
the tool never writes the ledger itself.

One blind spot is documented rather than papered over: exit 101 is
green by convention, so a program that ran to completion at its
release and PANICS today is invisible to the census. That is what the
time-travel leg exists to see (it found exactly one such case — the
xxHash64 spec-conformance fix).

### 68.3. The ledger

`tests/compat_ledger.json` is the sanctioned-drift registry. Every
entry names ONE exact historical program (file basename + content
sha256-16), the sanctioned change responsible, and the release that
migrated the in-tree fixture. Three kinds:

- **break** — the program ran green under its own release; today's
  toolchain fails it (or panics it). Five are registered: the
  deep-scan-19 import-path traversal guard (`..` segments in import
  paths are a local-file-inclusion vector), the Stage 83 inline-asm
  register-width rule (32-bit register names on int operands were a
  miscompilation, twice), the Stage 85 hex64 full-word rendering (16
  digits, unsigned — boot protocols carry 64-bit values that arrive
  as negatives), and the xxHash64 spec-conformance fix (the old
  digests were wrong for every input class, verified against
  libxxhash 0.8.3).
- **resurrect** — the program was RED under its own release (a
  toolchain bug) and runs green today. One is registered: the config
  quoted-dot-key write-only bug, whose red was masked by the
  101-is-green convention for ten releases.
- **drift** — the program still exits 0 on both toolchains but its
  OUTPUT changed. Three are registered: the Hieu-Louis-to-Halis data
  rename (twice — two fixtures echo `examples/data.txt`) and
  html_escape learning to escape the forward slash (the `</script>`
  XSS vector). A drift entry pins BOTH stdout digests and the last
  release that still produced the old one — any FURTHER drift of the
  same program fails the witness.

Break and resurrect entries may carry `old_red_from`: the tag from
which the program's own interpreter already showed the drift-era
verdict. For a break, that is the migration gap — the breaking change
landed but the migrated fixture had not yet shipped (the import guard
landed at v0.51.1; the migrated fixture shipped at v0.60.0; nine
releases carried a corpus entry their own interpreter rejected). For
a resurrect, it is the bug's landing (green before it, red from it;
before that tag the waiver does not apply and the normal agreement
classification takes over).

### 68.4. The time-travel witness

For each sampled tag the FULL tree at that tag is extracted and the
tag's OWN interpreter runs its own corpus — its world, its stdlib,
what vN actually shipped and tested. Beside it, today's interpreter
runs the same programs in the census layout (today's stdlib); the
census run for exactly that tag's import context is reused, so
context-dependent programs compare like-for-like. Exit code and
stdout must agree byte for byte, with exactly the sanctioned
exceptions the ledger names — and the witnessing runs BOTH ways:

- a break is verified to have really run green (exit 0) at its
  release, and to really not run green today;
- a resurrect is verified to have really been red at its release, and
  to really run green today;
- a drift is verified to carry exactly the two stdout digests the
  entry pins, on the releases the entry says it drifted;
- an `old_red_from` window is verified in both directions: green
  before the tag, red-or-failed from it.

A program that fails under its own release's interpreter is an
OLD-BUG, reported honestly and excluded from the comparison (its own
suite's 101-is-green convention may have masked it at the time). An
unnamed resurrection — a red-at-release program that runs green today
— is a problem to own, not a pass: the change of behaviour must be
named in the ledger or investigated. An unnamed divergence is the
alarm. The default sample is the two bookends (the oldest and the
latest release — dynamic, so the sample stays honest as the history
grows) plus one tag per sanctioned-drift family, so every waiver's
history is witnessed every run; `--time-travel all` sweeps every
release.

The full-history sweep was run once to build the ledger: all 170
release tags, 24,591 corpus instances — 24,329 agreements, 224
break-witnesses, 10 resurrection-witnesses, 28 drift-witnesses, every
instance accounted for, zero unexplained divergences, zero unnamed
resurrections, zero old bugs.

The historical runs are strictly sequential, on purpose. The corpus
contains port-binding fixtures (a fixed listen port) and
timing-sensitive handshakes (a client retrying ~500ms while a server
thread races to listen); two interpreters racing for the port, or the
same fixture slowed past its handshake budget by CPU contention, turn
a green corpus into a spurious panic. A verifier must not have a mode
that can falsify history.

### 68.5. The native leg

`--native` compiles every program whose interpreter leg was green
with the house recipe (bin/hlc + gcc -O2 -lm -pthread; the
freestanding recipe for `#![freestanding]` crates) and runs it:
native (exit, stdout) must equal interpreter (exit, stdout) byte for
byte. The differential suite's discipline extended across time — an
old program must still produce the same result on BOTH of today's
backends.

### 68.6. What the tests prove

`tests/ok/feat_stage128_compat.hls` is the suite's own canary — the
verdict lattice, the two-way ledger law, the content-dedup law and
the travel law as executable checks in the oldest stable core; it
enters the corpus at this release and is expected green ever after.
`examples/compat_demo.hls` runs the same arithmetic on a toy history
of three releases. `make compat-acceptance` (8 sections) drives the
real CLI, the real git history and the real ledger: the convention
and its refusal matrix (a missing, corrupt or schema-mismatched
ledger is exit 2), the census and the keying laws, the ledger
discipline (every sha spot-checked against the git object it names),
the certification (the full census replays green), the regression
alarm (a probe commit tagged into real history is caught with its
error line quoted and cleaned up; every direction of ledger drift
fails the verdict), the time-travel witness (the hand-computed
agreement matrix over six sampled releases), the native differential
over historical programs, and the corpus hygiene. The gate can run
in pieces (`--sections 1,2` or `HLS_COMPAT_GATE_SECTIONS`) for CI
step timeouts — a subset run says which sections it ran, never a
silent skip.

The suite's honest limits: a program that panicked under BOTH its
own release and today (a persistent red the 101-is-green convention
masked in both eras) agrees by convention and is not flagged; the
witness samples by default rather than sweeping (the sweep is a
one-time audit whose output is the ledger, re-runnable at will with
`--time-travel all`); and the census's compatibility claim is about
the interpreter-facing language and stdlib — historical snapshots are
not compared, because outputs may drift for sanctioned reasons, which
is precisely what the drift ledger exists to name.


## 69. The migration tool

Stage 128's ledger tells you what changed and why it was sanctioned;
the source a sanctioned change left behind still has to be updated.
Stage 129 closes that loop: `tools/hls-migrate.hls` (built as
`bin/hls-migrate`, `hls migrate`) is
a codemod engine whose rules are derived from the project's real,
documented breaking changes — the same events the Stage 128 ledger
records — each carrying the release that introduced it (`since`).
Where the ledger is the record of drift, `hls migrate` is the repair.

### 69.1. The rules

Six rules, oldest first, each the mechanical half of one historical
change:

| rule | since | what it does |
|---|---|---|
| `html-escape-slash` | v0.8.0-alpha | a golden literal compared against a direct `html_escape(<literal>)` call is re-rendered to today's exact output (the forward slash escaped as `&#x2F;` onwards); the input literal is never touched |
| `rename-project` | v0.20.0-alpha | every "Hieu Louis"/"Hieu-Louis" becomes "Halis", in strings and comments alike |
| `import-guard` | v0.51.1-alpha | an absolute import path is rewritten to file-relative form (AUTO); a `..` segment is reported MANUAL and never rewritten |
| `xxh64-spec` | v0.82.0-alpha | a pinned digest expectation on a literal input is recomputed with the spec-correct XXH64 the tool itself carries (the five libxxhash-0.8.3 vectors) and rewritten only when it disagrees |
| `asm-width` | v0.102.0-alpha | every 8/16/32-bit GPR spelling inside an asm! constraint becomes its full 64-bit name (bool operands included — Stage 83 carries a bool through an int64 register variable; template width modifiers untouched) |
| `hex64-word` | v0.103.0-alpha | a string literal compared against `hex64(...)` is re-parsed from the minimal-digit and negative `-0x` forms and re-rendered as the full 16-digit unsigned word |

The `..` case deserves the emphasis it gets: the deep-scan-19 guard
exists because a `..` import is a local-file-inclusion vector for any
service that compiles untrusted HLS. A codemod that silently rewrote
one would change what the program LOADS — the one thing a migration
must never do — so the rule reports it MANUAL with the reason, and
the fix (move the module below the importer, import downward) stays a
human decision.

### 69.2. The walk and the gate

A file is migrated by walking it through history: the rules run
oldest-first, each seeing the previous rule's output, so a file
crosses every release boundary in order — the journey its author's
tree took, compressed into one pass. Every rule is individually
idempotent (a recomputed digest, a re-rendered word and a renamed
string are all fixed points), so the pipeline is idempotent:
`--apply` twice leaves the second run with exactly the MANUAL
findings it started with and zero new edits.

`--from` names the dialect the source is written in (a release tag;
default v0.1.0-alpha), `--to` the target (default: the tool's
version). A rule fires only when `since > --from` — code written at
or after a breaking change already conforms to it. The roadmap
phrase is a real command: `hls migrate v0.34.0-alpha --to v1.0` over
a v0.34-era tree fires exactly the four post-v0.34 rules and gates
the two pre-v0.34 dialects off. The boundary is honest in both
directions: a v0.110 dialect is CLEAN on the whole migration bed,
and a rule is gated AT its own release (`--from v0.103.0-alpha` does
not re-fire hex64-word — code written at the breaking release
already carries it).

### 69.3. The honesty rules

A plan never touches a file. `--apply` writes a `.bak` beside every
file it rewrites — the FIRST backup wins, so the oldest original is
never lost — and reports every edit with file:line precision and the
reason quoted. `--verify` runs the checker (`boot.py --check`) on
every file the tool rewrote and fails loudly on the first error,
naming the file and the checker's first line — but SKIPS files that
still carry unresolved MANUAL findings, named: the tool refuses to
certify a file it knows is still broken for a reason it could not
fix. A golden the string decoder cannot read is MANUAL advice, never
a rewrite: the decoder implements exactly the lexer's four escapes
(`\n`, `\t`, `\\`, `\"`) and refuses everything else rather than
guessing. Exit codes: 0 = CLEAN or APPLIED, 1 = findings or a
verification failure, 2 = usage.

### 69.4. The migration bed and what the tests prove

`tests/migrate_tree/` is a v0.34-era tree carrying every
pre-migration pattern: an absolute import, two pre-rename strings, a
pre-slash html golden, a minimal-digit hex64 golden, a pre-spec
pinned digest, four asm! helpers covering every narrow GPR family
(32-bit names, a 16-bit port form, an 8-bit low form, a narrow
clobber, a 32-bit name on a bool operand), and a `legacy/` file
whose `..` import is the MANUAL case. Pre-migration the checker
rejects it in exactly three places; post-migration the app and
digest programs run green on BOTH backends and the kernel crate
checks clean.

`tests/ok/feat_stage129_migrate.hls` pins the codemod's arithmetic
as executable checks: the version-gate law (the six real
since-versions, the 4/2 AUTO/GATED split the roadmap phrase
produces), the migration verdict lattice (CLEAN, AUTO, MANUAL,
GATED), the hex64 word law as `mig_hex64` (the reference rendering,
nibble for nibble the core.section definition), the five XXH64
digest pins, the html golden with the escaped slash, and the import
guard's decision table. `make migrate-acceptance` (8 sections) is
the gate: the convention and its refusals, the registry and the unit
laws, the plan over the bed (byte-identical afterwards — a plan
never touches a file), the walk with verify and backups, the version
gate (the phrase verbatim, the CLEAN boundaries, --only/--skip), the
idempotence and honesty gates (the fixed point, first-backup-wins,
unified diffs, the undecodable golden), the verify gate (failures
named, MANUAL skips named), and the corpus hygiene. The gate can run
in pieces (`--sections` or `HLS_MIGRATE_GATE_SECTIONS`) for CI step
timeouts — a subset run says which sections it ran, never a silent
skip.


## 70. The deprecation mechanism

An API that cannot be retired cannot be frozen. Stage 130 adds the
language's deprecation mechanism — `#[deprecated]` and
`#[deprecated("why")]` on a function declaration — so the run toward
the v1.0 API freeze has a way to mark the surfaces that will not
survive it, and the users of those surfaces a machine-readable warning
at the exact call sites that would break.

### 70.1. The attribute

The attribute takes two forms: bare (`#[deprecated]`, no message) and
the message form (`#[deprecated("use fast_path(v) — the old form
double-counts zero")]`). The message must be a string LITERAL: the
notice is read at parse time, before any value could exist — the same
argument the `#[section]` name makes. A function carries exactly one
notice; two lists disagree about the reason, and the notice is the
contract the linter quotes. Extern declarations refuse the attribute
(the C declaration is the contract, not ours to deprecate), and the
let-binding grammar refuses it by name (a let binding has no call
sites to watch). The message's escapes decode with the lexer's own
four-escape rules — the linter quotes what the source said.

### 70.2. Pure metadata, both front-ends

Both compilers parse the attribute and both treat it as pure
metadata: the emitted C carries nothing for it, and a deprecated
function runs exactly like any other on the interpreter and natively.
Deprecation is documentation, not behaviour — a call to a deprecated
function is not an error, which is what makes the mechanism usable
mid-migration. The boot parser and the self-hosted parser carry the
same forms and the same refusals; the differential suite runs the
same three refusal fixtures (a non-literal message, a duplicated
notice, a let-binding placement) through both and matches the core
messages. The self-compile fixed point holds: the self-hosted
compiler compiles itself with the attribute code in place.

### 70.3. L013 — deprecated-call

The linter is the alarm. `hllint`'s L013 rule warns at every call
site that reaches a deprecated function, quoting the message (the
bare form says "no deprecation message given" instead of inventing
one). The registry spans the whole merged crate — a deprecation in an
imported module is exactly the case the rule exists for — while the
call sites come from the entry file's own functions: a warning names
the file being linted, never the module's own. Three honesty rules:

- a call site INSIDE a deprecated function is silent — the caller is
  deprecated too, and a migration's own scaffolding must not drown in
  its warnings;
- a METHOD name warns only when no non-deprecated method of the same
  short name exists anywhere in the crate — two structs may both
  define `scale`, and without a receiver-type analysis the ambiguous
  case stays silent rather than lying; the unambiguous case warns
  with the `method` qualifier;
- a function passed as a spawn / stream-combinator target warns
  through the same channel L002 uses, so a deprecated worker cannot
  hide behind `spawn(fn)`.

The rule is not fixable: choosing the replacement call is a design
decision — the deprecation message names the intent, the call site
names the context, and only the author has both. `hllint --fix`
leaves a deprecated-call file byte-identical. The formatter preserves
both attribute forms byte for byte.

### 70.4. What the tests prove

`tests/ok/feat_stage130_deprecated.hls` (with its imported sibling
`tests/ok/modules/depmod.hls`) pins the contract in the ok corpus:
both forms, live replacements that agree with their deprecated twins,
a deprecated wrapper whose own body stays silent, and an exact
five-warning L013 census documented in the file itself. Three
refusal fixtures in `tests/fail/` are rejected by both front-ends
with the same core message. `examples/deprecated_demo.hls` runs the
demo. `make deprecated-acceptance` (8 sections) is the gate: the
convention and its refusals, the parse laws, the self-hosted parity
(zero codegen, the fixed point), the same-file lint, the cross-module
lint, the honesty gates, the differential (the fixture byte-identical
across backends), and the corpus hygiene. The gate can run in pieces
(`--sections` or `HLS_DEPRECATED_GATE_SECTIONS`) for CI step
timeouts — a subset run says which sections it ran, never a silent
skip.

## 71. The LTS branch policy — backport-only after v1.0

After v1.0 the project maintains LTS release branches. An LTS
branch that accepts whatever lands on it is not an LTS branch — it
is main with a longer name. `tools/hls-lts.hls` (compiled to bin/hls-lts) turns the policy
into an executable contract with three laws, each enforced at the
point where a change would enter the branch: **backport-only**,
**patch-only**, and **fail-closed**.

### 71.1. The declaration

- `hls-lts init --tag v1.0.0 [--branch release/1.0]` declares the
  branch. The base tag must exist in the repository, parse as
  semver 2.0.0, and be a >= 1.0.0 RELEASE: a pre-1.0 base is
  refused (the policy begins after v1.0), a pre-release base is
  refused (an LTS is a release), a non-semver base is refused.
- The declaration lands in `.hls-lts.json` at the repository root:
  `policy` (currently `halis-lts-1`), `branch`, `base_tag`,
  `base_sha` (the tagged commit), `created`. One declaration per
  repository.
- A missing branch is created AT the base commit. Re-init with the
  same tag and branch is an idempotent no-op; a different tag or
  branch is refused as the new policy decision it is — even when
  the requested base tag does not exist at all.

### 71.2. The classifier

`hls-lts classify <commit>` names a commit's class with its
reasons (`--json` for machines). Two gates, in order; the first to
re-class wins:

- **The message law.** The subject's `word: ` prefix decides, over
  the project's own commit vocabulary:
  - BUGFIX: `fix`, `bugfix`, `revert`, `hotfix`, `regression`;
  - FEATURE: `feat`, `feature`, `add`, `stage`, `spec`, `stdlib`,
    `perf`, `opt`, `refactor` (a perf rewrite can change semantics;
    only provable repairs qualify for an LTS);
  - CHORE: `chore`, `release`, `docs`, `doc`, `test`, `tests`,
    `ci`, `meta`;
  - anything else — no prefix, an unrecognized prefix, or a
    colon-less `Stage N (...)` subject — is UNKNOWN.
- **The diff gate.** A BUGFIX whose diff introduces public API
  surface is a FEATURE in disguise: a new top-level `fn` in a
  `std/` or `core/` module (Halis has no access modifier — every
  top-level fn in a module is importable, so a new fn IS new API),
  a new module file under `std/` or `core/`, or a `SPEC.md` edit (a
  spec change is a language change). The gate is diff-aware: a fn
  rewritten in place (-/+ pair of the same name) is not new
  surface, and a `def` in `tools/*.py` is implementation detail
  that never trips it.

The classifier is fail-closed: UNKNOWN is a refusal class. "I
didn't label it" is never a path onto the branch.

### 71.3. The backport law

`hls-lts backport <commit>` cherry-picks a commit onto the declared
branch under the policy:

- the upstream commit must classify BUGFIX — FEATURE, CHORE and
  UNKNOWN upstreams are refused BY CLASS (a chore lands on the
  branch directly, not through backport);
- the pick carries the machine-readable provenance trailer
  `Backported-from: <full sha>` appended to the message, beside
  git's own `-x` "(cherry picked from commit ...)" line;
- `--dry-run` predicts the outcome and touches nothing;
- a dirty worktree (tracked-file modifications) is refused before
  anything happens; the policy file itself is untracked dirt by
  design and never blocks a pick;
- a conflicted pick is refused and cleaned up (`cherry-pick
  --abort`, then `--quit` for residual state); a duplicate pick
  (already applied) is refused the same way;
- every refusal leaves the branch byte-identical and returns the
  worktree to the branch it started on.

### 71.4. The tag law

`hls-lts tag-patch [--tag vX.Y.Z]` cuts the next LTS release:

- the tag is `vMAJOR.MINOR.PATCH` and nothing else: the leading
  `v` is part of the name, the three components are digits without
  leading zeros, and a pre-release or build suffix is a refusal (an
  LTS release is a release);
- the major.minor stays the base's forever — an LTS branch is
  patch-only; minor and major bumps are features and are refused
  by name;
- the chain is gapless: patch exactly +1 over the last tag on the
  branch (the base tag for the first release); an off-chain name is
  refused with the expected one named;
- the empty-release law: a release carries at least one commit
  since the previous tag — a tag on the same commit as the last
  release is noise, and a changelog of noise is how policy drift
  starts;
- `--dry-run` predicts; `--tag` explicit names are judged by the
  same law as the auto name.

### 71.5. The audit

`hls-lts audit [--json]` walks every commit on the branch since the
base and every tag reachable from it, and names every violation:

- a commit with a `Backported-from:` trailer must name an upstream
  commit that EXISTS in the repository and classifies BUGFIX — the
  trailer is CHECKED, not trusted (a forged trailer backporting a
  FEATURE is a violation; a ghost sha is a violation; git's `-x`
  line is accepted as an equivalent provenance record);
- a commit without a trailer must classify CHORE — a rogue direct
  commit (FEATURE) or an unclassified one (UNKNOWN) is a violation,
  named sha and subject;
- a backport whose own diff resolves into new API surface is a
  violation (conflict resolution is where features sneak in);
- the tag law over the branch's release chain: same major.minor,
  no pre-release or build suffix, gapless +1. A tag claiming a
  release BEYOND the LTS line (a greater major or minor reachable
  from the branch) is a violation wherever it was cut from; the
  pre-1.0 history the branch forks from and non-semver tags are
  outside the policy's scope.

Exit codes: 0 ok, 1 policy refusal (the rule is named), 2 usage
error. `status` prints the declaration, the tag chain and the audit
state; `--json` on `status`, `classify` and `audit` carries the
same facts for machines.

### 71.6. What the tests prove

`tests/ok/feat_stage132_lts.hls` pins the decision procedure in the
ok corpus: the classifier table with its fail-closed default (a
capital-S `Stage 131 (...)` subject is no prefix at all), the tag
grammar (v-prefixed, no leading zeros, no pre-release, no build),
the gapless +1 chain law (a gap and a duplicate patch both break
it), the trailer law (one line, exactly 40 hex — longer, shorter or
non-hex is not provenance), and the empty-release law. The
acceptance gate `make lts-acceptance` (8 sections) drives the REAL
CLI over REAL scratch git repositories: the convention, the init
law, the classifier with its diff gate, the backport law (the green
pick, the dry run, refusals by class with the branch byte-
identical, the duplicate pick, the dirty worktree, the conflicted
pick), the tag law, the audit law (including the forged-trailer and
ghost-sha cases), the release train (init → backport → v1.0.1 →
backport → v1.0.2 → audit green), and the corpus hygiene (checker,
interpreter, native differential, fmt-canonical, lint-clean).

## 72. The cross-implementation differential suite

The language ships four implementations of itself — the Stage-0
interpreter, the self-hosted C backend, the WebAssembly backend and
the LLVM IR emitter — and their agreement is now a measured fact
instead of an assumption. `tools/hls-xdiff.hls` (the native twin,
`bin/hls-xdiff`) runs the SAME program
through every backend and compares the observable behaviour: stdout
bytes and exit codes. Three backends execute (interp, native, wasm);
the llvm leg is a static participant — it emits IR and structurally
validates it, and every report labels it "static — validated, not
executed" in those words. An implementation that cannot run a
program is not silently absent: the wasm alpha names its subset
refusals and the suite reports them as skips with the refusal
quoted; a backend that TRIES and fails (an invalid module, a
timeout) has not agreed to anything, so an error leg caps the
verdict — `exact` must mean every backend that could run the
program ran it and agreed.

### 72.1. The channel

Backends may render one and the same double differently: printf says
"0.750000" and "-nan"; the wasm glue's JS Number says "0.75" and
"NaN". The oracle therefore compares both sides on a shared
canonical form — round to the printf channel's six decimal places,
shortest round-trip representation, exponent forms normalized,
±nan folded to nan, the sign of zero dropped — and records the
verdict as `normalized` instead of `exact` whenever raw bytes
differed. The channel is a narrow license, and the suite enforces
the limits as loudly as the license: short decimal forms ("1.5"),
version strings ("1.10") and integers ("9007199254740993") are
never rewritten — a divergence between those is real. The
suspicion rule is syntactic: six decimals is printf's own shape,
three or more is a real fraction, seven or more integer digits
crosses the magnitude where JS abbreviates; anything else passes
through untouched.

### 72.2. The halt classes

Exit codes compare exactly when backends agree; when they halt,
they compare as CLASSES. The interpreter and the native build panic
with 101 and honour exit(N); the wasm alpha halts every panic,
abort and exit(N) through one `unreachable` trap — the HALT is
propagated, the CODE is not (its emitter's documented alpha
convention: a visible halt beats a silent wrong answer). Uniform
101 with a wasm trap is `panic-equal`; a uniform hosted code N with
a trap is `halt-gap`, named with the code pair; a halt on one side
against a clean run on the other is a `divergence` — the loudest
alarm the suite owns, because the implementations disagree about
whether the program halts at all. stderr is recorded but never
compared: panic wording is backend-owned; that a halt happened,
and that the bytes before it agree, is what the oracle owns.

### 72.3. The ledger

A divergence the suite discovers is a finding, and findings are
owned, not swept. tests/xdiff/ledger.json names each sanctioned
divergence with the culprit backend, the per-backend state
signature observed at diagnosis, and a diagnosis that says what is
actually wrong. The judgment is two-way: a divergence whose entry
matches is SANCTIONED (the run stays green and quotes the
diagnosis); a ledgered program that compares clean again is STALE
(the entry must be trimmed — the good news must not outlive its
cause); an entry whose observed states no longer match is a
MISMATCH (the divergence moved — re-diagnose, never auto-pass); a
divergence with no entry is the regression alarm. `--update-ledger`
drafts entries from a live run; the tool never writes the ledger.

The first sweep found six real divergences, all wasm-side: two
emitter bugs that produce invalid modules (nested-generic calls
emit an i64 constant where the callee signature says i32; the
tail-call lowering loses the return value on the stack), the
documented-unimplemented str.to_float (a bare `unreachable`), a
wrong f64 comparison at the 2^63 corner (a value divergence the
printed bytes alone never show), and two missing soundness checks
— the runtime refinement guard and the byte_at bounds check are
not emitted, so a program the interpreter panics on runs on and
prints output the other backends never print. The ledger keeps
every one of them loud until it is fixed; healing one is the
STALE ring telling you to trim the entry.

### 72.4. The purity gate

A program is comparable only when its output is a function of its
source. Crate modes (#![freestanding], #![no_std], ...) have no
hosted main; imports of time/env/process/net/fs/thread and friends,
and the clock/rand/filesystem/network/scheduler builtins, make the
output a function of the world. The gate denies by table, names
its reason for every exclusion, and `--all` lifts it for auditing —
an impure program then earns whatever its legs earn, usually an
honest timeout error. `--discover` prints the census without
running a leg.

### 72.5. What the tests prove

`tests/ok/feat_stage133_xdiff.hls` pins the decision procedure in
the ok corpus: the channel-suspicion law and the pair-verdict
table (raw-equal is exact; same-double-different-bytes through a
channel token is normalized; everything else is divergence — with
"1.10" vs "1.1" pinned as divergence), the halt-class table (nine
rows, including the 0-vs-trap alarm and the trap-free uniform-101
panic class), the ledger judgment table including the fail-closed
unledgered alarm, and the purity deny table with its fail-closed
default for unknown modules. tests/xdiff/ carries seven fixtures
written for the table, one per verdict class. The acceptance gate
`make xdiff-acceptance` (8 sections, bin/hlc prerequisite) drives
the real CLI over the real backends: the convention (0/1/2, every
refusal names the rule, the reference-leg law), the channel's 17
vectors in process, the three-backend byte match proven by raw
digest equality (and by raw digest INEQUALITY plus canonical
equality for the float fixture — the channel did real work), the
halt law with an unledgered trap ringing exit 1, the ledger's
negative space (missing entry → regression, bogus entry → STALE,
moved states → MISMATCH), the purity census and --all's honesty,
the llvm leg's labelling, and the corpus showcase followed by the
full --core run green with every verdict class present and three
executing backends participated.

## 73. Fuzz corpus seeding from real-world packages

The Stage 18 fuzzer wrote its own inputs: a hand-written grammar of
small `main()`-only toys. Real code never reached the differential
oracle, because the generator cannot emit structs, enums, matches,
method calls or multi-parameter functions. `tools/hls-fuzzseed.py`
closes that gap: it harvests real functions out of the real-world
corpus — the packages the package manager has downloaded
(`.hls-pkg-cache/` and `.hls-pkg-deps/`, in exactly the layout
`hls-pkg` writes: `<cache>/<dep-name>/<repo-hash>/...`), plus the
project's own std/, core/, examples/, tests/ok/ and benchmarks/ —
and completes each into a self-contained, type-correct, deterministic
HARNESS. Every function a human wrote for a human purpose becomes a
fuzzable program; every hour of fuzzing starts from real shapes.

### 73.1. The harness

What is harvested is functions, not files. Each non-extern, non-
method, non-`main` function of a parsed file is an entry candidate.
An entry alone is not a program: the seeder closes it with two
closures. The CALL closure pulls in every non-extern function and
method the body transitively calls (enum variant constructors
included — `Shape.Circle(r)` is a constructor, not a module call,
because `Shape` resolves as a type in the file; `xs.get(i)` is a
receiver call, because `xs` is a local — the classifier reads the
fn's params, lets, for-variables, assignment roots and match
bindings before it judges a root). The TYPE closure pulls in every
struct and enum the signatures, the bodies, and the ALREADY-CLOSED
types' own shapes mention — a struct field typed `Rgb`, or an enum
variant payload typed `Rgb`, drags `Rgb` in, because the harness
must be able to SPELL every type it constructs. Both closures are
sliced from the ORIGINAL source with a brace matcher that honours
strings, escapes and `#` comments; attribute lines above a
definition are dropped (a seed is a semantic skeleton, not a byte
copy), and every method rides inside a synthesized one-method `impl`
block — a method sliced bare would be a plain fn, and the impl block
is what makes the checker resolve the receiver call.

The synthesized `main()` fixes the shape the whole stage speaks:
one corner-valued `let` per parameter (ints from {0, 1, 2, 3, 5,
10, -1, -2}; strings from the literal pool including "" and unicode;
lists from the shape pools; a bare generic T instantiates to int at
the call — the definition text is never rewritten), THEN the call,
THEN the projection of the result (int/float/bool via to_str, str
directly, lists elementwise, struct returns field-by-field when
every projected field is primitive, anything else a named constant
marker), THEN `return 0` — with `uses IO`. A Stage 98 refinement on
a parameter is satisfied by trying full corner vectors until the
checker accepts (eight attempts), then refusing by name: the
checker is the only judge of what the pool may feed a predicate.
Custom struct and enum parameters have no synthesizable literal and
are refused by name — value construction is knowledge the signature
does not carry.

### 73.2. The gate

A seed enters the corpus only when it is worth fuzzing and safe to
compare. PURITY: the harness text passes the deny table Stage 133's
differential suite uses — crate modes, world-effect imports,
nondeterministic builtins — plus the seed-specific rows the fuzzer
needs (isatty, cwd probes, cpu-feature probes, scheduler identities,
the second clock family the Stage 133 table predates), every row
named in the refusal; and no closure may DECLARE a world effect — a
declared world is refused as loudly as a used one. CLOSURE HONESTY:
a body that calls an extern fn, an `asm!` block, or a
module-qualified function is excluded BY NAME — externs are FFI,
asm is not interpreter-runnable, and a cross-module call would drag
whole std modules into a single-file harness (the honest Stage 134
boundary; where the callee's prefix agrees with one of the file's
own imports, the refusal names that import, so the skip census reads
like a map of the ecosystem). SMOKE: every candidate runs on the
interpreter once, on a bounded thread pool — ok and panic are both
kept (a panic is a legitimate differential observable, matched
class-for-class by the native side), timeout is excluded by default
and `--keep-timeouts` lifts the exclusion by name — a corpus seeded
with hangs is a corpus of wasted fuzz time. IDENTITY: the digest is
SHA-256 over the normalized source (comments and whitespace runs
stripped, quote-aware, string contents preserved) — the same
function reached through two paths lands once, with BOTH provenances
recorded; the digest is the function, not the file. BUDGET: a
closure over `--max-lines` (default 120) is a refusal naming the
budget.

### 73.3. Rank, mutation, determinism

The rank is an explicit FEATURE CENSUS over the normalized seed —
struct literals, matches, generics, method calls, recursion,
list/string operations, with static weights chosen so a struct-and-
match seed outranks an int-only toy — recorded per seed in the
manifest, so a rank is always auditable; the corpus is emitted in
rank order under `--limit`, and the pipeline smokes only the
overprovisioned shortlist (rank ×3) before the cut. The mutator
turns an ACCEPTED seed into `--mutate` mutants through eight lexical
ops — int corner swap, operator swap, string mutation, bool flip,
list shape change, line drop, line duplicate, and the harness-aware
parameter corner re-pick — every op applied outside string literals
and comments (a masked scan), every mutant re-parsed and re-checked
through the real pipeline before it enters the corpus, every drop
counted against its op. Mutant lineage (parent digest, op name) is
in the manifest. The mutator's big corners (INT64_MIN/MAX, powers
of two, the 10^9+7 modulus) apply one mutant at a time, where a
timeout costs one dropped mutant, not a dead corpus. Determinism is
a law: the walk is sorted, the RNG is seeded (default 134), name
hashing is crc32 — never Python's per-process-randomized hash — and
no wall-clock enters the manifest unless `--stamp` says so. The
same tree always seeds the same corpus; a corpus you cannot rebuild
is a corpus you cannot audit. The pipeline runs in five phases
(parse+close+check, rank, pooled smoke, write, mutate only the
accepted) and seeds the full 494-file tree — 5,868 functions
considered, 1,959 harnesses checker-verified — into a 200-seed
corpus with 166 surviving mutants in about seventy seconds.

### 73.4. The fuzzer integration

`hls-fuzz --seed-corpus DIR [--seed-ratio R]` loads the corpus off
disk — every file re-checked through the real pipeline (a stale or
hand-edited corpus must not poison the run; the rejected count is
reported, never swallowed) — and draws an R fraction (default 0.5)
of its programs from it, 0..2 mutator ops applied, the SAME op set
the seeder used: the mutator is shared through an explicit module
loader, one definition, no drift. The counters report the two
populations separately (`N run (M gen, K seeded)`); every other
Stage 18 law is unchanged — byte comparison, minimization, corpus
output. The minimizer now locates its region BY NAME: the main
function's body, between the opening line and the final `return 0`,
so a seeded program's provenance header and closure definitions
survive minimization intact.

### 73.5. The gate

`make fuzzseed-acceptance` (bin/hlc prerequisite) runs eight
sections over the real CLI, the real parser+checker, the real
native backend, the real fuzzer, and the fixture package
tests/fuzzseed_pkg — a real package in exactly the layout hls-pkg
writes, whose modules span the seedable surface (structs+methods,
enums+match, recursion, list and float parameters) AND the named
refusal surface (a Clock declaration, an Fs declaration, a std.str
import, custom struct and enum parameters, a parse error, a
guaranteed hang, a guaranteed panic, a comment-twin for the
identity law). The sections: the convention (exit codes 0/1/2, the
usage and missing-source refusals named, --json machine-parseable,
the stamp law, and two runs agreeing on the corpus); the harvest
law (the cache layout walked as hls-pkg writes it, provenance
labels, the parse error a named skip with the parser's own words);
the harness law (every emitted seed independently re-verified
through parse+check, the shape pinned including params-before-call,
the synthesis refusals named); the purity law (the declared-Clock
refusal, the text-level clock_ms row proven on its own, the Fs
declaration refusal, the import boundary named, the isatty row
live, every seed re-gated through the tool's own verdict fn); the
identity law (the twin's functions merged into single seeds
carrying both provenances); the census law (ranks non-increasing,
the method closure exact — scale_x_len's harness carries the Vec2
definition AND the scale method body, and no greedy leak reaches
the scalar seeds); the mutation law (every surviving mutant
re-verified, lineage valid and parent-resolvable, drop keys within
the op vocabulary, --keep-timeouts admitting the hang with
smoke=timeout while the default run refuses it by name); and the
differential — every corpus program byte-identical on interpreter
and native, the guaranteed panic landing as 101 on BOTH sides, the
seeded fuzzer green with the seeded counter above zero at ratio
1.0 and moving at both populations at 0.5, and --minimize returning
a clean seed unchanged. tests/ok/feat_stage134_fuzzseed.hls pins
the decision procedure in pure HLS: the normalization+digest
identity (three spacings, one function, one seed; a one-character
content difference is a different seed), the purity deny table and
the effect-set law (one world letter is enough to refuse; unknown
rows deny by default), the corner pool's edges as legal values
(INT64_MIN/MAX compare, halve, and increment in range), the rank
table's exact weights, and the directional harness-shape law (a
harness whose call precedes its parameter lets is malformed).

## 74. The soundness guarantee ledger

SECURITY.md states the security model in prose. Stage 135 makes the
model AUDITABLE: `tools/hls-guarantee.hls` (built as
`bin/hls-guarantee`) carries the guarantee
LEDGER — fifteen machine-readable rows, each a soundness guarantee
the toolchain makes, each bound to the tree it is claimed against by
three live parts.

### 74.1. The row anatomy

ANCHORS are (file, pattern) pairs — the enforcement points the
guarantee rests on, grepped in the tree at verify time with the
resolving line number recorded. An anchor that no longer resolves
VOIDS its row: the tool exits 1 naming the guarantee, and no report
is written. PROBES are real programs re-run through the real
toolchain at verify time: a refusal probe must be rejected by
`boot.py --check` with the pinned message substring (exit 1); a
panic probe must halt the interpreter with exit 101 and the pinned
panic line. A probe the checker suddenly ACCEPTS is a violation; a
probe file that has disappeared is a named error, never a silent
pass. The CONTRACT is the bounty mapping: what a violation of this
row looks like, what a report must ship, and what is honestly out of
scope.

### 74.2. The table

Seven critical rows open the ledger: G-MEM-01 (a moved or dropped
binding is unusable on every control-flow path), G-MEM-02 (no manual
free — the refcounted runtime releases exactly at scope exit),
G-TYPE-01 (static typing, no implicit conversion), G-ARITH-01
(overflow, division by zero and bounds are controlled panics, never
UB), G-EFF-01 (no undeclared world effect reaches through the static
call graph), G-TAINT-01 (a tainted value cannot reach a sink without
a sanitizer), G-CONC-01 (owned values cross task boundaries only by
clone or transfer; the Send rules close the rest). Six high rows
follow: G-MATCH-01 (match exhaustiveness), G-CAP-01 (capabilities
cannot be forged, cloned or taken outside a grant), G-SBX-01 (under
`--sandbox`, extern blocks and Proc-reaching programs are refused
and the file builtins are confined to DIR), G-CT-01 (a #[ct] claim
is verified branch-free over its named secrets), G-FFI-01 (externs
demand declared effects; taint crosses the boundary), G-DET-01 (the
bootstrap is a fixed point). Two medium rows close it: G-SPEC-01
(no shadowing, no unresolved names, no uninitialised bindings) and
G-CORPUS-01 (interpreter and native agree byte-for-byte over the ok
corpus, divergences sanctioned in the xdiff ledger). The two meta
rows are exactly the rows with no probe — they demonstrate
themselves through the suites that own them; every other row
demonstrates itself in the verify pass, 30 probes in under four
seconds.

### 74.3. The report and the anti-rot law

`bin/hls-guarantee report --out SOUNDNESS.md` regenerates the
bug-bounty scope document from the ledger — never hand-written,
never written from a violated ledger. The render is deterministic:
fixed row order (critical rows first, the definition order), no
wall-clock unless `--stamp`, the tree sha from `git rev-parse HEAD`
and the sha256 digest of the canonical ledger embedded in the
header, live anchor line numbers in every section. Two
regenerations at one tree are byte-identical; a hand-edit is a diff
against the digest. The document carries the eligibility contract
(name one ledger row, ship a reproducer the toolchain ACCEPTS,
demonstrate the row's violation at the boundary the row claims), the
severity vocabulary with ranks (critical 0, high 1, medium 2), the
seven-entry honest out-of-scope register (taint_unwrap as a user
decision, mis-declared externs, native stack depth, the proof
engine's fragment, sub-source-level side channels, kernel escapes
under the sandbox, sanctioned xdiff rows), the reporting channel
quoted live from SECURITY.md — itself an anchored file, so the
channel cannot silently move — and the reproduction contract.

### 74.4. The gate

`make guarantee-acceptance` (bin/hlc prerequisite) runs eight
sections over the real CLI, the real checker, the real interpreter
and the real native backend: the convention (0 verified / 1 named
violation / 2 usage; refusals name the rule); the ledger law (15
rows, ids shaped G-<FAM>-NN and unique, families and severities from
the closed vocabulary, the severity/family mapping pinned row by
row, claim/violation/repro/scope on every row); the anchor law (27
anchors resolved with line numbers; a tampered tree whose checker
lost "use of moved value" voids G-MEM-01 by name); the probe law
(30/30 green, refusal and panic messages recorded; a deleted probe
file named; a weakened shadowing refusal caught by its pinned
message); the drift law (one tampered tree carrying an anchor drift
AND a probe drift is refused naming both rows; the report refuses
the violated ledger and writes nothing); the report law
(byte-identical regeneration, every id in the document, the tree sha
equal to HEAD, --stamp changing only the Generated line); the bounty
law (the advisory channel and the 90-day window anchored live, the
severity table, every row contracted, the critical rows opening the
table); and the corpus showcase — tests/ok/feat_stage135_guarantee.hls
pins the decision procedure in pure HLS (the closed severity
vocabulary, the id grammar, the fail-closed void law, the probe
verdict law, the sorted-walk determinism law, the
seven-critical-rows count law), hlfmt-canonical, hllint-clean,
byte-identical on the interpreter and natively.

Exit codes: 0 verified, 1 a named violation (fail-closed), 2 usage
error. `make guarantee` is the fast re-demonstration pass;
`make guarantee-report` regenerates the document.

## 75. The per-commit performance ledger

Stage 124 built the instrument (`hls-bench`); Stage 136 adds the
memory. `hls-perf` is a LEDGER over commits: every `record`
is one measurement of the tracked suite
(`benchmarks/regression_watch.hls` — five deterministic,
allocation-shaped benches over the interpreter's hot shapes: the
arithmetic loop, string growth, heap-list churn, the byte-at-a-time
FNV mix, enum match dispatch) pinned to one clean commit in the
append-only ledger (`.hlperf/history.jsonl`, JSONL, one self-contained
object per line). A record that does not pin a commit is a rumour: the
tool reads `git rev-parse HEAD`, refuses a work tree with tracked
modifications (`--allow-dirty` to override, `--commit SHA` for the CI
import path), and stores the backend, the sha256 suite digest, the
measurement plan, the env fingerprint and every raw sample.

### 75.1. The laws

THE RECORD LAW — the ledger is append-only (a record never rewrites a
line; the bytes before are always a byte prefix of the bytes after);
`--from-report` imports an `hls-bench --json` report instead of
measuring (the CI path: one machine measures, another files it). THE
FLOOR LAW — a bench with fewer than two samples, non-positive
estimates, or a median without its raw samples is refused AT RECORD
TIME ("a median no sample supports is not a measurement"); a FAILED
bench fails the whole record (a dashboard built over half a suite is a
lie); a corrupt or type-unknown ledger line is a named error naming
the line, never a silent skip. THE INSTRUMENT LAW — comparisons happen
only within the same backend and the same byte-identical suite digest;
interpreter and native timings are different instruments, and a
changed suite is re-baselined, not compared. THE CLASSIFICATION LAW —
exactly Stage 124's: Welch p < 0.05 for significance, the
seeded-bootstrap CI of the median change against the noise band
(default 5%), the statistics IMPORTED from hls-bench itself so the
runner's numbers and the ledger's verdicts cannot drift; the six-way
vocabulary is no-change / within-noise / improved / regressed / new /
vanished, and a bench that disappears fails BY NAME (silently losing a
bench would hide regressions). THE GATE LAW — one unsanctioned
regressed or vanished bench exits 1 naming it; a SANCTION is a written
excuse with an author and a reason (a sanction without a reason is
refused; an unknown bench is refused naming the known ones); sanctioned
rows are loud but green. THE DETERMINISM LAW — the dashboard is a pure
render of the ledger bytes: sorted walks, the sha256 ledger digest
embedded, per-bench trend sparklines over 8 bands with integer
half-up math (a constant series renders the mid band — a wall of
max-height blocks would read as a regression that is not there), no
wall-clock unless `--stamp` (and then only the Generated line), so two
renders of one ledger are byte-identical and a hand-edited dashboard
is a diff.

### 75.2. The gate

`make perf` records at the current commit; `make perf-gate` is the CI
leg; `make perf-dashboard` regenerates PERFORMANCE.md;
`make perf-acceptance` runs eight sections over the real CLI, the real
runner, controlled ledgers and the negative space: the convention, the
record law (real end-to-end measurement, append-only prefix check, the
dirty-tree refusal on a throwaway clone), the floor law, the
classification law (identical / +40% / -40% / significant-but-in-band
pairs), the gate law (sanctions, baselines, ambiguity, instruments,
suite changes, --threshold), the determinism law (byte-identical
renders, the digest, the stamp, the sorted rows), the ledger law
(corrupt lines, unknown types, missing pins) and the corpus showcase —
tests/ok/feat_stage136_perf.hls pins the decision procedure in pure
HLS (the class truth table with its boundary law, the gate boolean,
the sanction-by-name law, the 40-hex pin grammar, the trend band law,
the 5-bench/5-command/6-class count law), hlfmt-canonical,
hllint-clean, byte-identical on the interpreter and natively.

Exit codes: 0 verified, 1 a named violation, 2 usage error.



## 76. The RSS-over-time ledger

Stage 125 built the instrument (`hls-rss`); Stage 137 adds the
history. `hls-mem` is a LEDGER over commits: every `record`
is one measurement of the tracked canary suite
(`benchmarks/rss_watch/` — four deterministic, allocation-shaped
workloads over the memory shapes a release can quietly regress: the
resident-set floor, the boxed-object layout, the push/pop heap churn,
the string-growth realloc ladder) pinned to one clean commit in the
append-only ledger (`.hlmem/history.jsonl`, JSONL, one self-contained
object per line). A record that does not pin a commit is a rumour:
the tool reads `git rev-parse HEAD`, refuses a work tree with tracked
modifications (`--allow-dirty` to override, `--commit SHA` for the CI
import path), and stores the suite digest (over workload NAMES AND
BYTES — a renamed or edited canary re-baselines), the pinned
measurement plan, the env fingerprint (page size, aslr mode, python,
cc, cpus, kernel) and, per workload, the marker-median distribution
across the record's `--samples` runs, the end RSS, the warmup-end RSS
and the hls-rss slope CIs. `--from-bundle` imports the machine bundle
instead of measuring; the bundle may carry the measuring machine's env
fingerprint, and when it does it wins — the record describes the
machine that measured, not the machine that files.

### 76.1. The laws

THE MEASUREMENT LAW — the instrument runs under `setarch -R` whenever
the platform provides it: ADDR_NO_RANDOMIZE, inherited through exec
into the compiled workload, pins the address-space layout so the
resident set reflects the code, not the loader's dice (the env
fingerprint records the mode). The metric is the MARKER MEDIAN — the
median resident set over the measured phase's cycle markers — not a
sampled maximum: a max is a lottery over transient spikes (background
threads touch stack pages that recede; the kernel's VmHWM remembers
them forever), while the marker median is the steady level the
workload stands on. The tracked suite is designed so that level IS
the peak: every workload holds its working set live at the cycle
marker and tears it down after, every cycle is a millisecond or more
of native work (the sampler and the marker reader must both keep
pace), and the growth transients stay under the marker state. THE
FLOOR LAW — every run of every workload must certify STABLE under
hls-rss before it can enter the ledger (a canary that leaks, or
cannot certify, is a bug, not a record: "file a bug, not a record");
a workload with fewer than two samples is refused ("a median no
sample supports is not a measurement"); a record without its page
size is refused — a record without its unit is not a record; the law
holds on read too: a ledger line whose workload carries a non-stable
verdict is a named error naming the line. THE CLASSIFICATION LAW —
the page law: the marker-median samples are integer pages and, with
the layout pinned, the distribution is often degenerate (every run of
one binary lands on the same pages — Welch's t-test returns p=1 when
both variances are zero and would call a deterministic thirty-page
growth "no change"), so significance is the SEEDED BOOTSTRAP CI
ITSELF excluding zero (a change is significant when no resample can
bring the medians together), and the noise band is floored in PAGES:
`max(--threshold percent of baseline, --floor pages, default 16)`,
because a percent of a small footprint is a fraction of the page RSS
moves in. Significant and beyond the band: regressed; beyond the band
downward: improved; significant but inside: within-noise; not
significant: no-change. The vocabulary is closed at six classes with
new and vanished completing it, and a workload that disappears fails
BY NAME (silently losing a canary would hide the leak it was watching
for). THE UNIT LAW — a page is a unit: comparisons happen only within
one byte-identical suite digest AND one page size; a baseline measured
in 8192-byte pages is a different instrument from a record in
4096-byte pages, refused by name, by default and by explicit
`--baseline`. THE GATE LAW — one unsanctioned regressed or vanished
workload exits 1 naming it; a SANCTION is a written excuse with an
author and a reason (a sanction without a reason is refused; an
unknown workload is refused naming the known ones); sanctioned rows
are loud but green. THE DETERMINISM LAW — the dashboard is a pure
render of the ledger bytes: sorted walks, the sha256 ledger digest
embedded, per-workload sparklines over 8 bands with integer half-up
math (a constant series renders the mid band), no wall-clock unless
`--stamp` (and then only the Generated line), so two renders of one
ledger are byte-identical and a hand-edited dashboard is a diff.

### 76.2. The dashboard and the gate

`make mem` records at the current commit; `make mem-gate` is the CI
leg; `make mem-dashboard` regenerates MEMORY.md — the verdict table
(base marker RSS, now, the change in pages and percent, the band, the
CI, the class), the resident-set-at-markers trend with sparklines
across the recorded commits ("RSS over time" made literal), the slope
watch (pages per 1000 cycles against hls-rss's own 0.25 page/cycle
leak threshold — the floor law's other half, trended so a slow creep
cannot hide behind a green gate) and the sanctions register. `make
memdash-acceptance` runs eight sections over the real CLI, the real
instrument, the real tracked suite and the negative space: the
convention, the record law (real end-to-end measurement with every
workload certifying STABLE, append-only prefix check, the bundle
round-trip, the dirty-tree refusal on a throwaway clone), the floor
law, the classification law (identical / zero-variance +40% /
zero-variance in-band / zero-variance -40% / with-variance pairs —
the zero-variance pair is the page law's whole point — and the
rename pair), the gate law (sanctions, baselines, ambiguity, self,
units, suite changes, --threshold, --floor), the determinism law
(byte-identical renders, the digest, the stamp, the sorted rows, the
trend table, the slope watch, the constant-trend mid band, the
first-record n/a), the ledger law (corrupt lines, unknown types,
missing pins, missing digests, missing page sizes, leaky records,
reasonless sanctions) and the corpus showcase —
tests/ok/feat_stage137_mem.hls pins the decision procedure in pure
HLS (the class truth table with its boundary law, the
CI-excludes-zero significance law, the band floor law, the
zero-variance page law, the gate and sanction-by-name laws, the
40-hex pin grammar, the unit law, the trend band law, the
4-workload/5-command/6-class count law), hlfmt-canonical,
hllint-clean, byte-identical on the interpreter and natively.

Exit codes: 0 verified, 1 a named violation (fail-closed), 2 usage
error. Layering: `hls-rss` (Stage 125) measures; `hls-mem` remembers
and judges — the page size, the quantile estimator and the median
are imported from hls-rss itself, and the bootstrap width is
hls-bench's `_BOOTSTRAP_B` (2000), the same width every dashboard in
this tree uses.



## 77. The compile-time ledger

Stage 124 built the runtime instrument; Stage 136 gave runtime its
ledger; Stage 137 gave memory its own; Stage 138 gives the
COMPILER's own wall time its ledger — the axis a language release
can regress that no program benchmark sees: the tool gets slower to
feed. `hls-ctime` is a LEDGER over commits: every `record`
is one measurement of the tracked compile suite
(`benchmarks/ctime_watch/` — five deterministic, compile-shaped
workloads over the front-end phases a release can quietly slow
down: the token stream `lex_dense`, the parse tree `parse_deep`,
the monomorphisation table `check_generic`, the effect graph
`check_effects`, the C emitter `gen_data`; the suite is import-free
by construction, and the digest covers workload names and bytes)
pinned to one clean commit in the append-only ledger
(`.hlctime/history.jsonl`, JSONL, one self-contained object per
line). A record that does not pin a commit is a rumour: the tool
reads `git rev-parse HEAD`, refuses a work tree with tracked
modifications (`--allow-dirty` to override, `--commit SHA` for the
CI import path), and stores the instrument, the sha256 suite
digest, the measurement plan, the env fingerprint and every raw
compile time.

### 77.1. The laws

THE INSTRUMENT LAW — the instrument is the compiler, and Halis
ships two of them, so they are two instruments, never compared:
`stage0` (the bootstrap chain: `tools/hlinterp/boot.py` running
`src/hlc.hls` over the workload, emitting C that is thrown away)
and `native` (`bin/hlc`, the self-hosted compiler). Both time the
same quantity — one full HLS-to-C compile, wall time, milliseconds
— through different machines; the gate refuses a comparison across
them by default and by explicit `--baseline`, exactly as interpreter
and native timings are different instruments in the perf ledger.
THE PINNING LAW, doubled: every record pins the compiler's own
identity alongside the commit — the sha256 over the compiler
source (`src/hlc.hls` + every `src/hlc/*.hls`, names and bytes)
and the sha256 of the compiler BINARY actually timed (`bin/hlc`
for native, an untracked build artifact whose bytes the record
must vouch for itself since the clean-tree check cannot;
`tools/hlinterp/boot.py` for stage0). THE STALE-BINARY LAW bites at record
time, the floor specific to compile time: a native record whose
compiler binary was already filed against a DIFFERENT compiler
source is refused — the same bin/hlc bytes cannot be the build of
two different compiler sources, so the binary was not rebuilt for
the commit it claims to measure ("run `make bootstrap`, then
record"); a doc-only commit leaves the source digest unchanged,
so its identical binary is expected, not stale, and a fresh binary
under a changed source is a rebuild, filed. THE RECORD LAW — the
ledger is append-only (a record never rewrites a line; the bytes
before are always a byte prefix of the bytes after);
`--from-report` imports a machine report instead of measuring (the
CI path: one machine measures, another files it — and the report
must carry all three digests itself, because the machine that
measured is the machine that can pin what it measured; a report
whose suite digest does not match the local suite is refused).
THE FLOOR LAW bites at record time and on read: a workload with
fewer than two samples is refused ("a median no sample supports is
not a measurement"), non-positive compile times are refused, a
workload whose compile fails is a named refusal ("file a bug, not a
record" — a dashboard built over half a suite is a lie), and a
hand-edited ledger line missing its commit pin or any of its three
digests is a named error naming the line, never a silent skip.
THE CLASSIFICATION LAW — exactly Stage 124's: Welch p < 0.05 for
significance, the seeded-bootstrap CI of the median change against
the noise band (default 10%, honest about wall time on a shared
machine; `--threshold` moves it), the statistics IMPORTED from
hls-bench itself so the runner's numbers and every ledger's
verdicts cannot drift; the six-way vocabulary is no-change /
within-noise / improved / regressed / new / vanished, and a
workload that disappears fails BY NAME (silently losing a workload
would hide the very regression it was watching for). THE GATE LAW —
one unsanctioned regressed or vanished workload exits 1 naming it;
a SANCTION is a written excuse with an author and a reason (a
sanction without a reason is refused; an unknown workload is
refused naming the known ones); sanctioned rows are loud but
green. THE DETERMINISM LAW — the dashboard is a pure render of the
ledger bytes: sorted walks, the sha256 ledger digest embedded, both
compiler digests pinned at the head (which source, which binary,
which instrument — the audit trail of the machine that measured),
per-workload trend sparklines over 8 bands with integer half-up
math (a constant series renders the mid band — a wall of
max-height blocks would read as a regression that is not there),
no wall-clock unless `--stamp` (and then only the Generated line),
so two renders of one ledger are byte-identical and a hand-edited
dashboard is a diff.

### 77.2. The gate

`make ctime` records at the current commit through the stage0
chain (`--instrument native` for bin/hlc, which must be freshly
built — the stale-binary law is the guard); `make ctime-gate` is
the CI leg; `make ctime-dashboard` regenerates COMPILETIME.md;
`make ctime-acceptance` runs eight sections over the real CLI,
both real compilers, the real tracked suite and the negative
space: the convention, the record law (real end-to-end
measurements through BOTH instruments, the append-only prefix
check, the no-git refusal, the bad-sha refusal, the dirty-tree
refusal on a throwaway clone), the floor law (sample floors,
failed compiles, foreign and digest-less reports, the
suite-mismatch refusal, and the stale-binary trio: refused /
doc-only-expected / fresh-filed), the classification law
(identical / +40% / in-band / -40% pairs and the rename pair),
the gate law (sanctions, baselines, ambiguity, instruments, suite
changes, --threshold), the determinism law (byte-identical
renders, the digest, the stamp, the sorted rows, the
constant-trend mid band, the first-record n/a), the ledger law
(corrupt lines, unknown types, missing pins, missing digests,
reasonless sanctions) and the corpus showcase —
tests/ok/feat_stage138_ctime.hls pins the decision procedure in
pure HLS (the class truth table with its boundary law, the gate
boolean, the sanction-by-name law, the 40-hex pin and 64-hex
digest grammars, the stale-binary law, the instrument law, the
trend band law, the 5-workload/5-command/6-class count law),
hlfmt-canonical, hllint-clean, byte-identical on the interpreter
and natively.

Exit codes: 0 verified, 1 a named violation (gate failure, dirty
tree, stale compiler binary, instrument mismatch), 2 usage error.
Layering: `hls-bench` measures programs; `hls-perf` remembers
program time; `hls-mem` remembers program memory; `hls-ctime`
remembers the time of the compiler itself — and the Welch test and
the seeded bootstrap are imported from hls-bench, the same law
every dashboard in this tree speaks.

## 78. The binary-size ledger

Stage 136 gave runtime its ledger; Stage 137 gave memory its own;
Stage 138 gave the compiler's wall time its own; Stage 139 gives
the BYTES their ledger — the axis a language release regresses
that no timing sees: the tool gets fatter to ship, and every
program it ships gets fatter with it. `hls-size` is a
LEDGER over commits: every `record` is one size measurement of
the tracked suite (`benchmarks/size_watch/` — five deterministic,
size-shaped workloads: the runtime floor `startup_floor`, the
string surface `str_table`, the per-function machinery `fn_grid`,
the type-driven struct emission `struct_grid`, the match dispatch
`match_matrix`) pinned to one clean commit in the append-only
ledger (`.hlsize/history.jsonl`, JSONL). A record that does not
pin a commit is a rumour, exactly as in every other ledger in
this tree.

### 78.1. The axis with no noise, and the five axes

Binary size is the axis with NO NOISE: the emitted C is byte-exact
by the bootstrap invariant (and the ledger PROVES it — a stage0
record and a native record of the same commit carry identical
axes for every shared workload, which the acceptance gate checks
byte for byte), the link recipe is the Makefile's own fixed
`cc -O2 -lm -pthread`, and the same toolchain on the same
architecture always makes the same bytes. So this ledger keeps
NO samples, runs NO statistics and hides behind NO noise band:
one byte of growth is a regression the gate must name. The
classification law is the integer byte compare, per axis —
`cur > base` regresses, `cur == base` holds, `cur < base`
improves — and a workload's class is the WORST of its FIVE AXES:
`c_bytes` (the emitted C — the emitter's girth), `bin_bytes` (the
linked native binary — what the user ships), and the `size(1)`
breakdown `text_bytes` / `data_bytes` / `bss_bytes` (where the
growth actually landed, at a resolution a file size cannot give).
Any axis growing regresses the workload; a workload improves only
when every axis shrank-or-held and at least one strictly shrank.
The section axes may be legitimately zero — a program with no bss
is a THIN program, not a broken one — but a zero emission or a
zero binary is a named refusal: an empty artifact is a bug, not a
size.

### 78.2. The instruments, and the compiler's own girth

The instrument is the compiler, two of them, never compared:
`stage0` (the bootstrap chain — `tools/hlinterp/boot.py` running
`src/hlc.hls` over the workload) and `native` (`bin/hlc`, the
self-hosted compiler). For the emitted bytes the two instruments
must agree byte for byte — the bootstrap invariant is this
ledger's own cross-check, run on every pair of records the
acceptance gate files. The native record carries one workload the
stage0 record cannot: `hlc_self`, the compiler's OWN girth — the
`c_bytes` of `bin/hlc.c`, the `bin_bytes` and sections of
`bin/hlc` — the row that answers "how fat is the tool this
commit". A record with an `hlc_self` row on the stage0 instrument
is refused.

### 78.3. The machine law, the stale-binary law, the gate

Every record pins the commit (clean tree or explicit `--commit`),
the compiler's identity twice (the sha256 of the compiler source
and of the binary measured through — the stale-binary law bites
at record time exactly as in the compile-time ledger: the same
bin/hlc bytes cannot be the build of two different compiler
sources; a doc-only commit's identical binary is expected, not
stale), AND the machine the bytes were made on: the cc version
line, the architecture, the link recipe. THE MACHINE LAW — sizes
from two toolchains are two different languages of the same
program, and the gate refuses to translate between them; a
changed cc, arch or recipe refuses the comparison and says which
key moved. THE GATE LAW — the newest record classifies against
the prior record of the same instrument and byte-identical suite:
no-change / improved / regressed, plus new and vanished on either
side of a rename; one unsanctioned regressed or vanished workload
exits 1 naming it; a SANCTION is a written excuse with an author
(sanctioned rows are loud but green); improvements are free,
always. THE DETERMINISM LAW — the dashboard (BINARYSIZE.md) is a
pure render of the ledger bytes: sorted walks, the sha256 ledger
digest embedded, both compiler digests and the machine pinned at
the head, per-workload bin_bytes trend sparklines over 8 bands
with integer half-up math (a constant series renders the mid
band), no wall-clock unless `--stamp` — two renders of one ledger
are byte-identical, so a hand-edited dashboard is a diff.

### 78.4. The gate commands and the acceptance battery

`make size` records at the current commit through bin/hlc (the
default instrument; `--instrument stage0` for the bootstrap
chain); `make size-gate` is the CI leg; `make size-dashboard`
regenerates BINARYSIZE.md; `make size-acceptance` runs eight
sections over the real CLI, both real instruments, the real
tracked suite and the negative space: the convention, the record
law (the hlc_self axes weighed against the real bin/hlc on disk;
the stage0 axes equal to the native axes byte for byte), the
floor law (missing axes, zero and negative sizes, foreign
reports, missing digests, the stale-binary three cases), the
classification law (identical, plus-one-byte, worst-axis-mixed,
one-strict-shrink, rename), the gate law (cross-instrument,
cross-machine, cross-suite refusals; the baseline laws; the
sanction laws), the determinism law, the ledger law and the
corpus showcase — tests/ok/feat_stage139_size.hls pins the
decision procedure in pure HLS (the byte class law, the
worst-axis law, the gate boolean, the sanction-by-name law, the
40-hex pin and 64-hex digest grammars, the machine law, the
stale-binary law, the trend band law, the count law),
hlfmt-canonical, hllint-clean, byte-identical on the interpreter
and natively.

Exit codes: 0 verified, 1 a named violation (gate failure, dirty
tree, stale compiler binary, instrument mismatch, machine
mismatch), 2 usage error. Layering: `hls-bench` measures
programs; `hls-perf` remembers program time; `hls-mem` remembers
program memory; `hls-ctime` remembers the time of the compiler
itself; `hls-size` remembers the bytes of the compiler's own
output — program and tool both. Where the perf and compile-time
ledgers speak Welch's law, this one speaks the byte compare, the
one law a deterministic axis deserves.

## 79. The third-party audit kit

Roadmap Stage 140 is one phrase: "Independent security audit
(third-party, paid)". A promise about the future is prose, and
prose rots — so Phase IX closes by turning the promise into a
LEDGER, exactly as Stage 135 turned the guarantees into one. The
kit — `tools/hls-auditkit.hls`, built as `bin/hls-auditkit`, the
native twin of the Python tool that retired — runs the whole
engagement as a
hash-chained, append-only record (`.hlaudit/engagement.jsonl`,
machine-local like every ledger in this tree) where every fact of
the audit is an entry somebody signed, and the lifecycle is seven
commands: `engage`, `brief`, `evidence`, `file`, `triage`,
`report`, `status`. The chain arithmetic is the family's ONE
definition (imported from hltlog_parts since Stage 13, the same
sha256(prev + canonical-json(entry minus chain_hash)) every
chained ledger in the tree speaks): every reader verifies the
whole chain first and names the broken line — a tampered ledger
is evidence, not a document, and nothing renders or appends from
it.

### 79.1. The scope is live, the drift is named

The audit scope is the Stage 135 guarantee ledger, imported at
run time and read, never copied: the brief can only scope what
the CURRENT tree still demonstrates, and a guarantee removed from
the ledger is removed from the audit the same day. The engagement
records the scope digest (sha256 over the ledger's canonical
JSON) it was signed against; every later evidence pass records
the digest it actually ran; and when they disagree the report
names the fact — "the last pass that ran a different scope did so
at `sha256:...`" — a scope that moved under the auditors is a
fact, never a silence. The reporting channel is anchored in
SECURITY.md (the same two anchors the guarantee ledger pins) and
checked at render time: a tree that lost the anchor refuses to
brief until it is re-anchored. THE BRIEF (the RFP) is a
deterministic render of the live scope — the census table, the
method (re-derive the anchors, re-run the probes, attempt the
violation contracts, bounty-style), the findings protocol, the
commercial terms — and it is the only command that may run before
a ledger exists, because solicitation precedes contract: on an
empty world it renders OPEN SOLICITATION.

### 79.2. The independence law

WHO ran a pass is recorded on the entry, and the label follows
the roster, never the runner's mood: a pass by a roster member is
INDEPENDENT (role auditor), anyone else's is SELF-ASSESSED (role
project) — and the report refuses to call a self-run pass
independent. Independence is a fact the ledger names, not a fact
it manufactures. The law is symmetric on both sides of the table:
FINDINGS ARE THE AUDITORS' TO FILE (the project cannot author
one), THE TRIAGE IS THE PROJECT'S TO GIVE (an auditor cannot
respond to one), and the signer of the contract cannot be on
their own roster — independence starts at the signature. An empty
roster is refused (an audit with no auditors is a monologue); a
window that ends before it starts is refused at the signature,
not discovered at the invoice; and a second engagement is refused
outright (a contract is not a draft — a new engagement is a new
ledger). THE PAID PART is a term of the contract, not a vibe: the
fee basis is recorded verbatim at engage time and the kit refuses
an engagement without one — a gratis review is not an
independent audit; it has no deliverable schedule, no remedy when
the deliverable is late, and no obligation to file what it found.

### 79.3. The findings protocol, the triage

A finding names ONE guarantee row from the scope (the `against`
law; a foreign row is refused naming the known ones — a finding
against nothing in the scope is out of the protocol by
definition), carries a severity from the closed FIVE-word audit
vocabulary — critical/high/medium/low/info, ranked 0..4, wider
than the bounty's three because auditors also file hardening
notes — and carries a REPRODUCER: a path that exists in the tree
or inline text, never both, never neither. A finding that cannot
be reproduced is an opinion, and opinions are not findings; a
reproducer that points at nothing is a rumor. Ids are sequential
(AF-001, AF-002, ...). THE TRIAGE is one verdict
(accepted/disputed/out-of-scope), one reason, one response per
finding — a second is refused: the record is the response, not a
negotiation. A triage without a reason is refused (the sanction
law, on the other side of the table). An ACCEPTED finding carries
its remediation commit at triage time — 40 hex naming a commit
that EXISTS (a well-formed sha that names nothing is refused: a
remediation that exists nowhere is a promise, not a commit; an
acceptance without its remediation is a wish, not a fix).
Disputed and out-of-scope carry no fix at all — the pairing is
strict and closed: a disputed finding with a fix is a
contradiction.

### 79.4. Fail-closed, fail-recorded, the state, the battery

An evidence pass re-runs the whole scope through the real checker
(the hls-guarantee engine, `bin/hls-guarantee`; the same counts) and exits 1
naming its refusals — and the transcript is still written, with
`outcome: failed` and the refusals verbatim: a failed pass is a
record, not a shame. THE STATE is derived from the census on
every render, never stored — vacant -> open -> underway ->
reported -> responded -> remediated. Responded requires every
finding triaged; remediated requires every acceptance to carry
its fix; and a finding-free audit honestly stays underway,
because the ledger cannot know the auditors rested — the report
is the deliverable either way. Both documents are deterministic
per input: sorted walks, no wall-clock unless `--stamp` (and then
only the Generated line), the ledger digest (the sha256 of the
raw bytes) embedded — two renders of one ledger are
byte-identical, so a hand-edited report is a diff. Exit codes: 0
the command's contract held, 1 a named refusal or a failed pass
(fail-closed), 2 usage error; every refusal names the rule, not
just the fact. The acceptance battery (`make
auditkit-acceptance`) runs eight sections over the real CLI, the
real scope, the real checker and the negative space — the
convention, the engagement law (the chain re-derived by the gate
itself through the family's imported arithmetic, not through the
tool's own reader), the brief law (open solicitation vs engaged,
the census equal to the live ledger row for row, the anchored
channel, the 14-row tree that briefs 14 rows), the evidence law
(INDEPENDENT vs SELF-ASSESSED, the counts equal to the guarantee
engine's, the FAILED pass recorded while the chain stays green,
the drift recorded as a fact), the finding law, the triage law,
the report law (the digest, the determinism, the banners, the
broken chain named at its line — an edited entry, a reordered
entry — with nothing rendering or appending from it) — and the
corpus showcase, tests/ok/feat_stage140_auditkit.hls, which pins
the decision procedure in pure HLS: the severity ranks, the
verdict pairing, the reproducer xor, the independence labels, the
state machine, the chain grammars (GENESIS the 64 zeros, the
40-hex fix), the count law (7 commands, 15 guarantees, 5
severities, 3 verdicts, 6 states, 2 repro modes, 2 outcomes, 4
entry kinds) and the honesty law (both outcomes recorded, the
drift named) — hlfmt-canonical, hllint-clean, byte-identical on
the interpreter and natively. 102 checks.

## 80. The API freeze

Roadmap Stage 141 is one phrase: "API freeze — syntax + stdlib
locked". Phase X opens with the loudest promise in the roadmap,
and the roadmap's own discipline applies: a promise about the
future is prose, and prose rots — nothing failed when a keyword
appeared or a signature moved. This stage turns the promise into
a FROZEN DOCUMENT — `tests/api_freeze.json`, committed to the
tree, content-addressed by the sha256 of its own canonical
surface — and a kit, `tools/hls-freeze.hls` (built as
`bin/hls-freeze`), with five commands (`snapshot` once, `verify`,
`amend`, `report`, `status`) that refuses to let the surface and the
document disagree.

### 80.1. The surface is derived live, from the real front-ends

The SYNTAX section of the freeze is read out of the tables the
checker actually tests membership against, never out of prose:
the keywords, the reserved identifiers and the token alphabet
from the boot lexer (`KEYWORDS`, `RESERVED_IDENTIFIERS`,
`TWO_CHAR`, `ONE_CHAR`); the crate attributes and the nine-effect
vocabulary from the parser (`CRATE_ATTRS`, `KNOWN_EFFECTS`); the
builtin functions from the checker's own `BUILTIN_FNS` table,
imported, not copied; the primitive method tables (str, int,
float, bool) from the checker's own dispatch tables. The
container and concurrency methods (list, map, Chan, Task — whose
dispatch lives inline in the checker) are DEMONSTRATED, not
asserted: every method in the probe roster is a real program
accepted by the real checker at derive time, and a junk name per
receiver is refused — a checker whose method table moved breaks
the probes loudly and the tool refuses to freeze (fail-closed,
never a guessed surface). The FUNCTION-attribute vocabulary is
read out of the parser's own census: a junk attribute is refused
with the `known: ...` enumeration, and the enumeration is frozen
verbatim beside its cleaned name list — the parser's own words.
And the self-hosted front-end must agree: the keyword chain in
`src/hlc/types.hls` (`is_keyword`) is grepped live and must equal
the boot lexer's set — a language whose two front-ends disagree
about what a keyword IS has no surface to freeze, and a keyword
deleted from ONE front-end is refused outright, before any
comparison.

### 80.2. The stdlib census, the contract not the bytes

The STDLIB section is every public item of every module under
`std/` and `core/`, parsed with the real parser: every fn with
its exact signature (parameter names, types, mutability; return
type; generic parameters; the computed effect set; purity;
extern-ness; the deprecation notice; the FFI taint marking; and
the rendered `requires`/`ensures` contracts), every struct with
its fields (types and defaultedness), every enum with its variant
payloads, and every import edge. Method-keyed fns freeze under
their `Struct.method` keys. LINE NUMBERS ARE DELIBERATELY NOT
PART OF THE SURFACE — the freeze pins the CONTRACT, not the
bytes: a comment move, a blank line, a reformatted header move no
row and an honest verify stays green; a parameter type, a return
type, an effect clause, a variant, a field or a deprecation is a
named event. The frozen census as shipped: 25 keywords, 2
reserved identifiers, 27 tokens (8 two-char + 19 one-char), 9
effects, 5 crate attributes, 16 function attributes, 130 builtin
functions, 35 builtin methods over 8 receivers (str 12, int 3,
float 3, bool 1, list 5, map 5, chan 5, task 1), and 98 modules
carrying 3402 fns, 185 structs, 36 enums and 211 import edges.

### 80.3. The digest, the drift, the law of additions

The digest is the sha256 of the canonical JSON of the surface
(sorted keys, compact separators, ensure-ASCII, no wall-clock, no
paths, no machine specifics). Every verify recomputes it TWO
ways: the document must agree with ITSELF (the digest matches the
surface it carries — a hand-edited document is named at its
self-disagreement) and with the WORLD (the live surface matches
the frozen one). The drift classification is closed — REMOVED (in
the freeze, gone from the tree), ADDED (in the tree, absent from
the freeze), CHANGED (present in both, different) — and
path-addressed (`stdlib.std.hex.fns.hex_byte.ret`): a drift you
cannot point at is a drift you cannot review. POST-FREEZE
ADDITIONS ARE DRIFT TOO: the API is locked, not merely
backwards-compatible — v1.0 cannot be promised while the surface
grows unrecorded. A grown builtin table, a new stdlib fn, a new
attribute in the parser's census — all named.

### 80.4. The amendment is a ledger entry, not an edit

The only legal mutation is `amend --reason "..." --by NAME`. It
refuses to run without a written reason (an unnamed change to a
frozen API is how freezes die), refuses a whitespace-only
reason, and refuses to run when the live surface already equals
the frozen one — a no-op amendment is noise, and noise is how
real amendments stop being read. A real amendment computes the
exact delta, rewrites the frozen document to the live surface,
and appends ONE record to `tests/api_freeze_amendments.jsonl` —
seq, kind, by, reason, commit, delta (the removed/added/changed
paths), from_digest, to_digest — chained with the family's ONE
arithmetic, imported from hltlog_parts since Stage 13:
sha256(prev_hash + canonical-json(entry minus chain_hash)),
genesis from 64 zeros, seqs 1..n with no hole, every reader
replaying from the start and naming the broken line. The chain
travels WITH the document — commit both or neither; a chain
without its freeze is a corrupted state no snapshot may paper
over.

### 80.5. The report never renders from drift, the battery

`report --out API.md` runs the whole verify first and refuses on
any drift — a document that describes a surface the tree no
longer has is not documentation, it is fiction. The render is
deterministic per freeze: sorted walks, no wall-clock unless
`--stamp` (and then only the Generated line), the digest
embedded — two renders of one freeze are byte-identical, so a
hand-edit is a diff. Exit codes: 0 the contract held, 1 a named
refusal or a detected drift (fail-closed), 2 usage error or a
broken probe; every refusal names the rule, not just the fact.
The acceptance battery (`make freeze-acceptance`) runs eight
sections over the real freeze, the real front-ends (imported and
probed directly — the gate never trusts the tool's own reader
where it can re-derive) and the negative space: the convention
(the digest self-consistency through the gate's own
canonicaliser, the genesis chain, the committed-files law), the
syntax law (the boot tables imported and compared, the
self-hosted chain grepped and equated, the live attribute
census, the method probes demonstrated), the census law (the
gate walks std/ and core/ itself and rebuilds the whole stdlib
surface with its own record builder — canonically equal, row for
row), the removal law, the mutation law (parameter, return,
effect, variant, field, deprecation — each named at its path),
the addition law (with its contrast: a comment-only edit is NOT
drift), the amend law (the refusals; the real amendment with its
chain_hash recomputed through the imported `chain_of`; the
tampered record named at its line) and the report law (two
renders byte-identical, the drifted tree refused) — and the
corpus showcase, tests/ok/feat_stage141_apifreeze.hls, which
pins the decision procedure in pure HLS: the drift vocabulary
(total over (frozen?, live?, differs?)), the amendment law, the
digest grammar (64 lowercase hex, determinism, avalanche,
self-agreement), the chain law (genesis, no holes, prev
binding, replay names the break), the count law (25 keywords, 2
reserved, 8+19 tokens, 9 effects, 5 crate attributes, 16
function attributes, 8 receivers, 35 methods), the method
rosters per receiver, the contract-not-bytes law and the state
machine (snapshot once, verify green on zero drift only, amend
absorbs and returns to green, report never renders from drift)
— hlfmt-canonical, hllint-clean, byte-identical on the
interpreter and natively. 103 checks.


## 81. The pure-HLS bootstrap — the committed C snapshot

The self-hosting cycle always had a Python-shaped ignition key:
every fresh checkout, every CI runner, every release build first
paid the interpreter — `tools/hlinterp/boot.py` walking the compiler source
statement by statement (~80 s) — before gcc ever saw a byte. The
seed was honest, but it made the language whose compiler is
written in itself depend on a different language to turn on, and
it sat on the build path of every artifact this tree shipped.

Stage 142 moves the ignition into the tree. The repository now
carries `snapshot/hlc.c` — the C the compiler emits for its own
source (37,111 lines, 2,576,679 bytes at the v0.161.0-alpha cut)
— and the default build compiles that:

```
[1/3] cc -O2 -o bin/hlc snapshot/hlc.c -lm -pthread
[2/3] bin/hlc src/hlc.hls bin/hlc_regen.c
[3/3] cmp snapshot/hlc.c bin/hlc_regen.c      # the fixed-point law
```

No Python anywhere in the chain. v0.164.0-alpha finished the
sentence: `boot/` left the tree entirely — the snapshot is the only
seed the repository carries. The interpreter the lab tooling still
uses (differential suites, the Python tools' front-end) lives under
`tools/hlinterp/` as plain tooling: no law, no target, no build
path names it. A fresh clone plus any C compiler is the whole
requirement list.

Stage 143 (v0.162.0-alpha) closed the loop the bootstrap opened:
the snapshot kit itself — the tool that classifies the tree,
digests the closure, regenerates the snapshot and proves the
lineages — was written in Halis (`tools/hls-snap.hls`). `bin/hlc`,
built from the committed snapshot, compiles it; `cc` links
`bin/hls-snap`; the make targets `snapshot-status` /
`snapshot-verify` / `snapshot-regen` / `snapshot-prove` drive it.
Every digest the manifest carries is computed by `std.sha256`, a
pure-HLS FIPS 180-4 implementation — the language certifies
itself with its own digest. That was the enabling precondition.
v0.163.0-alpha corrected the record — the roadmap line had named
the kit as the stage — and delivered the stage's own promise:
the bit-for-bit reproducible bootstrap chain, §81.7 below, and
its command `make snapshot-chain`.

### 81.1. The fixed-point law

The snapshot is derived, never written: the compiler built FROM
`snapshot/hlc.c` must re-emit `snapshot/hlc.c` byte-for-byte when
it compiles `src/hlc.hls`. `make bootstrap` proves this on every
build. The law is the trust anchor of the whole scheme:

- a hand-edited snapshot breaks it loudly — the edited bytes will
  not re-derive themselves;
- a compiler-source change not followed by a regen breaks it
  loudly — the new compiler emits new bytes;
- the failure message names both possibilities, because the law
  alone cannot tell a stale snapshot from a tampered one — the
  manifest (81.3) can.

The emission is semantic, not textual: a comment-only change to
`src/hlc/**` does NOT break the law (comments do not survive
compilation), while any semantic change does. The build never
cries wolf over a moved comment; it never stays quiet over a
moved statement.

### 81.2. The second lineage — freestanding, and the only one

`make snapshot-prove` is the FREESTANDING lineage: the hosted
compiler (built from the snapshot) emits its own source against
the no-libc runtime, cc links it `-ffreestanding -nostdlib`, and
that compiler must derive the SAME bytes the snapshot carries —
two chains over one source, no interpreter in either. Since
v0.164.0-alpha this is the only lineage the tree carries: the
Python oracle that once formed the third left with the seed, and
the retired `--seed` flag refuses BY NAME (a silent no-op would
hide the retirement) — its strongest form survives in the git
history that carried `boot/`. A snapshot no lineage can reproduce
is a snapshot nobody wrote. Prove refuses to run from a drifted
tree: a proof that a lineage matches a snapshot the manifest no
longer describes is not a proof, it is a coincidence. The
maintainer's cross-check when the pure chain refuses is the
freestanding lineage plus `make snapshot-chain` — two compilers,
two runtimes, one digest — never an interpreter.

### 81.3. The manifest

`snapshot/MANIFEST.json` records what the snapshot was cut from:

- the exact import closure of `src/hlc.hls` — 20 files at the
  v0.161.0-alpha cut, each content-addressed by sha256 — plus the
  canonical closure digest over the sorted closure;
- the snapshot's own sha256, line count and byte count;
- the release the snapshot ships in (pinned to the CHANGELOG
  heading; `verify` refuses a manifest that names a release the
  tree has moved past);
- the number of fixed-point rounds the regen took.

No wall-clock, no paths outside the tree, no machine specifics —
two regens of one state write byte-identical manifests. The
manifest is the fast path that NAMES drift without compiling
anything (`hls-snap status` classifies the tree FRESH /
STALE-SOURCES (naming the file, REMOVED / ADDED / CHANGED) /
TAMPERED / NO-SNAPSHOT — a closed vocabulary, total over its
inputs); the fixed-point law is the slow path that proves the
agreement with a compiler. A comment-only change moves the
closure but not the emission: the build stays green, the manifest
does not — the snapshot travels with the sources.

### 81.4. The regen protocol

`make snapshot-regen` is the ONLY legal mutation of the snapshot,
and it is a fixed-point iteration, not an edit: build the current
compiler from the committed snapshot, let it emit, compile THAT,
let it emit again, until the bytes stabilise — normally one round,
refused after eight (a codegen change that keeps changing its own
output is a bug, not a regen). The regen rewrites `snapshot/hlc.c`
AND `snapshot/MANIFEST.json` together — they commit together or not
at all — and REFUSES to run when the tree already matches its
snapshot (a no-op regen is noise, and noise is how real regens
stop being read). The two legal triggers are: a file in the
import closure moved (full regen), or the head release heading in
RELEASES.md moved (a manifest-only refresh — the emitted C did
not move). The native path refuses to run when the snapshot is
missing: the snapshot IS the seed now, and no interpreter can
re-derive it — the refusal names the restore. (Sources the
current compiler cannot yet parse have no interpreter shortcut
anymore: land the syntax change in two steps — a release whose
snapshot already parses it, then the change.)

### 81.5. Consequences for the build estate

CI's per-push bootstrap job needs no Python and its cache is keyed
on `hashFiles('snapshot/**', 'src/**')` (plus `std/**` and the kit
since the kit went Halis); the gcc/clang cc grid runs the pure
chain — bootstrap + `make snapshot-chain` + a smoke on both
compilers — which is exactly what that grid exists to prove since
the seeded ladder retired with the seed; the macOS and Windows
smokes and all six release builds compile the committed snapshot
directly — no interpreter, no previous-release fetch, no network —
and judge the fixed-point diff against the tree's own
`snapshot/hlc.c`, never a cache artifact. The nightly deep battery
runs `make snapshot-chain CC2=clang` (the chain through two
compilers), `make snapshot-prove` (the freestanding lineage) and
the full acceptance gate.

### 81.6. Acceptance

`make purebootstrap-acceptance` — since v0.163.0-alpha, 9 sections,
37 checks: the no-python law (bootstrap AND the snapshot
lifecycle green under a PATH that provably cannot resolve
python3 or python, on a tree copy that does not even carry
the interpreter); the fixed-point law (tampered snapshot and
semantic drift both fail the build with the named refusal, a
comment-only change does not — and the manifest names it); the
regen law (drift re-derived at the fixed point, no-op refused,
release-heading refresh manifest-only, missing-snapshot regen
refused); the agreement law (the freestanding compiler derives
the committed snapshot byte for byte, and the retired --seed
flag refuses by name); the manifest law (digest disagreement
and hand edits named TAMPERED, missing snapshot named
NO-SNAPSHOT); the independence smoke (the purely-bootstrapped
compiler compiles and runs fibonacci with
interpreter-identical output); the provenance law (the gate
re-derives the closure with its own walker and demands it equal
the manifest's, the version pins the CHANGELOG head, the rounds
are sane, no absolute path leaks into the snapshot text — the
same C from any checkout directory); the self-host law (the
kit's own build is pure and its emitted C carries no absolute
path); and the chain law (§81.7: the command green on the real
tree, two checkouts at different paths landing on one emission
and one digest, the hostile-environment chain, the CC2 form, the
drifted-tree refusal). The corpus fixtures
`tests/ok/feat_stage142_snapshot.hls` and
`tests/ok/feat_stage143_chain.hls` pin the two decision
procedures in pure HLS — hlfmt-canonical, hllint-clean,
byte-identical on the interpreter and natively; the chain
fixture digests with the REAL `std.sha256`, and its path law
carries the falsifiable negative (a leaky emitter that pasted
the checkout path WOULD be caught).

### 81.7. The chain law — the bit-for-bit reproducible bootstrap chain

`make snapshot-chain` (Stage 143's own promise, v0.163.0-alpha)
re-runs the whole bootstrap as TWO independent ignitions and
byte-compares every hop. Each round: cc compiles the committed
snapshot into a fresh native hlc; that hlc re-emits
`src/hlc.hls`; the emission must equal the snapshot (the
fixed-point law, which `make bootstrap` proves once) AND the
previous round's emission (the repeatability the fixed point
alone does not name: a chain self-consistent once is
deterministic; a chain self-consistent twice, from two
separately-built compilers, is reproducible). `CC2=clang` puts
a different C compiler in round two's slot — the chain's
tracked artifact is what the HLS compiler emits, not what cc
links, so any conforming cc in slot one must land on the same
bytes. The command closes with the CHAIN DIGEST — sha256 over
the snapshot and every round's emission, in round order — the
one number two machines, two checkouts and two compilers must
agree on. The acceptance gate proves the digest does not move
under two checkouts at different filesystem paths, nor under a
hostile environment (TZ / LANG / LC_ALL / SOURCE_DATE_EPOCH
poisoned, python-free PATH). Like `prove`, `chain` refuses a
drifted tree: a chain run from a tree the manifest does not
describe is not a proof, it is a coincidence.

The anchor Stage 143 builds on is exactly this: a deterministic
emitter, a content-addressed snapshot, a manifest that names
the exact closure, and a fixed-point law that runs on every
build — the chain law turns those ingredients into a number
any two machines can agree on.

## 82. The final audit

Roadmap Stage 144 is one phrase: "Independent third-party
security audit (final)". Stage 140 (§79) built the engagement
kit — the chained ledger, the independence labels, the findings
protocol, the one-response triage — and any engagement could
run on it. What the kit could not promise is the word in this
stage's parentheses. FINAL is a property of the artifact, not
of the paperwork: an audit is final when it was run against
the thing that will ship, when its closure is demonstrated
rather than declared, and when nothing can be released while
it is open. The final audit — `tools/hls-finalaudit.hls`, built
as `bin/hls-finalaudit`, the native twin of the Python tool that
retired — turns the word
into nine commands and one ledger (`.hlfa/final.jsonl`,
machine-local like every ledger in this tree, chained with the
family's one arithmetic): `engage`, `brief`, `evidence`,
`file`, `triage`, `signoff`, `gate`, `report`, `status`.

### 82.1. The pinned-artifact law — three anchors, not one

A Stage 140 engagement scoped ONE digest (the guarantee
ledger's) and honestly recorded the drift when the scope moved
under the auditors. The final audit is narrower on purpose: it
audits the FROZEN ARTIFACT, and the signature pins THREE
anchors at once — what the toolchain guarantees (the Stage 135
ledger, imported live, never copied), what the surface is (the
Stage 141 freeze: the committed document's surface digest PLUS
the head of its amendment chain, the chain verified with the
family's arithmetic before it may be pinned — the final audit
refuses to pin a broken freeze), and what the shipped compiler
bytes are (the Stage 142/143 manifest: the snapshot digest and
its import closure). Every evidence pass re-derives all three
live and records what it ran; the signoff refuses to close on
any anchor that moved since the engagement — A MOVED SURFACE
IS A NEW ENGAGEMENT, NOT AN AMENDMENT — and the gate enforces
the same law after the seal. A tree that carries no freeze, no
manifest or no guarantee ledger cannot even be engaged: the
final audit audits the frozen artifact, and such a tree has
nothing final to audit.

### 82.2. Closure requires independence, the fixes must land

Stage 140's state machine reached "remediated" on self-assessed
evidence alone — honest, because the labels never lied, but not
final. The final audit refuses to close that way: the signoff
requires at least one INDEPENDENT pass on record (a pass by a
roster member) and the LATEST pass of any label to have run
green — an audit that closes on the project's own evidence is
a rubber stamp with a paper trail. THE FIX-LANDING LAW upgrades
Stage 140's "the remediation commit exists" three ways: the
commit must be an ANCESTOR of the tree's HEAD (checked at
triage, again at signoff, again at the gate — a fix that is
not in the tree being released is a promise, not a fix), and it
must POSTDATE the finding it fixes (a commit whose committer
timestamp precedes the finding entry's is a contradiction,
refused with both timestamps named). The landing law needs a
real git history to read, so the signoff refuses a non-git
tree outright — and because `git rev-parse` walks UP the
directory tree, the kit's git helpers demand the repository
the tree OWNS: a tarball unpacked inside somebody else's repo
would otherwise answer landing questions about the wrong
history, silently.

### 82.3. The seal

`signoff` is the project's closing act — an auditor cannot
sign off, because the auditors' deliverable is the findings,
not the closure. The seal is written only when every closure
law holds (the census complete, the independent pass on record,
the latest pass green, the anchors unchanged, the fixes
landed), and the entry carries the tree it closed, the three
anchors re-derived live at seal time, and the closure census.
The seal CLOSES the ledger: after it, every writer refuses by
name — what comes after the seal is the next audit, not an
amendment — while the readers still read and the chain still
verifies. The state machine grows a seventh word, derived from
the census on every render, never stored: vacant -> open ->
underway -> reported -> responded -> remediated -> **sealed**.

### 82.4. The gate — what the release process runs

`gate` is the command the release process runs before cutting
a candidate, and its refusal on a missing ledger names its own
law: "a release candidate is not cut from an unaudited tree."
Green requires all of: the ledger sealed; the sealed tree an
ANCESTOR of the current HEAD — the release is cut from the
audited tree or its descendants, never AROUND the audit; the
three anchors still matching what the seal pinned (a freeze
that amended, a snapshot that moved or a scope that drifted
after the seal means the candidate is not the artifact that
was audited); and every recorded fix still landing. Anything
else exits 1 with the named refusal. RC1 is not a date on a
calendar; it is what this gate says yes to.

### 82.5. Acceptance

`make finalaudit-acceptance` — nine sections, 125 checks, over
the real CLI, the real anchors, the real checker and the real
git surface: the convention (readers on a missing ledger are
named errors; the gate's missing-ledger refusal quotes its own
law); the engagement law (the chain re-derived by the gate
itself through the family's imported arithmetic; the three
anchor digests re-derived by the gate's OWN arithmetic over the
committed files — the freeze document and its amendment chain,
the snapshot manifest, the guarantee ledger — never through
the tool's code; the dirty window, the self-signed roster, the
monologue, the second contract; the tree without a freeze or a
manifest that cannot be engaged); the brief law (the three
anchors quoted live with their digests, deterministic renders,
--stamp moving only the Generated line, the anchored reporting
channel, the closure-criteria section); the evidence law
(INDEPENDENT vs SELF-ASSESSED, the counts equal to the
guarantee engine's, the append-only bytes, the FAILED pass
recorded with its refusals while the chain stays green, the
drifted anchor recorded as a fact the pass names); the finding
law (sequential ids, off-roster filings refused, the closed
severity vocabulary, the reproducer xor); the triage law (the
wish without a fix, the malformed sha, the commit that names
nothing, the commit that never landed, the commit that
predates its finding, the verdict pairing, the one-response
law, the auditor's refusal); the signoff law (the solo ledger's
rubber stamp, the untriaged finding, the fix that no longer
lands, the moved freeze, the unreadable history; the happy seal
pinned to the live anchors — and then survived by four
writers' refusals, by name, while the readers still read and
the report renders the seal deterministically); the gate law
(red on every unsealed state, naming the state; green on the
sealed audit; green from a descendant of the sealed tree; red
on a release cut around the audit; each anchor's post-seal
mutation named as such). The corpus fixture
`tests/ok/feat_stage144_finalaudit.hls` pins the decision
procedure in pure HLS — the anchor law, the
independence-for-closure law, the landing law, the seven
states, the seal, the gate, the count law (9 commands, 3
anchors, 5 severities, 3 verdicts, 5 entry kinds, 2 reproducer
modes, 2 pass outcomes) and the honesty law — hlfmt-canonical,
hllint-clean, byte-identical on the interpreter and natively.

Stage 145 (the LTS policy) and the RC series (146–149) follow
from here, and the RCs inherit this stage's law: no candidate
is cut while the gate is red, and the first thing the release
process runs is `make finalaudit-gate`.

## 83. The published LTS policy — 3 years bug-fix, 5 years security

Stage 132 (§71) made the branch policy executable: WHAT may land on
an LTS line. This stage publishes the other half of the promise —
WHEN. The roadmap's phrase is "3 years bug-fix, 5 years security",
and a promise of that shape has to live in two places at once: a
document a user can read without running anything, and a gate that
refuses what the document forbids. One without the other is either
prose or an undocumented refusal. `tools/hls-lts.hls` and `LTS.md`
are those two places, wired so they cannot drift apart.

### 83.1. The publication

- `LTS.md` sits at the repository root and is a RENDER, not a
  maintained document: `hls-lts policy` derives it from the tool's
  own constants (`BUGFIX_YEARS = 3`, `SECURITY_YEARS = 5`), so the
  numbers on the page are the numbers the gates enforce — there is
  no second source of truth to edit around.
- The render is deterministic: no timestamps, no tree shas, two runs
  byte-identical. `make lts-policy-verify` (`hls-lts policy
  --check`) re-derives the committed copy and refuses drift, naming
  the regenerate command; a tree without the document says it is
  not published here.

### 83.2. The line and the calendar

- An LTS line is a major.minor. The window belongs to the LINE, not
  to each patch: it is measured from the committer day of the base
  release (`vMAJOR.MINOR.0`'s commit), and every patch on the line
  lives inside the same window. A line born late does not get a late
  window; a patch cut late does not extend one.
- `base + N years` is an anniversary — the same month and day, with
  February 29 clamped to the 28th when the target year is not a leap
  year (a line born 2024-02-29 is bug-fixed through 2027-02-28). The
  policy speaks in days: every date is a calendar day read from
  git's committer timestamp.
- The horizon day itself belongs to the phase it closes: the third
  birthday is the last full-support day, the day after it is
  security-only; the fifth birthday is the last supported day, the
  day after it is end of life.

### 83.3. The three phases and the marking

- `active` (base → +3 years): any BUGFIX backport and chores land.
  `security` (+3 → +5): SECURITY-marked BUGFIX backports and
  chores land. `eol` (past +5): nothing lands — a dead line takes
  nothing, not even bookkeeping.
- A bug fix is a SECURITY fix when its message carries a
  `Security: <reason>` line — the name case-insensitive, the value
  non-empty, the first such line decides. Fail-closed: no trailer,
  no security claim. The marking is a fact beside the class
  (`hls-lts classify` reports both), never a key past the class law
  — a marked FEATURE is still a FEATURE, and still refused.

### 83.4. The enforcement

- `hls-lts window [--tag vX.Y.Z] [--at DAY]` reads the window: the
  base day, both horizons, the phase at a day, the days remaining.
  `--at` pins the clock (default: today) so no gate depends on when
  it runs; `--tag` judges any release tag without a declaration
  (the tag must be a >= 1.0.0 release — the windows begin where the
  policy does).
- `backport` grows two gates: end of life refuses everything before
  any other question; the security phase refuses a plain BUGFIX
  with both horizons named. `--dry-run` reflects the phase.
- `tag-patch` cuts no release past end of life, and in the security
  phase requires at least one security backport since the previous
  tag — a chore-only release is how a security line pretends to be
  alive.
- `audit` judges history by the day each commit landed: an
  unmarked backport that arrived in the security window, any commit
  past end of life, and any tag cut from a commit dated past end of
  life are violations, named sha by sha. The base day git cannot
  name is itself a violation — the audit refuses to judge history
  it cannot date.
- `status` prints the live window (the phase today, both horizons);
  the declaration gains no fields and `halis-lts-1` keeps its name:
  the window law is the same policy grown its second dimension,
  derived live from the base tag every time.

### 83.5. What the tests prove

`make lts-policy-acceptance` (9 sections, 61 checks) drives the
real CLI over scratch repositories whose birthdays are fabricated
on command (GIT_COMMITTER_DATE) — a support window cannot wait
three years to be tested: the convention (the `--at` grammar, both
missing-policy remedies named, the publication live on the real
tree), the calendar law (the February-29 clamp through both
horizons, each boundary day on each side), the phase machine
(`--json` exact, the same law through the declaration and through
`--tag`), the marking law (the trailer grammar end to end), the
backport window law (refusals with horizons, the marked landing,
the dead line, the moved clock), the tag law, the audit law (the
unmarked landing, the posthumous commit, the posthumous tag), and
the publication law (determinism, the byte-identical committed
copy, the refused drift). The corpus fixture
`tests/ok/feat_stage145_ltspolicy.hls` pins the decision procedure
in pure HLS — the leap-year grammar and anniversary arithmetic over
Stage 131's date keys, the phase machine with its closed horizons,
the marking grammar, the admission law per phase — hlfmt-canonical,
hllint-clean, byte-identical on the interpreter and natively.
Stage 132's own gate still passes untouched (`make
lts-acceptance`, 106 checks): the second dimension was added
without bending the first.

The policy begins at v1.0 — a pre-1.0 LTS is a contradiction, and
`window --tag` refuses a pre-1.0 tag by name. Until the first line
is declared, LTS.md is the promise and the gates prove the
enforcement on scratch lines with fabricated birthdays; the day
`hls-lts init --tag v1.0.0` runs, the document becomes the clock.

## 84. The release candidate — readiness, the anchor, the feature freeze

A candidate is two promises tied together: this tree is good enough
to be called 1.0.0-rc.1, and after this tag the surface does not
move again until v1.0.0. Stage 141 (§78) froze the API against its
own derived document; this stage binds the RELEASE to the same
discipline — the readiness is machine-checked, the act of cutting
is recorded, and the freeze that follows is a gate over real
commits, not a sentence in the roadmap. `tools/hls-rc.hls` (written
in Halis, compiled by the compiler it certifies) carries the four
commands; `RC.md` and `.hls-rc.json` are the two artifacts that
travel with the tree.

### 84.1. The readiness — six laws, each named with its fact

- `hls-rc readiness` re-derives the checklist from the live tree on
  every run, never from a cache: **the repo law** (the anchor pins a
  commit; there must be a repository), **the roadmap law**
  (ROADMAP.md parsed live — exactly 150 rows, numbered in order,
  the closed stages a contiguous prefix, the open set confined to
  the RC tail; a feature stage still open past Stage 145
  contradicts a candidate whose surface froze at Stage 141; a
  cancelled row carries no status cell and is closed by
  definition), **the freeze law** (`tests/api_freeze.json` written
  by hls-freeze at Stage 141, carrying a sha256 digest, its frozen
  commit an ancestor of HEAD — the digest's arithmetic stays in the
  tool that owns it, and this kit refuses to guess a second copy),
  **the marker law** (one voice from the changelog heading, the
  snapshot manifest and the editor manifest), **the snapshot law**
  (the seed travels with the candidate), and **the LTS law**
  (LTS.md published while NO `.hls-lts.json` exists — the candidate
  opens no support window).
- The verdict is `READY` / `NOT READY` with every failing law named
  and its remedy spelled out; `--json` renders the same verdict for
  the release automation.

### 84.2. The candidate grammar and the anchor

- A candidate of v1.0.0 is `v1.0.0-rc.N` (or `rcN`), N in 1..4. A
  bare `v1.0.0` is the LTS release (Stage 150), not a candidate;
  the `-alpha`/`-beta` channels are what this tree retired; build
  metadata names a build, not a candidate; the number is
  `0`-free (`rc.02` is a rendering) and starts at `rc.1`; a fifth
  candidate is a roadmap amendment, not a release decision.
- The **stage law**: candidate N closes Stage 145+N, and by declare
  time the row is already ticked by the release that carries it —
  the roadmap's first open stage is the one after the candidate's
  own. The **sort law**: the candidate outranks every tag the tree
  has ever named, judged with the full semver 2.0.0 §11.4
  precedence — numeric identifiers numerically, alphanumeric
  ASCII-lexically, numeric < alphanumeric, a longer identifier list
  over its own prefix, the release outranking its own candidates.
- `hls-rc declare --tag v1.0.0-rc.1` runs the readiness, tightens
  the marker law to the tag itself, requires a clean tracked tree
  (the anchor pins a commit), and writes **`.hls-rc.json`** — the
  anchor: tag, commit, day (the committer day; `--at` pins it),
  stage, freeze digest, successor. A re-declaration is refused as
  noise; one anchor per tree.

### 84.3. The feature freeze as a gate

- From the anchor to v1.0.0, `hls-rc gate` classifies every commit
  with the SAME prefix grammar the LTS policy (§71) enforces — one
  classifier, every gate. BUGFIX (fix / bugfix / revert / hotfix /
  regression) and CHORE (chore / release / docs / doc / test /
  tests / ci / meta) land. FEATURE (feat / feature / add / stage /
  spec / stdlib / perf / opt / refactor) and UNKNOWN (no recognized
  prefix — fail-closed) are named sha by sha and the gate exits 1.
- The **diff gate** rides along: a commit with a fix prefix that
  adds a `std/` or `core/` file, introduces a new public function
  in a Halis module, or edits SPEC.md is re-classed into the
  FEATURE it really is — the message law first, the diff's
  testimony second. A `Security:` trailer is reported beside the
  class (a marked FEATURE is still a FEATURE); `--range A..B`
  judges any range the release manager points at.

### 84.4. The record and the publication law

- `hls-rc report` renders **RC.md** at the repository root: the
  candidate, the anchor, the freeze, the readiness table, the
  admission law, and the road to v1.0.0 read LIVE from the
  roadmap's own rows. The render is deterministic per anchor — no
  wall clock (the day is the anchor's committer day), no tree
  paths — and is never produced from a world whose markers moved
  past the anchor: the record renders at the candidate's own
  release, not after the train moved on.
- `make rc-report-check` re-derives the committed copy and refuses
  drift, naming the regenerate command — the same publication law
  LTS.md lives under (§83): the page is a render, not a memo.
- The acceptance gate (`make rc-acceptance`, nine sections, 68
  checks) drives the real CLI over real scratch git repositories —
  the checklist failing one law at a time, the grammar shape by
  shape, the anchor written and defended, the gate judging real
  commits, the render deterministic and drift-refused — and the
  corpus fixture `tests/ok/feat_stage146_rc1.hls` pins the decision
  procedure in pure HLS, byte-identical on the interpreter and
  natively.

The candidate defers to the published promise it inherits: the LTS
policy begins at v1.0.0, and the day `hls-lts init --tag v1.0.0`
runs (Stage 150), the support windows of §83 become the clock. Until
then the freeze law above is the only thing standing between the
tree and the release — and every fact on the record's page is
re-derived on demand.
