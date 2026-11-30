---
url: /mod/apk/cookbook-1.md
---

# x apk - Alpine Linux 軟件包管理增強工具

Alpine Linux 以其輕量，安全而備受青睞，而 `apk` 作為其官方包管理器，同樣簡潔高效。但有時，我們希望有更友好的交互方式、更便捷的鏡像切換以及更主動的安全防護。`x apk` 正是為此而生，它在原生 `apk` 的基礎上，為你帶來了全新的使用體驗。

<Terminal demo="/cookbook/mod/apk.1.cn.json" size="large" />

## 交互式探索：像逛應用商店一樣查找軟件包

忘記那些需要精確記憶包名的日子吧！直接運行 `x apk`，你會進入一個交互式的軟件包探索界面（默認使用強大的 `fzf` 工具）。在這裏，你可以：

*   **模糊搜索:** 實時輸入關鍵詞，動態過濾軟件包列表。
*   **實時預覽:** 選中某個軟件包，右側窗口會立即顯示其詳細信息。
*   **便捷操作:** 選擇心儀的軟件包後，可直接選擇安裝或查看更詳細的信息。

> 如果你沒有安裝 `fzf`，在你執行 `x apk` 命令後，`x-cmd` 會自動下載並啓動 `fzf`，無需手動預裝 `fzf`。

```sh
x apk
```

![x apk](/image/mod/apk.1_1.webp)

這種交互式的方式極大地降低了查找和安裝軟件包的門檻，尤其對於不確定具體包名的場景非常有用。

## 一鍵換源：告別龜速下載

在國內環境，直接連接 Alpine 官方源有時速度不理想。`x apk` 貼心地集成了鏡像管理功能，讓你輕鬆切換到速度更快的國內鏡像。

想看看有哪些推薦的鏡像源？

```sh
x apk mirror ls
```

執行該命令後，你會看到類似下面的列表，包含了官方源以及國內常用的鏡像源，如阿里雲、華為雲、清華大學等。

```
Code          Url                                  Name
official      dl-cdn.alpinelinux.org               官方源
ali           mirrors.aliyun.com                   阿里雲鏡像
huawei        mirrors.huaweicloud.com              華為鏡像
tuna          mirrors.tuna.tsinghua.edu.cn         清華大學鏡像
ustc          mirrors.ustc.edu.cn                  中國科學技術大學鏡像
sjtu          mirrors.sjtug.sjtu.edu.cn            上海交通大學鏡像
```

找到心儀的鏡像源後（比如清華大學的 `tuna`），只需一條命令即可完成切換：

```sh
x apk mirror set tuna
```

`x apk` 會自動備份原始配置，修改 `/etc/apk/repositories` 文件，並執行 `apk update` 更新索引。從此，享受飛一般的下載速度吧！如果想恢復到官方源，可以使用 `x apk mirror unset`。

## 安全掃描：主動防禦，防患未然

軟件供應鏈安全日益重要。你的系統裏安裝的軟件包是否存在已知的安全漏洞？`x apk` 集成了 `osv-scanner`，讓你能夠方便地對已安裝的軟件包及其依賴進行漏洞掃描。

```sh
x apk osv
```

該命令會分析 `/lib/apk/db/installed` 文件，並將已安裝的軟件包列表提交給 OSV-Scanner 進行檢測。掃描完成後，會報告發現的潛在漏洞信息，幫助你及時評估風險並採取相應措施（如升級軟件包）。這對於維護系統安全至關重要。

::: tip
`x apk` 通過交互式界面、便捷的鏡像管理和集成的安全掃描功能，極大地增強了 Alpine Linux 原生 `apk` 的使用體驗。無論你是 Alpine 新手還是老用户，`x apk` 都能助你更高效、更安全地管理你的軟件包。趕快嘗試一下吧！
:::
