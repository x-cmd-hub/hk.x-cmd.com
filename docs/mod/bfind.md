---
url: /mod/bfind.md
---
# x bfind

與 x find 共享剪枝規則的廣度優先搜索，淺層優先，適合逐步深入探索目錄結構


::: tip
與 x find 共享三維剪枝模型：(1) 隱藏目錄，(2) 項目噪音，(3) HOME 平台目錄。詳見 x find --help。
:::

::: tip
默認搜索 3 層。用 --depth 加深。在 git 項目中優先使用 git ls-files 和 git grep。
:::


## Examples

BFS 搜索當前目錄（默認3層）

```sh
x bfind .
```

5層搜索

```sh
x bfind --depth 5 .
```

顯示全部結果

```sh
x bfind --all .
```

排除 vendor 和 target，查找 .go 文件

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

HOME 搜索，關閉 HOME 排除

```sh
x bfind --no-homeprune ~
```

三維全關，等同 raw find（BFS 模式）

```sh
x bfind --unhide-all --reset-prune --no-homeprune -- .
```

將 find 的 DFS 結果轉為 BFS 順序

```sh
find . -name "*.go" | x bfind --dfs2bfs
```

將 x find 的結果按深度重排

```sh
x find . -type f | x bfind --dfs2bfs
```

將 grep 匹配文件按淺層優先排列

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bfind --dfs2bfs](/mod/bfind/--dfs2bfs.md) | 將 stdin 的 DFS 路徑重排為 BFS 順序輸出 |
