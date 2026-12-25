---
url: /mod/dnf/cookbook-1.md
---

# x dnf - 增強你的 Fedora/CentOS 包管理體驗

對於使用 Fedora 或 CentOS (以及其他基於 RPM 的發行版) 的用户來説，`dnf` 是日常必不可少的包管理工具。`x dnf` 命令在原生 `dnf` 的基礎上，提供了一系列增強功能，旨在簡化常見操作，提升效率和用户體驗，特別是在網絡環境不佳或需要頻繁切換鏡像源的場景下。

<Terminal demo="/mod/dnf.cn.json" size="large" />

## 交互式探索：輕鬆發現和安裝軟件包

厭倦了先 `dnf search` 再 `dnf install` 的流程？`x dnf` 提供了一個強大的交互式界面，讓你在一個視圖中完成軟件包的搜索、查看信息和安裝。

只需在終端輸入：

```bash
x dnf
```

默認情況下，`x dnf` 會啓動一個基於 `fzf` 的模糊搜索界面（如果你的系統安裝了 `fzf`）。你可以直接輸入關鍵詞來篩選軟件包列表。

::: tip
如果系統沒有安裝 `fzf`，`x dnf` 會自動降級到使用 `dmenu` 或其他備選方案。
:::

在這個界面中：

::::ul
:::li **實時搜索**: 輸入字符即可實時過濾軟件包列表。
:::
:::li **預覽信息**: 選中一個軟件包時，右側窗口會顯示 `dnf info` 的輸出，讓你快速瞭解包的詳情。
:::
:::li **選擇操作**: 按下回車鍵選中軟件包後，會彈出菜單讓你選擇下一步操作：
   - **Install**: 安裝選定的軟件包。
   - **Reinstall**: 重新安裝選定的軟件包。
   - **Info**: 再次查看軟件包的詳細信息。
   - **Browse repo**: 在瀏覽器中打開該軟件包在 Fedora Packages 網站上的頁面。
   - **dnf --help**: 查看原生 dnf 的幫助。
   - **EXIT**: 退出。
:::
::::

這個交互式界面極大地簡化了查找和安裝新軟件的過程，尤其是在你不確定確切包名的時候。

## 便捷的鏡像源管理

在國內訪問官方的 Fedora/CentOS 倉庫有時速度不理想。更換為國內的鏡像源是常見的優化手段。`x dnf` 讓這個過程變得異常簡單。

### 查看可用的鏡像源

`x-cmd` 預設了一些常用的國內鏡像源。你可以使用以下命令列出它們：

```bash
x dnf mirror ls
```

輸出會類似這樣：

```
Code       Url                                      Name
ali        https://mirrors.aliyun.com               阿里雲鏡像
huawei     https://mirrors.huaweicloud.com          華為雲鏡像
tuna       https://mirrors.tuna.tsinghua.edu.cn     清華大學鏡像
ustc       https://mirrors.ustc.edu.cn              中國科學技術大學鏡像
bfsu       https://mirrors.bfsu.edu.cn              北京外國語大學鏡像
```

這裏列出了鏡像的代號 (Code)、URL 和名稱。

### 一鍵切換鏡像源

想要切換到阿里雲鏡像？只需執行：

```bash
x dnf mirror set ali
```

`x dnf` 會自動完成以下操作：

::::ol
:::li **備份**: 備份當前的 `/etc/yum.repos.d/fedora.repo` 和 `/etc/yum.repos.d/fedora-updates.repo` 文件（以防你需要恢復）。
:::
:::li **修改配置**: 修改倉庫配置文件，註釋掉 `metalink` 行，啓用並修改 `baseurl` 指向阿里雲鏡像對應的地址。
:::
:::li **權限處理**: 如果當前用户沒有直接修改配置文件的權限，`x dnf` 會提示並使用 `sudo` 來執行修改操作。
:::
:::li **刷新緩存**: 自動執行 `dnf clean all` 和 `dnf makecache --refresh` 來清除舊緩存並應用新的鏡像源。
:::
::::

::: warning
切換鏡像源會修改系統的倉庫配置文件，請確保在進行操作前瞭解這些更改的影響。`x dnf` 會自動備份原有配置文件，如需恢復可以手動還原。
:::

同樣，你可以將 `ali` 替換為 `tuna`、`huawei` 等其他 `x dnf mirror ls` 列出的代號來切換到相應的鏡像源。

## 總結

`x dnf` 是原生 `dnf` 的一個強大助手，它通過提供交互式的軟件包瀏覽器和極其簡化的鏡像源管理功能，顯著提升了在 Fedora/CentOS 系統上進行包管理的效率和便捷性。無論是快速查找安裝軟件，還是優化下載速度，`x dnf` 都能為你節省大量時間和精力。現在就試試 `x dnf`，體驗更流暢的包管理吧！
