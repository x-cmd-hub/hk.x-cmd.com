---
url: /mod/git/clone.md
---
# x git clone

完整克隆，支持所有選項，克隆後自動應用 gitconfig


::: tip `clone` 是完整功能的克隆命令，支持所有 git clone 選項。
克隆後會自動進入目錄並應用 `x git config apply`。

支持多種快捷 URL 格式：
- `:gh/user/repo` → git@github.com:user/repo
- `:gt/user/repo` → git@gitee.com:user/repo
- `:gl/user/repo` → git@gitlab.com:user/repo
- `repo` → 使用默認 owner 自動補全
:::


## Usage

```sh
x git clone <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫路徑或 URL（支持 :gh/:gt/:gl 短名） |
| `#2` | 目錄 |
