# Cài đặt Halis

[English](../installation.md)

## Cài bản phát hành

Chạy trình cài đặt trong shell POSIX. Gói cài có `hlc`, `hlfmt` và mã nguồn `std/`, `core/`. Trình cài đối chiếu checksum của gói trước khi giải nén và thử biên dịch một chương trình có `import "std.result"` sau khi cài.

```sh
curl -fsSLO https://raw.githubusercontent.com/mhieuhonda/halis-lang/main/install.sh
sh install.sh --prefix "$HOME/.local"
export PATH="$HOME/.local/bin:$PATH"
```

Thêm dòng `PATH` vào cấu hình shell để dùng cho các phiên sau. Muốn cài một phiên bản cụ thể, dùng `sh install.sh --ref v1.0.3 --prefix "$HOME/.local"`. `--ref` nhận tag phát hành. Nếu bỏ `--prefix`, mặc định là `/usr/local` nếu ghi được, nếu không thì dùng `$HOME/.local`.

| Máy đang dùng | Cách cài |
| --- | --- |
| Linux hoặc macOS | Dùng lệnh ở trên. Có gói cho x86-64 và Arm64. Máy cần `curl` hoặc `wget`, công cụ giải nén và `sha256sum` hoặc `shasum`. |
| Windows | Dùng Git Bash hoặc MSYS2 để cài SDK Windows. Nếu dùng WSL, cài SDK Linux bên trong bản phân phối. |
| PowerShell | Tải ZIP Windows và `SHA256SUMS` từ [GitHub Releases](https://github.com/mhieuhonda/halis-lang/releases). Dùng `Get-FileHash -Algorithm SHA256 <archive>` để đối chiếu giá trị, giải nén rồi thêm `bin` vào `PATH`. Khi dùng `std.` hoặc `core.`, hãy biên dịch từ thư mục SDK hoặc chép hai thư mục thư viện vào dự án. |
| Máy không có gói dựng sẵn | [Dựng từ mã nguồn](#dựng-từ-mã-nguồn). Trên FreeBSD, dùng `gmake`. |

Phiên bản đã cài nằm tại `<prefix>/share/halis/VERSION`. Chạy lại trình cài với cùng prefix để nâng cấp. Dùng `sh install.sh --uninstall --prefix "$HOME/.local"` để gỡ bản cài theo tài khoản.

## Biên dịch chương trình

Tạo `hello.hls`:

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

Kết quả là `42`. Trên Windows, thay `cc` bằng `gcc` của MinGW-w64 và chạy `./hello.exe`. Khi `hlc` gọi được trình biên dịch C của máy, có thể dùng `hlc run hello.hls` thay cho ba lệnh trên. Bước cài SDK không cần trình biên dịch C.

## Dựng từ mã nguồn

Cài Git, GNU Make và GCC hoặc Clang. Trên Windows x86-64, dùng shell MINGW64 và cài `mingw-w64-x86_64-gcc`, `make`, `diffutils`.

```sh
git clone https://github.com/mhieuhonda/halis-lang.git
cd halis-lang
make bootstrap
make bin/hlfmt bin/hllint
make run F=examples/hello.hls
```

`make bootstrap` kiểm tra trình biên dịch bằng snapshot C trong repo. Các lệnh kiểm thử nằm ở [hướng dẫn đóng góp](CONTRIBUTING.md). Nếu chương trình gọi `net_tls_get`, cài gói phát triển libcurl rồi dùng `make run F=your-program.hls`. Make tự dò libcurl và thêm cờ khi liên kết chương trình; chương trình liên kết thiếu libcurl không dùng được hàm này.

## Tìm thư viện `std.` và `core.`

Trình biên dịch tìm ở thư mục chứa mã nguồn và các thư mục cha (tổng cộng tối đa năm thư mục), sau đó thử thư mục gốc của repo và thư mục làm việc hiện tại. Launcher của bản cài có thể dùng thư mục SDK làm nơi tìm cuối cùng mà vẫn giữ đúng đường dẫn vào và ra. Nếu cài với `--no-wrapper` hoặc giải nén thủ công, hãy chạy từ thư mục SDK hoặc để `std/` và `core/` trong dự án. Biến `HALIS_HOME` chỉ định gốc SDK cho launcher.

## Khi gặp lỗi

| Hiện tượng | Kiểm tra |
| --- | --- |
| `hlc: command not found` | Kiểm tra `<prefix>/bin` đã có trong `PATH`. |
| `module not found: std.…` | Dùng launcher hoặc đặt thư viện đúng chỗ; kiểm tra dự án có chép thiếu tệp trong `std/` hay không. |
| Không xác định được bản mới nhất | Dùng `--ref` để tránh phụ thuộc vào truy vấn bản mới nhất của GitHub. |
| Không có gói khớp | Kiểm tra kiến trúc máy và danh sách tệp của tag. Một số bản cũ chỉ đóng gói trình biên dịch. |
| Sai checksum | Dừng cài và tải lại gói lẫn tệp checksum từ trang phát hành. Nếu đặt `HALIS_DIST_SERVER`, cả hai tệp đều đến từ mirror đó. |
