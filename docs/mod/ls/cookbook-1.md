---
url: /mod/ls/cookbook-1.md
---

# x ls - 查看目錄或壓縮包內容

## 查看當前目錄內容

`x ls` 提供了交互式 APP，它能幫用户快速查看當前目錄或特定路徑下的內容，尤其適合調試時需要頻繁查看目錄內容的場景。

```sh
x ls
x ls ls ~/.x-cmd.root
```

![x ls (1)](/image/mod/ls.1_1.webp)

![x ls (2)](/image/mod/ls.1_2.webp)

在交互式 APP 中：
- 用户可以通過鍵盤按鍵快速切換不同的目錄，並查看其中的文件及其基本信息。
- 在選擇文件或目錄按下回車鍵後，將提供下一步快捷操作菜單，如切換目錄、刪除文件等。

## 查看 PATH 引入目錄的內容

在某些場景下，您可能需要查看系統中 PATH 環境變量所引入的目錄，以分析環境變量配置或排查命令是否正確執行。

運行以下命令，將提供交互式 APP 查看系統中 PATH 環境變量所引入的目錄與其內容。

```sh
x ls :path
```

![x ls :path](/image/mod/ls.1_3.webp)

## 查看壓縮包內容

`x ls` 還提供了快速列出壓縮包文件結構的功能，無需解壓，以應對需要檢查壓縮包內容或確認壓縮文件是否有效的場景。

```sh
x ls :/path/<壓縮包文件名>.zip
x ls :/path/<壓縮包文件名>.tar.gz
x ls :/Users/xcmd/Download/x-cmd.zip
```

![x ls :tar](/image/mod/ls.1_4.webp)

::: tip
支持查看 .zip, .tar.gz 等常見壓縮包格式
:::

---
[更多] 如果想進一步瞭解 ls 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/ls
