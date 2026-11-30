---
url: /mod/eget/usels.md
---
# x eget usels

列出所有 use 安裝的記錄（owner/repo 與 binary 名），TSV 格式帶表頭

## Examples

列出全部安裝記錄

```sh
x eget usels
```

統計安裝條數（跳過表頭）

```sh
x eget usels | tail -n +2 | wc -l
```

過濾特定倉庫

```sh
x eget usels | grep ripgrep
```

## Usage

```sh
x eget usels
```