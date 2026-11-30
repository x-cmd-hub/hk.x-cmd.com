---
url: /mod/smart/cookbook-1.md
---

# x smart - 你的終端磁盤健康助手

磁盤健康是保障數據安全和系統穩定運行的關鍵。`smartctl` 是一個強大的命令列工具，用於監控和報告硬盤驅動器（HDD）和固態硬盤（SSD）的 SMART（自監控，分析和報告技術）數據。然而，直接使用 `smartctl` 需要手動安裝、記住複雜的命令參數，並且需要指定設備路徑，這對於不熟悉 Linux/Unix 系統的用户來説可能有些門檻。

`x smart` 正是為了解決這些痛點而生。它是一款面向所有用户的終端磁盤健康工具，致力於在你的命令列中提供便捷，直觀的磁盤健康檢查體驗。藉助 `x smart`，你無需安裝 `smartctl`，也無需記住設備路徑，即可快速查看磁盤的 SMART 信息。

::: warning
smartctl 命令需要以 root 權限運行，從而允許訪問磁盤的 SMART 數據。如果你是 Linux 用户，x smart 會自動調用 sudo 模組來運行命令，無需手動加上 sudo 前綴
:::

## 快速上手：交互式磁盤概覽

`x smart` 最常用也是最直觀的用法是直接運行命令，它會以交互模式列出本地磁盤設備，方便你選擇要檢查的磁盤。

```sh
# 等同於 x smart --app
x smart
```

![smart_app](/image/mod/smart.1.webp)

該命令會列出所有可用的磁盤設備，並提示你選擇要檢查的磁盤。選擇後，將會顯示該磁盤的詳細 SMART 信息。

## 查看指定磁盤的 SMART 信息

如果你想了解特定磁盤的詳細信息，只需在 `x smart` 後面加上 `-a` 參數和設備路徑：

```sh
x smart -a /dev/sda  # Linux
x smart -a c:        # Windows
```

![smart_a](/image/mod/smart.2.webp)

這條命令會輸出指定磁盤的詳細 SMART 信息，與交互模式中選擇磁盤後的輸出相同。這對於腳本自動化或快速檢查特定磁盤非常有用。常見的設備路徑包括 Linux 上的 `/dev/sda`、`/dev/nvme0n1`，以及 macOS 上的 `/dev/disk0` 等。

## 結合 AI 智能分析磁盤健康

`x smart` 的強大之處不僅在於獲取原始數據，更在於能夠與 `x-cmd` 的 AI 模組（如 `@gemini`）無縫結合，對磁盤健康數據進行智能分析和報告。

### 生成磁盤健康報告

你可以將 `x smart` 的輸出直接管道（`|`）給 "@gemini" 模組，讓 AI 幫你生成一份專業的磁盤健康報告。

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

![smart_gemini_report](/image/mod/smart.3.webp)

這條命令會將 `/dev/disk0` 的 SMART 數據作為輸入，`@gemini` 會根據這些數據分析磁盤的健康狀況，並生成一份易於理解的報告，指出潛在問題和建議。

### 交互式討論磁盤狀態

如果你想更深入地瞭解磁盤的某個指標，或者對報告有疑問，可以直接與 AI 進行交互式對話。

```sh
x smart -a /dev/disk0 | @gemini
```

運行此命令後，`@gemini` 會啓動一個交互式會話，並預加載了磁盤的 SMART 數據。你可以直接向 AI 提問，例如"這個磁盤的健康狀況如何？"、`Reallocated_Sector_Ct` 屬性代表什麼？"或者"我應該擔心 `Current_Pending_Sector` 嗎？"，AI 會根據數據給出專業的解答。

## 搜索 `smartmontools.com` 官方文檔

當你在查看 SMART 數據時遇到不熟悉的屬性或錯誤代碼，或者想了解更多關於 `smartctl` 的信息時，`x smart` 提供了便捷的官方文檔搜索功能。

```sh
x smart : disk health
```

這條命令會使用 DuckDuckGo 在 `smartmontools.com` 網站上搜索關於"disk health"的內容，並以交互式表格的形式展示搜索結果。你可以輕鬆地瀏覽搜索結果，找到你需要的官方資料。

::: tip
x smart 可以與 AI 模組結合，自動分析磁盤健康狀況
:::

## 更多信息

請訪問我們的主頁以獲取更多信息： https://x-cmd.com/mod/smart
