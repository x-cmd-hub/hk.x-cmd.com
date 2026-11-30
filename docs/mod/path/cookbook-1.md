---
url: /mod/path/cookbook-1.md
---

<Terminal demo="/cookbook/mod/path.cn.json" size="large" />

# x path - 處理 PATH 變量

## 交互式查看 PATH 引入的目錄

執行 `x path` 命令後，**x-cmd** 會提供一個交互式 APP，用户能夠以此查看 PATH 引入的目錄和更多的詳細信息。

```sh
x path
```

![x path](/image/mod/path.1_1.webp)

在交互式 APP 中，左列為 PATH 引入的目錄，右列為文件包含的可執行文件。並且，APP 支持進一步查看可執行文件的信息。

::: tip
在選擇選項按下回車鍵後，x-cmd 會提供下一步的操作菜單，比如切換到選擇的目錄、從 PATH 中移除選擇的目錄等
:::

## 使用 rm 子命令，移除 PATH 中的目錄

`x path` 對 PATH 變量的影響僅限於當前會話環境，它不會影響全局環境的 PATH 變量。

比如移除當前會話環境中 PATH 變量引入的 `/opt/homebrew/bin` 目錄。

```sh
x path rm /opt/homebrew/bin
```

## 使用 uniq 子命令，去除 PATH 中重複出現的目錄

在 PATH 中存在多個相同的目錄時，使用 `x path rm <dir>` 命令會從 PATH 中移除所有的目錄。

如果你想去除多餘的相同目錄，執行 `x path uniq` 命令能快速去重。

```sh
x path uniq
```

::: info
x path uniq 可以快速去除 PATH 中重複出現的目錄，保持 PATH 整潔
:::
