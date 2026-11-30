---
url: /mod/python.md
---
# x python

增強型 python 命令


::: info 繼承 'python' 參數選項與指令
可查看 https://docs.python.org/ 官網

可通過 `x python --help` 命令查看更多信息
:::

## 介紹



python 模組致力於增強 python 用户在命令列中的用户體驗。



## 盡力而為的一致



儘量與 python 命令保持一致。但因為會有增強所以會導致不同，例如


1. `x python me:hi.py`，python模組會先把 試着從 hub 中下載 該文件到本地，然後執行
2. 因為 1 的增強，如果你剛好想運行當前文件夾中 `me:hi.py`，只能夠在前面加上 `./`: `x python ./me:hi.py`
3. 我們認為目錄名中存在 ":" 的情況極為罕見，因此有如此設計。



## 加入 GPT 功能



如果你想知道如何使用 python 命令實現功能，可以採用 co ( copilot，簡寫為 `,` ): 例如 `x python , 如何設置一個 HTTP 服務器以提供所有位於 $HOME 的內容 `，就會返回 `python -m http.server --directory "$HOME"`



如果你需要以此查詢相應的代碼，可以採用 coco（code copilot, 簡寫為 `,,` ): 


1. `x python ,, 將 $HOME 目錄下文件名放到 dict`
2. 我們會採用本地的 python 解析器 進行 lint，來檢測語法的正確性。如果有問題，用户可以選擇將問題和代碼打包返回 gpt，重新提問。

## Usage

```sh
x python <#1> <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | python 腳本 |
| `#n` | 繼承 `python` 子命令或參數選項 |
