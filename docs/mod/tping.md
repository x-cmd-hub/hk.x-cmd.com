---
url: /mod/tping.md
---
# x tping

該模組基於 TCP 協議，使用 curl 實現本地計算機到目標主機和端口的簡單明文 TCP 連接。


::: tip 為了解決 curl v8.4 之前的版本和 windows 上的 curl.exe，在獲取目標主機數據時需要用户手動斷開 TCP 連接的問題，使用 'x cosmo curl' 來調用 cosmo 的 curl 二進制。
關於 cosmo，可以使用 'x cosmo -h' 查看相關信息。
:::


## Examples

使用默認模式（詳細模式、80 端口）輸出 ping 的結果

```sh
x tping bing.com
```

以熱圖形式顯示 ping 的結果

```sh
x tping --heatmap bing.com
```

以條形圖模式顯示 ping 的結果

```sh
x tping --bar bing.com:80
```

ping 10 次後停止（限制 ping 次數）

```sh
x tping -n 10 bing.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tping run](/mod/tping/run.md) | 發送 TCP 連接 |
