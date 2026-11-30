---
url: /mod/hub/access.md
---
# x hub access

訪問控制 — 設置文件的公開或指定用户訪問權限

## Examples

將雲端文件設為公開可訪問

```sh
x hub access set --public <path>
```

授權指定用户訪問雲端文件

```sh
x hub access set --user <username> <path>
```

授權多個用户訪問雲端文件（逗號分隔）

```sh
x hub access set --user <user1>,<user2>,<user3> <path>
```

移除文件所有非擁有者的訪問權限

```sh
x hub access unset <path>
```

移除指定用户的訪問權限

```sh
x hub access unset --user <username> <path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub access set](#x-hub-access-set) | 設置文件訪問權限（公開或指定用户） |
| [x hub access unset](#x-hub-access-unset) | 撤銷訪問權限；不用 --user 時移除所有非擁有者，用 --user 時移除指定用户 |


### x hub access set

設置文件訪問權限（公開或指定用户）


- **Usage**:

```sh
x hub access set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 雲端文件路徑 |


### x hub access unset

撤銷訪問權限；不用 --user 時移除所有非擁有者，用 --user 時移除指定用户


- **Usage**:

```sh
x hub access unset <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` |  |
