# Tài liệu tiếng Việt — Halis

Thư mục này giữ bản dịch tiếng Việt của toàn bộ tài liệu Markdown trong repo. Tài liệu tiếng Anh vẫn là nguồn chân lý: khi có khác biệt, ưu tiên bản gốc tại gốc repo.

| Bản dịch | Tài liệu gốc | Nội dung |
| --- | --- | --- |
| [README.md](README.md) | [README.md](../README.md) | Giới thiệu Halis, các đảm bảo an toàn, cài nhanh, ví dụ ngôn ngữ |
| [SPEC.md](SPEC.md) | [SPEC.md](../SPEC.md) | Đặc tả đầy đủ ngôn ngữ: cú pháp, kiểu, effects, ownership, concurrency, FFI, bare-metal |
| [SECURITY.md](SECURITY.md) | [SECURITY.md](../SECURITY.md) | Chính sách bảo mật, phạm vi đảm bảo, bug bounty |
| [CONTRIBUTING.md](CONTRIBUTING.md) | [CONTRIBUTING.md](../CONTRIBUTING.md) | Hướng dẫn đóng góp, quy trình PR, chuẩn code |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | [CODE_OF_CONDUCT.md](../CODE_OF_CONDUCT.md) | Quy tắc ứng xử cộng đồng |
| [RELEASES.md](RELEASES.md) | [RELEASES.md](../RELEASES.md) | Nhật ký phát hành theo phiên bản |
| [LTS.md](LTS.md) | [LTS.md](../LTS.md) | Chính sách hỗ trợ dài hạn |
| [RC.md](RC.md) | [RC.md](../RC.md) | Trạng thái bản ứng viên phát hành v1.0.0 |
| [installation.md](installation.md) | [installation.md](../installation.md) | Hướng dẫn cài đặt chi tiết cho từng nền tảng |
| [benchmarks/README.md](benchmarks/README.md) | [benchmarks/README.md](../benchmarks/README.md) | Bộ benchmark và cách chạy, số liệu đối chiếu |
| [editors/vscode/halis/README.md](editors/vscode/halis/README.md) | [editors/vscode/halis/README.md](../../editors/vscode/halis/README.md) | Extension VS Code: cài đặt và sử dụng |

## Quy ước dịch

- **Khối mã giữ nguyên từng byte.** Mọi ví dụ code — kể cả comment tiếng Anh bên trong — được giữ đúng như bản gốc để luôn khớp với upstream và copy-paste được. Comment trong code là một phần của chương trình mẫu.
- **Thuật ngữ kỹ thuật** được dịch theo thông lệ tài liệu tiếng Việt; từ không có tên gọi tiếng Việt thông dụng (compiler có dịch, nhưng snapshot, bootstrap, freestanding, taint, sandbox…) được giữ nguyên tiếng Anh. Tên công cụ, tên hàm, tên kiểu, tên file không dịch.
- **Liên kết** trỏ đến bản tiếng Việt nếu có, ngược lại trỏ về tài liệu tiếng Anh gốc.
