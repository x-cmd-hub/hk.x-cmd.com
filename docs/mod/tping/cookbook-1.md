---
url: /mod/tping/cookbook-1.md
---

# x tping - 無需安裝 tcping，輕鬆實現 TCP 端口 ping 測試與圖形化展示

`ping` 命令基於 ICMP 協議，無法直接用於 TCP 端口的測試，因此我們可以使用 `x tping`。

`x tping` 提供一種簡便的主機 TCP 端口連通性和延遲測試方案，並支持熱圖、條形圖和詳細模式三種可視化結果。

## 以熱圖模式輸出 ping 結果

該模式基於延遲時間生成熱圖，熱圖顏色越淺，表示延遲越低，反之則表示延遲較高（XXX 表示請求掛起）

以下命令可以快速測試 `bing.com` 的 80 端口連通性，並以熱圖的形式呈現：

```sh
x tping -m bing.com
```

![x tping -m](/image/mod/tping.1_m.webp)

::: tip
除了熱圖，輸出結果還包括目標主機的 IP 地址、連接次數、平均連接時間等統計信息
:::

## 以詳細模式輸出 ping 結果

如果你需要輸出更為詳細的列表數據，可以採用詳細模式來輸出 ping 結果。

```sh
x tping bing.com
```

![x tping](/image/mod/tping.1.webp)

上述命令以列表形式輸出對 `bing.com` 80 端口的 Ping 結果。

除了默認的 80 端口，你還可以在目標主機後添加 `:` 和端口號，以指定要測試的端口。例如：

```sh
x tping bing.com:443
```

## 以條形圖模式輸出 ping 結果

條形圖模式通過條形的高度和顏色來表示延遲時間，延遲越低，條形越高顏色越淺，延遲越高，則相反（X 表示請求掛起）。

```sh
x tping -b bing.com
```

![x tping -b](/image/mod/tping.1_b.webp)

::: info
x tping 支持熱圖、條形圖和詳細模式三種可視化輸出
:::

---
[更多] 如果想進一步瞭解 tping 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/tping
