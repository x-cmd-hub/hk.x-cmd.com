---
url: /start/china-boost.md
---

# 國內用户體驗優化

<a href="https://gitee.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/Gitee-x--cmd%2Fx--cmd-blue?logoColor=C71D23&style=flat&colorA=18181B&colorB=107fbc&logo=gitee"
    alt="Gitee:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>
<a href="https://gitcode.com/x-cmd/x-cmd" target="_blank">
<img
    src="https://img.shields.io/badge/GitCode-x--cmd%2Fx--cmd-blue?logoColor=DA203E&style=flat&colorA=18181B&colorB=107fbc&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGAAAABgCAMAAADVRocKAAAAPFBMVEUAAADbIEDaID7aID/bID7fIEDaID7bIEDaID7aID7bID7cIEDbID3aID/aID/aID/YID3aID7dID7aID5zWHPKAAAAE3RSTlMAIN+/7xCfQGCAkDBwz69QcM9vGOdDSAAAArBJREFUaN7tmdtS7SAMhoEknArtUt7/XbfjdmbrsiQE2gtn+905o3+aIwHN/4d9w9yBPYqvrn3gYE+BrhMv3rUTqj+uUE/Q+qAPS+oUoUm4aKflE7YR0Ns1eRlM+owfrmlwUZlaaFp2TZxesenBx3D0c5vD01h4apul0oi+a/Pssv6GbYV4s36rUnywLRKk+K/C1ipp9fP2vVQ5A14nD9YY1Bh41U2f92i/fHOKScBzTXMBg9hxmjnknvXIhK9HJTr3/rPby2Y+KM8G+iMvnv5qSFBbwzfN80M+DKfAujMDMvA1MVZRQduQgTCYAdvpSZn0KUlR1QLRKC2A5Up03oCx0QP4wuYs8mNrnbOeshfqh7NRoBXRTjn/0yN0qQPpZgcM3OyAuduB7W4HDnUXU0zewwc+pxI2UuXYserntzaEXMJom/nZiw/ukS8iOUJ14q7z0p4hNpyyCWlQAD9UZJLwR1moaJmd2D57SFNLBlgPwoQHXBTc+MJCOGzhYAxYuSllHPX7wDDkYQup38nC+85ehwKF/Y8iI0HhKMkDsG0R+nu1+hlvC2XvF9LWrSKdId+byaRZGjUF0J12WSHKdYntWa4XLXC2O2Homv3HdgdAuiYJ/V7GSQMvPZWwVkedegdmSCJdsCE+OtmZrtRXZiCQ+oYm3/OA341w0+o79hNt4y3o9Z18kDwU+gE7w5o9bTMp8itun4XZ0fQv3WjZKv4HBMVLtBBeizP/4Qj7+PNpaR2ghN4jxflHodWvJJA/XWPIHiUD6h+Ya5NA5xw2gSx2y/L79a0WnJU6fl2ft7Cuf6cFZ9WNr9eXSbP6MDod41yYknqR1b73M6w7kUm9B2pMQJj6Z7hTyuuJIKvjHswCNlf+4wuZVWz050ZcjmQugkJJO1SHf88E8DluZH75CfwBt54WqcTQWY8AAAAASUVORK5CYII="
    alt="GitCode:x-cmd/x-cmd"
    class="inline-block mr-2" />
</a>

為保證國內用户的體驗，做了大量工作：

::::ul
:::li 中英雙語支持
除了日誌，所有幫助文檔和演示都提供中英雙語版本，方便理解和使用。默認語言將根據環境語言自動切換。

為了方便故障排除，日誌統一採用英文記錄。由於解決方案可能涉及多種語言，使用英文日誌能確保用户在搜索問題解決方案時，無論使用何種語言，都能通過粘貼英文日誌獲得更全面的搜索結果，避免遺漏潛在的解決方案。
:::

:::li 國內鏡像加速
所有發佈的索引元文件都會在中國地區同步發佈，確保能以更快的速度下載所需資源。
:::

:::li 雙平台二進制包發佈
二進制包在國外發布到 GitHub 的同時，也會在國內發佈到 codeberg.org 或者 NPM 上，保證中國用户也能享受到高速下載體驗。
:::

:::li 資源打包託管
對於重新打包的外部資源，例如 [tldr](/mod/tldr.md)，都會提供中國區的鏡像，進一步提升下載速度。
:::

:::li 便捷的鏡像源和代理配置工具
在 [apt](/mod/apt.md)、[apk](/mod/apk.md)、[brew](/mod/brew.md) 等模組提供 mirror 子命令用於配置國內鏡像源（如清華源），無需手動修改配置文件，簡化操作流程。除此之外，還可以藉助模組內的 proxy 子命令輕鬆設定應用專屬代理。
:::
::::

## 如何排查是否啓用體驗優化？

一般情況下，<u>安裝 X-CMD 時自動感知網絡與當前環境的相關配置，啓用體驗優化</u>。若未啓用可以通過下面的方式進行排查。

::::ul
:::li 語言設置
**幫助文檔、數據信息與補全項啓用中文優先**：由 `lang` 模組管理驅動

```sh
# 查看當前首選項語言
x lang get
# 設置首選使用的語言為中文
x lang use zh
```
:::

:::li 下載源設置
**X-CMD 二進制包、外部信息與索引源文件啓用國內下載鏡像源**：由 `websrc` 模組管理驅動

```sh
# 查看當前設置的下載源
x websrc
# 設置下載源為國內鏡像
x websrc use cn
```
:::
::::

## 我們仍在努力

部分軟件內部代碼所指向的下載源（如 Terraform 插件下載）可能存在訪問問題。雖然可以通過修改源碼重新編譯或進行系統級的證書修改和重定向來解決，但這些方法的侵入性較強，因此暫時沒有采用。

例如，[asdf](/mod/asdf.md) 依賴 github，用户除了可以通過 `http_proxy` 來設定當前 shell 環境代理，也可以使用 `x asdf proxy set` 命令來設定 asdf 的代理。日後用户使用 `x asdf` 時，x-cmd 會自動讀取代理配置文件，並通過代理方式使用 asdf。

## 歡迎交流

中國區的軟件供應鏈還有諸多可改善的地方，歡迎大家加入微信羣參與討論。

<table>
    <thead>
        <tr>
            <th class="text-center! table-border-right">x-cmd 用户交流</th>
            <th class="text-center! table-border-right">oh my x</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="w-50% table-border-right"><img src="/image/start/qywx.webp" alt="qywx-qrcode" class="m-auto"></td>
            <td class="w-50% table-border-right"><img src="/imgs/wechat_qrcode.webp" alt="wechat-qrcode" class="m-auto"></td>
        </tr>
        <tr>
            <td class="table-border-right">掃描添加小助手，完成驗證即可加入 x-cmd 用户交流羣，用於交流使用心得和分享最佳實踐</td>
            <td class="table-border-right">x-cmd 訂閲號，會定期發佈 x-cmd 官網上的新文章</td>
        </tr>
    </tbody>
</table>

