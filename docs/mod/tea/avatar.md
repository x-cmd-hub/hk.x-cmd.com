---
url: /mod/tea/avatar.md
---
# x tea avatar

用户地址薄管理

## Examples

添加 user &lt;user_path&gt; 到當前會話的 addressbook

```sh
x tea avatar add <key> <user_path>
```

使用用户地址薄 &lt;key&gt; 記錄的 &lt;user_path&gt; 來添加為倉庫成員

```sh
x tea repo collaborator add --repo <owner_repo> <key>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea avatar ls](#x-tea-avatar-ls) | 羅列當前會話記錄的所有地址薄 |
| [x tea avatar add](#x-tea-avatar-add) | 添加或修改地址薄中的 key 和 value |
| [x tea avatar get](#x-tea-avatar-get) | 通過 key 獲取地址薄記錄的 value |


### x tea avatar ls

羅列當前會話記錄的所有地址薄


- **Usage**:

```sh
x tea avatar ls
```

### x tea avatar add

添加或修改地址薄中的 key 和 value


- **Usage**:

```sh
x tea avatar add|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 地址薄鍵 |
| `#2` | 地址薄值 |


### x tea avatar get

通過 key 獲取地址薄記錄的 value


- **Usage**:

```sh
x tea avatar get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 地址薄鍵 |
