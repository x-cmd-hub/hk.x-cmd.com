---
url: /mod/man/cookbook-1.md
---

# x man - 增強版 man 命令

`x man` 命令是對標準 `man` 命令的增強，它提供了更便捷的 man page 查詢和使用體驗，包括使用 `fzf` 進行模糊搜索、使用 `mankier` 進行命令解釋以及直接查找 tldr 頁面等功能。


## 快速上手

```sh
x man ls          # 查看 ls 手冊
x man git         # 查看 git 手冊
```

## 基本用法

`x man` 命令的基本用法如下：

```bash
x man [OPTION] [keyword]
```

或者使用更簡潔的語法：

```bash
x man :[keyword]
```

其中 `keyword` 為你要查找的命令或關鍵字。


## 主要功能

### 1. 使用 fzf 進行模糊搜索

`x man` 默認使用 `fzf` 提供交互式的 man page 列表，方便你快速找到目標文檔。  無需任何參數，直接運行 `x man` 即可體驗：

```bash
x man
```

<!-- ![x man fzf](/image/mod/xman_fzf.png)  *(此處應替換為實際截圖)* -->
*(請替換 `/image/mod/xman_fzf.png` 為實際的截圖文件路徑)*


### 2. 直接查找 tldr 頁面

使用 `:` 前綴可以快速查找 tldr 頁面：

```bash
x man :ssh
```

這將直接顯示 `ssh` 命令的 tldr 頁面，提供簡潔明瞭的命令使用説明。


### 3. 使用 mankier 解釋命令

使用 `--explain` 或 `-e` 選項，可以使用 `mankier`  對命令進行更詳細的解釋：

```bash
x man -e ssh
```

這將使用 `mankier`  對 `ssh` 命令進行解釋，提供更易於理解的説明。


### 4. 使用關鍵字搜索 man page

使用 `-k` 選項可以根據關鍵字搜索 man page：

```bash
x man -k disk
```

這將使用交互式 UI 列出所有包含 "disk" 關鍵字的 man page。


##  高級用法

###  自定義配置 (未來功能，此處僅作展望)

未來版本可能會支持自定義配置，例如指定 `fzf` 的主題或其他個性化設置。


##  總結

`x man` 命令通過整合 `fzf` 和 `mankier` 等工具，極大地提升了 man page 的查找和使用效率。  無論是快速查找命令文檔，還是深入理解命令用法，`x man` 都能提供便捷的解決方案。
請訪問 [https://x-cmd.com/mod/man](https://x-cmd.com/mod/man) 獲取更多信息。


