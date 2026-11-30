---
url: /mod/gt/avatar.md
---
# x gt avatar

用户地址薄管理

## Examples

添加 user &lt;user_path&gt; 到當前會話的 addressbook
使用用户地址薄 &lt;key&gt; 記錄的 &lt;user_path&gt; 來添加為倉庫成員


```sh
x gt avatar add <key> <user_path>
x gt repo collaborator add --repo <owner_repo> <key>

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gt avatar ls](#x-gt-avatar-ls) | 羅列當前會話記錄的所有地址薄 |
| [x gt avatar add](#x-gt-avatar-add) | 添加或修改地址薄中的 key 和 value |
| [x gt avatar get](#x-gt-avatar-get) | 通過 key 獲取地址薄記錄的 value |


### x gt avatar ls

羅列當前會話記錄的所有地址薄


- **Usage**:

```sh
x gt avatar ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--raw` | 輸出格式為 鍵=值 |


### x gt avatar add

添加或修改地址薄中的 key 和 value


- **Usage**:

```sh
x gt avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 地址薄鍵 |
| `#2` | 地址薄值 |


### x gt avatar get

通過 key 獲取地址薄記錄的 value


- **Usage**:

```sh
x gt avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 地址薄鍵 |
