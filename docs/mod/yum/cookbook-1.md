---
url: /mod/yum/cookbook-1.md
---

<Terminal demo="/mod/yum.cn.json" size="large" />

# x yum - yum 命令增強

`yum` 是 CentOS、Fedora 和 RHEL 等 Linux 發行版上廣泛使用的軟件包管理器。`x-cmd` 的 `yum` 模組對原生 `yum` 命令進行了增強，提供了更友好的交互界面、鏡像源切換、代理設置等功能，讓包管理更加便捷高效。無論您是 Linux 新手還是經驗豐富的系統管理員，`x yum` 都能讓您的包管理工作事半功倍。

## 核心特性

::::ul
:::li 交互式軟件包安裝 (x yum)
告別繁瑣的命令列輸入！x yum 提供了一個直觀的交互式列表，您可以輕鬆瀏覽、搜索可用的軟件包。選中軟件包後，您可以選擇安裝 (install)、重新安裝 (reinstall)、查看信息 (info) 或瀏覽軟件倉庫。這種交互方式大大降低了新手用户的學習門檻，也提高了高級用户的操作效率
:::

:::li 快速鏡像源切換 (x yum mirror)
x yum mirror 讓您輕鬆切換到國內鏡像源（如阿里雲、中國科學技術大學、清華大學等），大幅提升軟件包下載速度
- `x yum mirror ls`: 列出所有可用的鏡像源，並清晰地展示它們的名稱、URL 和代碼
- `x yum mirror current`: 查看當前使用的鏡像源，方便您瞭解當前的配置
- `x yum mirror set <鏡像源代碼>`: 切換到指定的鏡像源 (例如 x yum mirror set ali)
- `x yum mirror unset`: 恢復到官方默認源，確保您在需要時可以回退到原始設置
:::

:::li 靈活的代理設置 (x yum proxy)
x yum proxy 幫助您輕鬆管理 yum 的代理設置，無論您是在企業內網還是需要通過代理訪問外部資源，都能輕鬆應對
- `x yum proxy use <代理地址>`: 設置全局代理，讓所有 yum 操作都通過指定的代理進行
- `x yum proxy unuse`: 取消全局代理設置，恢復直接連接
- `x yum proxy try <代理地址>`: 設置僅對當前 shell 會話有效的臨時代理，方便您在測試或臨時需求時使用
- `x yum proxy untry`: 取消臨時代理，回到之前的網絡配置
- `x yum proxy run <命令>`: 在代理環境下運行指定的命令，確保命令能夠通過代理正常執行
:::

:::li 無縫集成原生 Yum 命令
x yum 完全兼容原生 yum 的所有命令和選項，您無需改變原有的使用習慣。對於需要 root 權限的命令（如 install, remove 等），x yum 會自動使用 sudo，您只需輸入密碼即可，無需手動切換用户或添加 sudo 前綴
:::
::::

## 安裝和配置

要使用 x-cmd 的 yum 模組，您需要先安裝 x-cmd。請參考 x-cmd 的官方文檔獲取安裝指南。安裝完成後，x yum 即可直接使用，無需額外配置。

## 詳細用法示例

1. **交互式安裝軟件包**:

    ```bash
    x yum
    ```

    這將打開一個交互式列表。您可以使用上下箭頭鍵瀏覽，輸入關鍵字搜索，然後按回車鍵選中軟件包。接下來，您可以選擇安裝、重新安裝、查看信息等操作。

2. **切換到阿里雲鏡像**:

    ```bash
    x yum mirror set ali
    ```

    這將把您的 yum 鏡像源切換到阿里雲，加快軟件包下載速度。

3. **查看當前鏡像源**:

    ```bash
    x yum mirror current
    ```
    可以查看當前yum使用的具體鏡像源配置

4. **設置全局代理**:

    ```bash
    x yum proxy use http://127.0.0.1:8234
    ```

    將所有 yum 流量通過 http://127.0.0.1:8234 代理。

5. **安裝 curl 軟件包**:

    ```bash
    x yum install curl
    ```

    這與原生的 sudo yum install curl 效果相同，但更簡潔。

6. **查看 yum 的幫助信息**:

    ```bash
    x yum --help
    ```
    或者
    ```bash
    x yum -h
    ```

## 常見問題解答

::::ul
:::li 為什麼有些命令需要輸入密碼？
因為 yum 的某些操作（如安裝、刪除軟件包）需要 root 權限。x yum 內部使用 sudo 來執行這些命令，所以需要您輸入密碼
:::

:::li x yum mirror 支持哪些發行版？
目前，x yum mirror 主要支持 CentOS、Fedora 和 RHEL。未來計劃支持更多發行版
:::

:::li 如何更新 x-cmd 和 yum 模組？
x-cmd 通常會提供自身的更新機制。請參考 x-cmd 的文檔瞭解如何更新
:::
::::

## 總結

x-cmd 的 yum 模組通過提供交互式界面、鏡像源切換、代理設置等功能，顯著提升了 yum 的易用性和便捷性。無論您是 Linux 新手還是經驗豐富的系統管理員，x yum 都能讓您的包管理工作更加輕鬆高效。希望這份指南能幫助您快速上手 x yum，享受更愉快的命令列體驗！
