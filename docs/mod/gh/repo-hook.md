---
url: /mod/gh/repo-hook.md
---
# x gh repo hook

倉庫鈎子管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo hook ls](#x-gh-repo-hook-ls) | 羅列倉庫鈎子 |
| [x gh repo hook create](#x-gh-repo-hook-create) | 創建倉庫鈎子 |
| [x gh repo hook edit](#x-gh-repo-hook-edit) | 修改倉庫鈎子 |
| [x gh repo hook info](#x-gh-repo-hook-info) | 輸出倉庫鈎子信息 |
| [x gh repo hook rm](#x-gh-repo-hook-rm) | 刪除倉庫鈎子 |


### x gh repo hook ls

羅列倉庫鈎子


- **Usage**:

```sh
x gh repo hook ls
```

### x gh repo hook create

創建倉庫鈎子



::: tip
事件列表: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Usage**:

```sh
x gh repo hook create
```

### x gh repo hook edit

修改倉庫鈎子



::: tip
事件列表: https://docs.github.com/en/developers/webhooks-and-events/webhooks/webhook-events-and-payloads
:::


- **Usage**:

```sh
x gh repo hook edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子 ID (可通過 `x gh repo hook ls` 獲取) |


### x gh repo hook info

輸出倉庫鈎子信息


- **Usage**:

```sh
x gh repo hook info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子 ID (可通過 `x gh repo hook ls` 獲取) |


### x gh repo hook rm

刪除倉庫鈎子


- **Usage**:

```sh
x gh repo hook rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫鈎子 ID (可通過 `x gh repo hook ls` 獲取) |
