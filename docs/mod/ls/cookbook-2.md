---
url: /mod/ls/cookbook-2.md
---

# x ls (2) - 查看系統信息

## 查看進程信息

`x ls :ps` 提供了交互式 APP，它能幫用户快速查看當前系統中所有正在運行的進程及其基本信息（如進程ID、內存使用量等），適合需要頻繁檢查和控制進程的用户。

```sh
x ls :ps
```

![x ls :ps 1](/image/mod/ls.2_1.webp)

![x ls :ps 2](/image/mod/ls.2_2.webp)

- 在交互式 APP 中：
   - 用户可以使用鍵盤快捷鍵瀏覽不同的進程，並查看每個進程的詳細信息。
   - 在選中一個進程並按下回車鍵後，將提供下一步快捷操作菜單，比如查看詳細信息、結束進程等。

## 查看 CPU 信息

`x ls :cpu` 可以快速查看當前系統的 CPU 配置和狀態信息，包括處理器的型號、核心數、線程數等。

```sh
x ls :cpu
```

![x ls :cpu](/image/mod/ls.2_3.webp)

## 查看虛擬內存信息

`x ls :mem` 能夠顯示當前系統的虛擬內存使用情況，包括總內存、已使用內存、空閒內存等指標。

```sh
x ls :mem
```

![x ls :mem](/image/mod/ls.2_4.webp)

---
[更多] 如果想進一步瞭解 ls 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/ls

