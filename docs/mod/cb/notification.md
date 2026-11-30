---
url: /mod/cb/notification.md
---
# x cb notification

notification 管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb notification ls](#x-cb-notification-ls) | 用交互式 UI 列出通知 |
| [x cb notification ll](#x-cb-notification-ll) | 用終端表格列出通知 |
| [x cb notification info](#x-cb-notification-info) | 顯示通知詳細信息 |
| [x cb notification mark](#x-cb-notification-mark) | 把通知標記為已讀 |


### x cb notification ls

用交互式 UI 列出通知


- **Usage**:

```sh
x cb notification|n ls
```

### x cb notification ll

用終端表格列出通知


- **Usage**:

```sh
x cb notification|n ll
```

### x cb notification info

顯示通知詳細信息


- **Usage**:

```sh
x cb notification|n info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 通知 ID |


### x cb notification mark

把通知標記為已讀


- **Usage**:

```sh
x cb notification|n mark <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 通知 ID |
