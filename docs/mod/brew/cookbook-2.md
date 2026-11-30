---
url: /mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.cn.json" size="large" />

# x brew (2) - Homebrew 下載量統計與隱私設置

## 獲取 Homebrew 官方統計的軟件下載量數據

`x brew` 支持查看 `Homebrew` 核心程序包、cask 軟件等的下載安裝數據。

```sh
x brew analytics data
```

![x brew analytics data](/image/mod/brew.2_1.webp)

此外，還支持指定輸出格式和查詢的天數，如以 `CSV` 格式輸出 `Homebrew` cask 軟件最近 30 天中下載量前 10 的包。

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## 關閉 Homebrew 的跟蹤分析

`Homebrew` 默認會收集用户的使用數據，如軟件安裝、卸載、更新等操作數據，以優化軟件的安裝和使用體驗。

如果你對此存在疑慮，可以運行以下命令關閉：

```sh
x brew analytics off
```


---
[更多] 如果想進一步瞭解 brew 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/brew
