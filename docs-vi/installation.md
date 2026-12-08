# Cài đặt Halis

> **Bản gốc tiếng Anh:** [`../installation.md`](../installation.md).

Tài liệu này bao gồm mọi cách được hỗ trợ để đặt bộ công cụ Halis —
trình biên dịch `hlc`, trình định dạng `hlfmt` và thư viện chuẩn —
vào máy: Linux, macOS, Windows (MSYS2, Git Bash hoặc WSL2) và
containers, cộng với đường dẫn từ nguồn cho các trường hợp khác.

Phiên bản ngắn: một shell, và một lệnh.

```bash
curl -fsSL \
  https://raw.githubusercontent.com/mhieuhonda/halis-lang/main/install.sh \
  | sh
```

Không có gì được biên dịch. Kể từ bản phát hành sau v1.0.0, mọi bản lưu trữ phát hành
đều mang toàn bộ bộ công cụ — trình biên dịch và trình định dạng
dưới dạng binary, thư viện chuẩn dưới dạng nguồn — do đó việc cài đặt Halis là
tải xuống, kiểm tra tổng và sao chép, không phải xây dựng.

## Việc cài đặt mang lại cho bạn gì

| Phần | Nơi | Nó là gì |
|-------|-------|------------|
| `hlc` | `$PREFIX/bin/hlc` | Trình biên dịch, đằng sau một trình khởi động nhỏ (xem [cách import được giải quyết](#how-stdcore-imports-resolve)) |
| `hlfmt` | `$PREFIX/bin/hlfmt` | Trình định dạng mang tính quan điểm |
| `std/`, `core/` | `$PREFIX/share/halis/` | Thư viện chuẩn và runtime freestanding, dưới dạng nguồn |
| `examples/`, `LICENSE`, `README.md` | `$PREFIX/share/halis/` | Chương trình đầu tiên chuẩn mực và các bài báo |
| `VERSION`, `.manifest` | `$PREFIX/share/halis/` | Ghi nhận việc cài đặt — phiên bản, prefix, mọi đường dẫn được tạo |

`$PREFIX` là `/usr/local` khi đó có thể ghi được (hoặc trình cài đặt chạy
với tư cách root), nếu không thì `~/.local`. Chạy `--prefix DIR` để chọn
rõ ràng.

## Yêu cầu

Ít hơn nhiều so với việc xây dựng từ nguồn — không cần trình biên dịch C, không cần make, không cần
Python trên đường dẫn cài đặt:

| Nền tảng | Cần |
|----------|-------|
| Linux | `curl` hoặc `wget`, `tar`, và `sha256sum` (coreutils) hoặc `shasum` |
| macOS | cùng bộ — tất cả đều được đóng gói với hệ thống |
| Windows (MSYS2) | shell cơ bản cộng với `curl`; `pacman -S curl` nếu bạn thiếu nó |
| Windows (Git Bash) | không cần gì — curl, tar và sha256sum đều được đóng gói với Git for Windows |
| Windows (WSL2) | bộ Ubuntu/Debian ở trên, bên trong distro |

Các binary Linux được liên kết tĩnh, do cùng một bản lưu trữ chạy trên
glibc và musl — Debian, RHEL, Alpine, NixOS, mới và cũ. Các
binary macOS nhắm đến macOS 11 (Big Sur) và trở lên.

## Trình cài đặt thực sự làm gì

1. **Chọn bản lưu trữ của bạn** — nền tảng được khám phá từ `uname`, và
   bản lưu trữ phát hành phù hợp được chọn từ bản phát hành ổn định mới nhất
   (hoặc tag bạn đặt tên với `--ref`).
2. **Chứng minh đó là bản GitHub đã phát hành** — `SHA256SUMS` của bản phát hành
   được lấy và tổng của bản lưu trữ được tính toán và so sánh,
   cục bộ, trước khi bất cứ thứ gì được giải nén. Một bản tải về bị hỏng
   hoặc một mirror bị lỗi sẽ dừng việc cài đặt ngay tại đó.
3. **Giải nén và kiểm tra SDK là đầy đủ** — `bin/hlc`, `bin/hlfmt`,
   `std/` và `core/` phải tất cả đều có mặt; một bản lưu trữ trước
   các bản phát hành full-SDK (v1.0.0 chỉ mang trình biên dịch)
   sẽ bị từ chối với chỉ dẫn đến một bản mới hơn.
4. **Sắp xếp, sau đó hoán đổi** — mọi thứ được lắp ráp trong một thư mục sắp xếp
   và di chuyển vào vị trí với một lần đổi tên; một lần cài đặt thất bại
   không bao giờ chạm đến một lần cài đặt đang hoạt động.
5. **Chạy cổng chấp nhận của chính nó** — từ một thư mục trung lập,
   thông qua trình khởi động đã cài đặt, nó biên dịch một chương trình import
   `std.result`, và trình định dạng định dạng chương trình đó hai lần (lần thứ hai
   phải bằng lần đầu — định luật đẳng thức của trình định dạng).
   Biên dịch Halis sang C không cần bộ công cụ C, do đó
   cổng này chạy trên các máy không có trình biên dịch nào cả; khi có trình biên dịch
   hiện diện, chương trình smoke cũng được liên kết và chạy.

Trình cài đặt không bao giờ tự mình leo thang. Nếu prefix không thể ghi được,
nó dừng lại và nói rõ — chạy nó dưới `sudo`, hoặc chỉ định
`--prefix` đến một nơi bạn sở hữu.

## Tùy chọn

```text
./install.sh [options]
```

| Tùy chọn | Ý nghĩa |
|--------|---------|
| `--prefix DIR` | Cài đặt dưới DIR (mặc định: `/usr/local` khi có thể ghi, nếu không thì `~/.local`) |
| `--ref TAG` | Cài đặt tag bản phát hành này (`v1.0.3`), không phải bản mới nhất. Chỉ tag — branches và commits là bản xây dựng từ nguồn |
| `--no-wrapper` | Cài đặt trình biên dịch trần không có trình khởi động — xem [dưới đây](#how-stdcore-imports-resolve) về cái giá phải trả |
| `--uninstall` | Loại bỏ chính xác những gì một lần cài đặt đã ghi — không có gì khác |
| `-h`, `--help` | Văn bản sử dụng |

Môi trường: `HALIS_HOME` ghi đè gốc SDK mà trình khởi động neo vào,
cho các lần cài đặt được di chuyển. `HALIS_DIST_SERVER` chỉ định cho trình cài đặt
một mirror phục vụ bố cục bản phát hành (`$BASE/<tag>/<file>`) —
một offline mirror của riêng bạn, hoặc một proxy cache; tổng kiểm tra vẫn phải khớp,
nhưng lưu ý rằng cả bản lưu trữ và tổng kiểm tra đều đến từ mirror,
do đó mirror là quyết định tin cậy mà bạn tự mình đưa ra.

Chạy từ bên trong một checkout, script vẫn cài đặt các binary bản phát hành —
xây dựng cây tại chỗ là việc của `make bootstrap`,
không phải của trình cài đặt. Trình cài đặt nói rõ điều đó khi nó nhận ra.

## Ghi chú nền tảng

### Linux

Hoạt động trên x86_64 và aarch64, bất kỳ phân phối nào: các binary là tĩnh,
thư viện là nguồn. Không cần cài đặt gì ngoài curl và coreutils — trên một hình ảnh
thực sự tối thiểu, điều đó có nghĩa là:

```bash
apk add curl coreutils        # Alpine
apt-get install -y curl       # Debian, Ubuntu
dnf install -y curl           # Fedora, RHEL
```

sau đó là câu lệnh một dòng. Host 32-bit x86 và riscv64 không có bản lưu trữ được biên dịch sẵn —
xem [xây dựng từ một clone](#building-from-a-clone).

### macOS

Cả Apple silicon và Intel, macOS 11 và trở lên, trực tiếp từ câu lệnh một dòng —
`curl`, `tar` và `shasum` đều được đóng gói với hệ thống. Nếu
`~/.local` trở thành prefix (không có `/usr/local` có thể ghi),
thêm `~/.local/bin` vào `PATH` như trình cài đặt gợi ý.

### Windows

Ba tuyến đường được hỗ trợ, theo thứ tự đề xuất:

**Git Bash (đơn giản nhất).** Git for Windows mang mọi thứ trình cài đặt cần — sh, curl, tar, sha256sum —
và `tar` của Windows 10 chính nó xử lý việc trích xuất `.zip` ngay cả khi `unzip` vắng mặt.
Mở Git Bash và chạy câu lệnh một dòng không đổi.

**MSYS2 (shell POSIX đầy đủ).** Các binary bản phát hành được xây dựng với MinGW-w64 gcc —
cùng bộ công cụ mà MSYS2 sử dụng.

```bash
# MSYS2 MINGW64 shell (x86_64) or CLANGARM64 (aarch64):
pacman -S --needed curl
curl -fsSL https://raw.githubusercontent.com/mhieuhonda/halis-lang/main/install.sh | sh
```

`hlc` trên `$PATH` là trình khởi động (một shell script); trình biên dịch
chính là `hlc.exe`, và cả hai đều chạy từ bất kỳ prompt MSYS2 / Git Bash nào.

**WSL2 (Linux bên trong Windows).** Bên trong distro, Halis cài đặt
y hệt như trên Linux — cùng câu lệnh một dòng, binary Linux, hệ thống tệp Linux.
Các chương trình của bạn được xây dựng thành binary Linux.

```powershell
wsl --install -d Ubuntu
# then, inside Ubuntu:
sudo apt-get install -y curl
curl -fsSL https://raw.githubusercontent.com/mhieuhonda/halis-lang/main/install.sh | sh
```

**PowerShell, không có shell nào cả.** Tải xuống `windows-x86_64.zip`
(hoặc `-aarch64.zip`) từ trang phát hành, xác minh nó với `SHA256SUMS`,
và trích nó bất cứ đâu. Thêm thư mục `bin` vào `PATH` để có `hlc.exe` và `hlfmt.exe`.
Điểm đặc biệt là việc giải quyết import: `hlc` tìm `std/` thông qua các thư mục của tệp nhập
và thư mục gọi, do đó hoặc chạy nó từ thư mục đã trích (`cd halis-v1.0.3; .\bin\hlc.exe C:\proj\hello.hls C:\proj\hello.c`),
hoặc đóng gói `std/` và `core/` vào dự án của bạn — cả hai đều được tài liệu hóa trong
[cách import được giải quyết](#how-stdcore-imports-resolve). Để có trải nghiệm đầy đủ,
sử dụng Git Bash hoặc MSYS2 và trình cài đặt, thiết lập tất cả những điều này.

### FreeBSD, và mọi thứ khác không được liệt kê

Không có bản lưu trữ được biên dịch sẵn cho FreeBSD (hoặc máy chủ 32-bit x86, hoặc riscv64). Đường dẫn nguồn ngắn và hệ thống cơ bản hầu như đã có nó — `clang` đi kèm với FreeBSD, nhưng GNU make thì không:

```bash
sudo pkg install -y gmake curl git
git clone https://github.com/mhieuhonda/halis-lang.git
cd halis-lang
gmake bootstrap && gmake bin/hlfmt
```

Xem [xây dựng từ một bản sao](#building-from-a-clone) để hướng dẫn chi tiết.

### Containers

Dòng lệnh đơn hoạt động trong bất kỳ hình ảnh nào có curl và coreutils — không cần build-essential, không cần lớp công cụ:

```dockerfile
FROM debian:bookworm-slim
RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl coreutils \
 && rm -rf /var/lib/apt/lists/*
RUN curl -fsSL \
      https://raw.githubusercontent.com/mhieuhonda/halis-lang/main/install.sh \
      | sh
```

Ghim phiên bản để có hình ảnh có thể tái tạo — trình cài đặt đặt tên tag, và checksum ghim các byte:

```dockerfile
RUN curl -fsSL \
      https://raw.githubusercontent.com/mhieuhonda/halis-lang/main/install.sh \
      | sh -s -- --ref v1.0.3
```

## Xác minh cài đặt

Trình cài đặt đã biên dịch và định dạng một chương trình `std.result` trước khi báo cáo thành công — nhưng để kiểm tra thủ công, từ bất kỳ thư mục nào:

```bash
cat > hello.hls <<'EOF'
import "std.result"

fn main() -> int uses IO {
    let r: Result[int, str] = Result.Ok(42)
    println("Hello, Halis! " + result_unwrap_or(r, 0).to_str())
    return 0
}
EOF

hlc hello.hls hello.c
cc -o hello hello.c -lm -pthread
./hello        # Hello, Halis! 42
```

Phiên bản đã cài đặt được ghi trong `$PREFIX/share/halis/VERSION`.
(`hlc` hiện chưa có cờ `--version` — tệp này là bản ghi.)

## Cách std./core. import được giải quyết

Đây là phần duy nhất của Halis đã cài đặt đáng để hiểu, vì vậy nó được viết ra thay vì bị ẩn.

Trình biên dịch giải quyết `import "std.*"` và `import "core.*"` bằng cách đi qua **thư mục của tệp entry, sau đó bốn thư mục phía trên nó, sau đó là thư mục gọi nó**. Nó không có đường dẫn thư viện được cấu hình — bên trong một bản checkout điều đó chính xác, và bên ngoài một bản checkout nó có nghĩa là trình biên dịch trần không thể thấy thư viện.

Trình khởi chạy mà trình cài đặt đặt tại `$PREFIX/bin/hlc` lấp đầy khoảng trống đó:

- Nếu lời gọi đã có thể thấy `std/` hoặc `core/` (một bản checkout, một dự án được vendored), nó hoàn toàn nhường chỗ — trình biên dịch chạy chính xác như được gọi, và thư viện của bạn thắng.
- Nếu không, nó viết lại các đối số chứa đường dẫn thành dạng tuyệt đối và neo lại thư mục gọi trên SDK đã cài đặt, để `import "std.result"` có thể được giải quyết từ bất kỳ đâu. Đường dẫn đầu vào và đầu ra tương đối giữ nguyên ý nghĩa; không có gì khác di chuyển.

Để thay vào đó vendored thư viện vào một dự án — cách có thể tái tạo, ghim chính xác các nguồn mà chương trình của bạn xây dựng:

```bash
ln -s /usr/local/share/halis/std  ~/myproject/std
ln -s /usr/local/share/halis/core ~/myproject/core
# or copy them, for a hermetic tree:
cp -R /usr/local/share/halis/std  ~/myproject/std
cp -R /usr/local/share/halis/core ~/myproject/core
```

`--no-wrapper` cài đặt trình biên dịch không có trình khởi chạy. Import sau đó chỉ được giải quyết dựa trên tệp entry và thư mục gọi — hữu ích bên trong một bản checkout hoặc với thư viện được vendored, và trình cài đặt sẽ nói rõ điều đó khi bạn chọn nó.

## Cài đặt thủ công

Trình cài đặt để tiện lợi, không phải là nghi thức. Để đặt một bản phát hành bằng tay:

1. Tải xuống bản lưu trữ cho nền tảng của bạn và `SHA256SUMS` từ
   [trang phát hành](https://github.com/mhieuhonda/halis-lang/releases).
2. Xác minh: `sha256sum --check SHA256SUMS` (hoặc `shasum -a 256
   --check SHA256SUMS` trên macOS).
3. Giải nén nó nơi bạn muốn SDK — bản lưu trữ là một thư mục duy nhất
   chứa `bin/`, `std/`, `core/`, `examples/`, `LICENSE`,
   `README.md` và `VERSION`.
4. Đặt `bin` trên `PATH` — và chú ý [cách import được giải quyết](#how-stdcore-imports-resolve):
   hoặc chạy `hlc` với thư mục gốc SDK làm thư mục gọi, hoặc
   vendored `std/` và `core/` bên cạnh chương trình của bạn, hoặc sao chép
   thủ thuật trình khởi chạy ra khỏi `install.sh` (nó là một script tự chứa,
   và nó được viết để đọc).

## Nâng cấp và gỡ cài đặt

Cùng một lệnh nâng cấp: trình cài đặt chuẩn bị SDK mới và thay thế
nó bằng một lần đổi tên, thay thế bản cài đặt trước. Không có gì khác
trong prefix bị chạm đến.

```bash
curl -fsSL https://raw.githubusercontent.com/mhieuhonda/halis-lang/main/install.sh | sh
./install.sh --ref v1.1.0        # a specific line
```

Gỡ cài đặt loại bỏ chính xác những gì bản cài đặt đã ghi lại — các mục
trong `$PREFIX/bin` và thư mục SDK — và từ chối chạm vào bất cứ thứ gì khác:

```bash
./install.sh --uninstall
./install.sh --uninstall --prefix DIR    # if you chose a prefix
```

## Xây dựng từ một bản sao

Người đóng góp — và bất kỳ ai trên nền tảng không có bản lưu trữ đã biên dịch sẵn —
làm việc từ nguồn, và bản checkout là nguồn sự thật:

```bash
git clone https://github.com/mhieuhonda/halis-lang.git
cd halis-lang
make bootstrap          # ~20 s: cc compiles the committed C snapshot, HLS takes over
make bin/hlfmt          # the formatter, compiled by the fresh hlc
make run F=examples/hello.hls
bin/hlc run examples/hello.hls   # the same, as one command
make test               # the full suite (this one needs python3)
```

Các quy tắc bootstrap, kỷ luật snapshot và quy ước commit
sống trong [CONTRIBUTING.md](CONTRIBUTING.md). Trên FreeBSD,
thay thế `gmake` cho `make` (`pkg install gmake`).

Xây dựng từ nguồn cũng là cách bạn có được các phần mà bản nhị phân phát hành
cố tình loại bỏ — xem phần tiếp theo.

## Các phần tùy chọn

**TLS trong thư viện chuẩn.** `net_tls_get` (TLS tích hợp đằng sau `std.net`)
chỉ biên dịch khi các tệp phát triển của libcurl có mặt tại thời điểm build.
Bản nhị phân phát hành được build không có nó — cố tình, để mọi nền tảng hoạt động giống hệt nhau —
vì vậy tích hợp sẽ panic với thông báo rõ ràng "built without libcurl";
mọi thứ khác (TCP/UDP/DNS) hoạt động. Để có nó, build từ nguồn với `libcurl4-openssl-dev` (Debian/Ubuntu),
`libcurl-devel` (Fedora) hoặc `curl` (Homebrew) được cài đặt trước khi chạy `make bootstrap`.

**Công cụ lab Python.** Máy chủ ngôn ngữ, bộ gỡ lỗi thích ứng, REPL, bộ kiểm tra mã, trình chạy kiểm tra
và trình quản lý gói là các chương trình Python trong một bản checkout (`python3 tools/hls-lsp.py`, ...).
Chúng là công cụ lab, cố tình nằm ngoài đường dẫn cài đặt; chạy chúng từ một bản clone với `python3` 3.8+.
Các thành phần bản địa thiết yếu — `hlc`, `hlfmt` — không bao giờ cần nó.

**Hỗ trợ trình soạn thảo.** Mở rộng VS Code nằm trong
[editors/vscode/halis/](../editors/vscode/halis) (LSP, formatter, linter, debugger);
các tệp cú pháp và plugin Neovim trong
[editors/neovim/](../editors/neovim). Sao chép chúng từ một bản clone.

**Bare metal.** Công việc freestanding (`#![freestanding]`, `--target x86_64-unknown-none`, tệp link tùy chỉnh)
được thực hiện từ một bản clone — cây thư mục chứa `targets/`, máy móc linker-script và các cổng chấp nhận
mà một SDK đã cài đặt không có.

## Khắc phục sự cố

| Triệu chứng | Nguyên nhân và cách khắc phục |
|---------|---------------|
| `hlc: command not found` | `$PREFIX/bin` không có trên `PATH`. Đối với cài đặt `~/.local`: `export PATH="$HOME/.local/bin:$PATH"` trong profile shell. |
| `error: module not found: std.…` | Trình biên dịch chạy không có launcher và không có thư viện trong tầm tay. Hoạt động một cài đặt `--no-wrapper` (vendor `std/` và `core/`, hoặc cài đặt lại không có cờ), hoặc một `std/` vendor một phần che lấp SDK — module bị thiếu được đặt tên trong lỗi. |
| `no prebuilt toolchain for …` | Nền tảng của bạn nằm ngoài tập bản phát hành (linux/macos/windows trên x86_64/aarch64). [Build từ một bản clone](#building-from-a-clone). |
| `checksum mismatch` | Tải xuống bị hỏng hoặc gương bị lỗi. Chạy lại; nếu nó tiếp diễn, [báo cáo nó](SECURITY.md). |
| `the vX.Y.Z archive lacks std/` | Bản phát hành này có trước các bản lưu trữ SDK đầy đủ — v1.0.0 chỉ vận chuyển trình biên dịch. Cài đặt một bản phát hành sau: `--ref v1.0.3` hoặc mới hơn, hoặc bản mới nhất. |
| `SHA256SUMS does not name …` | Bản phát hành không mang bản lưu trữ cho nền tảng của bạn, hoặc `HALIS_DIST_SERVER` trỏ đến một gương với bố cục khác. Chọn một `--ref` khác, hoặc bỏ gương đi. |
| `the installed compiler did not compile the smoke program` | Nhị phân từ chối chạy trên máy này — kiến trúc sai là nghi phạm thông thường. Kiểm tra `uname -m` với bản lưu trữ bạn đã cài đặt; báo cáo mọi thứ khác. |
| `$PREFIX is not writable` | Chạy dưới `sudo`, hoặc chuyển `--prefix DIR` mà bạn sở hữu (dòng mặc định đã fallback đến `~/.local` cho người dùng không root). |
| `net_tls_get` panics with "built without libcurl" | Kết quả mong đợi với bản nhị phân phát hành. Build từ nguồn với gói phát triển của libcurl có mặt (xem [các phần tùy chọn](#optional-pieces)) để kích hoạt nó. |
| could not determine the latest release | GitHub API không xác thực bị giới hạn tốc độ. Chuyển `--ref` để đặt tên phiên bản một cách rõ ràng. |
| could not fetch SHA256SUMS for … / could not fetch … | Tag không phải là tag phát hành, mạng bị ngắt, hoặc `HALIS_DIST_SERVER` trỏ đến một gương không phục vụ bố cục phát hành. Kiểm tra tag, thử lại, và lưu ý proxy — `curl` tuân thủ `http_proxy`/`https_proxy`. |

## Ghi chú về bảo mật

- Mọi tải đi đều đi qua HTTPS; trình cài đặt chỉ truy xuất từ
  `github.com` dưới tên của kho lưu trữ này, hoặc từ một mirror bạn
  đã chọn rõ ràng với `HALIS_DIST_SERVER`.
- Tổng kiểm tra là cổng. SHA-256 của kho lưu trữ phải khớp với
  `SHA256SUMS` của chính bản phát hành trước khi bất cứ thứ gì được giải nén — và vì
  kho lưu trữ và tổng kiểm tra thường đi cùng nhau từ
  GitHub, bản ghi của đường ống phát hành là thứ bạn đang kiểm tra
  lại, không phải một lời hứa từ đường truyền.
- Các thẻ Git có thể, về nguyên tắc, được trỏ lại. Để cài đặt được ghim lại, có thể kiểm toán,
  hãy đọc bản ghi phát hành trong [RELEASES.md](RELEASES.md)
  cùng với thẻ bạn cài đặt, và ưu tiên các dòng LTS cho bất cứ thứ gì có
  thời gian tồn tại lâu dài ([chính sách LTS](LTS.md) quy định các khoảng thời gian hỗ trợ).
- Trình cài đặt ghi lại mọi đường dẫn nó tạo ra trong
  `$PREFIX/share/halis/.manifest`, và `--uninstall` từ chối
  xóa bất cứ thứ gì không được liệt kê ở đó. Nó tự mình không bao giờ nâng cao đặc quyền.

Để báo cáo một lỗ hổng bảo mật, hãy xem [SECURITY.md](SECURITY.md).
