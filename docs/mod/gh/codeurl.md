---
url: /mod/gh/codeurl.md
---
# x gh codeurl

獲取 GitHub 資源地址

## Examples

獲取 x-cmd/x-cmd 倉庫默認分支的 README.md 原始文件地址

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

獲取 x-cmd/x-cmd 倉庫 X 分支的 LICENSE/LICENSE.txt 原始文件地址

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

獲取 koalaman/shellcheck 倉庫的 GitHub-Actions wiki 文章的原始文件地址

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## Usage

```sh
x gh codeurl <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 以 https://github.com 開頭的資源地址 |
