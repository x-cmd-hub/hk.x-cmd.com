---
url: /mod/pixi/cookbook-1.md
---

# x pixi - 輕鬆駕馭 Pixi，跨平台包管理利器

對於追求高效和跨平台一致性的命令列愛好者來説，`pixi` 是一個基於強大 conda 生態的優秀工具。而 `x pixi` 模組則更進一步，旨在為你提供更流暢、更智能的 `pixi` 使用體驗。它不僅能自動處理 `pixi` 的安裝和激活，還特別為中國用户優化了下載 pixi 的體驗，並引入瞭如 `la`、`use` 等便捷命令，讓包管理和環境配置變得前所未有的簡單。

<Terminal demo="/mod/pixi.cn.json" size="large" />

## 首次運行？`x pixi` 為你搞定一切！

忘記繁瑣的安裝步驟吧！當你第一次運行 `x pixi` 相關命令時，它會自動檢測你的環境。如果 `pixi` 尚未安裝，`x pixi` 會為你下載、安裝並激活它。對於中國大陸的用户，它還會智能地選擇速度更快的 Codeberg 鏡像源，告別下載等待的煩惱。

::: tip
如果你只是想探索一下 `pixi` 的世界，直接運行 `x pixi` 即可啓動交互式界面
:::

如果你只是想探索一下 `pixi` 的世界，直接運行：

```sh
x pixi
```

這會啓動一個交互式的界面（基於 `fzf`），讓你能夠：

1.  **模糊搜索** `pixi` 支持的海量軟件包。
2.  **實時預覽** 包的詳細信息。
3.  **快速選擇** 下一步操作，例如查看詳情、臨時運行、全局安裝等。

**(示意圖：`x pixi` 啓動的 fzf 交互式搜索和預覽界面)**

這個交互式瀏覽器是發現新工具、瞭解包詳情的絕佳入口。

## 軟件包管理：`use` 與 `unuse`

`x pixi` 引入了 x-cmd 風格的 `use` 和 `unuse` 命令，讓你更直觀地管理通過 `pixi` 全局安裝的軟件包（這些包通常位於 `~/.pixi/bin` 目錄下）。

**安裝工具：**

想要在你的用户環境中安裝 `fish` shell？只需：

```sh
x pixi use fish
```

這等同於運行 `pixi global install fish`。你也可以一次安裝多個包：

```sh
x pixi use fish jq  # 同時安裝 fish 和 jq
```

**查看已安裝工具：**

想看看你全局安裝了哪些 `pixi` 包？

```sh
x pixi use ls
```

這會列出所有全局安裝的包及其依賴，相當於 `pixi global ls`。

**卸載工具：**

不再需要 `fish` 了？

```sh
x pixi unuse fish
```

或者使用 `use rm` 子命令：

```sh
x pixi use rm fish
```

這兩種方式都等同於 `pixi global uninstall fish`，會將其從你的全局環境中移除。

## 環境激活控制：`--activate` 與 `--deactivate`

`x pixi` 在安裝後默認會進行"激活"，這意味着它會將 `pixi` 的 `bin` 目錄（通常是 `~/.pixi/bin`）添加到你的 `PATH` 環境變量中，讓你可以在任何地方直接運行通過 `pixi global install` 安裝的命令。

::: warning
如果你希望新打開的終端不再自動加載 `pixi` 的環境（例如，避免潛在的命令衝突），可以使用以下命令
:::

如果你希望新打開的終端不再自動加載 `pixi` 的環境（例如，避免潛在的命令衝突），可以使用：

```sh
x pixi --deactivate
```

執行後，新啓動的 Shell 將不會包含 `pixi` 的路徑，全局安裝的 `pixi` 工具也就無法直接運行了。

需要重新啓用？運行 `x pixi --activate` 即可。

`x pixi` 將 `pixi` 的強大功能與 x-cmd 的便捷哲學相結合，提供了一個無縫、高效且用户友好的包管理解決方案。無論是初次接觸 `pixi` 還是希望優化現有工作流，`x pixi` 都值得你一試。
