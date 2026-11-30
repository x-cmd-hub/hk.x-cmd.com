---
url: /mod/git/cookbook-1.md
---

# x git - Git 命令增強工具

作為開發者，你是否每天都在和 Git 打交道？`x git` 在原生 Git 的基礎上增加了一系列實用功能，讓你的 Git 工作流更加高效。

## 快速上手

```sh
x git status          # 查看狀態
x git br              # 查看分支
x git lg              # 查看提交歷史
```

## 常用操作增強

告別繁瑣的 Git 操作：

::::ul
:::li `x git undo`
撤銷上一步操作，無論是暫存還是提交，都能輕鬆回退
:::

:::li `x git recent`
查看最近訪問過的分支，快速切換
:::

:::li `x git clean`
清理未跟蹤文件，支持交互式選擇
:::
::::

## 交互式操作

藉助 fzf 進行交互式選擇：

```sh
x git add -p          # 交互式暫存
x git br fz           # 交互式選擇分支
x git checkout fz     # 交互式切換
```

## 提交模板

規範提交信息，從模板開始：

```sh
x git commit          # 使用模板提交
x git cm "fix: bug"   # 快速提交
```

## 增強日誌

查看更直觀的提交歷史：

```sh
x git lg
```

## 別名一覽

| 命令 | 説明 |
|------|------|
| `x git st` | status |
| `x git br` | branch |
| `x git co` | checkout |
| `x git lg` | 增強日誌 |

::: tip
`x git` 完全兼容原生 Git 命令，你可以自由選擇使用增強功能還是原生命令。
:::
