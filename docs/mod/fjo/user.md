---
url: /mod/fjo/user.md
---
# x fjo user

用户管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | 輸出用户信息 |
| [x fjo user repo](#x-fjo-user-repo) | 用户倉庫管理 |
| [x fjo user email](#x-fjo-user-email) | 羅列當前用户郵件列表 |


### x fjo user info

輸出用户信息


- **Examples**:

輸出當前用户的信息

```sh
x fjo user info
```

輸出 &lt;username&gt; 用户公開的信息

```sh
x fjo user info <username>
```

- **Usage**:

```sh
x fjo user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x fjo user repo

用户倉庫管理


- **Examples**:

使用交互式 UI, 列出當前用户倉庫

```sh
x fjo user repo ls
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | 開啓交互式表格查看用户倉庫 |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | 羅列用户倉庫 |
| [x fjo user repo create](#x-fjo-user-repo-create) | 創建當前用户倉庫 |


### x fjo user repo ls

開啓交互式表格查看用户倉庫


- **Usage**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

羅列用户倉庫


- **Usage**:

```sh
x fjo user repo ll
```

### x fjo user repo create

創建當前用户倉庫


- **Usage**:

```sh
x fjo user repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |


### x fjo user email

羅列當前用户郵件列表


- **Usage**:

```sh
x fjo user email
```