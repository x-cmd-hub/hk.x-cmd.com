---
url: /mod/fjo/avatar.md
---
# x fjo avatar

用户地址薄管理

## Examples

添加 user &lt;user_path&gt; 到當前會話的 addressbook

```sh
x fjo avatar add <key> <user_path>
```

使用用户地址薄 &lt;key&gt; 記錄的 &lt;user_path&gt; 來添加為倉庫成員

```sh
x fjo repo collaborator add --repo <owner_repo> <key>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo avatar ls](#x-fjo-avatar-ls) | 羅列當前會話記錄的所有地址薄 |
| [x fjo avatar add](#x-fjo-avatar-add) | 添加或修改地址薄中的 key 和 value |
| [x fjo avatar get](#x-fjo-avatar-get) | 通過 key 獲取地址薄記錄的 value |


### x fjo avatar ls

羅列當前會話記錄的所有地址薄


- **Usage**:

```sh
x fjo avatar ls
```

### x fjo avatar add

添加或修改地址薄中的 key 和 value


- **Usage**:

```sh
x fjo avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 地址薄鍵 |
| `#2` | 地址薄值 |


### x fjo avatar get

通過 key 獲取地址薄記錄的 value


- **Usage**:

```sh
x fjo avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 地址薄鍵 |
