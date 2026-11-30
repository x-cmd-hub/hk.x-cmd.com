---
url: /mod/gl/snippet.md
---
# x gl snippet

項目代碼段管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl snippet list](#x-gl-snippet-list) | 獲取當前用户的片段列表 |
| [x gl snippet add](#x-gl-snippet-add) | 創建一個新的代碼段 |
| [x gl snippet get](#x-gl-snippet-get) | 獲取一個代碼段列表 |
| [x gl snippet file](#x-gl-snippet-file) | 以純文本形式返回原始文件的內容 |
| [x gl snippet edit](#x-gl-snippet-edit) | 更新現有代碼段 |
| [x gl snippet rm](#x-gl-snippet-rm) | 刪除已有的代碼段 |
| [x gl snippet public](#x-gl-snippet-public) | 列出所有公共代碼段 |


### x gl snippet list

獲取當前用户的片段列表


- **Usage**:

```sh
x gl snippet list|ls
```

### x gl snippet add

創建一個新的代碼段


- **Usage**:

```sh
x gl snippet add
```

### x gl snippet get

獲取一個代碼段列表


- **Usage**:

```sh
x gl snippet get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要檢索的代碼段的 ID |


### x gl snippet file

以純文本形式返回原始文件的內容


- **Usage**:

```sh
x gl snippet file|f <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要檢索的代碼段的 ID |


### x gl snippet edit

更新現有代碼段


- **Usage**:

```sh
x gl snippet edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要更新的代碼段的 ID |


### x gl snippet rm

刪除已有的代碼段


- **Usage**:

```sh
x gl snippet rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要刪除的代碼段的 ID |


### x gl snippet public

列出所有公共代碼段


- **Usage**:

```sh
x gl snippet public|p
```