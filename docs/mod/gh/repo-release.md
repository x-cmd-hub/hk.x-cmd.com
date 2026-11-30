---
url: /mod/gh/repo-release.md
---
# x gh repo release

倉庫發佈管理

## Examples

列出 x-cmd/x-cmd 倉庫所有的發佈版本

```sh
x gh repo release ls -r x-cmd/x-cmd
```

為 v0.0.1 標籤創建發行版本

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

上傳 &lt;file_path&gt; 文件作為 &lt;owner/repo&gt; 倉庫中 &lt;releaese_id&gt; 發行版本的附件資源

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | 羅列倉庫所有發行版本 |
| [x gh repo release create](#x-gh-repo-release-create) | 創建倉庫發行版本 |
| [x gh repo release edit](#x-gh-repo-release-edit) | 編輯倉庫發行版本信息 |
| [x gh repo release info](#x-gh-repo-release-info) | 查看倉庫發行版本信息 |
| [x gh repo release latest](#x-gh-repo-release-latest) | 查看倉庫最新的發行版本信息 |
| [x gh repo release rm](#x-gh-repo-release-rm) | 刪除倉庫發行版本 |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | 倉庫發行附件資源管理 |


### x gh repo release ls

羅列倉庫所有發行版本


- **Examples**:

列出 x-cmd/x-cmd 倉庫所有的發佈版本

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo release ls
```

### x gh repo release create

創建倉庫發行版本


- **Examples**:

為 v0.0.1 標籤創建發行版本

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

在 x-cmd/x-cmd 倉庫的 test 分支上，發佈 v1.1.0 版本，並添加描述信息 "# v1.1.0"

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Usage**:

```sh
x gh repo release create
```

### x gh repo release edit

編輯倉庫發行版本信息


- **Examples**:

將 ID 為 &lt;release_id&gt; 的版本修改為預發版本

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Usage**:

```sh
x gh repo release edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發行ID (可通過 `x gh repo release ls` 獲取) |


### x gh repo release info

查看倉庫發行版本信息


- **Examples**:

查看 x-cmd/x-cmd 倉庫中 ID 為 &lt;release_id&gt; 的版本的信息

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x gh repo release info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發行ID (可通過 `x gh repo release ls` 獲取) |


### x gh repo release latest

查看倉庫最新的發行版本信息


- **Examples**:

查看 x-cmd/x-cmd 倉庫最新發布的版本信息

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo release latest
```

### x gh repo release rm

刪除倉庫發行版本


- **Examples**:

刪除 x-cmd/x-cmd 倉庫中 ID 為 &lt;release_id&gt; 的發行版本

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **Usage**:

```sh
x gh repo release rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發行ID (可通過 `x gh repo release ls` 獲取) |


### x gh repo release attachment

倉庫發行附件資源管理


- **Examples**:

羅列 &lt;owner/repo&gt; 倉庫中 ID 為 &lt;releaese_id&gt; 的發行版本中的所有附件資源

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

上傳 &lt;file_path&gt; 文件作為 &lt;owner/repo&gt; 倉庫中 &lt;releaese_id&gt; 發行版本的附件資源

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

下載 &lt;owner/repo&gt; 倉庫中 ID 為 &lt;release_id&gt; 的發佈版本的全部附件

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | 羅列倉庫附件資源 |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | 獲取倉庫附件資源詳細信息 |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | 上傳倉庫附件資源 |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | 修改倉庫附件資源信息 |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | 刪除倉庫附件資源 |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | 下載指定的倉庫附件資源 |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | 下載指定版本的所有附件資源 |


### x gh repo release attachment ls

羅列倉庫附件資源


- **Examples**:

羅列 &lt;owner/repo&gt; 倉庫中 ID 為 &lt;releaese_id&gt; 的發行版本中的所有附件資源

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

獲取倉庫附件資源詳細信息


- **Examples**:

查看 &lt;owner/repo&gt; 倉庫中 ID 為 &lt;attachment_id&gt; 的附件資源的信息

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件資源 ID (可通過 `x gh repo release attachment ls` 獲取) |


### x gh repo release attachment upload

上傳倉庫附件資源


- **Examples**:

上傳 &lt;file_path&gt; 文件作為 &lt;owner/repo&gt; 倉庫中 &lt;releaese_id&gt; 發行版本的附件資源

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **Usage**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標上傳附件資源文件目錄地址, stdin '-' |


### x gh repo release attachment edit

修改倉庫附件資源信息


- **Examples**:

修改 &lt;owner/repo&gt; 倉庫中附件的名稱

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件資源 ID (可通過 `x gh repo release attachment ls` 獲取) |


### x gh repo release attachment rm

刪除倉庫附件資源


- **Examples**:

刪除 &lt;owner/repo&gt; 倉庫中 ID 為 &lt;attachment_id&gt; 的附件資源

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件資源 ID (可通過 `x gh repo release attachment ls` 獲取) |


### x gh repo release attachment download

下載指定的倉庫附件資源


- **Examples**:

下載 &lt;owner/repo&gt; 倉庫中 ID 為 &lt;attachment_id&gt; 的附件資源

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 附件資源 ID (可通過 `x gh repo release attachment ls` 獲取) |


### x gh repo release attachment downloadall

下載指定版本的所有附件資源


- **Examples**:

下載 &lt;owner/repo&gt; 倉庫中 ID 為 &lt;release_id&gt; 的發佈版本的全部附件

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Usage**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 發佈 ID |
