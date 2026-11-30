---
url: /mod/gh/repo-topic.md
---
# x gh repo topic

倉庫的主題分類管理

## Examples

列出 x-cmd/x-cmd 倉庫所有的主題標籤

```sh
x gh repo topic add -r user/x-cmd bug
```

給 x-cmd 倉庫添加一個叫 bug 的主題標籤

```sh
x gh repo topic ls -r x-cmd/x-cmd
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo topic ls](#x-gh-repo-topic-ls) | 列出倉庫所有的主題標籤 |
| [x gh repo topic add](#x-gh-repo-topic-add) | 添加倉庫主題標籤 |
| [x gh repo topic replace](#x-gh-repo-topic-replace) | 替換倉庫所有的主題標籤 |


### x gh repo topic ls

列出倉庫所有的主題標籤


- **Usage**:

```sh
x gh repo topic ls
```

### x gh repo topic add

添加倉庫主題標籤


- **Usage**:

```sh
x gh repo topic add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要添加到倉庫的主題標籤 (以 , 分隔) |


### x gh repo topic replace

替換倉庫所有的主題標籤


- **Usage**:

```sh
x gh repo topic replace <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要替換倉庫的主題標籤 (以 , 分隔) |
