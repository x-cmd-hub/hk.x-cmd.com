---
url: /mod/clawhub.md
---
# x clawhub

ClawHub 是 OpenClaw 團隊提供的技能市場，匯聚各類優質技能包，方便用户發現和使用。

clawhub 模組是 x-cmd 對 ClawHub 平台 API 的輕量級 CLI 封裝，用於搜索、查看、下載、發佈和管理技能包。


::: tip 中國區用户默認通過火上引擎提供的鏡像站（cn.clawhub-mirror.com）加速訪問。
鏡像站與主站存在同步延遲，部分最新上架的 skill 可能暫時無法下載。

如遇此情況，可執行 `x clawhub --cfg endpoint="https://clawhub.ai"` 切換回主站。
:::

::: tip
先運行 `x clawhub login` 設置 token 才能使用發佈等需認證的功能
:::

::: tip
ClawHub API - https://clawhub.ai/api/v1/openapi.json
:::


## Examples

瀏覽最新技能列表

```sh
x clawhub explore
```

查看熱門技能 Top 10

```sh
x clawhub explore --sort trending --limit 10
```

搜索包含 http 的技能

```sh
x clawhub search "http"
```

查看技能詳情

```sh
x clawhub skill get ontology
```

下載技能到指定文件

```sh
x clawhub download ontology -o ./ontology.zip
```

使用 token 登錄

```sh
x clawhub login clh_xxxx
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x clawhub --cfg](/mod/clawhub/--cfg.md) | 管理配置項（查看/設置/刪除） |
| [x clawhub --cur](/mod/clawhub/--cur.md) | 查看當前生效的配置值 |
| [x clawhub login](/mod/clawhub/login.md) | 登錄 ClawHub 賬户 |
| [x clawhub logout](/mod/clawhub/logout.md) | 登出 ClawHub 賬户 |
| [x clawhub whoami](/mod/clawhub/whoami.md) | 查看當前登錄賬户信息 |
| [x clawhub account](/mod/clawhub/account.md) | 賬户管理（whoami/login/logout） |
| [x clawhub explore](/mod/clawhub/explore.md) | 瀏覽最新技能列表 |
| [x clawhub search](/mod/clawhub/search.md) | 搜索 ClawHub 技能市場 |
| [x clawhub skill](/mod/clawhub/skill.md) | 技能管理（搜索/查看/發佈/刪除/轉移） |
| [x clawhub download](/mod/clawhub/download.md) | 下載技能包 |
| [x clawhub check](/mod/clawhub/check.md) | 檢查本地技能目錄的發佈前問題 |
| [x clawhub preview](/mod/clawhub/preview.md) | 創建技能發佈預覽到 /tmp |
| [x clawhub publish](/mod/clawhub/publish.md) | 完整的發佈流程（check -&gt; preview -&gt; upload） |
