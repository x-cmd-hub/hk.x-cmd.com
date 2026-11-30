---
url: /mod/ping.md
---
# x ping

ping 網絡連通性測試工具，用於測試主機是否可達。

支持多種可視化輸出模式，包括熱圖、條形圖等。

## Examples

Example: 默認 ping bing.com

```sh
x ping
```

Example: Ping bing.com

```sh
x ping bing.com
```

Example: 發送 4 個 ping 包到 8.8.8.8

```sh
x ping -c 4 8.8.8.8
```

Example: 以熱圖形式顯示 ping 結果

```sh
x ping --heatmap 8.8.8.8
```

Example: 以條形圖模式顯示 ping 結果

```sh
x ping --bar bing.com
```

Example: 處理 ping 輸出並以熱圖顯示

```sh
ping bing.com | x ping vis --heatmap
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ping --run](/mod/ping/--run.md) | 運行 ping 命令並以圖形化顯示結果 |
| [x ping vis](/mod/ping/vis.md) | 對輸入的 ping 命令結果進行圖形化處理 |
| [x ping --](/mod/ping/--.md) | 直接運行 ping 命令 |
