---
url: /start/ls.md
---

# ls -- 文件瀏覽

文件瀏覽和管理是高頻操作，x-cmd 除了收錄 yazi、eza、lf、ranger，還開發了僅依賴 shawk 的 `ls`、`stat`，以及基於 fzf 的 `ll`。

不同工具適用於不同場景，建議根據實際需求選擇。

## x-cmd 模組

::::ul
:::li ls 模組
- 只依賴 shell/awk，無第三方依賴
- 安裝 x-cmd 1MB 核心包即可使用
- 適合目錄較深的瀏覽，如 Java 項目源碼目錄
:::

:::li stat 模組
- 只依賴 shell/awk
- 查看文件詳細狀態
:::

:::li ll 模組
- 依賴 fzf（自動下載）
- 適合大量文件的文件夾中搜索定位
- 方向鍵快速前進後退
- 利用通用工具預覽數據（jq、yq、bat 等）
:::
::::

## pkg 工具

### eza

eza 是 exa 的後繼項目，Rust 編寫，支持多種瀏覽模式。

```bash
x eza
```

```bash
x env use eza
eza
```

### yazi

```bash
x yazi
```

Rust 編寫的終端文件管理器。

### lf

```bash
x lf
```

或

```bash
x env use lf
lf
```

### ranger

Python 編寫的文件管理器。

## 扁平化文件定位

- **find**：傳統查找命令
- **fd**：更友好的 find 替代
- **rg**：遞歸搜索文件內容

## 生成目錄樹

### tree 命令

```bash
x cosmo tree
```

### eza --tree

```bash
x eza --tree
x eza -T
```

## 總結

不同場景選擇不同工具：

| 場景 | 推薦工具 |
|------|----------|
| 輕量瀏覽 | ls、stat |
| 大量文件搜索 | ll |
| 現代列表 | eza |
| 完整文件管理器 | yazi、lf、ranger |
| 目錄樹 | tree、eza -T |
| 文件查找 | fd、rg |

x-cmd 降低安裝門檻，用户可更自由地根據場景選擇合適工具。
