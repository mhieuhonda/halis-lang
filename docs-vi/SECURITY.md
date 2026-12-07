# Chính sách bảo mật — Halis (HLS)

> **Bản gốc tiếng Anh:** [`../SECURITY.md`](../SECURITY.md).

## Cửa sổ hỗ trợ

Mỗi dòng LTS được **3 năm hỗ trợ sửa lỗi** và **5 năm hỗ trợ bảo mật**, được tính từ ngày bản phát hành cơ bản được cắt ra. Hai năm cuối chỉ dành cho bảo mật: sau kỷ niệm thứ ba, một sửa lỗi thông thường sẽ bị từ chối trên dòng đó, và sau năm thứ năm, dòng đó sẽ bị loại bỏ và không nhận bất cứ thứ gì. Chính sách đầy đủ — các giai đoạn, lịch trình, những gì khiến một sửa lỗi trở thành sửa lỗi bảo mật, những gì công cụ từ chối — được công bố trong [LTS.md](LTS.md) và được tạo ra từ các hằng số mà các cổng `hls-lts` thực thi, được tính toán lại trong mỗi lần chạy (`make lts-policy-verify`). Một sửa lỗi bảo mật dành để backport mang theo một trailer `Security: <reason>` trong thông điệp commit; việc kiểm toán đánh giá lịch sử của mỗi dòng theo ngày mỗi commit được cập nhật.

Dòng hiện tại là `release/1.0` (cơ sở `v1.0.0`, cắt ngày 2026-10-29): sửa lỗi đến ngày 2029-10-29, sửa lỗi bảo mật đến ngày 2031-10-29.

## Mô hình bảo mật

Halis được thiết kế sao cho an toàn là trạng thái mặc định, ở bốn lớp.

### Lớp 1 — Thời gian biên dịch

- **Hệ thống hiệu ứng.** Một hàm không có mệnh đề `uses` được đảm bảo không thể thực hiện bất kỳ I/O nào — console, file, clock, đối số dòng lệnh, thoát quá trình, DNS, ngẫu nhiên, tiến trình con, đồng thời. Chín hiệu ứng (`IO`, `Fs`, `Clock`, `Args`, `Exit`, `Net`, `Rand`, `Proc`, `Conc`) được khai báo và xác minh riêng lẻ qua đồ thị gọi; phân tích là một điểm cố định trên đồ thị gọi tĩnh, do đó các lời gọi gián tiếp không thoát ra khỏi nó. (`uses IO` là một blanket alias tương thích ngược chỉ cho gia đình IO.)
- **Theo dõi taint.** Một giá trị được đóng gói dưới dạng `tainted[T]` không thể đạt đến sink (`print`, `println`, `read_file`, `write_file`, `file_exists`, `exit`, `net_lookup`, `proc_exec`) tại thời điểm biên dịch. Đối số dòng lệnh đến với taint thông qua `tainted_args()`; nội dung file và stdin đến với taint thông qua `read_file_tainted()` / `read_line()`. Giá trị phải đi qua `std.sanitize` hoặc một `taint_unwrap()` rõ ràng trước.
- **Tính thuần khiết rõ ràng.** `fn f(...) pure` khai báo tính thuần khiết; bộ kiểm tra thực thi nó một cách truyền và đặt tên cạnh chứng minh khi vi phạm.
- **Kiểu tĩnh tuyệt đối.** Không có ép kiểu ngầm, không có suy luận lỏng lẻo, không có che bóng, điều kiện phải là `bool`, mọi binding có kiểu khai báo.
- **Không có null, không có biến chưa khởi tạo.** Mọi biến được gán tại thời điểm khai báo.
- **Quyền sở hữu.** Sử dụng sau khi move là lỗi biên dịch; `drop`, `clone` và `take` làm cho việc chuyển giao quyền sở hữu rõ ràng.

### Lớp 2 — Thời gian chạy

- Số học `int` 64-bit với kiểm tra tràn trên `+ - * / %` và phủ định đơn vị.
- Truy cập mảng và chuỗi được kiểm tra giới hạn; chia cho số không dừng an toàn.
- Lỗi thời gian chạy là `panic` được kiểm soát — mã thoát 101, không có hành vi không xác định, không có hỏng hóc im lặng.

### Lớp 3 — Cấu trúc

