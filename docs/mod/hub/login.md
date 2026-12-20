---
url: /mod/hub/login.md
---
# x hub login

登錄/註冊賬户


::: tip
非阻塞登錄：輸出的 URL 發給用户授權；TOKEN 與本地配置均已就緒，授權後（最長 60 秒）API 與 x hub 子命令直接可用，期間 401 token_not_active 重試即可。
:::


## Examples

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

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | 打開瀏覽器完成登錄與授權 |
| [x hub login wxqr](#x-hub-login-wxqr) | 終端內微信掃碼，驗證即登錄 |
| [x hub login email](#x-hub-login-email) | 郵箱驗證登錄（需已綁定郵箱） |
| [x hub login agent](#x-hub-login-agent) | 非阻塞：輸出 URL 與 TOKEN 後立即退出，配置已寫入，按輸出 HINT 操作 |


### x hub login website

打開瀏覽器完成登錄與授權


- **Usage**:

```sh
x hub login website
```

### x hub login wxqr

終端內微信掃碼，驗證即登錄


- **Usage**:

```sh
x hub login wxqr
```

### x hub login email

郵箱驗證登錄（需已綁定郵箱）


- **Usage**:

```sh
x hub login email
```

### x hub login agent

非阻塞：輸出 URL 與 TOKEN 後立即退出，配置已寫入，按輸出 HINT 操作


- **Usage**:

```sh
x hub login agent
```