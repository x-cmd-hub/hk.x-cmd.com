---
url: /mod/apt/cookbook-1.md
---

# x apt - 告別繁瑣，擁抱更智能的 Debian/Ubuntu 包管理

對於經常在 Debian、Ubuntu 或其衍生系統（如 Kali、Raspberry Pi OS）上工作的你來説，`apt` 命令一定不陌生。但你是否曾覺得原生 `apt` 在搜索軟件包、切換國內鏡像源或檢查安全漏洞時略顯不便？`x apt` 就是為了解決這些痛點而生的！它不僅包含了 `apt` 的所有功能，更在此基礎上提供了諸多增強特性，讓你的包管理工作流更加高效和愉悦。

<Terminal demo="/cookbook/mod/apt.1.cn.json" size="large" />

## 亮點速覽

::::ul
:::li 交互式探索
告別 `apt search` 的信息洪流，使用 `fzf` 或 `pick` 驅動的交互界面輕鬆查找、預覽和選擇軟件包。
:::

:::li 一鍵換源
內置國內常用鏡像源（阿里、清華、中科大等），`x apt mirror` 讓你輕鬆切換，告別手動修改 `sources.list` 的繁瑣。
:::

:::li 安全掃描
集成 `osv-scanner`，`x apt osv` 助你一鍵掃描已安裝軟件包的已知漏洞，守護系統安全。
:::

:::li 智能代理
`x apt proxy` 讓你更方便地為 `apt` 操作配置和管理網絡代理。
:::

:::li 無縫 sudo
對於需要 root 權限的操作（如安裝、更新、換源），`x apt` 會智能地使用 `sudo` 執行，無需你手動添加。
:::
::::

## 交互式探索：像逛應用商店一樣查找軟件

厭倦了 `apt search` 後滾屏查找？直接運行 `x apt` (或 `x apt fz`) 試試！

```sh
x apt
```

這會啓動一個基於 `fzf` 的交互式界面（如果你的環境支持）。你可以：

1.  **實時搜索:** 輸入關鍵詞，列表會動態過濾軟件包。
2.  **詳細預覽:** 選中一個軟件包，右側窗口會顯示 `apt show` 的信息，包括描述、版本、依賴等，並帶有語法高亮，閲讀更舒適。
3.  **快捷操作:** 選擇軟件包後，會彈出菜單讓你選擇下一步操作：安裝、重裝、查看詳情、甚至瀏覽該軟件包的官方倉庫頁面！

![x apt](/image/mod/apt.1_1.webp)

這種交互方式極大地提高了查找和決策安裝軟件的效率。

## 告別手動換源：輕鬆切換國內鏡像

在國內網絡環境下，官方的 `apt` 源速度可能不理想。`x apt mirror` 讓切換鏡像源變得前所未有的簡單。

首先，查看當前支持哪些鏡像源：

```sh
x apt mirror ls
```

你會看到類似這樣的列表，包含了常用的國內鏡像站點及其簡稱：

```
Code          Url                                  Name
ali           mirrors.aliyun.com                   阿里雲鏡像
tuna          mirrors.tuna.tsinghua.edu.cn         清華大學鏡像
bfsu          mirrors.bfsu.edu.cn                  北京外國語大學鏡像
ustc          mirrors.ustc.edu.cn                  中國科學技術大學鏡像
tencent       mirrors.tencent.com                   騰訊雲鏡像
```

想要切換到清華大學的鏡像源？只需執行：

```sh
x apt mirror set tuna
```

`x apt` 會自動備份你當前的源配置，然後根據你的系統（Ubuntu/Debian/Kali/Raspberry Pi）和架構，智能地修改 `/etc/apt/sources.list` 或相關文件，將官方源替換為清華源（安全更新源通常會保留官方或特定鏡像）。最後，它會自動運行 `apt update` 來刷新軟件包列表。整個過程無需手動編輯文件，一步到位！如果想恢復到之前的配置，可以使用 `x apt mirror unset`。

## 系統安全掃描：防患於未然

你的系統是否安裝了存在已知漏洞的軟件包？`x apt osv` 可以幫你檢查。

```sh
x apt osv
```

這個命令會調用強大的 `osv-scanner` 工具，掃描你係統上通過 `dpkg` 安裝的所有軟件包（也就是 `apt` 管理的包），並與 OSV (Open Source Vulnerability) 資料庫進行比對，列出存在的安全漏洞。這對於維護服務器或開發環境的安全至關重要。

::: tip
`x apt` 通過這些精心設計的增強功能，極大地提升了原生 `apt` 的使用體驗。它不僅保留了 `apt` 的全部能力（你可以像以前一樣使用 `x apt update`, `x apt upgrade`, `x apt remove <package>` 等命令），還通過交互式界面、便捷的鏡像和代理管理、以及安全掃描等特性，讓你在 Debian/Ubuntu 系的包管理工作中更加得心應手。
:::

現在就試試 `x apt`，感受更智能、更高效的命令列包管理吧！
