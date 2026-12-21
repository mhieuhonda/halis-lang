# Halis in VS Code

[Tiếng Việt](../../../docs-vi/editors/vscode/halis/README.md)

This folder contains the `.hls` syntax grammar, editor commands, and the launcher for the Halis debug adapter.

## Load the extension

Open this folder in VS Code. In **Run and Debug**, use an Extension Development Host configuration with the following fields:

```json
{
    "name": "Run Halis extension",
    "type": "extensionHost",
    "request": "launch",
    "args": ["--extensionDevelopmentPath=${workspaceFolder}"]
}
```

Open a `.hls` file in the new window. Syntax highlighting does not need the compiler or a language server.

## Debug a program

Build the adapter from the repository root:

```sh
make bin/hls-dap
```

Set `halis.debugAdapterPath` to the absolute path to the adapter if the debug workspace is outside the checkout. Use `hls-dap.exe` on Windows if that is the file produced by your toolchain. With a `.hls` file open, choose **Halis: Debug Program**, or add this entry to `.vscode/launch.json`:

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

## Language server, formatting, and linting

The extension's LSP, format, and lint launchers still refer to legacy Python scripts. The current checkout builds native tools; setting `halis.languageServerPath` to a native binary does not remove the Python wrapper. Until those launchers are updated, use the native tools from a terminal:

```sh
make bin/hls-lsp bin/hlfmt bin/hllint
bin/hls-lsp --check examples/hello.hls
bin/hlfmt -w examples/hello.hls
bin/hllint examples/hello.hls
```

If you do not have the legacy scripts, leave `halis.formatOnSave` off. The debug adapter is launched separately and does not use `halis.pythonPath`.
