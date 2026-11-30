---
url: /mod/theme/cookbook-1.md
---

<Terminal demo="/cookbook/mod/theme.1.cn.json" size="large" />

# x theme (1) - 美化終端

## 交互式預覽終端主題

`x theme` 模組可用於修改命令列提示符的顯示樣式和 `x-cmd` 交互部件的配色，讓你的終端更賞心悦目、更個性化。

只需執行以下命令，即可打開交互式 APP，直觀地瀏覽和預覽不同的終端主題：

```sh
x theme
```

![x theme](/image/mod/theme.1_1.webp)

- 在交互式 APP 中，你可以方便地選擇和調整主題：
    - **上半部分**顯示主題列表：
        - **最左側**是主題類別，如 `cvus`、`scv` 等；
        - **中間部分**代表不同的組件搭配方案，如 `el` 適用於簡潔風格，`dracula` 適用於暗黑風格；
        - **最右側**是配色方案，例如 `blue-1`、`orange-2` 等。
    - **下半部分**顯示當前選中主題的實時預覽效果，讓你在應用前先行體驗。

## 查看當前正在使用的主題

主題的命名規則遵循 `<組件搭配方案/配色方案>` 的格式，如 `el/1`、`el/blue-2`。

`el` 表示組件搭配方案，`blue` 表示以藍色為主調色，`1` 表示顏色偏明亮，`2` 表示顏色偏暗淡。

```sh
x theme current
```

![x theme current](/image/mod/theme.1_2.webp)

## 設置主題

`x theme` 模組內置了 `120+` 種主題，你可以使用 `x theme ls -a` 命令快速查看所有可用主題。

如果想要更改終端主題，可以使用 `x theme use` 命令，在全局環境中應用新的主題：

::::ul
::: li 應用主題 `el`

```sh
x theme use el
```

:::
::: li 應用主題 `dracula/orange-1`

```sh
x theme use dracula/orange-1
```

:::
::: li 隨機主題模式

```sh
x theme use random
```

:::
::::

![x theme use random](/image/mod/theme.1_3.webp)

::: tip
上述的 `random` 是一個隨機主題模式，每次打開新的 shell 會話時都會自動抽取一個不同的主題，讓終端界面保持新鮮感。（算是一個彩蛋主題~）
:::

---
[更多] 如果想進一步瞭解 theme 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/theme
