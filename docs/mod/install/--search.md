---
url: /mod/install/--search.md
---
# x install --search

[實驗性功能] 從多個軟件源和 skill 平台聚合搜索軟件和 skill

## Examples

從所有來源搜索匹配 "ppt" 的軟件和 skill

```sh
x install --search ppt
```

僅從軟件源中搜索 PDF 相關軟件

```sh
x install --search --package pdf
```

僅從 skill 平台中搜索 PPT 相關 skill

```sh
x install --search --skill ppt
```

搜索並以 JSON 格式輸出結果

```sh
x install --search --json ppt
```

## Usage

```sh
x install --search [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 搜索關鍵詞 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--package` | 僅從軟件源中搜索（apt、brew、pixi、npm 等） |
| `--skill` | 僅從 skill 平台中搜索（skills.sh、clawhub.ai 等） |
| `--json` | 以 JSON 格式輸出（供 AI Agent 使用） |
| `--tsv` | 以 TSV 格式輸出 |
| `--csv` | 以 CSV 格式輸出 |
