---
url: /mod/pkg/cookbook-1.md
---

# x pkg - 命令列工具下載與管理

還在為安裝命令列工具而發愁？不想使用複雜的包管理器？`x pkg` 正是為你準備的！500+ 精選工具，無需 root 權限，一鍵安裝即用。

## 快速上手

安裝工具，只需一行：

```sh
x pkg install jq       # 安裝 jq
x pkg install fzf     # 安裝 fzf
x pkg install bat     # 安裝 bat
```

## 三種使用模式

`x pkg` 為你提供了靈活的使用方式：

::::ul
:::li 直接執行
不安裝，直接調用，不污染環境
```sh
x jq '.foo' data.json
```
:::

:::li 會話使用
當前 shell 會話可用
```sh
x pkg try jq
jq '.foo' data.json
```
:::

:::li 全局安裝
永久加入 PATH，所有 Shell 可用
```sh
x pkg use jq
jq '.foo' data.json
```
:::
::::

## 工具搜索

不知道有沒有需要的工具？先搜索：

```sh
x pkg search json      # 搜索 JSON 相關工具
x pkg search git       # 搜索 Git 相關工具
x pkg ls               # 列出所有可用工具
```

## 工具管理

安裝後的管理同樣簡單：

```sh
x pkg ls installed     # 查看已安裝
x pkg rm <tool>        # 卸載工具
x pkg upgrade          # 升級工具
```

## 工具分類

`x pkg` 精選了各類常用工具：

*   **開發工具**：git, docker, kubectl
*   **文本處理**：jq, yq, fzf, bat
*   **系統工具**：htop, btop, curl, wget
*   **網絡工具**：httpie, curlie

::: tip
所有工具都經過測試和優化，確保在不同平台上都能穩定運行。無需擔心依賴問題！
:::
