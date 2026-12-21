# Đợt đo benchmark tháng 11/2026

> Số liệu lịch sử. Xem [hướng dẫn đo hiện hành](README.md) hoặc [báo cáo gốc](../../benchmarks/campaign-2026-11.md).

Tất cả mọi thứ đo lường Halis, ở một nơi: các bộ benchmark vi mô theo phong cách criterion, các chương trình workload, các bộ theo dõi thời gian biên dịch / kích thước nhị phân / RSS, và bản ghi của một chiến dịch đo lường hoàn chỉnh — ngày, phiên bản, lệnh và mọi con số — để một lần chạy trong tương lai có thể được so sánh với nó, và một hồi quy có thể được đặt tên.

---

## Những gì có ở đây

| Đường dẫn | Loại | Nó đo lường gì | Cách chạy nó |
| --- | --- | --- | --- |
| `regression_watch.hls` | bộ hls-bench | Năm hot shape: vòng lặp số học, tăng trưởng chuỗi, churn danh sách, vòng byte FNV-1a, phân phối enum match. Bộ suite mà perf ledger theo dõi theo mặc định. | `bin/hls-bench --native benchmarks/regression_watch.hls` |
| `e2e_watch.hls` | bộ hls-bench | Sáu algorithm bench: sàng đến 10k, JSON parse của tài liệu 221-byte, base64 cả hai chiều, CRC-32, sắp xếp so sánh được cấp bởi LCG, CSV split/join. | `bin/hls-bench --native benchmarks/e2e_watch.hls` |
| `sieve.hls` | chương trình | Sàng Eratosthenes đến 100,000, tự đếm thời gian của chính nó. | `bin/hlc run benchmarks/sieve.hls` |
| `json_bench.hls` | chương trình | 100 lần parse của payload JSON cố định 221-byte. | `bin/hlc run benchmarks/json_bench.hls` |
| `crypto_bench.hls` | chương trình | FNV-1a 32/64 và CRC-32 trên chuỗi 77-byte, 100 vòng mỗi loại. | `bin/hlc run benchmarks/crypto_bench.hls` |
| `conc_bench.hls` | chương trình | Mở rộng đồng thời kênh: 8 yêu cầu qua 1/2/4 worker, thời gian tường cho mỗi độ rộng. | `bin/hlc run benchmarks/conc_bench.hls` |
| `simd_bench.hls` | chương trình | Tương quan FIR 8-tap, scalar so với bề mặt SIMD, giai đoạn đúng đắn 1M-element cộng với giai đoạn thời lượng trong cache. | `bin/hlc run benchmarks/simd_bench.hls` |
| `ctime_watch/` | bộ theo dõi | Năm workload có hình dạng biên dịch (lexer, parser, generics, effects, codegen) được đo thời gian qua cả hai trình biên dịch. | `make ctime` / `bin/hls-ctime record --instrument native` |
| `size_watch/` | bộ theo dõi | Năm workload có hình kích thước cộng với `hlc_self` (kích thước của chính trình biên dịch), được đo byte chính xác. | `make size` |
| `rss_watch/` | bộ theo dõi | Bốn canary cấp phát (sàn khởi động, tăng trưởng chuỗi, boxed nodes, churn danh sách), resident set tại các điểm đánh dấu chu kỳ. | `make mem` |
| `run_bench.sh` | script | Kiểm tra vi phân: mỗi chương trình benchmark chạy ba cách — trình thông dịch Stage-0, native qua hlc biên dịch bởi Stage-0, native qua hlc self-hosted — cả ba đầu ra phải khớp nhau. | `bash benchmarks/run_bench.sh` |

Hai file `*_watch.hls` ở cấp cao nhất là các **bộ suite**, không phải
chương trình: chúng không định nghĩa `main`, chỉ có thân `fn bench_<name>()`,
và `bin/hls-bench` là trình chạy của chúng (kế hoạch thích ứng 30 mẫu, median với
khoảng tin cậy seeded-bootstrap — luật criterion). Mọi thứ khác là một chương trình
độc lập mà bạn có thể biên dịch và chạy trực tiếp.

