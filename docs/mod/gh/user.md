---
url: /mod/gh/user.md
---
# x gh user

用户管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | 輸出用户信息 |
| [x gh user email](#x-gh-user-email) | 羅列當前用户郵件列表 |
| [x gh user issue](#x-gh-user-issue) | 羅列當前用户 issue |
| [x gh user repo](#x-gh-user-repo) | 用户倉庫管理 |
| [x gh user ssh](#x-gh-user-ssh) | 用户 SSH key 管理 |
| [x gh user gpg](#x-gh-user-gpg) | 用户 GPG key 管理 |


### x gh user info

輸出用户信息


- **Examples**:

輸出當前用户的信息

```sh
x gh user info
```

輸出 &lt;username&gt; 用户公開的信息

```sh
x gh user info <username>
```

- **Usage**:

```sh
x gh user info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gh user email

羅列當前用户郵件列表


- **Usage**:

```sh
x gh user email
```

### x gh user issue

羅列當前用户 issue


- **Usage**:

```sh
x gh user issue
```

### x gh user repo

用户倉庫管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | 開啓交互式表格查看用户倉庫 |
| [x gh user repo ll](#x-gh-user-repo-ll) | 羅列用户倉庫 |
| [x gh user repo create](#x-gh-user-repo-create) | 創建當前用户倉庫 |


### x gh user repo ls

開啓交互式表格查看用户倉庫


- **Usage**:

```sh
x gh user repo ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gh user repo ll

羅列用户倉庫


- **Examples**:

羅列當前用户授權倉庫

```sh
x gh user repo ls
```

羅列 &lt;username&gt; 用户倉庫

```sh
x gh user repo ls <username>
```

- **Usage**:

```sh
x gh user repo ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gh user repo create

創建當前用户倉庫


- **Usage**:

```sh
x gh user repo create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 倉庫名稱 |


### x gh user ssh

用户 SSH key 管理


- **Examples**:

羅列當前用户 SSH 公鑰

```sh
x gh user ssh ls
```

使用標準輸入流創建 GitHub SSH 公鑰

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | 羅列用户 SSH 公鑰信息 |
| [x gh user ssh create](#x-gh-user-ssh-create) | 添加 SSH 公鑰給當前用户 |
| [x gh user ssh info](#x-gh-user-ssh-info) | 輸出當前用户公鑰詳細信息 |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | 移除當前用户公鑰 |


### x gh user ssh ls

羅列用户 SSH 公鑰信息


- **Usage**:

```sh
x gh user ssh ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定用户名. 默認為當前用户 |


### x gh user ssh create

添加 SSH 公鑰給當前用户


- **Examples**:

為當前用户創建 &lt;title&gt; 描述信息的 SSH 公鑰

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

使用標準輸入流創建 GitHub SSH 公鑰

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Usage**:

```sh
x gh user ssh create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | SSH 公鑰, stdin '-' |


### x gh user ssh info

輸出當前用户公鑰詳細信息


- **Usage**:

```sh
x gh user ssh info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 公鑰ID (可通過 `x gh user ssh ls` 獲取) |


### x gh user ssh rm

移除當前用户公鑰


- **Usage**:

```sh
x gh user ssh rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 公鑰ID (可通過 `x gh user ssh ls` 獲取) |


### x gh user gpg

用户 GPG key 管理


- **Examples**:

羅列當前用户的 GPG 密鑰

```sh
x gh user gpg ls
```

使用標準輸入流傳遞 GPG 密鑰併為當前用户添加該密鑰

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | 羅列用户 GPG key 信息 |
| [x gh user gpg create](#x-gh-user-gpg-create) | 添加 GPG key 給當前用户 |
| [x gh user gpg info](#x-gh-user-gpg-info) | 輸出當前用户 GPG key 信息 |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | 移除當前用户 GPG key |


### x gh user gpg ls

羅列用户 GPG key 信息


- **Usage**:

```sh
x gh user gpg ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定用户名. 默認為當前用户 |


### x gh user gpg create

添加 GPG key 給當前用户



::: tip * 關於生成 GPG 密鑰信息, 可查看:
https://docs.github.com/zh/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* ASCII-armored 密鑰格式開頭 e.g: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **Examples**:

為當前用户添加 GPG 密鑰

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

使用標準輸入流傳遞 GPG 密鑰併為當前用户添加該密鑰

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Usage**:

```sh
x gh user gpg create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | ASCII-armored 格式的 GPG 密鑰. stdin(-) |


### x gh user gpg info

輸出當前用户 GPG key 信息


- **Usage**:

```sh
x gh user gpg info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | GPG key ID (可通過 `x gh user gpg ls` 獲取) |


### x gh user gpg rm

移除當前用户 GPG key


- **Usage**:

```sh
x gh user gpg rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | GPG key ID (可通過 `x gh user gpg ls` 獲取) |
