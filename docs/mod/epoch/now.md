---
url: /mod/epoch/now.md
---
# x epoch now

檢查時間戳距今是否在指定範圍內（必須顯式指定 --le 或 --ge）


::: tip
cron job 跑得太頻繁？腳本里 `x epoch now --le 1m $(cat ts.txt)` 不在 1 分鐘內就退出 1
:::

::: tip
整數 epoch 用秒精度；帶小數的實數 epoch（如 1710000000.123）自動用毫秒精度，is 也能識別
:::


## Examples

示例: 校驗該時間戳是否在 5 分鐘內（典型 token 過期檢查）

```sh
x epoch now --le 5m 1710000000
```

示例: 校驗時間戳距今 10 分鐘到 1 小時之間

```sh
x epoch now --le 1h --ge 10m 1710000000
```

示例: 校驗用户緩存目錄裏時間戳的 30 天 TTL

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## Usage

```sh
x epoch now
```