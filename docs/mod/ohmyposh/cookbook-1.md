---
url: /mod/ohmyposh/cookbook-1.md
---

# x ohmyposh - 美化終端

## 交互式預覽終端主題

`x ohmyposh` 為 [oh-my-posh](https://ohmyposh.dev) 設計的增強模組。只需執行以下命令，即可打開交互式 APP 來預覽多款終端主題。

```sh
x ohmyposh
```

![x ohmyposh](/image/mod/ohmyposh.1_1.webp)

::: tip
在交互式 APP 中，左邊是主題名稱，右邊是主題效果樣式。用户選擇回車後，即可選擇使用指定的終端主題
:::

## 查看當前正在使用的主題

以下命令可以查看當前正在使用的終端主題
```sh
x ohmyposh current
```

![x ohmyposh current](/image/mod/ohmyposh.1_2.webp)

## 設置主題

`x ohmyposh` 模組內置了 `120+` 種終端主題，你可以使用 `x ohmyposh ls` 命令查看所有可用的主題。

如果想要更改終端主題，可以使用 `x ohmyposh use` 命令，在全局環境中應用新的主題：

```sh
x ohmyposh use montys
x ohmyposh use half-life
```

## 不同環境使用不同主題

`x ohmyposh` 支持指定不同終端環境使用不同的主題，方便用户區分不同環境。

```sh
# 設置在 VSCode 終端環境使用 half-life 主題
x ohmyposh use --vscode half-life

# 設置在 Windows Terminal 環境使用 blueish 主題
x ohmyposh use --windows blueish
```

還可設置在不同 Shell 環境使用不同的主題。
```sh
# 設置在 PowerShell 環境使用 'montys' 主題
x ohmyposh use --shell powershell montys

# 設置在 Fish Shell 環境使用 'half-life' 主題
x ohmyposh use --shell fish half-life
```

## 自定義終端主題

`x ohmyposh` 模組支持用户自定義終端主題，用户可以創建自己的終端主題，並使用 `x ohmyposh use` 命令來應用自定義的主題。

```sh
x ohmyposh use /path/to/my-theme.json
```

::: info
x ohmyposh 支持 JSON 格式的自定義主題文件
:::

---
[更多] 如果想進一步瞭解 ohmyposh 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/ohmyposh
