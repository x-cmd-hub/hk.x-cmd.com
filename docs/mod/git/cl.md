---
url: /mod/git/cl.md
---
# x git cl

輕量克隆，跳過 LFS 大文件下載


::: tip `cl` 是 `clone` 的輕量版本，設置 GIT_LFS_SKIP_SMUDGE=1 跳過 LFS 文件下載。
適合快速瀏覽倉庫代碼，不需要大文件的情況。

需要完整克隆（包括 LFS 文件）請使用 `clone`。
:::


## Examples

示例: 輕量克隆 GitHub 倉庫，跳過 LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

## Usage

```sh
x git cl <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫路徑或 URL（支持 :gh/:gt/:gl 短名） |
| `#2` | 目錄 |
