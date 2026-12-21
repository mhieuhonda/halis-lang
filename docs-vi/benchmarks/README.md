# Đo hiệu năng Halis

[English](../../benchmarks/README.md)

Chọn phép đo theo phần cần thay đổi. Thời gian `hlc` sinh mã, thời gian trình biên dịch C tạo tệp thực thi và thời gian chương trình chạy là ba số đo riêng.

## Chạy benchmark

Từ gốc repo:

```sh
make bootstrap
make bin/hls-bench
bin/hls-bench --native benchmarks/regression_watch.hls
bin/hls-bench --native benchmarks/e2e_watch.hls
```

Bộ regression đo các thao tác nhỏ như vòng lặp số nguyên và cập nhật danh sách. Bộ end-to-end đo tải thực tế hơn, như phân tích JSON, sắp xếp và sàng số nguyên tố. `hls-bench` báo trung vị qua nhiều mẫu. Có thể chạy độc lập các chương trình như [`sieve.hls`](../../benchmarks/sieve.hls), [`json_bench.hls`](../../benchmarks/json_bench.hls) và [`conc_bench.hls`](../../benchmarks/conc_bench.hls) bằng `make run F=benchmarks/sieve.hls` (thay đường dẫn tương ứng).

| Muốn biết | Lệnh |
| --- | --- |
| Chương trình native có chạy chậm hơn không? | `make perf` |
| Biên dịch có lâu hơn không? | `make ctime` |
| Mã C hoặc tệp thực thi có lớn hơn không? | `make size` |
| Bộ nhớ thường trú có tăng theo số vòng lặp không? | `make mem` |

Số liệu cũ và phương pháp đo nằm trong [báo cáo tháng 11/2026](campaign-2026-11.md). Các con số ở đó gắn với commit ghi trong báo cáo.

## Tải thử xử lý văn bản

[`text_spans.hls`](../../benchmarks/text_spans.hls) đo chi phí cấp phát khi xử lý JSON và CSV. Mỗi lượt đo đọc hoặc ghi 1.500 giá trị có đoạn văn bản dài, xen dấu nháy hoặc xuống dòng. Bài thử `repeat` tạo chuỗi 200.000 byte 64 lần. Chép cùng tệp benchmark sang cả hai cây mã nguồn rồi biên dịch riêng từng bản:

```sh
bin/hlc benchmarks/text_spans.hls bin/text_spans.c
cc -O2 -o bin/text_spans bin/text_spans.c -lm -pthread
bin/text_spans json-decode
```

Đợt đo tháng 12/2026 so với `b1cc48c` trên Windows Server x64 (Xeon Platinum 8171M, MinGW GCC 16.2). Bảng ghi trung vị của chín lượt chạy luân phiên, gồm cả thời gian mở tiến trình:

| Tải thử | Trước | Sau |
| --- | ---: | ---: |
| Đọc JSON | 1.767 ms | 56 ms |
| Ghi JSON | 1.675 ms | 45 ms |
| Đọc CSV | 2.432 ms | 43 ms |
| Ghi CSV | 1.723 ms | 32 ms |
| `str_repeat` | 314 ms | 32 ms |

Kết quả kiểm tra đầu ra khớp ở mọi cặp. Đây là số đo cho dữ liệu có trường văn bản dài; mức chênh lệch sẽ khác với dữ liệu ngắn hoặc có nhiều ký tự thoát.

## So sánh hai phiên bản

Dựng hai bản bằng cùng trình biên dịch, cờ tối ưu, tập lệnh đích và dữ liệu thử. Đối chiếu kết quả chương trình trước. Đo thời gian chạy riêng với thời gian biên dịch, luân phiên thứ tự chạy hai bản và ghi trung vị cùng số mẫu. Kèm dữ liệu đầu vào và thông tin máy để phép đo có thể chạy lại.
