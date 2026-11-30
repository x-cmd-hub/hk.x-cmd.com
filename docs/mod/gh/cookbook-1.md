---
url: /mod/gh/cookbook-1.md
---

# 基本使用


::: tip
為何再造輪子 ? 相比 gh 有什麼優勢
:::

1. `x gh` 在內部使用了很久 ( 2021 年 ), 集成了很多功能.
2. 體積更輕, 集成在 x-cmd 的 1MB 的安裝包裏; 僅依賴 curl
3. 我們希望更一致的 TUI 和交互, 我們用同樣的設計完成 gitlab, gitee, codeberg, gitea, forgejo 的 CLI

## x-cmd 的 pkg 引入了 gh 這個包

注意, x-cmd 同時支持用户方便使用官方 gh 命令:

::::ul
::: li 長期啓用官方 `gh`

```bash
x env use gh
```
:::

::: li 臨時試用 `gh`

```bash
x env try gh  # 或者僅在當前 session 激活
```
:::
::::
