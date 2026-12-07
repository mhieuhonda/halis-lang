# Bản thử nghiệm — Halis (HLS)

> **Bản gốc tiếng Anh:** [`../RC.md`](../RC.md).

Được tạo từ trạng thái thực tế của cây bởi `tools/hls-rc.hls` — tài liệu này được render, không được bảo trì. Không chỉnh sửa thủ công; tạo lại nó bằng `bin/hls-rc report --out RC.md`. `make rc-report-check` tạo lại bản sao đã commit với cùng render và từ chối sự chệch hướng.

## Ứng cử viên

- tag: **v1.0.0-rc.4** — bản thử nghiệm phát hành của v1.0.0, cắt tại roadmap Stage 149 (v1.0 Release Candidate 4, sign-off)
- anchor: commit `4015a7f79d2e99a6d9487bfdcba5cc5b777ed667`, cắt vào 2026-10-29 (ngày committer), được ghi trong `.hls-rc.json`
- freeze: bề mặt API bị đóng băng tại digest `02b449f3e1b23322...` (Stage 141, đóng băng tại 9dbed2e1138d kể từ release 0.159.0-alpha, điều tra được viết lại một lần trên chuỗi — sửa đổi 2 đã ghi nhận enum `irq_handler(N)` của trình phân tích cú pháp gốc); từ anchor này đến v1.0.0 bề mặt không thể di chuyển trừ qua chuỗi sửa đổi (`hls-freeze amend --reason ... --by ...`)
- successor: v1.0.0 — bản phát hành thực tế, bước cuối cùng của con đường dưới đây, cắt theo cách lần chạy thử khô cuối cùng đã tập diễn: hàng roadmap được đánh dấu, các marker được di chuyển, anchor nghỉ hưu với commit phát hành, tag được cắt, dòng LTS được mở (`hls-lts init --tag v1.0.0`), các window trở thành clock
- sign-off: **mhieuhonda**, 2026-10-29 — ứng cử viên mang sự phê duyệt của người ký; `bin/hls-rc signoff --check` tạo lại nó tại mỗi gate

## Sự sẵn sàng mà tag dựa vào

| luật | kết quả |
|-----|---------|
| luật repo | được giữ — root là một git repository |
| luật roadmap | được giữ — stages 1..149 đóng, tập mở là đệ quy từ Stage 150 |
| luật freeze | được giữ — freeze Stage 141, anchor tại 9dbed2e1138d |
| luật marker | được giữ — changelog, snapshot manifest và editor manifest đều nói 1.0.0-rc.4 |
| luật snapshot | được giữ — snapshot/hlc.c có mặt — bootstrap seed đi cùng ứng cử viên |
| luật lts | được giữ — LTS.md đã được xuất bản, không có dòng nào được tuyên bố — chính sách là lời hứa cho đến khi v1.0.0 làm nó thành clock |

## Luật freeze — những gì được đưa vào giữa ứng cử viên và v1.0.0

| class | có thể được đưa vào | quy tắc |
|-------|----------|----------|
| BUGFIX | có | fix / bugfix / revert / hotfix / regression |
| CHORE | có | chore / release / docs / test / ci / meta |
| FEATURE | không | feat / feature / add / stage / spec / stdlib / perf / opt / refactor |
| UNKNOWN | không | không có prefix được công nhận — fail-closed |

Một BUGFIX thêm một file `std/` hoặc `core/`, giới thiệu một hàm public mới, hoặc chỉnh sửa SPEC.md được phân loại lại thành FEATURE thực sự của nó (cửa diff). `bin/hls-rc gate` duyệt qua phạm vi từ anchor và đặt tên cho mọi vi phạm sha theo sha; `make rc-gate` là cửa phát hành.

## Con đường đến v1.0.0

- Stage 149 — v1.0 Release Candidate 4 (sign-off) [✅]
- Stage 150 — **HLS v1.0 — LTS release** [⬜]

Chính sách LTS ([LTS.md](../LTS.md)) bắt đầu tại v1.0.0: ngày `hls-lts init --tag v1.0.0` chạy, các window hỗ trợ trở thành clock. Ứng cử viên này không mở dòng LTS nào — một LTS trước v1.0.0 là mâu thuẫn. Cho đến lúc đó, luật freeze ở trên là thứ duy chắn giữa cây và bản phát hành, và `make rc-readiness` / `make rc-gate` / `make rc-report-check` giữ mọi sự thật trên trang này được tạo lại.
