---
url: /mod/line/contain.md
---
# x line contain

檢查文件或標準輸入是否包含目標字符串，找到則返回 0。

## Examples

檢查文件是否包含 "pattern"，如果存在則打印 "found"。

```sh
x line contain pattern /path/to/file && echo "found"
```

## Usage

```sh
x line contain
```