- **Không có GC, không có free thủ công.** Runtime được tạo ra là đếm tham chiếu với retain/release chính xác tại thời điểm thoát phạm vi; bộ kiểm tra stress bộ nhớ xác minh một RSS phẳng dưới giới hạn không gian địa chỉ 256 MB.
- **Data races là không thể về mặt cấu trúc.** Tập quy tắc Send cộng với quy tắc ranh giới quyền sở hữu — chia sẻ một biến với một tác vụ bên ngoài kênh là lỗi biên dịch — từ chối mọi data race một cách tĩnh.
- **Trình biên dịch bị giới hạn.** Trình biên dịch không đọc và không ghi gì ngoài các file đầu vào và đầu ra được đặt tên. `--sandbox DIR` giới hạn các file builtin của DIR và từ chối các khối `extern "C"` và chương trình `uses Proc` — cả hai đều có thể thoát khỏi sandbox.

### Lớp 4 — Kiểm toán

- `hlc --audit` (và trình thông dịch lab tương đương) in cây capability và effect của mọi hàm — khai báo so với tính toán, OK hoặc VIOLATION được đặt tên cho mỗi hàm — cộng với phần taint-flow: những hàm nào đạt đến mỗi nguồn taint và mỗi sink.
- `hls-pkg audit` mở rộng cùng một báo cáo trên toàn bộ cây phụ thuộc; lockfile đóng bề mặt effect của mọi phụ thuộc, và `hls-pkg verify` kiểm tra lại các digest nội dung.
- Sổ đảm bảo tính đúng đắn (`make guarantee-report`) cố định mười lăm đảm bảo với điểm neo thực thi và các probe tiêu cực, và đồng thời là tài liệu phạm vi bounty lỗi.
- Package đã ký (minisign/ed25519), một log minh bạch được nối chuỗi SHA-256 với giao thức gossip, SBOM theo bản phát hành (CycloneDX + SPDX) và xác dựng có thể tái tạo đóng chuỗi cung ứng.

## Giới hạn trung thực

Những gì Halis **chưa** bảo vệ:

- **FFI tin header.** `extern "C"` là sound nhưng một extern khai báo sai (khẳng định `int` cho một hàm trả về `char*`) không được kiểm tra. `hlbindgen` giảm thiểu điều này bằng cách tạo ra khối từ header C với kiểm tra kích thước ABI `_Static_assert`.
- **Taint là single-label.** `tainted[str, Html]` so với `tainted[str, Sql]` là công việc trong tương lai; ngày nay một sanitisation xóa sạch giá trị cho mọi sink.
- **Đệ quy sâu trên host không có stack guard.** Trên x86-64 Linux có host, tràn stack bản địa là một `panic: stack overflow` sạch (thoát 101). Freestanding, `--no-libc`, các kiến trúc khác và các hệ điều hành khác vẫn lỗi với tín hiệu mặc định của nền tảng. Thuộc tính `#[tail_call]` chuyển các đệ quy cuối được xác minh thành nhảy ở bất kỳ độ sâu nào.
- **Bằng chứng là một mảnh.** Nó lý luận về số học khoảng và các mẫu ngữ pháp; bất cứ thứ gì ngoài mảnh đó vẫn giữ kiểm tra thời gian chạy ngay cả dưới `-O fast`.

Một người dùng đóng gói mọi đầu vào trong `taint_unwrap()` ngay lập tức đánh bại hệ thống taint — đó là một lựa chọn rõ ràng của người dùng, không phải lỗi của toolchain.

## Báo cáo lỗ hổng

Phát hiện lỗi khiến trình thông dịch và bản dựng bản địa không thống nhất, phát ra C không an toàn, hoặc bypass hệ thống taint hoặc effect? Đó là một lỗi nghiêm trọng.

**Kênh ưa thích:** mở một GitHub Security Advisory riêng tư tại <https://github.com/mhieuhonda/halis-lang/security/advisories/new>.
Báo cáo giữ riêng tư cho đến khi một sửa lỗi được công bố. Vui lòng không mở một vấn đề công khai cho các báo cáo bảo mật.

- **Xác nhận:** trong vòng 48 giờ.
- **Công bố phối hợp:** một cửa sổ 90 ngày. Chúng tôi công bố sửa lỗi và một CVE (nếu áp dụng) trong cửa sổ, và yêu cầu người báo cáo đợi cho đến khi sửa lỗi được công bố trước khi công bố công khai.
- **Backports:** một sửa lỗi cho một dòng được hỗ trợ được backport với một trailer `Security: <reason>` và cập nhật trong bản vá tiếp theo của dòng đó.

## Phạm vi

Chính sách này bao gồm chính toolchain — các nguồn trình biên dịch, runtime được tạo ra, bộ kit snapshot và thư viện chuẩn. Chương trình người dùng được quản lý bởi mô hình trên, nhưng các đảm bảo của toolchain chỉ mạnh như các sanitizer người dùng thực sự gọi.
