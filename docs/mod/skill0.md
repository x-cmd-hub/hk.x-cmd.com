---
url: /mod/skill0.md
---
# <span class="flex items-center justify-between gap-1"><span>x skill0</span> <span class="text-x-brand">🔥</span></span>

skill0 是一類特殊的 skill ， 被設計為零號 skill. skill0 聚集在各領域的元知識，包含最佳實踐 + 數據/行為約定（如 rule、score）. 我們減少信息密度，並敦促 LLM 通過工具來根據當前環境，從一手文檔，網絡，skill 社區實時獲取（例如 x rfc , x cve, x wkp，agent-browser 等 工具)，建立在理解的前提下執行，並形成最適合的個性化 skill 集合以及記憶體。


::: tip
一般 skill 提供最新的操作指南、數據、知識、和方法論（內容豐富，但不一定會不斷更新）。 skill0 聚集各領域的元知識（最佳實踐 + 數據/行為約定，如 rule、score），裝得少（設計如此），敦促 LLM 用合適工具（x wkp / x rfc / x cve、瀏覽器、搜索引擎 等）取最新知識，及當前環境最適合的實踐。
:::

::: tip LLM 持續更新訓練數據、方法論、思維鏈，但數據幻覺無解 — 難以指望 LLM 是無損壓縮。社區、個人 skill 可能不更新，或有安全問題。
理念是：發揮 LLM 不斷更新的能力，閲讀外部的 skill ，在理解的前提下按當前環境用一手數據 + 形式邏輯求證，形成適合自身的 skill + 記憶體。
:::


## Examples

列出所有 sub-skill

```sh
x skill0 ls
```

TSV 輸出，便於後續處理

```sh
x skill0 ls --tsv
```

解析 ccal 的 SKILL.md 路徑

```sh
x skill0 which ccal
```

用 bucket/slug 形式

```sh
x skill0 which data/ccal
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x skill0 ls](/mod/skill0/ls.md) | 列出 skill0 catalog。TTY 表格，管道 TSV。 |
| [x skill0 which](/mod/skill0/which.md) | 把 sub-skill 名解析為絕對路徑。 |
