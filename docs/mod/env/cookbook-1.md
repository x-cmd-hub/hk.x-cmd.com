---
url: /mod/env/cookbook-1.md
---

# x env (1) - 交互式搜索和安裝軟件工具

## 交互式搜索和安裝軟件工具

`x env` 模組是基於 `x-cmd pkg` 體系構建的開發環境和依賴項管理工具，能用於安裝和管理 `500+` 個軟件工具，且不需要 `root` 權限。

執行以下命令，即可打開交互式 APP，輕鬆地搜索、安裝所需的工具和依賴。

```sh
x env
```

<!-- [image] 展示 x env 的交互式 APP -->
![x env --app 1](/image/mod/env.1_1.webp)
<!-- [image] 展示 x env 的下一步快捷操作菜單 -->
![x env --app 2](/image/mod/env.1_2.webp)

- 在交互式 APP 中：
    - **左側列**：顯示軟件工具的分類和軟件包名，如 `lang/python`、`lang-js-ts/node`、`data-line/fzf` 等。
    - **中間列**：展示所選軟件工具的可選版本，幫助用户選擇合適的版本進行安裝。
    - **右側列**：提供軟件的相關信息，包括軟件的簡要介紹、官網鏈接，開源協議等，以幫助用户快速瞭解軟件詳情。
    - 在選擇軟件按下回車鍵後，將提供下一步快捷操作菜單，如安裝並使用軟件等。


## 安裝並使用指定軟件工具

使用 `x env use` 命令，可以將軟件安裝到全局環境。無論是重啓終端，還是開啓新會話，該軟件都會處於激活狀態，方便隨時使用。

如果你需要使用指定版本的軟件，可以在命令中指定版本號。以安裝和使用 `python` 為例：

```sh
x env use python
x env use python=v3.11.0+23.11.0-1
```

<!-- [image] 展示 x env use python 安裝 python 的流程 -->
![x env use](/image/mod/env.1_3.webp)

## 從全局環境中移除指定軟件工具

如果您想從全局環境中取消某個軟件的使用，可以使用 `x env unuse` 命令。如從全局環境中移除 `python`：

```sh
x env unuse python
```

<!-- [image] 展示 x env unuse python 命令的輸出 -->
![x env unuse](/image/mod/env.1_4.webp)

## 僅在當前環境中安裝並使用指定軟件工具

有時你可能想嘗試新的軟件或新版本，但不希望它們影響全局環境配置。

例如，試用 `fzf` 和 `v23.9.0` 版本的 `node`：

```sh
x env try fzf node=v23.9.0
```

<!-- [image] 展示 x env try 命令安裝和使用軟件的流程 -->
![x env try](/image/mod/env.1_5.webp)

通過上述方式安裝的軟件或版本只會在當前會話中有效，關閉終端或退出當前會話後，它們會被自動清除，非常適合開發測試或臨時任務。

---
[更多] 如果想進一步瞭解 env 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/env
