---
url: /mod/hub/account.md
---
# x hub account

賬户管理 — 查看信息、重命名、綁定、升級套餐

## Examples

查看賬户信息（用户名、區域、郵箱、套餐、空間用量）

```sh
x hub account info
```

登錄/註冊賬户

```sh
x hub account login
```

使用郵箱登錄

```sh
x hub account login email <email>
```

重命名賬户

```sh
x hub account rename <new_name>
```

綁定郵箱

```sh
x hub account bind email <email>
```

升級賬户套餐

```sh
x hub account upgrade --plan <plan>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | 登錄/註冊賬户，賬户不存在則自動註冊 |
| [x hub account logout](#x-hub-account-logout) | 登出賬户，清除本地 token 和密鑰 |
| [x hub account info](#x-hub-account-info) | 查看賬户信息（用户名、區域、郵箱、套餐）和雲端空間用量 |
| [x hub account rename](#x-hub-account-rename) | 重命名賬户 |
| [x hub account upgrade](#x-hub-account-upgrade) | 升級賬户套餐（starter / pro，按月或按年） |
| [x hub account bind](#x-hub-account-bind) | 綁定郵箱，綁定後可使用郵箱登錄 |
| [x hub account delete](#x-hub-account-delete) | 刪除賬户（不可恢復） |


### x hub account login

登錄/註冊賬户，賬户不存在則自動註冊



::: tip
非阻塞登錄：輸出的 URL 發給用户授權；TOKEN 與本地配置均已就緒，授權後（最長 60 秒）API 與 x hub 子命令直接可用，期間 401 token_not_active 重試即可。
:::


- **Examples**:

登錄/註冊賬户（統一認證），AI Agent 直接運行即可

```sh
x hub login
```

打開瀏覽器授權登錄（瀏覽器內可選 GitHub/微信/郵箱完成登錄）

```sh
x hub login website
```

終端內微信掃碼直接登錄（本人認證，無授權確認頁）

```sh
x hub login wxqr
```

郵箱驗證直接登錄（本人認證，無授權確認頁）

```sh
x hub login email <email>
```

非阻塞登錄：輸出 URL 與 TOKEN 立即返回，配置已就緒

```sh
x hub login agent
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | 打開瀏覽器完成登錄與授權 |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | 終端內微信掃碼，驗證即登錄 |
| [x hub account login email](#x-hub-account-login-email) | 郵箱驗證登錄（需已綁定郵箱） |
| [x hub account login agent](#x-hub-account-login-agent) | 非阻塞：輸出 URL 與 TOKEN 後立即退出，配置已寫入，按輸出 HINT 操作 |


### x hub account login website

打開瀏覽器完成登錄與授權


- **Usage**:

```sh
x hub account login website
```

### x hub account login wxqr

終端內微信掃碼，驗證即登錄


- **Usage**:

```sh
x hub account login wxqr
```

### x hub account login email

郵箱驗證登錄（需已綁定郵箱）


- **Usage**:

```sh
x hub account login email
```

### x hub account login agent

非阻塞：輸出 URL 與 TOKEN 後立即退出，配置已寫入，按輸出 HINT 操作


- **Usage**:

```sh
x hub account login agent
```

### x hub account logout

登出賬户，清除本地 token 和密鑰


- **Usage**:

```sh
x hub account logout
```

### x hub account info

查看賬户信息（用户名、區域、郵箱、套餐）和雲端空間用量


- **Usage**:

```sh
x hub account info
```

### x hub account rename

重命名賬户


- **Usage**:

```sh
x hub account rename <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 新賬户名 [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

升級賬户套餐（starter / pro，按月或按年）


- **Usage**:

```sh
x hub account upgrade
```

### x hub account bind

綁定郵箱，綁定後可使用郵箱登錄


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | 綁定郵箱 |


### x hub account bind email

綁定郵箱


- **Usage**:

```sh
x hub account bind email <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 郵箱地址 |


### x hub account delete

刪除賬户（不可恢復）


- **Usage**:

```sh
x hub account delete
```