---

## Bản ghi chiến dịch

Một chiến dịch hoàn chỉnh đã được chạy và mọi con số dưới đây đến từ nó.

| Trường | Giá trị |
| --- | --- |
| Ngày đo lường | 2026-11-16 (UTC) |
| Phiên bản Halis | `v1.0.2-6-g7641796` |
| Commit được đo | `764179625b032537264d031b3f62616d0497be66` |
| Bootstrap | được xác thực tại commit này — hlc native tái dẫn xuất `snapshot/hlc.c` byte cho byte (`make bootstrap` thoát OK) |
| Trình biên dịch được kiểm tra | `bin/hlc`, được build từ snapshot C đã commit với `cc -O1` (mặc định của Makefile `BOOT_CFLAGS`), sau đó được chứng thực tại điểm cố định |
| Công thức benchmark native | `bin/hlc` (cờ mặc định — không `--fast`, không `--lto`, không `--target-feature`) → C, sau đó `gcc -O2 <file>.c -lm -pthread` |
| Toolchain C | GCC 14.2.0 (`gcc (Debian 14.2.0-19) 14.2.0`) |
| Hệ điều hành | Linux (64-bit) |
| Thiết bị đo lường | `hls-bench` (schema báo cáo 0.142.0-alpha), `hls-perf`, `hls-ctime`, `hls-size`, `hls-mem`, `hls-rss`, `hls-bench-stdlib` — tất cả được build từ cùng một tree tại commit trên |

**Chính sách công bố.** Cơ phần cứng mà chiến dịch chạy trên không được
công bố; mọi điều được nói về máy đo lường là nó chạy Linux 64-bit. Xem các
con số tuyệt đối như lời khai của một máy, hữu ích cho so sánh tương đối và theo dõi
hồi quy trên lớp nền này — không bao giờ như một xếp hạng chéo máy. Không có gì
trang này phụ thuộc vào danh tính của máy để tính hợp lệ: mọi trục dưới đây cũng
mang theo lệnh chính xác để đo lường lại nó.

### Phương pháp

* **Các bộ suite (`hls-bench`)** — kế hoạch thích ứng mặc định: 30 mẫu mỗi
  bench, 30 ms warmup, 15 ms mỗi mẫu, số lần lặp tự động điều chỉnh
  giữa 1 và 2^30. Được báo cáo: median của ước tính trên mỗi mẫu trên mỗi
  lần lặp với CI bootstrap 2000-resample (seeded từ tên bench qua CRC-32,
  nên dữ liệu giống nhau luôn cho báo cáo giống nhau), cộng với mean, độ lệch
  chuẩn, median absolute deviation, throughput trong đơn vị được khai báo,
  thống kê ngoại lệ, và chi phí cho mỗi lần lặp của harness (đã trừ context,
  in riêng). Cả hai backend đã được chạy: `--native` (hlc + gcc -O2) và leg
  trình thông dịch Stage-0 mặc định.
* **Ghi sổ (`hls-perf`, `hls-ctime`)** — kế hoạch cố định mà các dashboard ghim:
  10 mẫu × 400 lần lặp cố định mỗi bench (perf), 6 mẫu mỗi workload (ctime),
  mỗi record được ghim vào commit sạch, digest của bộ suite và danh tính
  thiết bị đo. Các số được trích dẫn dưới đây cho tỷ lệ interpreter/native
  đến từ các record này.
* **Các chương trình độc lập** — mỗi cái biên dịch một lần với công thức trên,
  sau đó chạy 9 lần trên máy yên tĩnh; các đọc millisecond tự báo cáo và
  wall clock của tiến trình được thu thập mỗi lần chạy và tóm tắt (min / median / mean / max / stdev / CV).
  Các chương trình tự đo thời gian trong millisecond hoàn chỉnh — trung thực ở độ phân giải đó,
  thô hơn nó; cái nhìn độ phân giải ns của cùng các workload là bộ
  suite `e2e_watch`.
* **Kích thước nhị phân** — không có thống kê theo thiết kế: C được emit
  byte chính xác (bất biến bootstrap) và công thức liên kết là cố định,
  nên một lần đo là lần đo.
