---
url: /mod/gl/avatar.md
---
# x gl avatar

用户地址薄管理

## Examples

添加 user &lt;user_id&gt; 到當前會話的 addressbook
使用用户地址薄 &lt;key&gt; 記錄的 &lt;user_id&gt; 來添加為倉庫成員


```sh
x gl avatar add <key> <user_id>
x gl repo member add --repo <owner/repo> <key>

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl avatar ls](#x-gl-avatar-ls) | 羅列當前會話記錄的所有地址薄 |
| [x gl avatar add](#x-gl-avatar-add) | 添加或修改地址薄中的 key 和 value |
| [x gl avatar get](#x-gl-avatar-get) | 通過 key 獲取地址薄記錄的 value |


### x gl avatar ls

羅列當前會話記錄的所有地址薄


- **Usage**:

```sh
x gl avatar ls
```

### x gl avatar add

添加或修改地址薄中的 key 和 value


- **Usage**:

```sh
x gl avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 地址薄鍵 |
| `#2` | 地址薄值 |


### x gl avatar get

通過 key 獲取地址薄記錄的 value


- **Usage**:

```sh
x gl avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 地址薄鍵 |
