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



::: tip AI Agent 登錄流程：
1. 執行 `x hub login`
2. 讀取輸出中的 URL=xxx
3. 將 URL 發送給用户，讓用户在瀏覽器中打開並完成授權（無需用户回覆已授權，程序會自動輪詢檢測）
4. 等待輸出 STATUS=success 即表示登錄成功

若輪詢超時或被中斷（輸出 STATUS=timeout），可在用户完成授權後執行

`x hub login verify` 手動複查：返回 STATUS=success 表示登錄成功，

STATUS=pending 表示尚未完成瀏覽器授權。
:::


- **Examples**:

登錄/註冊賬户，AI Agent 直接運行即可

```sh
x hub login
```

使用 GitHub 登錄

```sh
x hub login github
```

使用郵箱登錄

```sh
x hub login email <email>
```

微信登錄，指定過期時間（如 1d、7d）

```sh
x hub login --expire <duration> wechat
```

郵箱登錄，指定過期時間和地區

```sh
x hub login --expire <duration> --region <region> email <email>
```

手動查詢登錄是否完成（自動輪詢退出後複查）

```sh
x hub login verify
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | 微信掃碼登錄 |
| [x hub account login wechat](#x-hub-account-login-wechat) | 網頁端微信登錄 |
| [x hub account login github](#x-hub-account-login-github) | 網頁端 GitHub 登錄 |
| [x hub account login email](#x-hub-account-login-email) | 郵箱登錄（需提前綁定郵箱） |
| [x hub account login verify](#x-hub-account-login-verify) | 手動查詢登錄是否完成（用於自動輪詢退出後複查） |


### x hub account login wxqr

微信掃碼登錄


- **Usage**:

```sh
x hub account login wxqr
```

### x hub account login wechat

網頁端微信登錄


- **Usage**:

```sh
x hub account login wechat
```

### x hub account login github

網頁端 GitHub 登錄


- **Usage**:

```sh
x hub account login github
```

### x hub account login email

郵箱登錄（需提前綁定郵箱）


- **Usage**:

```sh
x hub account login email
```

### x hub account login verify

手動查詢登錄是否完成（用於自動輪詢退出後複查）


- **Usage**:

```sh
x hub account login verify <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 登錄 ticket（可選，缺省讀取上一次輪詢的 ticket） |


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