# Đóng góp cho Halis

[English](../CONTRIBUTING.md)

## Dựng và kiểm thử

Làm theo [hướng dẫn dựng từ mã nguồn](installation.md#dựng-từ-mã-nguồn), sau đó chạy:

```sh
make bootstrap
make test
```

`make test` chạy tám bộ kiểm thử. Linux là môi trường chuẩn cho bộ đầy đủ, gồm cả các ca freestanding và đối chiếu backend. [Workflow CI](../.github/workflows/ci.yml) ghi các bài kiểm tra nhanh trên macOS và Windows. Muốn chạy riêng một bộ, dùng mục tương ứng, chẳng hạn `make suite-04-optimizers-acceptance`. `make lint` kiểm tra cây mã nguồn; `bin/hllint file.hls` kiểm tra một tệp.

Đặt chương trình chạy được ở `tests/ok/` và chương trình phải bị từ chối ở `tests/fail/`. Khi thêm đường chạy nhanh, kiểm thử cả đường nhanh lẫn đường thường và đối chiếu kết quả hoặc chẩn đoán. Với thay đổi hiệu năng, ghi rõ tải thử, máy, bộ công cụ và số đo trước/sau; xem [hướng dẫn benchmark](benchmarks/README.md).

## Sinh lại snapshot trình biên dịch

Khi thay đổi `src/hlc.hls`, `src/hlc/` hoặc một tệp mà trình biên dịch nạp qua `import`, chạy:

```sh
make snapshot-regen
make bootstrap
make snapshot-verify
```

Commit `snapshot/hlc.c` và `snapshot/MANIFEST.json` cùng thay đổi mã nguồn. Không sửa tay tệp sinh ra. `make snapshot-chain` chạy hai chuỗi bootstrap độc lập; `make snapshot-chain CC2=clang` dùng một trình biên dịch C khác ở chuỗi thứ hai. Trên máy có hỗ trợ, `make snapshot-prove` kiểm tra thêm chuỗi freestanding.

## Tìm mã cần sửa

| Đường dẫn | Nội dung |
| --- | --- |
| `src/hlc/` | Phân tích từ vựng, cú pháp, kiểm tra kiểu và sinh mã |
| `std/`, `core/` | Thư viện chuẩn và các mô-đun freestanding |
| `tools/` | Các công cụ của Halis và trình thực thi Stage-0 |
| `tests/ok/`, `tests/fail/`, `tests/acc/` | Ca chạy được, ca phải báo lỗi và các bộ kiểm thử |
| `Makefile`, `mk/`, `.github/workflows/` | Lệnh dựng, kiểm thử và CI |

Thụt lề bốn dấu cách, đặt hàm và biến theo `snake_case`, kiểu theo `PascalCase`. Ghi rõ hành vi và điều kiện lỗi của hàm công khai. Dùng `Result[T, E]` cho lỗi dự kiến. Viết thư viện chuẩn bằng Halis và chỉ khai báo hiệu ứng thực sự cần. Khi thêm mô-đun, bổ sung ca kiểm thử và ví dụ.

Giữ các kiểm tra tràn số và giới hạn chỉ số trừ khi trình biên dịch chứng minh được chúng dư thừa. Giữ nguyên quy tắc hiệu ứng, quyền sở hữu, taint và kết quả thống nhất giữa trình thông dịch và bản native. API v1.0 đã được đóng băng; nếu cần thay đổi có chủ đích, làm theo quy trình sửa đổi trong [đặc tả](SPEC.md).

## Gửi thay đổi

Với thay đổi lớn, mở issue để thảo luận trước. Tạo nhánh ngắn hạn từ `main`, viết commit gọn và ghi kết quả kiểm thử trong pull request. Ví dụ: `compiler: avoid copying unescaped literals` hoặc `docs: clarify imports outside a checkout`. Giữ lịch sử tuyến tính và đợi CI trước khi hợp nhất.

`release/1.0` chỉ nhận bản vá theo [chính sách LTS](LTS.md). Người bảo trì cập nhật [RELEASES.md](RELEASES.md) trước khi gắn tag. Xem [quy tắc ứng xử](CODE_OF_CONDUCT.md) khi làm việc chung và [chính sách bảo mật](SECURITY.md) nếu cần báo cáo riêng. Đóng góp dùng [giấy phép MIT](../LICENSE).
