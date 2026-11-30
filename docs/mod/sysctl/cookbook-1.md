---
url: /mod/sysctl/cookbook-1.md
---

# x sysctl | 增強版內核參數查看工具

`sysctl` 是查看和修改內核參數的命令，但原生命令輸出冗長且不易閲讀。**x sysctl** 提供了更直觀的交互式界面，讓內核參數查看變得簡單高效。

## 快速上手

### 交互式瀏覽（默認）

```bash
x sysctl
```

在終端中啓動交互式 TUI 界面：
- 支持鍵盤上下滾動瀏覽
- 實時顯示參數名和當前值
- 按 `q` 退出

### 搜索特定參數

```bash
x sysctl fz
```

啓動 fzf 交互式搜索：
- 輸入關鍵詞實時過濾（如 `vm` 查看虛擬機相關參數）
- 支持模糊匹配
- 回車查看選中參數詳情

### 腳本處理（TSV 格式）

```bash
x sysctl --tsv
```

以 TSV 格式輸出，適合腳本處理：
```
vm.swapusage	kern.osrevision	hw.memsize
...
```

## 常用場景

### 查看內存相關參數

```bash
x sysctl fz
# 然後輸入：memsize
```

快速找到 `hw.memsize`、`hw.memsize_usable` 等內存相關參數。

### 查看系統版本信息

```bash
x sysctl | grep kern.osrelease
```

### 導出所有參數到文件

```bash
x sysctl --tsv > sysctl_all.txt
```

## 輸出格式對比

| 格式 | 命令 | 用途 |
|------|------|------|
| **TUI** | `x sysctl` | 交互式瀏覽 |
| **TSV** | `x sysctl --tsv` | 腳本處理 |
| **CSV** | `x sysctl --csv` | 表格導入 |
| **Raw** | `x sysctl --raw` | 原始格式 |

## 與原生 sysctl 的區別

| 功能 | 原生 sysctl | x sysctl |
|------|-------------|----------|
| 交互式瀏覽 | ❌ | ✅ TUI 界面 |
| 模糊搜索 | ❌ | ✅ fzf 支持 |
| 結構化輸出 | ❌ | ✅ TSV/CSV |
| 查看所有參數 | `sysctl -a` | `x sysctl --tsv` |

## 注意事項

- **只讀模式**：x sysctl 主要用於查看參數，修改參數仍需使用原生 `sysctl`
- **權限**：某些敏感參數需要 root 權限才能查看
- **macOS vs Linux**：參數名有所不同，x sysctl 會自動適配
