---
url: /mod/gh/repo-file.md
---
# x gh repo file

倉庫文件管理

## Examples

羅列倉庫根目錄的文件

```sh
x gh repo file ls --repo <owner/repo>
```

羅列倉庫指定目錄 &lt;dir&gt; 的文件

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

上傳本地 &lt;base_file_path&gt; 文件到 &lt;owner/repo&gt; github 倉庫默認分支的 &lt;target_file_path&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | 羅列倉庫目錄的文件 |
| [x gh repo file tree](#x-gh-repo-file-tree) | 羅列倉庫目錄的文件樹 |
| [x gh repo file upload](#x-gh-repo-file-upload) | 上傳文件到倉庫 |
| [x gh repo file download](#x-gh-repo-file-download) | 從倉庫下載文件 |


### x gh repo file ls

羅列倉庫目錄的文件



::: tip
最大羅列 1000 文件, 如果想羅列更多文件, 可以使用 `x gh repo file tree` 命令
:::


- **Usage**:

```sh
x gh repo file ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫目錄路徑. 默認為根目錄 |


### x gh repo file tree

羅列倉庫目錄的文件樹



::: tip
當使用遞歸參數時, 樹數組的限制為 100,000 個, 最大為 7 MB.
:::


- **Usage**:

```sh
x gh repo file tree <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標 tree sha. 默認為倉庫根目錄 |


### x gh repo file upload

上傳文件到倉庫


- **Examples**:

上傳本地 &lt;base_file_path&gt; 文件到 &lt;owner/repo&gt; github 倉庫默認分支的 &lt;target_file_path&gt;

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **Usage**:

```sh
x gh repo file upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標上傳倉庫路徑 |


### x gh repo file download

從倉庫下載文件


- **Usage**:

```sh
x gh repo file download <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標倉庫文件路徑 |
| `#2` | 下載到指定本地文件路徑. (可選 下載到當前目錄) |
