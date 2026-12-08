# Các bản phát hành Halis

> **Bản gốc tiếng Anh:** [`../RELEASES.md`](../RELEASES.md).

Bản ghi các bản phát hành cho chuỗi công cụ Halis. Mỗi tag được tạo trên kho lưu trữ này đều có một mục trên trang này; quy tắc này được thực thi ở phía CI (một lần push tag mà không có phần `## [vX.Y.Z]` tương ứng dưới đây sẽ bị pipeline từ chối).

Quy phiên bản theo [Semantic Versioning]. Hỗ trợ theo chính sách [LTS](LTS.md) đã xuất bản: mỗi dòng LTS nhận được **3 năm hỗ trợ sửa lỗi** và **5 năm hỗ trợ bảo mật**, được tính từ ngày bản phát hành cơ bản được cắt.

**Bản ổn định hiện tại: v1.0.3** — phát hành 2026-12-08, dòng LTS `release/1.0` (mở tại v1.0.0; sửa lỗi đến **2029-10-29**, sửa bảo mật đến **2031-10-29**).

---

## [v1.0.3] — 2026-12-08 — bản vá deep-scan

Bản vá mà cuộc kiểm toán đọc toàn bộ cây mã nguồn. Giữa v1.0.2 và lần cắt này, chiến dịch deep-scan đã đi khắp chuỗi công cụ từ đầu đến cuối — checker, proof pass, codegen, runtime, std, core, các hằng số OS-dev và mọi gate từng ghim chúng — và những gì nó tìm thấy, nó đã đóng lại: năm mươi bảy commit, battery xanh ở từng bước của con đường. Điều đi kèm với đợt quét này:

