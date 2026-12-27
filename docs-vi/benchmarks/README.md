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

### Đọc JSON từ luồng và tách chuỗi

Chạy `bin/text_spans json-stream` để đọc 1.500 chuỗi JSON dài có ký tự thoát bằng `JsonReader`. Chạy `bin/text_spans split` để tách một chuỗi khoảng 66 KB theo `::` 1.500 lần. So với `eb86f1a` trên Windows Server x64 (Xeon Platinum 8171M, MinGW GCC 16.2, `-O2`), trung vị của 11 lượt chạy luân phiên, tính cả thời gian khởi động tiến trình, là:

| Tải thử | Trước | Sau |
| --- | ---: | ---: |
| `json-stream` | 1.541 ms | 74 ms |
| `split` | 467 ms | 115 ms |

Hai bản cho cùng kết quả kiểm tra đầu ra. Số đo `split` áp dụng cho chuỗi dài có dấu phân cách thưa.

### Đổi hoa/thường ASCII và đếm chuỗi con

[`scan.hls`](../../benchmarks/strings/scan.hls) chạy mỗi tải thử 128 lần trên chuỗi 32 KiB. Chép tệp sang cả hai cây mã nguồn và chạy `bin/hlc benchmarks/strings/scan.hls bin/str_scan.c`, rồi `cc -O2 -o bin/str_scan bin/str_scan.c -lm -pthread`. Truyền tên tải thử cho `bin/str_scan`.

So với `408c196` trên cùng máy Windows Server x64 và bộ công cụ ở trên, trung vị của 11 lượt chạy luân phiên, tính cả thời gian khởi động, là:

| Tải thử | Trước | Sau |
| --- | ---: | ---: |
| `lower-sparse` (đổi 1 byte mỗi 1.024 byte) | 681 ms | 28 ms |
| `lower-dense` (đổi mọi byte) | 721 ms | 719 ms |
| `upper-unchanged` (đã viết hoa) | 693 ms | 18 ms |
| `count-prefix` (mẫu 129 byte có tiền tố lặp) | 422 ms | 31 ms |
| `count-byte` (mẫu 1 byte) | 432 ms | 12 ms |

Cả năm tải thử đều cho cùng kết quả kiểm tra đầu ra.

## Phân tích cú pháp từ token có sẵn

[`parse_tokens.hls`](../../benchmarks/front_end/parse_tokens.hls) tách token một lần, rồi phân tích cú pháp 100 lần trên cùng dãy token. Chương trình in tổng số nút biểu thức. Chép tệp benchmark sang cả hai cây mã nguồn và dùng cùng một tệp đầu vào cho cả hai bản:

```sh
bin/hlc benchmarks/front_end/parse_tokens.hls bin/parse_tokens.c
cc -O2 -o bin/parse_tokens bin/parse_tokens.c -lm -pthread
bin/parse_tokens /path/to/baseline/src/hlc/runtime.hls
```

Với cùng máy và cách đo ở trên, thời gian phân tích cú pháp giảm từ 2.357 ms xuống 2.307 ms. Cả hai bản đều cho 1.321.500 nút biểu thức. Thời gian sinh toàn bộ mã C cho `src/hlc.hls` chỉ dao động khoảng 1% so với bản gốc qua hai đợt đo; bài thử parser chỉ đo một phần của quy trình đó.

## Sắp xếp số nguyên

Biên dịch [`sort_int.hls`](../../benchmarks/collections/sort_int.hls) ở cả hai cây mã nguồn:

```sh
bin/hlc benchmarks/collections/sort_int.hls bin/sort_int.c
cc -O2 -o bin/sort_int bin/sort_int.c -lm -pthread
bin/sort_int ordered
```

Bài thử sắp xếp 16.385 số nguyên 96 lần. Riêng `small-random` sắp xếp 512 số nguyên 3.072 lần. Với `nearly-ordered`, chỉ phần tử cuối cùng bị lệch thứ tự. So với `e0d11ee` trên cùng máy Windows Server x64 và MinGW GCC 16.2 (`-O2`), trung vị của 11 lượt chạy luân phiên, tính cả thời gian khởi động, là:

| Tải thử | Trước | Sau |
| --- | ---: | ---: |
| `ordered` | 149 ms | 29 ms |
| `nearly-ordered` | 156 ms | 148 ms |
| `random` | 291 ms | 289 ms |
| `small-random` | 143 ms | 117 ms |

Kết quả kiểm tra đầu ra khớp giữa hai bản.

Hai tải thử `full-width` và `cutoff-full-width` dùng số nguyên có dấu trên toàn dải 64 bit. `cutoff-full-width` sắp xếp 4.096 số 384 lần; đây là kích thước mà thư viện chuẩn bắt đầu dùng radix sort.

So với `2c39c83`, bảng dưới ghi trung vị của 11 lượt chạy xen kẽ với cùng bộ công cụ trên Windows. Kết quả kiểm tra đầu ra khớp giữa hai bản.

