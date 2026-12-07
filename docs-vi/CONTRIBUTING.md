# Đóng góp cho Halis

> **Bản gốc tiếng Anh:** [`../CONTRIBUTING.md`](../CONTRIBUTING.md).

Cảm ơn bạn đã quan tâm đến việc đóng góp. Tài liệu này bao gồm quy trình build, các quy ước, các quy định mà thay đổi của bạn phải tuân theo, và cách đưa nó vào.

## Bắt đầu nhanh

```bash
git clone https://github.com/mhieuhonda/halis-lang.git
cd halis-lang
make bootstrap    # cc compiles the committed C snapshot, HLS takes
                 # over, the fixed-point law must hold — no Python
make test         # ok/ + fail/ corpus, differential, bootstrap
                 # determinism, LLVM, memory stress, fmt, lint
```

Yêu cầu: `gcc` hoặc `clang`, và `make`. Python 3.8+ là tùy chọn
chỉ dùng trong lab — trình thông dịch dưới `tools/hlinterp/` chạy các
bộ kiểm tra differential và công cụ lab Python; không có gì trên bất kỳ
đường dẫn build, release hay snapshot nào đọc nó.

## Mô hình nhánh

| Nhánh | Mục đích |
|--------|---------|
| `main` | Phát triển. Phiên bản minor tiếp theo được phát triển ở đây. |
| `release/1.0` | Dòng LTS. Chỉ backfix bug, mỗi cái có một trailer `Backported-from:`; các bản patch được tạo bởi `hls-lts tag-patch`. |
| `feature/<topic>`, `fix/<topic>` | Các nhánh ngắn hạn theo chủ đề, PR nhắm vào `main`. |

Lịch sử không bao giờ được viết lại trên `main` hoặc trên `release/1.0`. Mỗi
commit phải build được (`make bootstrap`) và vượt qua bộ kiểm tra
(`make test`).

### Kiến trúc CI/CD

Bốn workflow nằm dưới `.github/workflows/`:

| Workflow | Trigger | Nó làm gì |
|----------|---------|--------------|
| `ci.yml` | push, pull_request, tags | Cổng chính: bootstrap, snapshot verify, chain proof, differential suites, cc grid, macOS/Windows smokes, tooling. Các thay đổi chỉ docs bỏ qua các job nặng; một tag push phải mang phần `## [vX.Y.Z]` của nó trong RELEASES.md. |
| `release.yml` | version tags, manual dispatch | Build `hlc` đa nền tảng bản gốc + SHA256SUMS + GitHub Release. |
| `nightly.yml` | hàng ngày | Toàn bộ bộ kiểm tra tuần tự: cross-triples, size/memory/freeze gates, chain và pure bootstrap, proof engines, seeded fuzz. |
| `codeql.yml` | pushes đến `main`, hàng tuần | CodeQL (mở rộng bảo mật) trên công cụ lab và các workflow. |

Mỗi action bên ngoài được ghim đến một SHA commit chính xác (được
kiểm tra bởi Dependabot, một PR nhóm hàng tuần). `bin/` được cache trong CI
dựa trên hash nội dung của `snapshot/**` + `src/**`.

### Snapshot C được commit

`snapshot/hlc.c` — bản phát thải của chính trình biên dịch cho `src/hlc.hls`,
được mang theo trong cây — là hạt giống mà pure bootstrap biên dịch.
`snapshot/MANIFEST.json` ghi lại nó được cắt từ đâu, có địa chỉ
dựa trên nội dung. Hai quy định:

- **Không bao giờ chỉnh sửa hai file này bằng tay.** Quy luật điểm cố định
  (`make bootstrap`) và các quy luật manifest (`make snapshot-verify`)
  đều từ chối một chỉnh sửa bằng tay, đặt tên quy luật đã kích hoạt.
