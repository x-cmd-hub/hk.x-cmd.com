---
url: /mod/clawhub/account.md
---
# x clawhub account

賬户管理（whoami/login/logout）

## Examples

檢查是否已登錄

```sh
x clawhub is-login
```

查看當前登錄賬户信息

```sh
x clawhub account whoami
```

使用 token 登錄

```sh
x clawhub account login clh_xxxx
```

登出並清除本地 token

```sh
x clawhub account logout
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x clawhub account is-login](#x-clawhub-account-is-login) | 檢查是否已登錄（返回 0 表示已登錄，返回 1 表示未登錄） |
| [x clawhub account whoami](#x-clawhub-account-whoami) | 查看當前登錄賬户信息 |
| [x clawhub account login](#x-clawhub-account-login) | 登錄 ClawHub 賬户 |
| [x clawhub account logout](#x-clawhub-account-logout) | 登出賬户，清除本地 token |


### x clawhub account is-login

檢查是否已登錄（返回 0 表示已登錄，返回 1 表示未登錄）


- **Usage**:

```sh
x clawhub account is-login
```

### x clawhub account whoami

查看當前登錄賬户信息


- **Usage**:

```sh
x clawhub account whoami
```

### x clawhub account login

登錄 ClawHub 賬户


- **Examples**:

使用 Bearer token 登錄 ClawHub

```sh
x clawhub login clh_xxxx
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x clawhub account login token](#x-clawhub-account-login-token) | 使用 Bearer token 登錄 |


### x clawhub account login token

使用 Bearer token 登錄


- **Usage**:

```sh
x clawhub account login token <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | ClawHub Bearer token (以 clh_ 開頭) |


### x clawhub account logout

登出賬户，清除本地 token


- **Usage**:

```sh
x clawhub account logout
```