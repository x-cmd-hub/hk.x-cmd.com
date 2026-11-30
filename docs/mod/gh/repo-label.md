---
url: /mod/gh/repo-label.md
---
# x gh repo label

倉庫 issue 標籤管理

## Examples

列出 x-cmd/x-cmd 倉庫的所有 label

```sh
x gh repo label ls -r x-cmd/x-cmd
```

給 x-cmd/x-cmd 創建一個 enhancement 的標籤

```sh
x gh repo label create -r x-cmd/x-cmd enhancement
```

刪除 user/myrepo 倉庫的 enhancement 標籤

```sh
x gh repo label rm --repo user/myrepo enhancement
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo label ls](#x-gh-repo-label-ls) | 羅列倉庫的所有標籤 |
| [x gh repo label create](#x-gh-repo-label-create) | 為倉庫創建標籤 |
| [x gh repo label edit](#x-gh-repo-label-edit) | 更新倉庫的標籤 |
| [x gh repo label rm](#x-gh-repo-label-rm) | 刪除倉庫的標籤 |


### x gh repo label ls

羅列倉庫的所有標籤


- **Usage**:

```sh
x gh repo label ls
```

### x gh repo label create

為倉庫創建標籤


- **Usage**:

```sh
x gh repo label create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標籤名稱 |


### x gh repo label edit

更新倉庫的標籤


- **Usage**:

```sh
x gh repo label edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標籤名稱 |


### x gh repo label rm

刪除倉庫的標籤


- **Usage**:

```sh
x gh repo label rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 標籤名稱 |
