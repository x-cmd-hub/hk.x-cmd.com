---
url: /mod/pacman/cookbook-1.md
---

# x pacman - 交互式搜索與管理軟件，一鍵切換鏡像源

## 交互式搜索軟件工具

`pacman` 是 Arch Linux 及其衍生發行版（如 Manjaro、EndeavourOS、ArcoLinux）的包管理器，用於安裝、升級和管理軟件包，支持二進制包和本地編譯的 AUR 包（配合 AUR 助手）。

為了提升軟件搜索和管理的效率，`x pacman` 提供了一個基於 `fzf` 的交互式 APP，用户可以在交互式 APP 中快速查找和查看各類軟件工具及其安裝信息。

::: tip
如果您的環境中沒有安裝 `fzf`，在執行 `x pacman` 命令時，`x-cmd` 會自動下載並啓動 `fzf`，您無需預裝 `fzf`
:::

```sh
x pacman
```

![x pacman](/image/mod/pacman.1_1.webp)

![x pacman](/image/mod/pacman.1_2.webp)

在交互式 APP 中，你可以使用模糊搜索查找軟件工具：

::::ul
:::li 左側窗口
顯示是軟件工具的包名
:::

:::li 右側窗口
顯示軟件工具的相關信息，如版本、依賴項等信息
:::

:::li 下一步操作
在選擇軟件按下回車鍵後，將提供下一步快捷操作菜單，如安裝或刪除軟件等
:::
::::

這種交互方式讓你無需記住複雜的 pacman 命令，就能高效地查找並管理系統中的軟件包。

## 快速切換 pacman 鏡像源

pacman 默認使用系統配置的鏡像源，但不同地區的鏡像源在速度和穩定性上可能有所不同。

為了讓下載更快、更穩定，可以使用以下命令切換鏡像源。例如，將 pacman 鏡像源設置為清華大學鏡像源（TUNA）：

```sh
x pacman mirror set tuna
```

![x pacman](/image/mod/pacman.1_3.webp)

運行上述命令後，`x pacman` 會自動更新 `/etc/pacman.d/mirrorlist` 配置文件並**刷新軟件包資料庫**。

此外，`x pacman` 還支持設置阿里雲、中國科學技術大學（USTC）等多個鏡像源，你可以運行 `x pacman mirror ls` 命令查看所有可用的鏡像源。

::: tip
使用 `x pacman mirror ls` 查看所有可用鏡像源
:::

---
[更多] 如果想進一步瞭解 pacman 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/pacman
