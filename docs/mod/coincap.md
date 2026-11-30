---
url: /mod/coincap.md
---
# x coincap

CoinCap 是一個提供 1,000 多種加密貨幣實時行情的平台。

該模組集成了 CoinCap API，將 CoinCap 豐富的數據源直接帶入終端，為用户提供沉浸式的交互體驗和靈活的數據查詢能力，支持 JSON/CSV 輸出，便於腳本開發與自動化分析。


::: tip
獲取 CoinCap apikey: https://pro.coincap.io/dashboard
:::


## Examples

示例: 獲取 CoinCap 平台加密貨幣實時行情

```sh
x coincap
```

示例: 以交互式 app 查看實時行情

```sh
x coincap --app
```

示例: 以 JSON 格式輸出行情數據

```sh
x coincap --json
```

示例: 以 CSV 格式輸出行情數據

```sh
x coincap --csv
```

示例: 交互式初始化 API 配置

```sh
x coincap init
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x coincap init](/mod/coincap/init.md) | 使用交互模式初始化配置 |
| [x coincap --cfg](/mod/coincap/--cfg.md) | 配置管理，可管理 apikey、請求默認代理等配置 |
| [x coincap --cur](/mod/coincap/--cur.md) | 當前會話默認值管理 |