- **Nếu bạn thay đổi bất cứ thứ gì dưới `src/hlc.hls` hoặc `src/hlc/`, hãy chạy
  `make snapshot-regen` và commit `snapshot/hlc.c` +
  `snapshot/MANIFEST.json` CÙNG VỚI thay đổi của bạn** (hoặc cả hai).
  `make snapshot-prove` chạy dòng dõi freestanding — trình biên dịch no-libc
  suy xuất lại cùng các byte. `make snapshot-chain` chạy lại toàn bộ bootstrap
  như hai lần khởi độc lập và so sánh byte mọi hop; chạy nó trước khi gắn tag một bản release
  (`CC2=clang` cho dạng cross-compiler).

Bộ công cụ bảo vệ snapshot — `tools/hls-snap.hls` — chính là Halis,
được biên dịch bởi `bin/hlc`; không bước nào cần Python.

### Bảo vệ nhánh (áp dụng trên `main`)

- **Pull requests là bắt buộc** cho tất cả người push không phải admin; các
  push trực tiếp bị giới hạn cho chủ sở hữu repo.
- **CI phải pass** trên mọi PR: job lint (actionlint, shellcheck,
  hllint trên compiler/stdlib/core, spec-check), self-compilation byte-identical,
  no-libc cross-bootstrap ladder và chain proof, differential suites, gcc/clang grid,
  macOS và Windows smokes, và job tooling.
- **Lịch sử tuyến tính** — không có merge commits; rebase trước khi merge.
- **Không force-push, không xóa nhánh.**
- Tất cả các cuộc hội thoại review phải được giải quyết trước khi merge.

## Cách đóng góp

1. **Mở một issue** mô tả những gì bạn muốn thay đổi và lý do, và
   đợi phản hồi từ người bảo trì — điều này tránh lãng phí công sức nếu
   sự thay đổi nằm ngoài phạm vi.
2. **Fork hoặc tạo nhánh** từ `main`, đặt tên nhánh là `feature/<topic>`
   hoặc `fix/<topic>`.
3. **Thực hiện thay đổi** theo các quy ước dưới đây.
4. **Chạy các gate:**
   ```bash
   make test
   make bootstrap        # the pure-HLS fixed point
   make snapshot-chain   # the chain, twice over, byte for byte
   ```
   Nếu bạn đã chạm đến nguồn trình biên dịch, hãy thực hiện thêm `make snapshot-regen`
   và commit snapshot đã di chuyển cùng với thay đổi của bạn.
5. **Commit với một thông điệp rõ ràng** (xem định dạng dưới đây).
6. **Mở một pull request** vào `main`; tham chiếu đến issue
   (`Closes #N`).
7. **Phản hồi review** bằng cách push vào cùng một nhánh; không
   force-push trừ khi được yêu cầu.

## Quy ước

### Bố cục file

```
src/hlc.hls              # Compiler entry point (imports src/hlc/*.hls)
src/hlc/                 # Compiler modules: types, lexer, parser,
                         # checker, proof, codegen, PGO, SIMD, LTO...
snapshot/                # The committed C snapshot + manifest — the
                         # bootstrap seed; mutate only via
                         # make snapshot-regen, never by hand
core/                    # Freestanding runtime for bare-metal targets
std/                     # Standard library (pure HLS); large modules
                         # are a facade + parts under std/<module>/
tools/                   # The toolchain (mostly Halis) and the lab
                         # interpreter under tools/hlinterp/
examples/                # Demonstration programs
tests/ok/                # Valid programs (must compile + run)
tests/fail/              # Programs that MUST be rejected
tests/acc/*_acceptance.hls  # The acceptance gates, in Halis (one per law)
tests/run_tests.sh       # the suite driver over the Halis gates
Makefile, mk/            # Core targets; stage sections live in mk/
```

### Các module thư viện chuẩn

Mọi module dưới `std/` phải:

- Là **HLS thuần túy** — không có Python, không có C.
- **Không khai báo mệnh đề `uses`** trừ khi module liên quan rõ ràng đến
  I/O (ví dụ: `std.time` đọc đồng hồ). Các module thuần túy có thể được sử dụng
  bên trong trình biên dịch chính.
- **Tự chứa** — chỉ import các module khác trong `std/` hoặc `core/`.
- Đi kèm với **một test** dưới `tests/ok/feat_stdlib_<name>.hls`
  với các vector câu trả lời đã biết khi có thể.
