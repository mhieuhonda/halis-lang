# Halis — Extension VS Code

> **Bản gốc tiếng Anh:** [`../../../../editors/vscode/halis/README.md`](../../../../editors/vscode/halis/README.md).

Extension chính thức cho chuỗi công cụ Halis trong VS Code. Nó tích hợp
trình ngôn ngữ `hls-lsp`, định dạng `hlfmt`, bộ kiểm tra `hllint`
và trình gỡ lỗi `hls-dap` vào trình soạn thảo.

## Tính năng

- **Trình ngôn ngữ** — LSP đầy đủ thông qua `tools/hls-lsp.py`:
  - hiển thị thông tin với các kiểu suy luận
  - đi đến định nghĩa (liên file, theo dõi import)
  - tìm tham chiếu, đổi tên trên các tài liệu mở
  - ký hiệu tài liệu (dàn ý)
  - chẩn đoán — lỗi kiểu và hiệu ứng khi gõ
  - hoàn thiện từ khóa, hàm dựng sẵn và định danh
- **Định dạng** — lệnh `Format File` chạy `hlfmt -w` trên tài liệu
  đang hoạt động; bật `halis.formatOnSave` để định dạng khi lưu.
- **Bộ kiểm tra** — lệnh `Lint File` chạy `hllint --strict` và
  hiển thị đầu ra trong một kênh riêng; `halis.lintOnSave`
  lặp lại khi lưu.
- **Trình gỡ lỗi** — gỡ lỗi một chương trình Halis qua bộ chuyển đổi gỡ lỗi
  (`bin/hls-dap`, bộ chuyển đổi gốc, Giao thức Bộ chuyển đổi Gỡ lỗi qua stdio):
  - điểm ngắt được xác thực với AST thực (một dòng không có câu lệnh
    sẽ bật sang câu lệnh gần nhất và thông báo)
  - bước qua / bước vào / bước ra, dừng khi nhập, tạm dừng
  - xem biến: cục bộ với kiểu khai báo, trường struct, payload enum,
    phần tử list
  - bảng điều khiển gỡ lỗi đánh giá biểu thức thực trong khung tạm dừng
    (số học, chuỗi trường, hàm người dùng, hàm dựng sẵn)
  - các panic dừng chương trình tại vị trí panic với thông báo và stack thực
    (bộ lọc ngoại lệ `panics`, bật theo mặc định)
  - các tác vụ được tạo hiện như các luồng với stack riêng

## Gỡ lỗi

Thêm cấu hình khởi chạy vào `.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "halis",
            "request": "launch",
            "name": "Debug Halis program",
            "program": "${workspaceFolder}/main.hls",
            "args": [],
            "stopOnEntry": false
        }
    ]
}
```

Hoặc chạy `Halis: Debug Program` từ bảng lệnh palette với một file `.hls` được mở. Bộ chuyển đổi được khởi động tự động với Python được cấu hình (`halis.pythonPath`); chỉ định `halis.debugAdapterPath` đến một nhị phân `hls-dap` cụ thể để ghi đè tự động phát hiện.

## Cài đặt

Extension là một plugin thư mục đơn (không cần bước build npm).
Để cài đặt cục bộ để phát triển:

```bash
cd editors/vscode/halis
npm install vscode-languageclient   # the one LSP dependency
# Then in VS Code: "Extensions: Install from Location..."
# and pick the editors/vscode/halis folder.
```

Để chạy trong Extension Development Host:

1. Mở thư mục `editors/vscode/halis` trong VS Code.
2. Nhấn `F5` (hoặc *Run > Start Debugging*).
3. Một cửa sổ mới mở với Halis extension được tải.

## Cấu hình

| Cài đặt | Mặc định | Mô tả |
|---------|---------|-------------|
| `halis.languageServerPath` | `""` | Đường dẫn đến `hls-lsp.py`. Rỗng = tự động phát hiện. |
| `halis.debugAdapterPath` | `""` | Đường dẫn đến nhị phân `hls-dap`. Rỗng = tự động phát hiện. |
| `halis.formatOnSave` | `false` | Chạy `hlfmt -w` khi lưu. |
| `halis.lintOnSave` | `true` | Chạy `hllint` khi lưu. |
| `halis.pythonPath` | `"python3"` | Trình thông dịch cho toolchain (LSP, formatter, linter, debug adapter). |

## Tự động phát hiện

Khi một cài đặt đường dẫn là rỗng, extension sẽ tìm kiếm:

1. `<workspace>/tools/<tool>.py` (`hls-lsp.py`, `hlfmt.py`,
   `hllint`, `hls-dap`)
2. tên công cụ trên `PATH` (cho các cài đặt toàn hệ thống)
