---
url: /mod/gl/codeurl.md
---
# x gl codeurl

獲取 GitLab 資源地址

## Examples

獲取 x-cmd/x-cmd 倉庫默認分支的 README.md 原始文件地址

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd
```

獲取 x-cmd/x-cmd 倉庫 X 分支的 LICENSE/LICENSE.txt 原始文件地址

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## Usage

```sh
x gl codeurl <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 以 https://gitlab.com 開頭的資源地址 |
