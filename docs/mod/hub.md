---
url: /mod/hub.md
---
# x hub

hub 是構建在 x-cmd 雲服務上的腳本管理工具，致力於幫助用户打造專屬的雲端腳本空間。它支持將腳本安全地上傳至雲端加密託管，確保隱私不泄露，同時便於隨時訪問、跨設備調用或分享給他人。


::: tip
AI Agent 可直接運行 `x hub login`，會自動獲取登錄 URL，將 URL 發送給用户在瀏覽器中完成授權即可
:::

::: tip
使用 hub 模組需要 x-cmd hub 賬號，支持使用 GitHub 或微信登錄
:::


## Examples

登錄 Hub 賬號，AI Agent 直接運行即可，將輸出的 URL 發給用户完成授權

```sh
x hub login
```

上傳本地文件 example.txt 到雲端 me:example.txt, 並設置為公開文件

```sh
x hub file put --public example.txt
```

在知識庫中搜索相關問題答案。

```sh
x hub rag ask "x-cmd 如何使用"
```

上傳本地文件到雲端

```sh
x hub file put <local_path> <remote_path>
```

從雲端下載文件到本地

```sh
x hub file get <remote_path>
```

列出雲端指定目錄下的文件，默認為根目錄

```sh
x hub file ls [<path>]
```

查看雲端文件內容

```sh
x hub file cat [<username>:]<path>
```

創建文件分享鏈接

```sh
x hub share <remote_path>
```

在知識庫中搜索問題

```sh
x hub rag ask <question>
```

上傳文件到個人知識庫

```sh
x hub rag upload <file>
```

雲端編譯腳本為二進制文件

```sh
x hub cc <file>
```

查看賬户信息和空間使用

```sh
x hub info
```

將文件設為公開

```sh
x hub access set --public <path>
```

列出所有可用的 Skill 模板

```sh
x hub site skill ls
```

使用 Skill 模板創建 AI 站點

```sh
x hub site create --skill <skillId> --title <title> <file>
```
## 介紹



hub 模組通過 x-cmd 雲服務幫助用户輕鬆管理文件雲託管，並且結合 x-cmd 的 x 命令，即可實現雲端腳本的運行。


- 雙重文件加密以保護用户隱私，即使在服務端也無法獲取用户數據。
- posix 文件操作，讓熟悉用户`ls/cat`等命令的用户輕鬆上手。
- 文件共享支持，用户可以將雲端文件分享給他人。



## 常用功能 - 雲文件管理和分享



hub 參考 posix 的文件管理設計來實現文件管理功能。


1. **類 posix 文件操作**：繼承 posix 命令 `ls/cat/rm` 等操作，用户通過這類命令即可管理雲端文件，讓用户管理雲端文件如同管理本地文件一般。
2. **文件上傳下載**：用户可以通過 `put/download` 命令操作來上傳下載雲端文件。且提供 `eput` 功能實現文件加密上傳。
3. **更安全的文件分享**：文件全程以加密的形式在雲上傳輸，下載到本地之後由 client 端解密。(僅限加密上傳的文件)
4. **link 文件**：特有的 link 寫法，無需將文件上傳到 x-cmd 雲服務器。x-cmd 服務器僅在雲端文件中記錄用户文件的 url，當需要運行該文件時，hub 將會自動下載對應url的文件，然後運行。



## 保障用户信息安全



在 `x hub` 中，信息安全主要涉及 密鑰託管 和 文件安全 兩方面：


1. **文件安全**：使用 `eput` 功能時，x-cmd 使用端對端加密技術，將用户文件加密後上傳到雲端。x-cmd 雲端不會收到任何關於用户的明文文件。
2. **密鑰託管**：端對端加密的過程中，x-cmd 在 client 端生成一對密鑰對。並將密鑰對加密後上傳到雲端。在用户更換設備時，可直接從 x-cmd 雲端獲取加密的密鑰對，在本地輸入密碼解密後即可使用。



> 在第一次使用 `eput` 功能時，x-cmd 會指引用户輸入一個密碼來保護用户的密鑰。用户在更換設備之後無需擔心原有密鑰傳輸問題，輸入設置的密碼即可繼續管理 x-cmd 雲端文件。



PS. 不過注意的是，你要是忘記了私鑰的密碼同時丟了明文的私鑰文件，那麼你的文件就無法解密了。所以要儘量記住你的密碼。



## x-cmd 賬户管理 以及 用户名機制



hub 還可以用於管理 x-cmd 的賬户信息，x-cmd 支持使用 GitHub 以及微信進行登陸。首次登陸我們會為你自動創建賬號。登陸後就可以使用 hub 雲端文件管理功能了。



hub 也有對應的用户名機制，你可以通過 `account` 來查看你的用户名。默認用户名是 `u-<用户id>`。若你想修改用户名，可以通過 `account rename` 來修改。用户名前綴固定為 `u-`。



對於當前用户，x-cmd 允許使用 me 來代替用户名，例如 `file cat me:example.txt` 就可以查看存儲在 x-cmd 的雲端文件 example.txt 的內容。



## 與 x-cmd 的集成



hub 與 x-cmd 的集成非常緊密，用户可以通過 `x <用户名|alias>:<文件路徑>` 的方式來運行雲端文件。例如 `x me:example.sh` 就可以運行雲端文件 example.sh。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub file](/mod/hub/file.md) | 文件管理 — 上傳、下載、查看雲端文件 |
| [x hub share](/mod/hub/share.md) | 管理雲端文件的分享鏈接（默認為創建）。

當文件名以 .zip 結尾時，後端自動解壓並創建多文件分享；其他文件按單文件分享處理。 |
| [x hub rag](/mod/hub/rag.md) | RAG 知識庫 — 搜索、上傳、管理個人知識庫文檔 |
| [x hub ai](/mod/hub/ai.md) | AI 聊天與 Agent 服務 |
| [x hub cc](/mod/hub/cc.md) | 雲端編譯腳本為二進制文件（支持 Go、Gop、Zig），默認下載到當前目錄 |
| [x hub login](/mod/hub/login.md) | 登錄/註冊賬户 |
| [x hub account](/mod/hub/account.md) | 賬户管理 — 查看信息、重命名、綁定、升級套餐 |
| [x hub access](/mod/hub/access.md) | 訪問控制 — 設置文件的公開或指定用户訪問權限 |
| [x hub org](/mod/hub/org.md) | 組織管理 — 創建/刪除組織，管理組織成員 |
| [x hub keypair](/mod/hub/keypair.md) | 密鑰管理 — 生成、上傳、下載加密密鑰對 |
| [x hub site](/mod/hub/site.md) | AI 站點 — 查詢 Skill 模板，創建和管理 AI 生成的網頁 |
| [x hub logout](/mod/hub/logout.md) | 登出賬户，清除本地 token 和密鑰 |
| [x hub info](/mod/hub/info.md) | 查看賬户信息（用户名、區域、郵箱、套餐、空間用量） |
| [x hub bind](/mod/hub/bind.md) | 綁定郵箱，用於接收通知和郵箱登錄 |
| [x hub _advise](/mod/hub/_advise.md) | 補全專用命令，直接調用無效 |
