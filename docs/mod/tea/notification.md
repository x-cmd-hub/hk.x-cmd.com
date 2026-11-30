---
url: /mod/tea/notification.md
---
# x tea notification

notification 管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea notification ls](#x-tea-notification-ls) | 用交互式 UI 列出通知 |
| [x tea notification ll](#x-tea-notification-ll) | 用終端表格列出通知 |
| [x tea notification info](#x-tea-notification-info) | 顯示通知詳細信息 |
| [x tea notification mark](#x-tea-notification-mark) | 把通知標記為已讀 |


### x tea notification ls

用交互式 UI 列出通知


- **Usage**:

```sh
x tea notification|n ls
```

### x tea notification ll

用終端表格列出通知


- **Usage**:

```sh
x tea notification|n ll
```

### x tea notification info

顯示通知詳細信息


- **Usage**:

```sh
x tea notification|n info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 通知 ID |


### x tea notification mark

把通知標記為已讀


- **Usage**:

```sh
x tea notification|n mark <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 通知 ID |
