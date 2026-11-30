---
url: /mod/gt/repo-release.md
---
# x gt repo release

倉庫發佈管理

## Examples

列出 x-cmd/x-cmd 倉庫所有的發佈版本

```sh
x gt repo release ls -r x-cmd/x-cmd
```

在 x-cmd/x-cmd 倉庫的 test 分支上，發佈 v1.1.0 版本，並添加描述信息 "# v1.1.0"

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

將文件作為附件上傳到 x-cmd/x-cmd 倉庫的某個發行版本

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

羅列 x-cmd/x-cmd 倉庫的某個發行版本下的所有附件

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | 羅列倉庫所有發行版本 |
| [x gt repo release create](#x-gt-repo-release-create) | 創建倉庫發行版本 |
| [x gt repo release info](#x-gt-repo-release-info) | 輸出倉庫發行版本信息 |
| [x gt repo release edit](#x-gt-repo-release-edit) | 編輯倉庫發行版本信息 |
| [x gt repo release rm](#x-gt-repo-release-rm) | 刪除倉庫發行版本 |
| [x gt repo release latest](#x-gt-repo-release-latest) | 輸出倉庫最後一次發行版本信息 |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | 倉庫發行版本附件管理 |


### x gt repo release ls

羅列倉庫所有發行版本


- **Examples**:

列出 x-cmd/x-cmd 倉庫所有的發佈版本

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gt repo release ls
```

### x gt repo release create

創建倉庫發行版本


- **Examples**:

在 x-cmd/x-cmd 倉庫的 test 分支上，發佈 v1.1.0 版本，並添加描述信息 "# v1.1.0"

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Usage**:

```sh
x gt repo release create
```

### x gt repo release info

輸出倉庫發行版本信息


- **Examples**:

查看 x-cmd/x-cmd 倉庫中 ID 為 &lt;release_id&gt; 的版本的信息

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x gt repo release info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發行ID (可通過 `x gt repo release ls` 獲取) |


### x gt repo release edit

編輯倉庫發行版本信息


- **Examples**:

將 ID 為 &lt;release_id&gt; 的版本修改為預發版本

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Usage**:

```sh
x gt repo release edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發行ID (可通過 `x gt repo release ls` 獲取) |


### x gt repo release rm

刪除倉庫發行版本


- **Examples**:

刪除 x-cmd/x-cmd 倉庫中 ID 為 &lt;release_id&gt; 的發行版本

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x gt repo release rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發行ID (可通過 `x gt repo release ls` 獲取) |


### x gt repo release latest

輸出倉庫最後一次發行版本信息


- **Examples**:

查看 x-cmd/x-cmd 倉庫最新發布的版本信息

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gt repo release latest
```

### x gt repo release attachment

倉庫發行版本附件管理


- **Examples**:

將 &lt;file_path&gt; 作為附件上傳到 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

羅列 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本的所有附件

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

刪除 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本下的 ID 為 &lt;attachment_id&gt; 的附件

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | 羅列發行版本附件 |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | 輸出發行版本附件信息 |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | 上傳文件作為發行版本附件 |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | 下載發行版本附件 |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | 刪除發行版本附件 |


### x gt repo release attachment ls

羅列發行版本附件


- **Examples**:

羅列 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本的所有附件

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

以 JSON 格式輸出 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本的所有附件

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **Usage**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

輸出發行版本附件信息


- **Examples**:

查看 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本下的 ID 為 &lt;attachment_id&gt; 的附件信息

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **Usage**:

```sh
x gt repo release attachment|asset info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件ID (可通過 `x gt repo release attachment ls` 獲取) |


### x gt repo release attachment upload

上傳文件作為發行版本附件



::: tip
通過將 `<file_path>` 設置為 `-` 從標準輸入讀取文件. 附件名稱默認使用文件路徑參數的文件名.
:::


- **Examples**:

將 &lt;file_path&gt; 作為附件上傳到 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **Usage**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 待上傳附件的文件路徑. 使用 `-` 從標準輸入讀取 |


### x gt repo release attachment download

下載發行版本附件


- **Examples**:

下載 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本下的 ID 為 &lt;attachment_id&gt; 的附件到當前目錄

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

下載 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本下的 ID 為 &lt;attachment_id&gt; 的附件到 ./dist 目錄

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **Usage**:

```sh
x gt repo release attachment|asset download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件ID (可通過 `x gt repo release attachment ls` 獲取) |


### x gt repo release attachment rm

刪除發行版本附件


- **Examples**:

刪除 x-cmd/x-cmd 倉庫 ID 為 &lt;release_id&gt; 的發行版本下的 ID 為 &lt;attachment_id&gt; 的附件

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **Usage**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件ID (可通過 `x gt repo release attachment ls` 獲取) |
