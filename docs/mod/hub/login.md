---
url: /mod/hub/login.md
---
# x hub login

登錄/註冊賬户


::: tip AI Agent 登錄流程：
1. 執行 `x hub login`
2. 讀取輸出中的 URL=xxx
3. 將 URL 發送給用户，讓用户在瀏覽器中打開並完成授權（無需用户回覆已授權，程序會自動輪詢檢測）
4. 等待輸出 STATUS=success 即表示登錄成功

若輪詢超時或被中斷（輸出 STATUS=timeout），可在用户完成授權後執行

`x hub login verify` 手動複查：返回 STATUS=success 表示登錄成功，

STATUS=pending 表示尚未完成瀏覽器授權。
:::


## Examples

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

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub login wxqr](#x-hub-login-wxqr) | 微信掃碼登錄 |
| [x hub login wechat](#x-hub-login-wechat) | 網頁端微信登錄 |
| [x hub login github](#x-hub-login-github) | 網頁端 GitHub 登錄 |
| [x hub login email](#x-hub-login-email) | 郵箱登錄（需提前綁定郵箱） |
| [x hub login verify](#x-hub-login-verify) | 手動查詢登錄是否完成（用於自動輪詢退出後複查） |


### x hub login wxqr

微信掃碼登錄


- **Usage**:

```sh
x hub login wxqr
```

### x hub login wechat

網頁端微信登錄


- **Usage**:

```sh
x hub login wechat
```

### x hub login github

網頁端 GitHub 登錄


- **Usage**:

```sh
x hub login github
```

### x hub login email

郵箱登錄（需提前綁定郵箱）


- **Usage**:

```sh
x hub login email
```

### x hub login verify

手動查詢登錄是否完成（用於自動輪詢退出後複查）


- **Usage**:

```sh
x hub login verify <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 登錄 ticket（可選，缺省讀取上一次輪詢的 ticket） |
