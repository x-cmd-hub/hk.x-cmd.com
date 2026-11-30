---
url: /mod/starship/cookbook-1.md
---

# x starship - 美化終端

## 交互式預覽終端主題

`x starship` 為 [starship](https://starship.rs) 設計的增強模組。只需執行以下命令，即可打開交互式 APP 來預覽多款終端主題。

```sh
x starship
```

![x starship](/image/mod/starship.1_1.webp)

::: tip
在交互式 APP 中，左邊是主題名稱，右邊是主題效果樣式。用户選擇回車後，即可選擇使用指定的終端主題
:::

## 查看當前正在使用的主題

以下命令可以查看當前正在使用的終端主題
```sh
x starship current
```

![x starship current](/image/mod/starship.1_2.webp)

## 設置主題

`x starship` 模組內置多種終端主題，你可以使用 `x starship ls` 命令查看所有可用的主題。

如果想要更改終端主題，可以使用 `x starship use` 命令，在全局環境中應用新的主題：

```sh
x starship use gruvbox-rainbow
x starship use pastel-powerline
```

## 不同環境使用不同主題

`x starship` 支持指定不同終端環境使用不同的主題，方便用户區分不同環境。

```sh
# 設置在 VSCode 終端環境使用 jetpack 主題
x starship use --vscode jetpack

# 設置在 Windows Terminal 環境使用 pastel-powerline 主題
x starship use --windows pastel-powerline
```

還可設置在不同 Shell 環境使用不同的主題。
```sh
# 設置在 PowerShell 環境使用 'pastel-powerline' 主題
x starship use --shell powershell pastel-powerline

# 設置在 Fish Shell 環境使用 'jetpack' 主題
x starship use --shell fish jetpack
```

## 自定義終端主題

`x starship` 模組支持用户自定義終端主題，用户可以創建自己的終端主題，並使用 `x starship use` 命令來應用自定義的主題。

```sh
x starship use /path/to/my-theme.json
```

::: info
x starship 支持 JSON 格式的自定義主題文件
:::

---
[更多] 如果想進一步瞭解 starship 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/starship
