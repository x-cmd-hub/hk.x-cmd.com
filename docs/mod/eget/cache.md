---
url: /mod/eget/cache.md
---
# x eget cache

統一管理 eget 緩存（原始歸檔 + 抽取後的 snap binary）


::: tip eget 維護兩套緩存：
- `cache/<owner>--<repo>/<version>/<asset>` —— 原始下載的歸檔包，帶 SHA-256 校驗。
  - `snap/<owner>--<repo>/<version>/bin/<binary>` —— 抽取後可直接執行的 binary。

`snap` / `use` / `upgrade` 全部走 snap 緩存；`download` 默認歸檔。
:::

::: tip `clear` 對兩類緩存採用不同策略：歸檔每倉庫保留 N 個版本（默認 5）；snap 只保留 `.default-version`（當前 active 版本），其它版本視為過期。
snap 默認版本被 `clear` 保護 —— 想徹底清掉需要 `rm <owner/repo>` 或 `purge`。
:::


## Examples

列出所有緩存條目（帶 KIND / REPO / VERSION / BYTES 列）

```sh
x eget cache ls
```

顯示三類緩存（歸檔 / snap / use 列表）的路徑與佔用

```sh
x eget cache info
```

清理：歸檔每倉庫保留 5 個版本，snap 僅保留 .default-version

```sh
x eget cache clear 5
```

刪除某倉庫的歸檔 + snap 緩存

```sh
x eget cache rm jqlang/jq
```

用 URL 刪除（與 owner/repo 等價）

```sh
x eget cache rm https://github.com/jqlang/jq
```

全部清空（不可恢復）

```sh
x eget cache purge
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x eget cache ls](#x-eget-cache-ls) | 列出 archive + snap 緩存條目（TSV：KIND / REPO / VERSION / BYTES / PATH） |
| [x eget cache info](#x-eget-cache-info) | 顯示三類緩存的路徑與大小 |
| [x eget cache clear](#x-eget-cache-clear) | 清理舊版本（歸檔每倉庫保留 N 個，默認 5；snap 保留 .default-version） |
| [x eget cache purge](#x-eget-cache-purge) | 清空全部緩存（不可恢復） |
| [x eget cache rm](#x-eget-cache-rm) | 刪除某倉庫的歸檔 + snap 緩存 |


### x eget cache ls

列出 archive + snap 緩存條目（TSV：KIND / REPO / VERSION / BYTES / PATH）


- **Examples**:

列出所有緩存條目

```sh
x eget cache ls
```

只看前面幾條

```sh
x eget cache ls | head
```

- **Usage**:

```sh
x eget cache ls
```

### x eget cache info

顯示三類緩存的路徑與大小


- **Examples**:

顯示 archive / snap / use 列表的路徑與佔用

```sh
x eget cache info
```

- **Usage**:

```sh
x eget cache info
```

### x eget cache clear

清理舊版本（歸檔每倉庫保留 N 個，默認 5；snap 保留 .default-version）


- **Examples**:

清理：歸檔每倉庫保留 5 個版本，snap 僅保留 .default-version

```sh
x eget cache clear 5
```

移除所有歸檔，snap 僅保留 .default-version

```sh
x eget cache clear 0
```

- **Usage**:

```sh
x eget cache clear
```

### x eget cache purge

清空全部緩存（不可恢復）


- **Examples**:

全部清空（不可恢復，下次 use/snap 會重新下載）

```sh
x eget cache purge
```

- **Usage**:

```sh
x eget cache purge
```

### x eget cache rm

刪除某倉庫的歸檔 + snap 緩存


- **Examples**:

用 owner/repo 刪除

```sh
x eget cache rm jqlang/jq
```

用 URL 刪除（與 owner/repo 等價）

```sh
x eget cache rm https://github.com/jqlang/jq
```

- **Usage**:

```sh
x eget cache rm
```