* **RSS** — 5 mẫu của resident set tại các điểm đánh dấu chu kỳ, chạy dưới
  `setarch -R` với layout được ghim; mỗi canary phải chứng minh một độ dốc
  bằng phẳng (0.0 trang mỗi kilocycle) trước khi có thể được lưu.
* **Kiểm tra vi phân** — `run_bench.sh` chạy mỗi chương trình benchmark qua
  cả ba leg; các đầu ra (số lần đếm, checksum, hash) giống hệt nhau leg này
  đến leg khác, thuộc tính mà chuỗi bootstrap hứa hẹn.

---

## Kết quả

Tất cả thời gian là trên mỗi lần lặp bench như được định nghĩa bởi mỗi bộ suite (một lần gọi
`bench_<name>` trừ khi bộ suite nói khác); CI là khoảng bootstrap 95% của median.

### Microbenchmarks — `regression_watch.hls`, native backend

| Bench | Median | CI | Mean | Std dev | MAD | Throughput |
| --- | --- | --- | --- | --- | --- | --- |
| `bench_int_loop` | 519.9 ns | [519.5, 520.3] ns | 519.9 ns | 0.7 ns | 0.5 ns | 246 M loop-iterations/s |
| `bench_str_build` | 113.1 ns | [113.0, 113.4] ns | 113.5 ns | 1.2 ns | 0.2 ns | 846 M chars/s grown |
| `bench_list_ops` | 202.5 ns | [202.4, 202.6] ns | 202.4 ns | 2.7 ns | 0.1 ns | 316 M elements/s moved |
| `bench_fnv_hash` | 1.081 µs | [1.081, 1.082] µs | 1.094 µs | 35.2 ns | 0.9 ns | 351 MB/s hashed |
| `bench_match_enum` | 280.0 ns | [279.8, 280.3] ns | 280.3 ns | 1.4 ns | 0.3 ns | 171 M dispatches/s |

30 samples mỗi bench. Điều tra ngoại lệ đã xác định 0–6 samples mỗi bench
(tối đa 20% trên `bench_fnv_hash`, chủ yếu là mức độ nghiêm trọng cao, hình dạng scheduler) —
giá trị trung vị và MAD hầu như không thay đổi, đó là lý do để báo cáo
cả hai.

### Workload benches — `e2e_watch.hls`, native backend

| Bench | Median | CI | Mean | Throughput |
| --- | --- | --- | --- | --- |
| `bench_sieve_10k` | 22.932 µs | [22.919, 22.983] µs | 22.957 µs | 436 M slots/s sieved |
| `bench_json_parse` | 131.716 µs | [131.558, 131.941] µs | 135.449 µs | 16.3 MB/s parsed |
| `bench_base64_round` | 502.172 µs | [501.735, 502.460] µs | 502.779 µs | 15.9 MB/s coded |
| `bench_crc32_100` | 76.065 µs | [76.044, 76.101] µs | 76.153 µs | 101 MB/s hashed |
| `bench_sort_lcg_512` | 156.729 µs | [156.618, 156.857] µs | 160.304 µs | 3.19 M elements/s sorted |
| `bench_split_join` | 40.160 µs | [40.129, 40.229] µs | 40.204 µs | 89.5 MB/s scanned |

Mỗi lần lặp mang công việc được nêu trong tiêu đề bộ: mười lần phân tích JSON
(2,210 bytes), năm mươi lần round-trip base64 (8,000 bytes coded),
một trăm lần vòng CRC-32 (7,700 bytes), một lần lọc hoàn chỉnh, một lần
sắp xếp 512 phần tử, một trăm lần split/join (3,600 bytes).

### Interpreter vs native — the self-hosting gap

Thời gian trung vị mỗi lần lặp qua trình thông dịch Stage-0 so với
native backend, từ các bản ghi sổ cái (plan cố định 10 × 400):

