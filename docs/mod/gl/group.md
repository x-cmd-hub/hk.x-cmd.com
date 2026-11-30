---
url: /mod/gl/group.md
---
# x gl group

團隊管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl group ls](#x-gl-group-ls) | 列出所有羣組 |
| [x gl group info](#x-gl-group-info) | 顯示羣組信息 |
| [x gl group create](#x-gl-group-create) | 創建羣組 |
| [x gl group edit](#x-gl-group-edit) | 更新羣組 |
| [x gl group rm](#x-gl-group-rm) | 刪除羣組 |
| [x gl group member](#x-gl-group-member) | 羣組成員管理 |
| [x gl group repo](#x-gl-group-repo) | 羣組倉庫管理 |
| [x gl group mr](#x-gl-group-mr) | 列出羣組合並請求 |
| [x gl group variable](#x-gl-group-variable) | 羣組變量管理 |


### x gl group ls

列出所有羣組


- **Usage**:

```sh
x gl group ls
```

### x gl group info

顯示羣組信息


- **Usage**:

```sh
x gl group info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;group_path&gt; 或 .id=&lt;group_id&gt; |


### x gl group create

創建羣組


- **Usage**:

```sh
x gl group create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 羣組的名稱 |


### x gl group edit

更新羣組


- **Usage**:

```sh
x gl group edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;group_path&gt; 或 .id=&lt;group_id&gt; |


### x gl group rm

刪除羣組


- **Usage**:

```sh
x gl group rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;group_path&gt; 或 .id=&lt;group_id&gt; |


### x gl group member

羣組成員管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl group member ls](#x-gl-group-member-ls) | 列出羣組成員 |
| [x gl group member info](#x-gl-group-member-info) | 顯示羣組成員用户信息 |
| [x gl group member add](#x-gl-group-member-add) | 添加羣組成員 |
| [x gl group member edit](#x-gl-group-member-edit) | 更新羣組成員 |
| [x gl group member rm](#x-gl-group-member-rm) | 移除羣組成員 |


### x gl group member ls

列出羣組成員


- **Usage**:

```sh
x gl group member ls
```

### x gl group member info

顯示羣組成員用户信息


- **Usage**:

```sh
x gl group member info <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member add

添加羣組成員


- **Usage**:

```sh
x gl group member add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member edit

更新羣組成員


- **Usage**:

```sh
x gl group member edit|ed <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group member rm

移除羣組成員


- **Usage**:

```sh
x gl group member rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_path&gt; 或 .id=&lt;user_id&gt; |
| `#n` |  |


### x gl group repo

羣組倉庫管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl group repo ls](#x-gl-group-repo-ls) | 列出所有羣組 |


### x gl group repo ls

列出所有羣組


- **Usage**:

```sh
x gl group repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | ID 或羣組路徑 |


### x gl group mr

列出羣組合並請求


- **Usage**:

```sh
x gl group mr
```

### x gl group variable

羣組變量管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl group variable ls](#x-gl-group-variable-ls) | 列出羣組變量 |
| [x gl group variable info](#x-gl-group-variable-info) | 顯示羣組變量信息 |
| [x gl group variable create](#x-gl-group-variable-create) | 創建羣組變量 |
| [x gl group variable edit](#x-gl-group-variable-edit) | 更新羣組變量 |
| [x gl group variable rm](#x-gl-group-variable-rm) | 刪除羣組變量 |


### x gl group variable ls

列出羣組變量


- **Usage**:

```sh
x gl group variable ls
```

### x gl group variable info

顯示羣組變量信息


- **Usage**:

```sh
x gl group variable info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 變量的 key |


### x gl group variable create

創建羣組變量


- **Usage**:

```sh
x gl group variable create
```

### x gl group variable edit

更新羣組變量


- **Usage**:

```sh
x gl group variable edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 變量的 key |


### x gl group variable rm

刪除羣組變量


- **Usage**:

```sh
x gl group variable rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 變量的 key |
