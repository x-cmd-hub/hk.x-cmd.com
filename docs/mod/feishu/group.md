---
url: /mod/feishu/group.md
---
# x feishu group

獲取飛書羣組列表、羣信息、羣成員

## Examples

列出飛書羣組

```sh
x feishu group ls
```

獲取指定羣的信息

```sh
x feishu group info --chatid <chat_id>
```

以 JSON 格式列出羣組

```sh
x feishu group ls --json
```

列出指定羣的成員

```sh
x feishu group member ls --chatid <chat_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu group ls](#x-feishu-group-ls) | 列出飛書羣組 |
| [x feishu group info](#x-feishu-group-info) | 獲取指定羣的基本信息 |
| [x feishu group member](#x-feishu-group-member) | 列出指定羣的成員 |


### x feishu group ls

列出飛書羣組


- **Examples**:

列出所有飛書羣組

```sh
x feishu group ls
```

以 JSON 格式列出羣組

```sh
x feishu group ls --json
```

按創建時間升序排列

```sh
x feishu group ls --sort ByCreateTimeAsc
```

- **Usage**:

```sh
x feishu group ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--sort` &lt;type&gt; | 排序方式 |
| `--page` &lt;size&gt; | 每頁數量 |
| `--json` | 以 JSON 格式輸出 |


### x feishu group info

獲取指定羣的基本信息


- **Examples**:

獲取指定羣的信息

```sh
x feishu group info --chatid <chat_id>
```

以 JSON 格式獲取羣信息

```sh
x feishu group info --chatid <chat_id> --json
```

- **Usage**:

```sh
x feishu group info [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 羣 chat_id（可通過 `x feishu group ls` 獲取） |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出 |


### x feishu group member

列出指定羣的成員


- **Examples**:

列出指定羣的成員

```sh
x feishu group member ls --chatid <chat_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu group member ls](#x-feishu-group-member-ls) | 列出指定羣的成員 |


### x feishu group member ls

列出指定羣的成員


- **Examples**:

列出指定羣 chat_id 的成員

```sh
x feishu group member ls --chatid <chat_id>
```

以 JSON 格式列出羣成員

```sh
x feishu group member ls --chatid <chat_id> --json
```

- **Usage**:

```sh
x feishu group member ls [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | 羣 chat_id（可通過 `x feishu group ls` 獲取） |
| `--page` &lt;size&gt; |  | 每頁數量（最大 100） |
| `--id-type` &lt;type&gt; |  | 成員 ID 類型（open_id / union_id / user_id，默認 open_id） |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出 |