| Bench | Interpreter | Native | Ratio |
| --- | --- | --- | --- |
| `bench_int_loop` | 381.7 µs | 515 ns | 741× |
| `bench_str_build` | 25.67 µs | 112.1 ns | 229× |
| `bench_list_ops` | 231.2 µs | 200.9 ns | 1151× |
| `bench_fnv_hash` | 1.405 ms | 1.091 µs | 1288× |
| `bench_match_enum` | 234.1 µs | 278.4 ns | 841× |
| **geometric mean** | | | **733×** |

Cùng so sánh qua `e2e_watch` (plan thích ứng): sieve 2888×,
CRC-32 3146×, sort 1357×, base64 173×, JSON 126×, split/join 14× —
geometric mean 394×. Khoảng cách phụ thuộc vào hình dạng, như nó phải:
một bench mà công việc dựa vào các l gọi runtime hàng loạt (string split/join, JSON
walks) thu hẹp khoảng cách; một bench là pure interpreter dispatch
(sieve, byte loops) mở rộng nó.

### Standalone programs (9 lần chạy mỗi chương trình, native)

| Program | Self-reported median | Range | Process wall (median) | Binary size |
| --- | --- | --- | --- | --- |
| `sieve` (100k, 9,592 primes) | < 1 ms | 0–1 ms | 1.005 ms | 62,856 B |
| `json_bench` (100 parses) | 2 ms | 1–2 ms | 2.108 ms | 99,672 B |
| `crypto_bench` (3 × 100 rounds) | 0 ms each | 0–1 ms | 0.604 ms | 94,880 B |
| `conc_bench` | per-width table below | — | 1,374.9 ms | 28,360 B |
| `simd_bench` | per-build table below | — | 808.3 ms | 87,376 B |

Các giá trị tự báo cáo là toàn milliseconds; `crypto_bench`'s
các workload thực sự dưới-millisecond và đọc là 0 ms — các
phiên bản ns-resolution của các workload đó sống trong `e2e_watch`
(`bench_crc32_100`: 76 µs per 100 rounds). Kiểm tra vi phân
xác nhận đầu ra giống hệt nhau trên cả ba chân cho mọi chương trình:
9592 primes, checksum 4799999856 cho mỗi worker width, FIR checksum
185322304113 scalar = vector, FNV/CRC values byte-identical.

### Concurrency scaling — `conc_bench`

8 requests, mỗi request là một CPU-bound serve loop, qua một shared jobs channel:

| Workers | Wall clock (median) | Range | Speedup vs 1 worker |
| --- | --- | --- | --- |
| 1 | 613 ms | 540–641 ms | 100% |
| 2 | 386 ms | 330–402 ms | 159% |
| 4 | 370 ms | 362–377 ms | 165% |

Scaling từ một worker đến hai worker rõ ràng; bốn worker đạt đỉnh trên
máy này thay vì gấp đôi lần nữa. Checksum per-request là
4799999856 trong mọi lần chạy của mọi width — câu trả lời không bao giờ thay đổi,
chỉ đồng hồ thay đổi.

### SIMD — default build vs `--target-feature avx2`

The FIR correlation kernel, cache-resident phase, best-of-5
interleaved rounds (medians of 5 program runs each):

| Build | Scalar | Vector | Scalar/vector | Checksums |
| --- | --- | --- | --- | --- |
| default (portable) | 7 ms | 129 ms | 0.05× | match |
| `--target-feature avx2` | 7–8 ms | 1 ms | 7–8× | match |

Hai phát hiện trung thực. Đầu tiên: bản build mặc định biên dịch SIMD
surface đến đường dẫn portable, và với kernel này đường dẫn đó ~18×
chậm hơn scalar loop — `has_feature(avx2)` báo cáo false trong khi
`simd_cpu_supports(avx2)` báo cáo true, tức là runtime phát hiện capability
nhưng trình biên dịch không được báo dụng để sử dụng nó. Thứ hai: với
feature flag bật, đường dẫn vector thắng 7–8× và checksums vẫn khớp
với scalar side. Bài học cho độc giả: truyền
`--target-feature` khi máy triển khai hỗ trợ nó; bản mặc định là bản
correctness-first, portability-first.

### Thời gian biên dịch — `ctime_watch`, cả hai công cụ

