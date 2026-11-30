---
url: /start/developer.md
---

# 給開發工程師的介紹

作為腳本開發愛好者，x-cmd 的目標一句話概括:

> 如何讓我們編寫的腳本，能夠在不同環境下，快速部署運行。

## 需要解決的問題

::::ol
:::li 下載腳本
:::

:::li 安裝運行時依賴
按需下載腳本語言環境，觸發依賴庫的安裝，觸發運行
:::
::::

如果延續採用 TypeScript/Node.js 或 Golang 來解決，相當輕鬆。事實上早期第一個版本採用 TypeScript 編寫，實現了類似 npx 的功能。後因啓動效率問題用 Go 重寫。直到三年前，開始在 bash 和 posix-shell 探索可能的解決方案。經過三年摸索，x-cmd 終於成形。

## 如今的 x-cmd，基本上可以做到 asdf 的功能

::::ul
:::li 功能覆蓋
asdf 功能（asdf = nvm + pyenv + sdkman + 各種語言環境管理器）
:::

:::li 技術差異
asdf 採用 bash 編寫，x-cmd 採用兼容性更強的 posix-shell 和 awk。作為後發者，x-cmd 在加載和啓動時間開銷遠遠更小
:::

:::li 包數量
asdf 可安裝工具（800+）相對 x-cmd（500+）更多。x-cmd 為保證下載源穩定和安全，直接對大部份工具進行重新打包和發佈，工作量很大
:::

:::li 生態互補
x-cmd 提供 asdf 模組，asdf 用户可採用 asdf 模組直接使用 asdf 龐大生態。asdf 依賴 git，x-cmd 可在不方便全局安裝 git 的環境自動在本地用户環境下載並安裝 git，以最低入侵性原則使用
:::
::::

## git 增強

::::ul
:::li git 模組
提供 git 領域常用命令的增強 —— 例如從一個倉庫永久性刪除一個文件
:::

:::li gitconfig 模組
提供針對項目的聲明式配置功能
:::

:::li githook
提供類似於 husky 的功能
:::

:::li CLI 工具
採用 sh/awk 實現輕量級但交互性極強的 [gh](/mod/gh.md)、[gt](/mod/gt.md) 等常用 git 服務 CLI
:::
::::

## AI/LLM

（待補充）

## 針對不同開發環境體系的增強

（待補充）

## 雲服務 CLI 工具的快捷使用

（待補充）
