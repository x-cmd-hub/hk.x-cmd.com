---
url: /mod/gl/user.md
---
# x gl user

用户管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | 輸出用户信息 |
| [x gl user email](#x-gl-user-email) | 獲取當前用户電子郵件 |
| [x gl user ssh](#x-gl-user-ssh) | SSH key 管理 |
| [x gl user gpg](#x-gl-user-gpg) | GPG key 管理 |
| [x gl user repo](#x-gl-user-repo) | 用户的倉庫管理 |


### x gl user info

輸出用户信息


- **Usage**:

```sh
x gl user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | &lt;user_login_path&gt; 或 .id=&lt;user_id&gt; (為空則為當前用户) |


### x gl user email

獲取當前用户電子郵件


- **Usage**:

```sh
x gl user email
```

### x gl user ssh

SSH key 管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | 羅列用户 SSH public keys |
| [x gl user ssh info](#x-gl-user-ssh-info) | 輸出用户 SSH public key 信息 |
| [x gl user ssh create](#x-gl-user-ssh-create) | 創建用户 SSH public key |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | 刪除用户 SSH public key |


### x gl user ssh ls

羅列用户 SSH public keys


- **Usage**:

```sh
x gl user ssh ls
```

### x gl user ssh info

輸出用户 SSH public key 信息


- **Usage**:

```sh
x gl user ssh info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | SSH 的密鑰 ID |


### x gl user ssh create

創建用户 SSH public key


- **Usage**:

```sh
x gl user ssh create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | SSH 的公鑰。stdin ("-"") |


### x gl user ssh rm

刪除用户 SSH public key


- **Usage**:

```sh
x gl user ssh rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | SSH 的 key ID |


### x gl user gpg

GPG key 管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | 羅列用户 GPG keys |
| [x gl user gpg info](#x-gl-user-gpg-info) | 輸出用户 GPG key 信息 |
| [x gl user gpg create](#x-gl-user-gpg-create) | 創建用户 GPG key |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | 刪除用户 GPG key |


### x gl user gpg ls

羅列用户 GPG keys


- **Usage**:

```sh
x gl user gpg ls
```

### x gl user gpg info

輸出用户 GPG key 信息


- **Usage**:

```sh
x gl user gpg info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | GPG 的密鑰 ID |


### x gl user gpg create

創建用户 GPG key


- **Usage**:

```sh
x gl user gpg create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | GPG key。stdin ("-"") |


### x gl user gpg rm

刪除用户 GPG key


- **Usage**:

```sh
x gl user gpg rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | GPG 的 key ID |


### x gl user repo

用户的倉庫管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | 列出用户的倉庫 |


### x gl user repo ls

列出用户的倉庫


- **Usage**:

```sh
x gl user repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户路徑（默認為經過身份驗證的用户） |