Trung vị của 6 mẫu cho mỗi workload; mỗi mẫu là một lần biên dịch đầy đủ từ HLS sang C:

| Workload | Stage-0 chain | Native hlc | Tỷ lệ |
| --- | --- | --- | --- |
| `lex_dense` | 768.0 ms | 6.418 ms | 120× |
| `parse_deep` | 548.7 ms | 4.143 ms | 132× |
| `check_generic` | 953.0 ms | 7.454 ms | 128× |
| `check_effects` | 507.7 ms | 3.522 ms | 144× |
| `gen_data` | 593.0 ms | 4.238 ms | 140× |
| **geometric mean** | | | **133×** |

Hai công cụ này không bao giờ được so sánh một cách chính thức (cổng từ chối dịch chuyển giữa chúng); cột tỷ lệ là quan sát của chiến dịch này về những gì việc tự-hosting mang lại, không phải là cổng. Trình biên dịch native xử lý 120–144× nhiều front-end hơn mỗi giây so với chu trình trình thông dịch đã khởi động nó.

### Kích thước nhị phân — `size_watch`, công cụ native

Một lần đo, không nhiễu — C được phát ra là byte-exact theo bất biến bootstrap và công thức liên kết được cố định:

| Workload | Emitted C | Binary | text | data | bss |
| --- | --- | --- | --- | --- | --- |
| `startup_floor` | 120,218 B | 17,496 B | 4,338 B | 688 B | 120 B |
| `str_table` | 122,801 B | 22,112 B | 8,195 B | 800 B | 120 B |
| `fn_grid` | 124,236 B | 22,224 B | 8,086 B | 704 B | 120 B |
| `struct_grid` | 124,139 B | 21,952 B | 8,238 B | 704 B | 120 B |
| `match_matrix` | 128,126 B | 21,936 B | 8,090 B | 704 B | 120 B |
| `hlc_self` | 3,108,017 B | 1,527,464 B | 1,106,964 B | 180,344 B | 1,792 B |

Một chương trình Halis chỉ làm mỗi việc khởi động và dừng lại tốn ~17.5 KB từ đầu đến cuối (4.3 KB văn bản thực tế); trình biên dịch chính là một nhị phân native 1.5 MB. Cột máy mà công cụ này ghim lại là `gcc (Debian 14.2.0-19) 14.2.0` với công thức liên kết cố định của repo này — kích thước từ một toolchain khác là một ngôn ngữ khác.

### Bộ nhớ resident — `rss_watch`

Trung vị resident set với marker, 5 mẫu, layout được ghim, độ dốc được xác nhận là phẳng trước khi ghi lại (tất cả bốn canary đều đo được 0.0 trang mỗi kilocycle — không rò rỉ, không tăng):

| Canary | Marker RSS | Diễn giải |
| --- | --- | --- |
| `startup_floor` | 269 trang | chi phí resident của một chương trình trần (~1.0 MiB tại trang 4 KiB) |
| `node_box` | 824 trang | lưu lượng heap boxed-node ổn định phẳng |
| `list_churn` | 425 trang | đẩy/rút danh sách nặng tái chế thay vì tăng trưởng |
| `str_grow` | 2,123 trang | tăng trưởng chuỗi liên tục đạt đến cao trào và giữ vững |

### Kiểm toán zero-cost của stdlib — `hls-bench-stdlib`

Luật Stage-32: mọi hàm stdlib công khai đều được benchmark dưới 1.0 µs mỗi lần gọi. Kiểm toán danh mục tất cả 1.799 hàm công khai, biên dịch một driver cho mỗi hàm, chạy nó với các đầu vào đại diện (200,000 lần lặp, thấp hơn trong hai đồng hồ tường), và báo cáo bảng trung vị chậm nhất trước. Kết quả của chiến dịch này:

| Kết quả | Số lượng |
| --- | --- |
| measured | 1,003 (trung vị 0.010 µs, phần trăm 90 là 0.43 µs) |
| skipped — no safe default inputs | 793 |
| over the 1.0 µs threshold | 7 |
| failed to run | 3 |

