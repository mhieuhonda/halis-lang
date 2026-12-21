<p align="center">
  <img src="../docs/halis-logo.jpg" alt="Halis" width="144">
</p>

<h1 align="center">Halis</h1>

Halis là ngôn ngữ biên dịch có kiểm tra số học, khai báo hiệu ứng tường minh và trình biên dịch viết bằng chính Halis. Backend mặc định sinh mã C để GCC hoặc Clang tạo chương trình chạy trực tiếp trên máy. Halis không dùng bộ gom rác.

[Cài đặt](installation.md) · [Đặc tả](SPEC.md) · [Ví dụ](../examples/) · [English](../README.md)

## Chạy chương trình đầu tiên

Từ cây mã nguồn, với GNU Make và GCC hoặc Clang:

```sh
git clone https://github.com/mhieuhonda/halis-lang.git
cd halis-lang
make bootstrap
make run F=examples/hello.hls
```

Dòng kết quả đầu tiên là `Hello, Halis!`. Nếu không muốn tự biên dịch `hlc`, hãy [cài SDK có sẵn](installation.md#cài-bản-phát-hành). Khi đóng gói chương trình Halis thành tệp thực thi, bạn vẫn cần trình biên dịch C.

## Đọc hiệu ứng ngay ở chữ ký hàm

```hls
fn square(n: int) -> int {
    return n * n
}

fn main() -> int uses IO {
    println(square(7).to_str())
    return 0
}
```

`square` không khai báo hiệu ứng. `main` cần `uses IO` vì gọi `println`; bỏ `uses IO` thì lời gọi bị từ chối. Trình biên dịch theo dõi hiệu ứng qua các lời gọi hàm. `hlc --audit` cho thấy cả nhóm hiệu ứng được khai báo và các hiệu ứng thực sự được suy ra.

Phép tính số nguyên và truy cập theo chỉ số đều được kiểm tra. Trình kiểm tra kiểu theo dõi quyền sở hữu và thao tác chuyển giá trị; `clone()` tạo bản sao tường minh. Dữ liệu có kiểu `tainted` phải được xử lý trước khi truyền vào các thao tác dành riêng cho dữ liệu tin cậy. Xem quy tắc trong [đặc tả](SPEC.md) và giới hạn trong [chính sách bảo mật](SECURITY.md).

## Các lệnh thường dùng

| Việc cần làm | Lệnh |
| --- | --- |
| Biên dịch và chạy từ cây mã nguồn | `make run F=examples/hello.hls` |
| Chạy với đối số | `bin/hlc run app.hls -- arg1 arg2` |
| Sinh mã C để biên dịch riêng | `bin/hlc app.hls app.c` |
| In LLVM IR từ cây mã nguồn | `make emit-llvm F=app.hls` |
| Xem hiệu ứng và luồng dữ liệu taint | `bin/hlc --audit app.hls` |
| Xem quyết định tối ưu | `bin/hlc --opt-stats app.hls app.c` |
| Định dạng và lint | `make bin/hlfmt bin/hllint`, sau đó chạy `bin/hlfmt -w app.hls` và `bin/hllint app.hls` |

Bắt đầu từ [`examples/`](../examples/). Thư viện ứng dụng nằm trong [`std/`](../std/); mã dành cho môi trường freestanding nằm trong [`core/`](../core/). Nếu dùng VS Code, xem [hướng dẫn thiết lập](editors/vscode/halis/README.md).

## Trình biên dịch tự dựng như thế nào?

`make bootstrap` dùng trình biên dịch C của hệ thống để dựng `snapshot/hlc.c`, rồi dùng `hlc` vừa dựng để dịch `src/hlc.hls` ngược ra C. Hai tệp C phải giống nhau từng byte. Bản snapshot được sinh từ mã nguồn và lưu sẵn trong repo để việc dựng không cần một bản `hlc` cài trước.

Nếu muốn sửa trình biên dịch, đọc [hướng dẫn đóng góp](CONTRIBUTING.md). Nếu muốn đo hiệu năng, xem [hướng dẫn benchmark](benchmarks/README.md) để tách thời gian chạy, thời gian biên dịch, kích thước tệp và bộ nhớ.

## Bản phát hành

Tải chương trình đã biên dịch trên [GitHub Releases](https://github.com/mhieuhonda/halis-lang/releases) và tra lịch sử ở [RELEASES.md](RELEASES.md). `release/1.0` là nhánh hỗ trợ dài hạn; thời hạn nằm trong [chính sách LTS](LTS.md). Người bảo trì dùng `hls-lts status` để xem trạng thái hỗ trợ và `make release-acceptance` để kiểm tra bản phát hành.

Halis dùng [giấy phép MIT](../LICENSE). Xem thêm tại [mục lục tài liệu tiếng Việt](index.md).