- Đi kèm với **một ví dụ** dưới `examples/<name>_demo.hls`
   cho thấy cách sử dụng thực tế.

### Phong cách code HLS

- Thụt lề 4 khoảng trắng, không dùng tab (được thực thi bởi `.editorconfig`).
- `snake_case` cho hàm và biến, `PascalCase` cho
  struct và enum.
- Mọi hàm công khai đều có một dòng doc comment: nó làm gì, và mọi điều kiện panic.
- Sử dụng `panic` **chỉ cho các lỗi lập trình**. Các lỗi dự kiến sử dụng
  `Result[T, E]` từ `std.result`.
- Không có toán tử bitwise (`&`, `|`, `^`, `<<`, `>>`) — ngữ pháp
   không có. Phân tích thao tác bit thành phép nhân / chia lấy dư /
   phép chia trên `int64`, hoặc sử dụng `std.bits`.

### Tin nhắn commit

```
<area>: <imperative summary, <= 70 chars>

<optional body, wrapped at 72 chars>
```

Các khu vực được sử dụng trong repo này:

- `compiler:` — thay đổi đối với `src/hlc.hls` / `src/hlc/`
- `stdlib:` — thay đổi đối với `std/` hoặc `core/`
- `tools:` — thay đổi đối với `tools/`
- `tests:` — thay đổi đối với `tests/`
- `docs:` — chỉ tài liệu
- `ci:` — workflows, dependabot, gitignore, editorconfig
- `build:` — Makefile, packaging

## Các luật mà thay đổi của bạn phải tuân thủ

1. **I/O là một hiệu ứng được khai báo.** Một hàm không khai báo `uses`
   phải được đảm bảo tĩnh thực hiện không có tác vụ nào — console,
   files, clock, network, randomness, subprocess, concurrency.
2. **Mọi thao tác được kiểm tra.** Không có "chế độ nhanh" mới bỏ qua
   kiểm tra tràn hoặc giới hạn; chỉ có proof engine có thể loại bỏ
   một kiểm tra, và chỉ với một proof.
3. **Không có null, không có trạng thái chưa khởi tạo, không có globals ẩn.**
4. **API bị đóng băng.** Bề mặt v1.0 di chuyển ở một digest được ghim;
   để mở rộng nó cần `hls-freeze amend` với lý do viết và một tác giả,
   và sổ cái sửa đổi mang theo sự thay đổi. Một PR di chuyển bề mặt
   mà không có một sửa đổi sẽ bị từ chối.
5. **Định luật vi phân.** Trình thông dịch và bản build gốc phải tạo
   đầu ra giống hệt nhau trên mọi chương trình kiểm tra. Nếu bạn thêm
   một tính năng trình biên dịch, hãy thêm ít nhất một kiểm tra vi phân
   dưới `tests/ok/` sử dụng nó; nếu bạn thay đổi ngữ nghĩa, các kiểm tra
   hiện tại vẫn phải vượt qua — nếu không thì đó là một thay đổi phá vỡ
   và thuộc về phiên bản phụ tiếp theo.

Một PR vi phạm bất kỳ điều nào trong số này sẽ bị từ chối, bất kể lợi ích về hiệu suất.

## Phát hành

Phiên bản được cắt bởi maintainers:

- **Trên `main`:** phiên bản phụ tiếp theo phát hành theo từng phiên bản;
   một thẻ phiên bản yêu cầu phần `## [vX.Y.Z]` của nó trong [RELEASES.md](RELEASES.md)
   (cổng CI từ chối một thẻ không có nó), và workflow phát hành xây dựng các artifact.
- **Trên `release/1.0`:** các bản sửa lỗi trên `main` được backport với
   `hls-lts backport` (công cụ ghi trailer `Backported-from:` và từ chối mọi thứ
   không phải là bản sửa lỗi), và các bản phát hành patch được cắt với `hls-lts tag-patch`.
   Lịch sử của dòng được kiểm tra bởi ngày mỗi commit được tạo.

## Giấy phép

Bằng cách đóng góp, bạn đồng ý rằng các đóng góp của bạn được cấp phép
theo Giấy phép MIT (xem [LICENSE](../LICENSE)).
