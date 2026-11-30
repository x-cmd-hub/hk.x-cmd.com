---
url: /mod/worker/info.md
---
# x worker info

顯示 Worker 詳細信息


::: tip
輸出包含 PID、啓動時間、狀態（ongoing/done）；適合在腳本中判斷 Worker 是否還在跑
:::


## Usage

```sh
x worker info [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--ns` |  | 指定命名空間 |
| `--name` |  | 指定 Worker 名稱 |
