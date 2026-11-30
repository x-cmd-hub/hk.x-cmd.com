---
url: /mod/tea/user.md
---
# x tea user

用户管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tea user info](#x-tea-user-info) | 輸出用户信息 |
| [x tea user repo](#x-tea-user-repo) | 用户倉庫管理 |
| [x tea user email](#x-tea-user-email) | 羅列當前用户郵件列表 |


### x tea user info

輸出用户信息


- **Examples**:

輸出當前用户的信息

```sh
x tea user info
```

輸出 &lt;username&gt; 用户公開的信息

```sh
x tea user info <username>
```

- **Usage**:

```sh
x tea user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x tea user repo

用户倉庫管理


- **Examples**:

使用交互式 UI, 列出當前用户倉庫

```sh
x tea user repo ls
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x tea user repo ls](#x-tea-user-repo-ls) | 開啓交互式表格查看用户倉庫 |
| [x tea user repo ll](#x-tea-user-repo-ll) | 羅列用户倉庫 |
| [x tea user repo create](#x-tea-user-repo-create) | 創建當前用户倉庫 |


### x tea user repo ls

開啓交互式表格查看用户倉庫


- **Usage**:

```sh
x tea user repo ls
```

### x tea user repo ll

羅列用户倉庫


- **Usage**:

```sh
x tea user repo ll
```

### x tea user repo create

創建當前用户倉庫


- **Usage**:

```sh
x tea user repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |


### x tea user email

羅列當前用户郵件列表


- **Usage**:

```sh
x tea user email
```