Bảy hàm vượt ngưỡng, chậm nhất trước: `sha256.sha256_hex` 9.85 µs, `sha256.sha256_hash` 5.34 µs, `sha256.sha256_pad` 2.29 µs, `uuid.ulid_from` 1.41 µs, `hex.hex_encode` 1.18 µs, `log.log_epoch_ms_to_rfc3164` 1.11 µs, `sse.sse_build_heartbeat_block` 1.01 µs — thống trị bởi các lõi làm việc (vòng hash, mã hóa hex 64-byte) ở đó ngưỡng µs mỗi lần đo lường thuật toán hơn bất kỳ chi phí trừu tượng nào; những hàm *có dạng wrapper* chậm nhất (`base64_encode` 0.80 µs, `crypto_fnv1a_64_hex` 0.85 µs) đều vượt qua ngưỡng. Ba lần thất bại — `sha256_block_word`, `sha256_message_schedule`, `sha256_compress_block` — panic với "string access out of bounds" dưới đầu vào đại diện của kiểm toán, một sự không khớp hình dạng đầu vào mà chiến dịch này báo cáo là tìm thấy, không phải là bào chữa.

---

## Cách tái tạo

```console
$ make bootstrap                                  # the compiler, proven at the fixed point
$ make bin/hls-bench bin/hls-perf bin/hls-ctime bin/hls-size bin/hls-rss bin/hls-mem bin/hls-bench-stdlib

$ bin/hls-bench --native benchmarks/regression_watch.hls     # tables above, native leg
$ bin/hls-bench          benchmarks/e2e_watch.hls            # interpreter leg
$ bin/hls-perf record --native                               # ledger record, native backend
$ bin/hls-perf record                                       # ledger record, interpreter backend
$ bin/hls-ctime record                                      # compile time, Stage-0 chain
$ bin/hls-ctime record --instrument native                  # compile time, native hlc
$ make size                                                 # binary size (also: make size-dashboard)
$ make mem                                                  # RSS canaries
$ bash benchmarks/run_bench.sh                              # the three-leg differential check
$ bin/hls-bench-stdlib --json stdlib-report.json            # the zero-cost audit
```

Đối với so sánh SIMD, xây dựng `simd_bench` hai lần — một lần với các cờ mặc định, một lần với `bin/hlc --target-feature avx2` — và diff hai báo cáo.

Đợi số tuyệt đối của bạn sẽ khác với các bảng trên — máy khác, cùng luật. *Hình dạng* của các trung vị ( benchmark nào thống trị cái nào, chiều rộng CI, các tỷ lệ) là phần di chuyển.

## Giám sát các hồi quy

Các bộ test không chỉ để đọc một lần; cổng của repo dựa vào chúng cho mỗi commit:

* `make perf` / `make perf-gate` / `make perf-dashboard` — bộ test được theo dõi (`regression_watch.hls`) được ghi vào sổ cái chỉ thêm vào `.hlperf/`, với cổng Welch + bootstrap được gieo hạt tại dải nhiễu 5%, được render ra `PERFORMANCE.md`.
* `make ctime` / `make ctime-gate` / `make ctime-dashboard` — cùng luật cho thời gian biên dịch, hai công cụ, không bao giờ so sánh.
* `make size` / `make size-gate` / `make size-dashboard` — một byte tăng trưởng là một hồi quy được đặt tên; không có dải nhiễu để trốn sau.
* `make mem` / `make mem-gate` / `make mem-dashboard` — trung vị RSS dưới luật trang (một canary rò rỉ là lỗi, không phải kỷ lục).

Bốn sổ cái đều nằm trong các thư mục dot bị gitignored; mỗi bản ghi được ghim vào một commit sạch, và các cổng từ chối cây bẩn.

## Ghi chú từ chiến dịch này

