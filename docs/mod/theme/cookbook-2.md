---
url: /mod/theme/cookbook-2.md
---

<Terminal demo="/cookbook/mod/theme.2.cn.json" size="large" />

# x theme (2) - 提升終端體驗

## 在命令列提示符上添加表情（emoji）

`x theme` 模組允許用户在命令列提示符上添加各種 `emoji`，讓你的終端更具個性和趣味性。

例如，在當前會話的命令列提示符上加入點贊(👍)表情或顯示中山當天的天氣：

```sh
x theme feature try emoji 👍
x theme feature try emoji "$( curl -s "wttr.in/中山?format=%c" )"
```

![x theme feature - emoji](/image/mod/theme.2_1.webp)

如果你希望為全局環境中的命令列提示符添加某些 `emoji`，可以使用類似以下命令：

```sh
x theme feature use emoji 👍
```

## 調整命令列提示符的符號（symbol）

`x theme` 模組提供了修改命令列提示符符號的功能。如果你對某些文化或符號感興趣，想在提示符中展示特定的文化符號，可以嘗試以下命令。

例如，嘗試將當前會話命令列提示符的符號更改為道教文化的字符，或是埃及文化的字符：

```sh
x theme feature try symbol --topic dao
x theme feature try symbol --topic egypt
```

![x theme feature - symbol](/image/mod/theme.2_2.webp)

## 使用 transient 功能

為了讓用户在使用終端時能夠更加專注於當前操作，避免被冗餘的信息分散注意力，`x theme` 模組還提供了一個強大的功能 —— `transient`。

啓用 transient 功能後，在每次命令執行時會自動清除舊的命令列提示符內容，減少無關信息的顯示。

```sh
x theme feature try transient_enable always
```

![x theme feature - transient](/image/mod/theme.2_3.webp)

---
[更多] 如果想進一步瞭解 theme 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/theme
