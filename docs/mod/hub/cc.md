---
url: /mod/hub/cc.md
---
# x hub cc

雲端編譯腳本為二進制文件（支持 Go、Gop、Zig），默認下載到當前目錄

## Examples

雲端編譯腳本，二進制下載到當前目錄

```sh
x hub cc <file>
```

編譯並輸出到指定路徑

```sh
x hub cc -o <output_path> <file>
```

編譯並安裝到系統路徑

```sh
x hub cc -o /usr/local/bin/<name> <file>
```

## Usage

```sh
x hub cc <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 需要編譯的腳本文件路徑 |
