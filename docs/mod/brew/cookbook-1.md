---
url: /mod/brew/cookbook-1.md
---

<Terminal demo="/cookbook/mod/brew.1.cn.json" size="large" />

# x brew (1) - 交互式 UI 與鏡像源管理

## 交互式搜索軟件工具

執行 `x brew` 命令後，**x-cmd** 會提供一個 `fzf` 交互式 APP，用户能夠以此搜索各種軟件工具和軟件的安裝信息。

```sh
x brew
```

![x brew](/image/mod/brew.1_1.webp)

在交互式 APP 中，左側一列是軟件工具的包名，右側窗口顯示軟件工具的安裝信息，如版本、依賴項。

## 更改 Homebrew 的鏡像源

`x brew` 使用 `$HOMEBREW_PREFIX/etc/homebrew/brew.env` 文件配置 `Homebrew` 的下載源。

使用以下命令即可設置 `Homebrew` 的下載源為清華大學鏡像源。

```sh
x brew mirror set tuna
```

此外，`x brew` 還支持設置阿里雲、中國科學技術大學等鏡像源，你可以運行 `x brew mirror ls` 命令查看。

## 常用命令

::::ul
:::li 安裝軟件包
```sh
x brew install node
```
:::

:::li 搜索軟件包
```sh
x brew search python
```
:::

:::li 列出已安裝
```sh
x brew list
```
:::

:::li 升級所有
```sh
x brew upgrade all
```
:::
::::

::: tip
在 macOS 上使用 Homebrew 遇到下載慢的問題？試試 `x brew mirror set tuna` 切換到清華鏡像！
:::

---
[更多] 如果想進一步瞭解 brew 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/brew
