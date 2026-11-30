---
url: /mod/cb/codeurl.md
---
# x cb codeurl

獲取 Codeberg 資源地址

## Examples

獲取 x-cmd/x-cmd 倉庫默認分支的 README.md 原始文件地址

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd
```

獲取 x-cmd/x-cmd 倉庫 X 分支的 LICENSE/LICENSE.txt 原始文件地址

```sh
x cb codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## Usage

```sh
x cb codeurl <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 以 https://codeberg.org 開頭的資源地址 |