| Tải thử | Trước radix sort | Sau |
| --- | ---: | ---: |
| `ordered` | 30 ms | 30 ms |
| `nearly-ordered` | 144 ms | 85 ms |
| `random` | 310 ms | 100 ms |
| `small-random` | 136 ms | 122 ms |
| `full-width` | 291 ms | 133 ms |
| `cutoff-full-width` | 209 ms | 89 ms |

## Truy cập danh sách có kiểm tra biên

Biên dịch [`sieve.hls`](../../benchmarks/sieve.hls) ở cả hai cây mã nguồn và chạy cùng tải thử:

```sh
bin/hlc benchmarks/sieve.hls bin/sieve.c
cc -O3 -o bin/sieve bin/sieve.c -lm -pthread
bin/sieve 5000000 20
```

Trên Windows Server x64 (Xeon Platinum 8171M, MinGW GCC 16.2), trung vị của 11 lượt chạy xen kẽ giảm từ 1.146 ms ở `2fe8b7e` xuống 1.017 ms. Cả hai bản đều cho tổng kiểm tra `6970260`. Bài sàng đo đường đọc và ghi `list[bool]` có kiểm tra biên.

## Đổi hoa/thường ASCII trên đầu vào dày

Build [`scan.hls`](../../benchmarks/strings/scan.hls) ở cả hai bản như phần trên. Trên `e18c4af`, Linux x86-64 (Intel Xeon, GCC 14.2, `-O2`), trung vị của các lần chạy xen kẽ:

| Workload | Trước | Sau |
| --- | ---: | ---: |
| `lower-dense` | 227 ms | 5.7 ms |
| `lower-sparse` | 4.1 ms | 4.0 ms |
| `upper-unchanged` | 2.3 ms | 2.3 ms |
| `count-prefix` | 9.3 ms | 9.3 ms |
| `count-byte` | 2.3 ms | 2.3 ms |

Checksum khớp ở cả hai bản. Hàm không còn tạo một chuỗi cho mỗi byte đổi: nó dùng lại một chuỗi cho mỗi giá trị byte kết quả, nối vào một bộ đệm duy nhất và phát một đoạn lặp cùng chữ qua `str_repeat`. Với văn bản lẫn lộn mà các byte kề nhau khác nhau, hai bản mất thời gian bằng nhau.

## Bộ mã hóa byte

Build [`codec.hls`](../../benchmarks/strings/codec.hls) ở cả hai bản:

```sh
bin/hlc benchmarks/strings/codec.hls bin/codec.c
cc -O2 -o bin/codec bin/codec.c -lm -pthread
bin/codec base64 4
bin/codec hex 4
```

Workload mã hóa rồi giải mã 1 MiB phủ mọi giá trị byte, bốn vòng. Trên `e18c4af`, cùng máy và toolchain, trung vị của 7 lần chạy xen kẽ:

| Workload | Trước | Sau |
| --- | ---: | ---: |
| `base64` | 546 ms | 229 ms |
| `hex` | 721 ms | 304 ms |

Checksum khớp ở cả hai bản. Encoder và decoder giữ một chuỗi cho mỗi byte kết quả khác nhau (`str_byte_unit`) thay vì gọi `chr` cho từng byte; phần chi phí còn lại là một lần push list cho mỗi byte và lần join cuối.

## Phép lấy dư số nguyên

Biên dịch [`remainder.hls`](../../benchmarks/arithmetic/remainder.hls) ở cả hai cây mã nguồn:

```sh
bin/hlc benchmarks/arithmetic/remainder.hls bin/remainder.c
cc -O3 -o bin/remainder bin/remainder.c -lm -pthread
bin/remainder positive 80000000
bin/remainder mixed 80000000
```

So với `7f9f4e5` trên Windows Server x64 (Xeon Platinum 8171M, MinGW GCC 16.2), trung vị của 11 lượt chạy xen kẽ là:

| Tải thử | Trước | Sau |
| --- | ---: | ---: |
| `positive` (mỗi lượt dùng kết quả không âm của lượt trước) | 284 ms | 258 ms |
| `mixed` (duyệt số bị chia gồm cả âm lẫn dương) | 121 ms | 128 ms |

Kết quả kiểm tra đầu ra khớp. Vòng lặp phụ thuộc vào kết quả trước giảm độ trễ; lượt duyệt dữ liệu trộn dấu chậm hơn trên máy thử. Đợt đo riêng với `-O2` qua chín mẫu cho kết quả 290 → 265 ms với `positive` và 154 → 156 ms với `mixed`.

## So sánh hai phiên bản

Dựng hai bản bằng cùng trình biên dịch, cờ tối ưu, tập lệnh đích và dữ liệu thử. Đối chiếu kết quả chương trình trước. Đo thời gian chạy riêng với thời gian biên dịch, luân phiên thứ tự chạy hai bản và ghi trung vị cùng số mẫu. Kèm dữ liệu đầu vào và thông tin máy để phép đo có thể chạy lại.
