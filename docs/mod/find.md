---
url: /mod/find.md
---
# x find

100% 兼容原生 find 表達式，自動剪枝噪音目錄以加速搜索。默認排除隱藏目錄，以及 node_modules 和 __pycache__。搜索根目錄為 $HOME 時，自動排除平台系統目錄以避免權限彈窗。


::: tip
注意！請使用三個維度管理 prune：(1) 隱藏目錄——主要噪聲來源，默認全部排除，通過 --unhide 放行指定目錄；(2) 非隱藏目錄，默認排除 node_modules、__pycache__，可通過 --prune 追加；(3) 搜索根目錄為 $HOME 時，自動排除平台目錄（macOS: Applications/Library 等）避免權限彈窗，可用 --no-homeprune 關閉。
:::

::: tip
--prune 和 --unhide 支持 : 分隔多值：--prune vendor:venv 等同於 --prune vendor --prune venv。
:::

::: tip
在 git 項目中，優先使用 git ls-files 和 git grep 進行更高效的索引搜索。全局搜索可使用 mdfind (macOS) 或 locate (Linux)。
:::

::: tip
使用 x bfind 進行 BFS（廣度優先）搜索 — 共享排除規則，結果按深度排序（淺層優先）。默認 3 層，可用 -d 調整。
:::

::: tip
原理：find ROOT ! \( [隱藏目錄控制] -prune -o &lt;排除項1&gt; -prune -o &lt;排除項2&gt; -prune ... \) [用户表達式]。三維是思維框架——--prune 接受任何目錄名（含隱藏目錄），生成獨立的排除條件。若 --unhide 和 --prune 同時指向同一隱藏目錄，該目錄仍會被排除。
:::


## Examples

搜索 .ts 文件（自動排除隱藏目錄和噪音）

```sh
x find . -name "*.ts"
```

放行 .vscode .claude，找 json

```sh
x find --unhide .vscode:.claude -- . -name "*.json"
```

追加排除 build 和 release 目錄

```sh
x find --prune build:release -- . -name "*.go"
```

HOME 找 json，關閉 HOME 排除

```sh
x find --no-homeprune ~ -name "*.json"
```

重設 prune 列表，排除 release 和 build 兩個目錄

```sh
x find --reset-prune --prune release:build -- . -name "*.log"
```

三維全關，等同 raw find

```sh
x find --unhide-all --reset-prune --no-homeprune -- . -name "*.ts"
```

## Usage

```sh
x find
```