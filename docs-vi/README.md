<div align="center">

<img src="docs/halis-logo.jpg" alt="The Halis logo" width="190">

# Halis

**Một ngôn ngữ lập trình an toàn, tự-hosted, ưu tiên native.**

An toàn là mặc định. Effects được khai báo. Không có gì ẩn giấu.

[![Release](https://img.shields.io/github/v/release/mhieuhonda/halis-lang?color=228be6)](https://github.com/mhieuhonda/halis-lang/releases)
[![License](https://img.shields.io/badge/license-MIT-40c057)](../LICENSE)
[![Docs](https://img.shields.io/badge/docs-halis--lang-ae3ec9)](https://github.com/mhieuhonda/halis-lang#readme)
[![Updated](https://img.shields.io/github/last-commit/mhieuhonda/halis-lang?label=updated&color=fab005)](https://github.com/mhieuhonda/halis-lang/commits)

[Specification](../SPEC.md) · [Releases](../RELEASES.md) · [Security](../SECURITY.md) · [Contributing](../CONTRIBUTING.md) · [LTS policy](../LTS.md)

</div>

> **Bản gốc tiếng Anh:** [`../README.md`](../README.md).

---

## Tại sao Halis

Halis tồn tại vì một niềm tin: **an toàn không phải là tùy chọn, và
hiệu suất không phải là cái giá phải trả cho sự an toàn.** Một hàm không có
mệnh đề `uses` được *trình biên dịch đảm bảo là pure* — không phải theo
thỏa thuận, không phải qua xem xét, mà do cấu trúc. Mọi phép toán số học
được kiểm tra, mọi truy cập mảng được kiểm tra giới hạn, và binary được phát
hành là một executable native không có trình thông dịch, không có bộ thu gom
rác và không có runtime ẩn dưới.

```hls
# No `uses` clause: the compiler guarantees this function is pure.
fn sum_squares(n: int) -> int {
    let mut total: int = 0
    let mut i: int = 0
    while i < n {
        total = total + i * i
        i = i + 1
    }
    return total
}

# I/O is a declared capability — remove `uses IO` and this will not compile.
fn main() -> int uses IO {
    println("sum = " + sum_squares(100).to_str())
    return 0
}
```

Halis được viết bằng Halis. Trình biên dịch là 100% self-hosted, và
bootstrap chứng minh một điểm cố định trên mỗi build: trình biên dịch được
xây từ snapshot đã commit phải tái dẫn xuất snapshot đó **byte cho byte**.

## Các đảm bảo

1. **I/O là một effect được khai báo.** Chín effect — `IO`, `Fs`, `Clock`,
   `Args`, `Exit`, `Net`, `Rand`, `Proc`, `Conc` — được khai báo trên
   hàm cần chúng và được xác minh qua toàn bộ đồ thị gọi. Không có cách
   thoát qua lời gọi gián tiếp.
2. **Mọi operation đều được kiểm tra.** Tràn số nguyên, chia cho
   không và truy cập ngoài giới hạn dừng lại an toàn. Không có công tắc
   nào vô hiệu hóa các kiểm tra; cách duy nhất một kiểm biến mất là một
   bằng chứng hình thức rằng nó chết.
3. **Không có null. Không có trạng thái chưa khởi tạo, không có global,
   không có gì ẩn.** Mọi thứ đều rõ ràng để có thể được kiểm toán.
4. **An toàn bộ nhớ không có GC.** Use-after-move là lỗi biên dịch;
   `clone()` sao chép sâu; runtime giải phóng chính xác khi thoát scope.
   Bộ kiểm tra độ căng bộ nhớ chạy hàng trăm nghìn vòng cấp phát với RSS
   phẳng, dưới giới hạn không gian địa chỉ 256 MB trong CI.
5. **Data races không thể xảy ra do cấu trúc.** Giá trị chỉ đi qua ranh
   giới task qua kênh; chia sẻ một biến với task ngoài kênh là lỗi biên dịch.
6. **Input không đáng tin bị taint theo mặc định.** `tainted[T]` giá trị
   không thể đến sink — in ra, file, exit, DNS, subprocess — cho đến khi
   chúng đi qua `std.sanitize` hoặc một untaint rõ ràng.
7. **Toàn bộ chương trình có thể kiểm toán.** `hlc --audit` in ra báo cáo
   capability và taint-flow của mọi hàm: khai báo vs tính toán, với vi phạm
   được đặt tên.

Mỗi đảm bảo được gắn trong một sổ cái được kiểm tra bởi máy — mười lăm hàng
soundness với điểm neo thực thi và probe tiêu cực (`make guarantee-report`),
 và phạm vi là tài liệu bug-bounty được công bố.

## Một chút về ngôn ngữ

```hls
import "std.result"
import "std.sanitize"

struct Point {
    x: int,
    y: int
}

impl Point {
    fn dist2(self: Point) -> int {
        return self.x * self.x + self.y * self.y
    }
    fn translate(mut self: Point, dx: int) -> void {
        self.x = self.x + dx
    }
}

enum Shape {
    Circle(float),
    Rect(int, int)
}

fn area(s: Shape) -> float {
    return match s {
        Circle(r) => 3.14159 * r * r,
        Rect(w, h) => (w * h).to_float()
    }
}

# Error handling without exceptions: Result + the `?` propagate
fn answer() -> Result[int, str] {
    let n: Result[int, str] = int_parse("41")
    n?
    return Result.Ok(result_unwrap(n) + 1)
}

fn main() -> int uses IO, Args {
    let p: Point = Point { x: 3, y: 4 }
    p.translate(1)
    println("dist2 = " + p.dist2().to_str())    # dist2 = 32

    let a: Result[int, str] = answer()
    println("answer = " + result_unwrap_or(a, 0).to_str())    # answer = 42

    # Command-line input arrives tainted; sanitise or untaint first
    let argv: list[tainted[str]] = tainted_args()
    if argv.len() > 1 {
        println("hello, " + sanitize_filename(argv.get(1)))
    }
    return 0
}
```

Nhiều chương trình khác nằm trong [`examples/`](../examples) — từ đếm từ
trên file thực đến một HTTP server hoàn chỉnh với session, bảo vệ CSRF và
server-sent events.

## Self-hosting, được chứng minh mỗi build

```
snapshot/hlc.c ── cc ──► bin/hlc ── compiles ──► src/hlc.hls
(committed seed)          (native)                   │
     ▲                                                 │
     └────────── must re-derive byte for byte ─────────┘
```

`make bootstrap` biên dịch snapshot C đã commit — bản phát của chính trình
biên dịch, được mang trong cây và được định địa chỉ nội dung bởi
`snapshot/MANIFEST.json` — và yêu cầu trình biên dịch kết quả phải tái dẫn
xuất snapshot đó chính xác. Một snapshot lỗi thời hoặc được chỉnh sửa bằng tay
làm build thất bại với tiếng ồn. `make snapshot-chain` đi xa hơn: nó chạy
toàn bộ bootstrap như hai lần khởi độc lập, so sánh byte mọi hop — mỗi vòng
so với snapshot, vòng so với vòng — và in ra chain digest; `CC2=clang` chứng
minh một trình biên dịch khác ở vị trí đầu tiên đến cùng các byte.

Không có Python nào tham gia vào bất kỳ build, release hay snapshot path.
Trình thông dịch dưới `tools/hlinterp/` là công cụ lab cho các bộ kiểm tra
differential; không có gì trên một lifecycle path đọc nó.

## Quick start

Yêu cầu: `gcc` hoặc `clang`, và `make`. Đó là toàn bộ danh sách.

```bash
git clone https://github.com/mhieuhonda/halis-lang.git
cd halis-lang

make bootstrap          # ~20 s: cc builds the seed, HLS takes over
make run F=examples/hello.hls
bin/hlc run examples/hello.hls   # the same, as one command

make test              # ok/ + fail/ corpus, differential, bootstrap
                        # determinism, LLVM, memory stress, fmt, lint
```

Lệnh hàng ngày:

| Command | What it does |
|---------|--------------|
| `bin/hlc run [flags] prog.hls [args...]` | Compile, build natively and run in one command — everything after the input file (or a `--`) is the program's own argv, and hlc exits with its exit code. `HLS_CC` / `HLS_CFLAGS` pick the C compiler and add flags |
| `make run F=prog.hls` | Compile to C, build natively, run |
| `make check F=prog.hls` | Type- and effect-check without running |
| `make audit F=prog.hls` | Capability + taint-flow report of the program |
| `make fmt` / `make lint` | Format and lint the tree |
| `bin/hlc --emit llvm prog.hls out.ll` | Emit LLVM IR instead of C |
| `make lto F=prog.hls` | Whole-program link-time optimisation, then run |
| `make pgo` | Profile-guided build of the compiler itself |

## Bộ công cụ

Toàn bộ bộ công cụ được viết bằng Halis và tự biên dịch chính nó:

| Công cụ | Chức năng |
|--------|----------|
| `hlc` | Trình biên dịch — HLS sang C, LLVM IR hoặc HLIR; bao gồm bộ kiểm tra, công cụ chứng minh và bộ tối ưu; `hlc run` thực thi một chương trình từ nguồn đến file nhị phân chạy được trong một lệnh |
| `hlfmt` | Formatter có quan điểm riêng với file cấu hình nhóm; comment được giữ ở mọi vị trí |
| `hllint` | Linter ưu tiên an toàn với tùy chọn `--fix` tự động sửa và quy tắc `#[deprecated]` |
| `hls-lsp` | Máy chủ ngôn ngữ: hover, định nghĩa, tham chiếu, đổi tên, hoàn thiện, gợi ý inline |
| `hls-dap` | Bộ gỡ lỗi: điểm ngắt, bước chạy, xem biến, REPL trong frame tạm dừng |
| `hls-repl` | REPL tương tác — `:type`, `:effects`, `:audit`; phiên làm việc là một chương trình |
| `hltest` | Test runner trong ngôn ngữ: table tests, snapshot testing, `--grep` |
| `hls-bench` | Micro-benchmark theo kiểu Criterion với baseline và so sánh |
| `hls-pkg` | Quản lý gói: dependency định vị nội dung, lock, audit, verify, publish với transparency log |
| `hls-rt` / `hls-det` / `hls-rss` | Chứng nhận soft-real-time, deterministic-scheduler và RSS-stability |
| `hls-perf` / `hls-mem` / `hls-ctime` / `hls-size` | Bốn dashboard hồi quy — hiệu năng, bộ nhớ, thời gian biên dịch, kích thước file nhị phân |
| `hls-freeze` | Bề mặt API bị đóng: digest-pinned, amendment-chain ledger, drift refused |
| `hls-guarantee` | Tái dẫn xuất soundness ledger và xác định phạm vi bug-bounty |
| `hls-compat` / `hls-migrate` | Phát lại corpus của mọi bản phát hành trước; nâng cấp cây cũ |
| `hls-lts` / `hls-rc` | Bộ công cụ hỗ trợ dòng và bản phát hành ứng viên — chính sách là số học, không phải văn bản |
| `hlbindgen` | C-header đến khối `extern "C"` an toàn với kiểm tra kích thước ABI |
| `hlprove` / `hlmodel` | Báo cáo chứng minh với cầu nối z3/CVC5 SMT; model checking trạng thái hữu hạn |
| `hls-fuzz` / `hls-fuzzseed` | Fuzzer vi phân và seeding corpus từ gói thực tế |
| `hls-auditkit` / `hls-finalaudit` | Đơn kiểm toán bên thứ ba: briefs, evidence, findings, con dấu |
| `hlserve` / `hls-wasm-pack` | Máy chủ phát triển và gói WebAssembly sẵn để xuất bản |

## Thư viện chuẩn

Hơn sáu mươi module HLS thuần túy, được nhóm theo ba họ ứng dụng
mà Halis hướng đến phục vụ:

| Nhóm | Module |
|-------|---------|
| Core | `str`, `math`, `fmt`, `list`, `map`, `set`, `collections`, `bits`, `option`, `result`, `hash`, `regex`, `template`, `log` |
| System | `io`, `fs`, `env`, `process`, `thread`, `sync`, `time`, `stream`, `async`, `archive`, `uuid` |
| Web | `http`, `http2`, `http_router`, `http_server`, `websocket`, `sse`, `cookie`, `session`, `csrf`, `graphql`, `openapi`, `dom`, `jsffi`, `url`, `html` |
| Data | `json`, `json_stream`, `csv`, `config`, `crypto`, `sha1`, `sha256`, `base64`, `hex`, `simd` |
| CLI | `cli`, `tui`, `color`, `progress`, `complete`, `man`, `hlsdoc`, `hlscli` |
| Security | `taint`, `sanitize`, `csrf`, `crypto` |
| Bare metal | `core.alloc`, `core.mem`, `core.interrupt`, `core.mmio`, `core.port`, `core.dma`, `core.atomics`, `core.boot`, `core.asm`, `core.stack`, `core.section`, `core.rt` |
| Testing | `test`, `quickcheck`, `bench` |

Mọi module đều là HLS thuần túy, khai báo capability của mình một cách minh bạch, và
đi kèm với các test đáp án đã biết trong `tests/ok/` và một ví dụ có thể chạy trong `examples/`.

## Mục tiêu tiêu chuẩn

| Backend | Triples và ghi chú |
|---------|-------------------|
| Native C | `x86_64`/`aarch64`/`riscv64` Linux, macOS, Windows, FreeBSD — đường dẫn mặc định |
| LLVM IR | Text emission cho mọi target được LLVM hỗ trợ |
| WebAssembly | `wasm32` với `std.jsffi` / `std.dom`, được tối ưu và đóng gói bởi `hls-wasm-pack` |
| Bare metal | `x86_64-unknown-none`, `aarch64-unknown-none`, `riscv64-unknown-none` — Multiboot2/Limine headers, IDT/GDT syntax, MMIO, DMA-safe buffers, custom link scripts and sections, DWARF 5 |

Halis không xây dựng một hệ điều hành; nó xây dựng ngôn ngữ mà người khác sử dụng để xây dựng — `#![freestanding]`, `#![no_std]`, kiểm soát bộ nhớ ở cấp trang và I/O volatile.

## Xác minh và phát hành

- **Khác biệt ở mọi nơi.** Trình thông dịch, bản build native và
  backend wasm phải tạo ra các byte giống hệt nhau trên cùng một chương trình;
  các bộ test khác nhau chạy trên mọi PR và các lớp halt được so sánh,
  không chỉ đầu ra.
- **Bảng điều khiển hồi quy.** Hiệu suất, RSS, thời gian biên dịch và
  kích thước nhị bản được ghi lại cho mỗi commit; một hồi quy không có sự chấp thuận bằng văn bản sẽ không vượt qua cổng.
- **Kiểm toán độc lập.** Hai bộ kit kiểm toán bên thứ ba — bộ kit cam kết thường trực và bộ kit kiểm toán cuối cùng ghim chặt bề mặt đóng băng, manifest snapshot và sổ đảm bảo — với sự độc lập của mỗi lần đi qua bằng chứng được gán nhãn và con dấu đóng được thực thi bởi `make finalaudit-gate`.
- **API đóng băng.** Bề mặt v1.0 di chuyển với một digest được ghim và một sổ sửa đổi được nối chuỗi bằng hash; `make freeze-verify` từ chọi mọi sự lệch lạc trên mỗi commit.
- **Cổng phát hành.** `make release-acceptance` đánh giá cây trạng thái hợp lệ của dòng phát hành, và `hls-lts status` đọc đồng hồ của dòng mở.

## Bản phát hành và hỗ trợ

**v1.0.2 là bản phát hành ổn định hiện tại** — xem [RELEASES.md](../RELEASES.md)
để ghi lại mọi tag và quy định cho các bản tiếp theo.

Nhánh `release/1.0` là dòng LTS: chỉ backport các bản sửa lỗi,
mỗi bản đều có trailer `Backported-from:`, các bản patch được cắt
không có khoảng trống, và toàn bộ lịch sử có thể kiểm toán được
theo ngày mỗi commit được thực hiện. Mỗi dòng LTS nhận được
**3 năm hỗ trợ sửa lỗi** và **5 năm hỗ trợ bảo mật**;
chính sách đầy đủ — các giai đoạn, quy định về lịch,
những thứ công cụ từ chối — được công bố trong
[LTS.md](../LTS.md) và được tạo ra từ các hằng số mà cổng thực thi.

Để báo cáo lỗ hổng, xem [SECURITY.md](../SECURITY.md).

## Tài liệu

| Tài liệu | Nội dung bao gồm |
|----------|----------------|
| [SPEC.md](../SPEC.md) | Tham chiếu ngôn ngữ — quy tắc từ vựng, kiểu, hiệu ứng, taint, quyền sở hữu, IR, mọi hệ thống con |
| [installation.md](../installation.md) | Cài đặt toolchain — mọi nền tảng được hỗ trợ |
| [RELEASES.md](../RELEASES.md) | Ghi nhận bản phát hành và quy định hỗ trợ |
| [SECURITY.md](../SECURITY.md) | Mô hình bảo mật, giới hạn trung thực của nó, và cách báo cáo |
| [LTS.md](../LTS.md) | Chính sách hỗ trợ — được tạo ra, không được bảo trì |
| [RC.md](RC.md) | Ghi nhận bản phát hành ứng viên cuối cùng |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Cách xây dựng, kiểm thử và đưa ra thay đổi |
| [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) | Tiêu chuẩn cộng đồng |
| [editors/vscode/halis/](../editors/vscode/halis) | Mở rộng VS Code — LSP, formatter, linter, debugger |

## Đóng góp

Mỗi đóng góp phải đảm bảo các cam kết trên và vượt qua
`make test`. Mỗi tính năng ngôn ngữ mới được sử dụng
bên trong trình biên dịch trước khi phát hành — `hlc` luôn là
khách hàng đầu tiên của ngôn ngữ. Nhánh `main` được bảo vệ;
công việc được đưa vào thông qua các yêu cầu kéo với CI xanh
trên ma trận gcc/clang và phiên bản Python.

Bắt đầu với [CONTRIBUTING.md](../CONTRIBUTING.md) — nó hướng dẫn
bootstrap, các quy tắc snapshot, phong cách code và định dạng commit.

## Giấy phép

[MIT](../LICENSE) © 2026 mhieuhonda
