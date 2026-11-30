---
url: /mod/stat.md
---
# x stat

顯示文件或文件系統的狀態信息。

顯示詳細的元數據，包括權限、所有者、大小、時間戳和其他文件屬性。

## Examples

示例: 以 TUI 方式查看當前路徑下所有文件的詳細信息

```sh
x stat
```

示例: 查看 file.txt 的詳細狀態信息

```sh
x stat file.txt
```

示例: 顯示根目錄的文件系統狀態

```sh
x stat -f /
```

示例: 以 JSON 格式輸出文件狀態

```sh
x stat -j file.txt
```

示例: 啓動交互式 UI 瀏覽文件狀態

```sh
x stat --app
```

## Usage

```sh
x stat <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 文件 |
