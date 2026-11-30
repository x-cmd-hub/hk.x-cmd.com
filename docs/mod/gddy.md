---
url: /mod/gddy.md
---
# x gddy

通過終端命令管理 Godaddy website


::: tip 獲取 Godaddy api key 和 secret key: https://developer.godaddy.com/keys
- 交互環境中可使用 `x gddy init` 進行初始化配置，配置信息將存放於本地保存
- 亦可運行命令 `x gddy --cfg key=<key> secret=<secret>` 添加私人令牌
- 請設置 production 環境的 key 和 secret
- x gddy &lt;subcmd&gt;, 若 subcmd 不是正確的 subcmd， 則會把 subcmd 當作域名來去查找是否可用
:::


## Examples

列出當前賬號下的所以域名

```sh
x gddy domain ls
```

查看 google.com 的域名是否可用

```sh
x gddy search google.com
```

向指定域名 x-net.org 添加一個名為 hjj 的 DNS 記錄，記錄的數據為 "114.34.18.48"

```sh
x gddy domain record add --name hjj --data "114.34.18.48" x-net.org
```

指定域名 x-net.org 中移除名為 hjj 的 DNS 記錄

```sh
x gddy domain record rm --name hjj  x-net.org
```

查看域名 x-net.org 的詳細信息

```sh
x gddy domain info x-net.org
```
## 介紹

    gddy 模組是 X-CMD 對 godaddy 接口的封裝， 使用 posix shell, awk 和 curl 來實現。



## 大體功能介紹

    gddy 模組主題提供了日常最常使用的域名信息查詢和域名的 DNS 的增刪改查

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gddy domain](/mod/gddy/domain.md) | 管理域名 |
| [x gddy search](/mod/gddy/search.md) | 查看指定域名是否可用(賬號下至少有 20 個域名才能用此 api) |
| [x gddy init](/mod/gddy/init.md) | 初始化配置 |
| [x gddy --cfg](/mod/gddy/--cfg.md) | godaddy 配置管理 |
