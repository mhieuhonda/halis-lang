# Halis trong VS Code

[English](../../../../editors/vscode/halis/README.md)

Thư mục này chứa cấu hình tô màu cú pháp `.hls`, lệnh của trình soạn thảo và bộ khởi chạy debug adapter.

## Nạp extension

Mở thư mục extension trong VS Code. Trong **Run and Debug**, dùng cấu hình Extension Development Host với các trường sau:

```json
{
    "name": "Run Halis extension",
    "type": "extensionHost",
    "request": "launch",
    "args": ["--extensionDevelopmentPath=${workspaceFolder}"]
}
```

Mở tệp `.hls` trong cửa sổ mới. Tô màu cú pháp không cần trình biên dịch hay language server.

## Gỡ lỗi chương trình

Dựng adapter từ gốc repo:

```sh
make bin/hls-dap
```

Nếu workspace không nằm trong bản clone, đặt `halis.debugAdapterPath` thành đường dẫn tuyệt đối tới adapter. Trên Windows, chọn `hls-dap.exe` nếu công cụ tạo tệp có đuôi `.exe`. Mở tệp `.hls` rồi chọn **Halis: Debug Program**, hoặc thêm cấu hình sau vào `.vscode/launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Debug Halis program",
            "type": "halis",
            "request": "launch",
            "program": "${workspaceFolder}/main.hls",
            "args": [],
            "stopOnEntry": true
        }
    ]
}
```

## Language server, định dạng và lint

Các lệnh LSP, định dạng và lint trong extension vẫn gọi script Python cũ. Repo hiện dựng công cụ native; trỏ `halis.languageServerPath` vào tệp native vẫn không bỏ được lớp gọi Python. Trong lúc các lệnh đó chưa được cập nhật, có thể dùng công cụ native từ terminal:

```sh
make bin/hls-lsp bin/hlfmt bin/hllint
bin/hls-lsp --check examples/hello.hls
bin/hlfmt -w examples/hello.hls
bin/hllint examples/hello.hls
```

Nếu không có script cũ, để `halis.formatOnSave` tắt. Debug adapter chạy riêng và không dùng `halis.pythonPath`.