- **An toàn bộ nhớ, đóng ở các mép.** Một giá trị bị move bằng take()/drop() bên trong thân while/for bị từ chối ở vòng lặp kế tiếp — trình điều khiển vòng lặp nối mọi cạnh lùi vào fixpoint và chẩn đoán nêu nguyên nhân (PR #50). Đệ quy không giới hạn trên Linux x86-64 hosted giờ là một `panic: stack overflow` sạch sẽ (exit 101) thay cho một SIGSEGV trần: trình xử lý SIGSEGV/SIGBUS trên một stack thay thế theo từng luồng, không đọc /proc/self/maps. Các kênh mượn đi qua future_ready/chan.send/spawn/async_spawn lấy +1 của mình thay vì truyền thô, các combinator stream/future sở hữu tham chiếu kênh của chúng thay vì rò vào binding, và tiến trình con proc_spawn không còn kế thừa các pipe anh em. SPEC, SECURITY và báo cáo guarantee mô tả hành vi mới.
- **Biên dịch sai âm thầm, không còn.** Các đợt được đánh số — mười chín lỗ hổng, mười tám cái nữa, rồi mười lăm cái rải qua LTO, PGO, SIMD và IRQ stub x86 — đã đóng hết những chỗ native và interpreter không đồng ý: tham số owned của builtin được sinh đúng một lần (nhánh `||` từng phát một temp không có khai báo), binding của một nhánh match không rò vào các nhánh sau, literal cùng tên trong scope anh em với capacity khác nhau lên layout heap, escape analysis thấy mọi let cùng tên, instantiation generic phát requires check của nó, DCE của LTO giữ thân #[irq_handler] và #[section], parser PGO không treo vì một dấu cách dẫn đầu, và proof pass ngừng tin các length fact cũ — một fixpoint may-shrink trên toàn call graph, để -O fast ngừng bỏ bounds check mà interpreter vẫn phải trả.
- **Các hằng số bare-metal nói sự thật của silicon.** Bộ mã hóa GDT từng hoán đổi byte 5 và 6 và đảo nibble cờ (Figure 3-8 của SDM đặt ACCESS tại byte 5) — một bảng nạp rồi giải mã sai mọi descriptor, vô hình với mọi gate vì vòng encode→decode đối xứng dưới cả hai layout. Địa chỉ config PCI là 0xCF8/0xCFC như SPEC mục 40 vẫn luôn nói (chúng từng vận chuyển dưới dạng 0xF8/0xFC), hai chế độ phân phối NMI/SMI của LAPIC từng bị hoán đổi, idt_ist_install không còn OR chỉ số IST vào type attribute (ist=1 từng biến mọi gate thành trap gate), và phần còn lại của chín hằng số tự mâu thuẫn — đóng gói TSS/IDT IST, biên remap PIC, stride và TPR của LAPIC, mask page-fault, phép kiểm DMA cover, cắt trường Multiboot — giờ đọc đúng điều silicon đọc. Các fixture lịch sử từng ghim giá trị tiền-sửa-chữa được miễn trên hồ sơ: compat census chứng nhận 308/316 xanh, 8 miễn, 0 hồi quy.
- **std nói sự thật ở các mép.** Một Cookie header như sid=hello.world từng giết server — dữ liệu vào từ client giờ gặp một validator hình dạng, không còn decoder hay panic. Bộ đọc JSON stream coi trọng dấu phân cách RFC 8259 ([1 2], [1,], {"a":} là lỗi), dòng trống SSE tôn trọng kết thúc CRLF và CR, escape \u/\U của TOML phát UTF-8 thật (\u00e9 từng là một byte Latin-1 nơi é cần hai byte; \U0001F600 từng panic), pseudo-entry GNU LongLink khôi phục tên tar vượt quá 100 byte, INT64_MIN sống qua duration_mul, BigDecimal và duration_to_str, và strtod no-libc từng áp dụng số mũ thập phân ngược ("2.5" từng parse thành 250.0). Định dạng float chính xác đến với {:e}, các stream NDJSON gia nhập họ, và guard xung đột tên tách thành hai namespace fn và type — fn Pair cạnh struct Pair giờ là một chương trình hợp lệ.
- **Nhanh hơn tại lõi của runtime.** Chuỗi là một malloc (cặp header-plus-data đã nghỉ hưu), map rỗng và boxed list rỗng giữ lazy, biến thể enum rỗng bất tử, value struct của interpreter cưỡi payload, và lexer lấy cả cụm literal một lần: boot nhanh 2x, sort bench 9x, self-compile 1.35x — battery suite 713s → 693s nối tiếp, 470s trong các lane. Một chiến dịch e2e_watch sáu bench dưới criterion runner ghi lại các con số, và README benchmarks mang theo mọi trục đã đo.
- **`hlc run` — lệnh một bước.** `hlc run [flags] prog.hls [args...]` gộp ba lệnh mà một lần chạy từng cần thành một: mọi flag đi qua, mọi thứ sau tệp nhập là argv của chính chương trình, spawn không qua shell, và hlc thoát với exit code của chương trình. Artifact sống trong một thư mục scratch riêng và không để lại gì; một build hỏng giữ lại C đã sinh và nêu tên nó; HLS_CC / HLS_CFLAGS chọn trình biên dịch. Một gate năm phần điều khiển CLI, và CI smoke chào nó.
- **Các suite nhanh, và checkout sạch chạy được.** Trình điều khiển làm nóng sẵn build cache content-addressed — phút gcc của corpus được trả một lần và mọi gate sao chép nó — và các cơn bão scratch biến mất (7300 mkdir, 2600 cp): suite_01 253s → 28s, suite_02 245s → 12s. Năm mục acceptance chưa từng xây các binary mà gate của chúng điều khiển (mỗi lần chạy chết rc=127 trên checkout sạch), gate size xây tool mà các leg của nó điều khiển, gate serve đợi chu trình seeding của watcher trước khi ghi (cơn flake CI, đã đóng), gate freeze hoàn tất chuyển giao của chính mình không còn process con python nào, trace determinism gọi kênh là của chính chương trình, và audit LTS fail closed trên một dòng nó không thấy được.
- **Tài liệu nói tiếng Việt.** Cả mười một tệp markdown đều có bản song ngữ dưới docs-vi/ — README, SPEC, SECURITY, CONTRIBUTING, CODE_OF_CONDUCT, RELEASES, LTS, RC, installation, benchmarks và readme phần mở rộng VS Code — cùng một chỉ mục tại docs-vi/index.md. Code block giữ nguyên từng byte, định danh, tên tool và chẩn đoán không đụng tới, và mỗi trang tiếng Anh nêu bản song ngữ của nó ngay dưới tiêu đề.
- **Đã sửa trên đường đi.** hlfmt -d từng sập trên diff giàu deletes và đánh số sai hunk; hlscli spawn argv trực tiếp tại cả mười call site — siêu ký tự shell trong đường dẫn và tham số người dùng không bao giờ là cú pháp lệnh — và install vận chuyển core/, trọn bộ std (config, graphql, http2, regex) và hlfmt (import std.config không còn link với một bản cài thiếu); `make lint` trần bao phủ chính các nguồn của cây; re-join của sandbox ngừng báo ./f.txt ở thư mục gốc, và probe readlink của sandbox rời khỏi các bản hosted Windows (MinGW không có readlink — bootstrap từng chết vì khai báo ngầm); cuộc đua thân http, cookie padding và vòng round-trip io/csv đã hết; và các leg xdiff cưỡi các bản gốc native.

---

## [v1.0.2] — 2026-11-16 — hạm đội trở thành bản gốc

Bản vá mà Python chính thức rời khỏi chuỗi công cụ. v1.0.1 vẫn còn giao khoảng ~70 công cụ dưới dạng bản sao `.py` bên cạnh trình biên dịch của chúng; tất cả chúng — từ `hlboot` đến `hlwasm-pack` — giờ đây đều là Halis chạy trên bootstrap riêng của nó, trình thông dịch phòng thí nghiệm `hlinterp` đã rời khỏi cây mã nguồn, và các workflow CI chỉ xây dựng và chạy tệp nhị phân. Điều đi kèm với sự chuyển đổi này:

- **Trình gỡ lỗi, bản gốc (Giai đoạn 121).** `bin/hls-dap` giao tiếp đầy đủ Debug Adapter Protocol qua stdio: các điểm dừng (có chụp ảnh), bước qua, ngăn xếp, biến, đánh giá, dừng ngoại lệ khi panic. Hai hàm dựng đi kèm — `read_byte()`, đọc stdin chặn chính xác byte mà một khung cần, và `stdout_flush()`, làm sạch ống tin theo tin nhắn mà một stdout C được lưu trữ không tự thực hiện. Cổng chấp nhận chín phần thúc đẩy nó hoạt động (85 khẳng định); VS Code khởi chạy tệp nhị phân trực tiếp, không dùng trình thông dịch.
- **Trình ngôn ngữ máy chủ, bản gốc (Các giai đoạn 113–115).** `hls-lsp` chạy dưới dạng một tệp nhị phân bản gốc — định nghĩa, di chuột, gợi ý chèn, đổi tên và các công cụ refactoring — được kiểm soát bởi ba bộ giao thức cấp độ thúc đẩy máy chủ thực tế qua stdio.
- **Bộ thử nghiệm trở thành Halis.** Mỗi bộ Python và pin giờ đây là một cổng `tests/acc/*.hls` được biên dịch bởi `hlc` chính; trình điều khiển bộ chạy các lane song song, xây dựng các công cụ nó điều khiển, và khởi động một trình biên dịch Giai đoạn-0 dùng chung cho mỗi lần chạy thay vì hàng trăm cái.
- **Nhanh hơn tại lõi nóng.** Trình từ khớp các chuỗi thay vì các byte, trình đánh giá ghim tên vào khung môi trường của chúng, chuỗi ký tự được nội bộ hóa, trình tạo dựng `s = s + x` phát triển tại chỗ, danh sách các kiểu nguyên thủy loại bỏ hộp của từng phần tử, và hạt giống bootstrap khởi động ở -O1.
- **Đã sửa trên đường đi.** Hình ảnh bare-metal aarch64 và riscv64 thực sự boot; số lượng kênh sử dụng nguyên tử (một cuộc đua thực sự); bảng tiến trình lấy khóa trước fork; các lỗi cổng và workflow chỉ CI có thể thấy.

---

## [v1.0.1] — 2026-10-29 — bản phát hành của trình cài đặt

Bản vá đầu tiên trên dòng 1.0, được cắt từ main nơi công việc tệp nhị phân phát hành đã hoàn thành. Các tệp lưu trữ của v1.0.0 vẫn còn chứa trình biên dịch cơ bản — `hlc`, giấy phép, readme — vì vậy kiểm tra toàn bộ-SDK của trình cài đặt đã từ chối bản phát hành ổn định duy nhất có, và câu một dòng trong README không có gì để cài đặt. Các tệp lưu trữ của v1.0.1 là SDK mà pipeline đã xây dựng kể từ: `bin/hlc`, `bin/hlfmt`, `std/`, `core/`, ví dụ chuẩn và bản ghi VERSION, trên tất cả sáu nền tảng, dưới một `SHA256SUMS`.

Đã sửa với nó:

- **Các chân Windows của pipeline Phát hành** chứng minh điểm cố định của trình định dạng dưới dạng Windows CRT không thể xáo trộn. Đầu ra được chuyển hướng của một chương trình MinGW là một luồng văn bản — mỗi `\n` nó phát ra được đưa vào tệp dưới dạng `\r\n` — vì vậy luật byte được đánh giá trong bộ nhớ (`hlfmt -c`) và luồng được phát ra được so sánh modulo chính xác CR đó. Các chân Linux và macOS có cùng kiểm tra trong bộ nhớ; sự khác biệt byte của chúng giữ hình dạng.
- **install.sh** ghi trong `.manifest` chỉ các mục bin mà một cài đặt thực sự tạo ra — trình khởi chạy hoặc trình biên dịch cơ bản, không bao giờ cả hai, và trình định dạng dưới tên nó mang trên hệ điều hành này — vì vậy `--uninstall` không còn chỉ định đường dẫn chưa bao giờ được ghi. Cổng chấp nhận gọi trình định dạng bằng tên thực của nó trên Windows (`hlfmt.exe`), và một bản nâng cấp chuyển chính tả của trình biên dịch sẽ loại bỏ cái mà bản cài đặt trước để lại, khi bản ghi của chính bản cài đặt đó tuyên bố nó.
- **installation.md** diễn đạt lỗi của trình cài đặt như trình cài đặt nói chúng, và bình luận bootstrap khớp với Giai đoạn 142 — bản C được commit, không có hạt giống.

---

## [v1.0.0] — 2026-10-29 — bản phát hành LTS đầu tiên

Bản phát hành ổn định mà mọi thứ trước đó đang hướng tới. Dòng ứng cử viên (rc.1 → rc.4) đã tập dượt cho lần cắt; đây chính là lần cắt đó. Các đánh dấu phiên bản — manifest snapshot, manifest trình soạn thảo, bản ghi này — đã chuyển đến 1.0.0 với một tiếng nói, neo bản phát hành ứng cử viên đã nghỉ hưu cùng với commit phát hành, tag đã được cắt, và `hls-lts init --tag v1.0.0` đã mở dòng hỗ trợ `release/1.0`. Từ ngày này, chính sách LTS đã xuất bản là đồng hồ: sửa lỗi đến 2029-10-29, sửa bảo mật đến 2031-10-29.

Những gì v1.0 vận chuyển:

- **Ngôn ngữ.** Chín hiệu hiệu ứng được theo dõi tĩnh (`IO`, `Fs`, `Clock`, `Args`, `Exit`, `Net`, `Rand`, `Proc`, `Conc`) với tính thuần khiết từ chối mặc định; theo dõi taint (`tainted[T]`, nguồn và sink taint, họ `std.sanitize`); quyền sở hữu với `drop` / `clone` / `take` và sử dụng-sau-move bị từ chối tại thời điểm biên dịch; số học được kiểm tra và giới hạn trên mọi thao tác; hợp đồng, kiểu tinh chỉnh và một cơ chế chứng minh có thể loại bỏ các kiểm tra đã chứng minh là không hoạt động; tổng quát, enum với `match` toàn diện, lan truyền lỗi `?`, và không có null, không có biến toàn cục, không có hành vi không xác định.
- **Một chuỗi công cụ tự lưu trữ.** Trình biên dịch (`hlc`) được viết bằng Halis; bootstrap là HLS thuần túy từ bản snapshot C đã commit (`snapshot/hlc.c`) và chứng minh luật điểm cố định trên mỗi lần build; `make snapshot-chain` chạy lại bootstrap như hai lần khởi động độc lập và so sánh byte mọi bước. Trình định dạng, trình kiểm tra, trình ngôn ngữ máy chủ, bộ điều chỉnh gỡ lỗi, REPL, trình chạy benchmark, trình quản lý gói, bộ kit snapshot, công cụ freeze và bộ kit phát hành đều là Halis.
- **Mục tiêu.** C bản gốc, LLVM IR, WebAssembly (`wasm32` với JS-FFI và ràng buộc DOM), và các triple bare-metal `x86_64-unknown-none`, `aarch64-unknown-none`, `riscv64-unknown-none` — với chế độ `#![freestanding]` / `#![no_std]`, giao thức boot, cú pháp ngắt và MMIO cho phát triển hệ điều hành.
- **Thư viện tiêu chuẩn** gồm 60+ mô-đun thuần HLS trên ba gia đình ứng dụng mà dự án đã hứa từ ngày đầu tiên: công cụ CLI, ứng dụng web, và phát triển hệ điều hành.
- **Một bộ xác minh.** Mười lăm đảm bảo âm thanh được tài liệu hóa với phạm vi bounty lỗi, các bộ khác biệt liên triển khai (trình thông dịch, C bản gốc, wasm, LLVM), chứng nhận ổn định RSS, trình lập lịch xác định, và một bộ fuzz được gieo hạt từ các gói thực tế.
- **Quản trị mà một công cụ có thể đọc.** Bề mặt API đi qua bị đóng băng và ghim digest với sổ sửa đổi chuỗi băm; chính sách LTS được tạo ra từ các hằng số mà cổng của nó thực thi; hai bộ kit kiểm toán bảo mật bên thứ ba độc lập (sự tham gia, bằng chứng đi qua, các phát hiện, con dấu) đã đi cùng các ứng cử viên phát hành; bộ tương thích phát lại mọi corpus được chấp nhận của các bản phát hành trước đó đối với chuỗi công cụ hiện tại.

Hỗ trợ cho bản phát hành này chạy theo chính sách [LTS policy](LTS.md). Con đường đã tạo ra nó — 150 giai đoạn, mười giai đoạn, từ hạt giống bootstrap đến trình biên dịch chứng minh từng byte của chính nó — nay đã trở thành lịch sử; ghi chép công việc về những gì trước đó là lịch sử git chính nó.

---

## Dòng ứng viên bầu cử

Bốn bản phát hành ứng viên bầu cử đã tập phát hành giữa 2026-10-28 và 2026-10-29, mỗi phiên một vòng, mỗi phiên neo trong cây (`bin/hls-rc declare`) và mỗi phiên đóng dưới đợt đóng băng tính năng (`bin/hls-rc gate` — các bản sửa lỗi và công việc được cập nhật, tính năng được đặt tên và bị từ chối). Ghi chép của ứng viên cuối cùng được giữ trong [RC.md](RC.md).

### [v1.0.0-rc.4] — 2026-10-29 — ký duyệt

Sự chấp thuận cuối cùng. `bin/hls-rc signoff` khắc tên người ký vào neo — cây phải ở trạng thái xanh tại thời điểm ký, và `signoff --check` tái suy xét phán quyết tại mỗi cổng thay vì tin tưởng vào chữ ký đã lưu trữ. Một chữ ký cho mỗi ứng viên, ghi chép nói về nó chính xác một lần, dòng kế tiếp đặt tên là v1.0.0.

### [v1.0.0-rc.3] — 2026-10-28 — lần chạy thử cuối cùng

Ngày phát hành đã được đi qua từ đầu đến cuối trên một thế giới thử nghiệm trước khi được đi qua trên cây thật: các dấu di chuyển được neo được nghỉ hưu, thẻ cắt được mở, dòng LTS trở thành đồng hồ — và buổi sáng hôm sau đã tập phát hành với nó, backport và bản vá đầu tiên được bao gồm.

### [v1.0.0-rc.2] — 2026-10-28 — vòng sửa lỗi

Lượt tăng cường. Một tệp đầu vào bị thiếu được đặt tên tại exit 2 trên cả hai front-end, không bao giờ gây panic trên đường mà người dùng đã gõ; một đích không thể ghi bị từ chối trước codegen; một đường ống đầu ra bị hỏng chết lặng. Đợt đóng băng vẫn xanh suốt vòng này.

### [v1.0.0-rc.1] — 2026-10-28 — đóng băng tính năng

Ứng viên được tuyên bố. Danh sách kiểm tra sự sẵn sàng được giữ nguyên tất cả các quy luật, neo được viết, và từ neo đến phát hành mỗi commit được đánh giá: BUGFIX và CHORE có thể được cập nhật, FEATURE và UNKNOWN được đặt tên sha theo sha và bị từ chối.

---

## Thời đại alpha (v0.1.0 → v0.166.0-alpha)

Một trăm chín mươi bản phát hành alpha giữa 2026-08-27 và 2026-10-28 đã xây dựng mọi thứ ở trên, trong mười giai đoạn. Câu chuyện phát hành từng phiên của thời đại đó sống trong changelog mà trang này thay thế; ghi chép quan trọng là những gì các bản phát hành để lại.

| Thời đại | Phiên bản | Nó đã xây dựng gì |
|-----|----------|---------------|
| Nền tảng | v0.1.0 – v0.4 | Hạt giống bootstrap, trình biên dịch self-hosted, điểm cố định, module, enum và generic, ownership |
| Mô hình bảo mật | v0.5 – v0.9 | Effects chi tiết, từ khóa `pure`, taint tracking, sandbox |
| Backend & tối ưu hóa | v0.21 – v0.37 | HLIR, LLVM, WebAssembly, PGO, LTO, SIMD, biên dịch chéo, đệ quy cuối được xác minh, phân tích escape |
| Song song & chứng minh | v0.27 – v0.35 | Song song không data-race, hợp đồng, engine chứng minh, hệ thống kiểm thử và fuzzing |
| Thư viện chuẩn | v0.53 – v0.71 | I/O, fs, net, HTTP/1.1 + HTTP/2, JSON streaming, regex, hashing, collections, sync, threads, time, archives, UUID/ULID |
| Theo dõi CLI | v0.72 – v0.82 | Phân tích đối số, TUI, màu, tiến độ, logging có cấu trúc, config, shell completion, tài liệu và trang man |
| Theo dõi Web | v0.78 – v0.95 | Router, HTTP server, WebSocket, cookies, session, CSRF, template, SSE, GraphQL, OpenAPI, JS-FFI, SSR, đóng gói wasm |
| Nền tảng phát triển OS | v0.96 – v0.115 | Chế độ freestanding, core `no_std`, allocator, bảng trang, cú pháp interrupt/MMIO/port, giao thức boot, bare-metal triples, DWARF 5 |
| Xác minh & chuỗi cung ứng | v0.116 – v0.131 | Suy luận bất biến, refinement types, phân tích side-channel, xác minh constant-time, SBOM, package đã ký, transparency logs, capability tokens, ký audit-log |
| DX & quản trị | v0.132 – v0.166 | LSP/DAP/REPL/benchmarks, snapshot testing, compatibility replay, công cụ di chuyển, deprecation, semver enforcement, bốn dashboard hồi quy, kiểm toán độc lập, API freeze, bootstrap pure-HLS, chính sách LTS |

---

## Phiên bản và hỗ trợ

- **Semantic Versioning** quản lý tất cả các thẻ; `hls-pkg` thực thi nó trên các phụ thuộc (phương thức yêu cầu, tính bất biến khi xuất bản, xác định lệch).
- **Dòng LTS** là các dòng major.minor được tuyên bố với `hls-lts init --tag vX.Y.0`; một dòng nhánh chỉ nhận backport, cắt các bản vá phát hành không có khoảng trống, và được kiểm toán bởi ngày mỗi commit được cập nhật. Xem [LTS.md](LTS.md).
- **Các bản phát hành trước phiên bản 1.0 không được hỗ trợ.** Các thẻ alpha vẫn có sẵn cho các lần replay của bộ tương thích, nhưng không có cam kết nào đi kèm với chúng.
