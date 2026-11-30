---
url: /mod/ps/tree.md
---
# x ps tree

使用 BFS 遍歷顯示進程樹。

支持多種輸出格式，並可根據 stdout 自動檢測。

## Examples

Example: 顯示 PID 1 的進程樹（默認 TSV 輸出）

```sh
x ps tree 1
```

Example: 以 CSV 格式輸出

```sh
x ps tree 1 --csv
```

Example: 僅輸出子進程 PID 列表

```sh
x ps tree 1 --pidlist
```

Example: 反向輸出（從葉子到根）

```sh
x ps tree 1 --reverse
```

Example: 使用交互式 UI 查看

```sh
x ps tree 1 --app
```

## Usage

```sh
x ps tree <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 樹遍歷的根 PID（默認：1） |
