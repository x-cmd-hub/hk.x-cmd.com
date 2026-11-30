---
url: /mod/cb/user.md
---
# x cb user

用户管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | 輸出用户信息 |
| [x cb user repo](#x-cb-user-repo) | 用户倉庫管理 |
| [x cb user email](#x-cb-user-email) | 羅列當前用户郵件列表 |


### x cb user info

輸出用户信息


- **Examples**:

輸出當前用户的信息

```sh
x cb user info
```

輸出 &lt;username&gt; 用户公開的信息

```sh
x cb user info <username>
```

- **Usage**:

```sh
x cb user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x cb user repo

用户倉庫管理


- **Examples**:

使用交互式 UI, 列出當前用户倉庫

```sh
x cb user repo ls
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | 開啓交互式表格查看用户倉庫 |
| [x cb user repo ll](#x-cb-user-repo-ll) | 羅列用户倉庫 |
| [x cb user repo create](#x-cb-user-repo-create) | 創建當前用户倉庫 |


### x cb user repo ls

開啓交互式表格查看用户倉庫


- **Usage**:

```sh
x cb user repo ls
```

### x cb user repo ll

羅列用户倉庫


- **Usage**:

```sh
x cb user repo ll
```

### x cb user repo create

創建當前用户倉庫


- **Usage**:

```sh
x cb user repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |


### x cb user email

羅列當前用户郵件列表


- **Usage**:

```sh
x cb user email
```