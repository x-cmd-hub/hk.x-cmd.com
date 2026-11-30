---
url: /mod/git/ci.md
---
# x git ci

記錄對倉庫的更改，支持 AI 自動生成提交信息


::: tip 不帶 `-m` 參數時，自動調用 AI 根據 `git diff` 生成符合 Conventional Commits 規範的提交信息。
傳入 `-m` 時使用指定的提交信息。其他參數透傳給原生 `git commit`。
:::


## Examples

示例: AI 自動生成提交信息（基於 git diff）

```sh
x git ci
```

示例: 指定提交信息

```sh
x git ci -m 'feat: add user login'
```

示例: 指定消息+作者，組合使用

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## Usage

```sh
x git ci|commit <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `git commit` 參數（--amend, --author, -S 等） |