* Chiến dịch đã tự tìm thấy và sửa một lỗi công cụ: `hls-perf record` bị kẹt trên trường báo cáo mà `hls-bench` gốc đã đổi tên (`samples` → `raw_samples`) khi trình chạy loại bỏ Python — mọi bản ghi đều chết do xác thực "fewer than 2 samples". Đường dẫn bản ghi giờ chấp nhận cả hai cách viết (commit `e308d85`).
* `run_bench.sh` giờ nhận diện các file bộ test (`regression_watch.hls`, `e2e_watch.hls`) và chỉ chúng vào `hls-bench` thay vì thất bại khi biên dịch một chương trình cố tình không có `main`.
* `e2e_watch.hls` mới với chiến dịch này — sáu thuật toán bench dưới trình chạy criterion, bạn hàng ở mức độ workload cho `regression_watch.hls`.

## Theo dõi: chuỗi one-malloc và map lười (2026-12-05)

Chiến dịch trên đo thời gian chạy như nó được giao trong v1.0.2. Một lần kiểm tra tiếp qua các hình thức phân bổ của runtime — cùng luật, mọi trục được đo lại theo cùng cách — đã được thực hiện trong commit này:

* **`hl_str_alloc` chứa cả header và bytes trong MỘT malloc**
  (`cap == -1`: con trỏ dữ liệu hướng ngay sau header; lần grow đầu tiên di chuyển bytes đến một khối riêng, và release tham chiếu `cap` để biết hình dạng nào nó giải phóng). Mọi slice, mọi `to_str`, mọi join và mọi literal được sao chép trước đây phải trả hai lần phân bổ trong khi một lần đã chứa cùng bytes.
* **Bản map rỗng không phân bổ gì** — `slots/vals/order` giữ NULL cho đến lần `set` đầu tiên mở rộng bảng lên 16 (`borrow` ngắt mạch `cap == 0`; release và grow là no-op trên hình dạng rỗng). Một bản map rỗng là đối tượng đắt đỏ nhất của ngôn ngữ trên mỗi lần tạo: một `calloc(16)` cộng hai `malloc`, trả trên mọi scope, memo và facts table chưa từng chứa mục nào.
* Lexer ngừng trả phí theo byte cho công việc thông thường: các chuỗi ký tự được lấy trong một slice (không phải một chuỗi 1-byte trên mỗi byte), literal số đi qua `filter_us` nguyên vẹn khi không chứa dấu gạch dưới, toán tử hai ký tự khớp trên so sánh byte thay vì slice 2-byte mới, và `is_keyword` giới hạn độ dài bảng từ của nó.

**Điều nó mang lại, trên máy này, cùng công thức như chiến dịch**
(gcc 14.2.0, `gcc -O2 <file>.c -lm -pthread`, best-of-N trên một hộp hai lõi yên tĩnh):

| Trục | Trước | Sau | Đo lại với |
| --- | --- | --- | --- |
| hlc tự-biên dịch `src/hlc.hls` (ms, best of 7) | 337 | 249 | build cả hai trình biên dịch snapshot với `gcc -O2`, time `hlc src/hlc.hls out.c` |
| chương trình churn map/string (40k insert + 40k lookup, builder 4k-concat, 20k slice + join; ms, best of 3) | 21 | 17 | cùng công thức trên bất kỳ chương trình nặng string/map nào |
| bộ test đầy đủ, tuần tự `JOBS=1` (Σ của các wall per-gate của driver, giây) | 713 | 693 | `JOBS=1 make test` |
| bộ test đầy đủ, mặc định lanes (wall cả chạy, giây) | — | 470 | `make test` |

Phát thải vẫn tuân thủ luật: `make bootstrap` tự chứng minh lại điểm cố định, `make snapshot-chain` nhận một digest từ hai lần khởi chạy độc lập, và các chân vi phân biệt (interpreter == native) là byte-green — thay đổi runtime di chuyển số lần phân bổ, không phải bytes trên dây. Số wall suite cũng mang theo thay đổi driver của cùng commit (chiều rộng lane mặc định = số core của máy): các test loopback của corpus giờ đọc `HL_TEST_GATE_IDX` (xuất ra per gate) để bù offset cổng lắng nghe của chúng, và điều chỉnh retry kết nối với sleeps, do đó các gate chồng nhau không đánh cắp listener của nhau cũng không đói một thread server vừa spawn.
