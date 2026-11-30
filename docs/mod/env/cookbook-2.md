---
url: /mod/env/cookbook-2.md
---

# x env (2) - 管理和升級軟件工具

## 升級已安裝的軟件

`x env` 能讓你的軟件管理更加方便。如果你需要升級已經安裝的軟件工具，以獲得新功能或修復已知問題，可以使用 `x env upgrade` 命令。

例如，升級 `deno` 的版本：

```sh
x env upgrade deno
x env upgrade deno=v2.2.2
```

<!-- [image] x env upgrade 升級軟件的輸出 -->
![x env upgrade](/image/mod/env.2_1.webp)

## 查看已在全局環境中使用的軟件工具

為了方便用户查看 `x env use` 命令安裝的軟件工具，默認在交互式環境下，`x env ls` 命令會提供交互式 APP。

```sh
x env ls
```

<!-- [image] 展示 x env ls 的交互式 APP -->
![x env ls 1](/image/mod/env.2_2.webp)
<!-- [image] 展示 x env ls 的下一步快捷操作菜單 -->
![x env ls 2](/image/mod/env.2_3.webp)

- 在交互式 APP 中：
    - **實時搜索**：在輸入框中鍵入關鍵詞，您可以快速搜索特定軟件工具。
    - **快捷操作菜單**：選擇某個軟件後，按下回車鍵將展示一系列操作選項，例如升級、刪除軟件等。

如果你想以簡單的列表形式查看，可以使用以下方式：

```sh
x env ls | cat
```

<!-- [image] 展示 x env ls 的列表形式 -->
![x env ls 3](/image/mod/env.2_4.webp)

這將輸出一個按行顯示的列表，幫助您快速瞭解已在全局環境中啓用的軟件工具。

## 列出已安裝的軟件工具

如果你想查看所有已安裝的軟件工具，無論是否在全局環境中啓用，可以使用 `-i` 命令選項來列出所有已安裝的工具：

```sh
x env ls -i
```

---
[更多] 如果想進一步瞭解 env 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/env
