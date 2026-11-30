---
url: /mod/theme.md
---
# x theme

更改命令列主題，全局管理所有與 x 相關的交互部件的顯示風格。

如果想在線查看介紹以及主題，可訪問 https://x-cmd.com/theme/


::: tip
變量 `___X_CMD_THEME_RELOAD_DISABLE` 控制是否加載主題
:::


## Examples

開啓主題預覽客户端選擇主題

```sh
x theme
```

查看當前使用的主題配置

```sh
x theme current
```

使用並設置 'robby' 作為命令列主題

```sh
x theme use robby
```

嘗試在當前命令列主題中使用 festival emoji

```sh
x theme feature try emoji -t festival
```

設置全局的主題 feature 默認啓用 transient 功能

```sh
x theme feature use transient_enable always
```

設置全局的主題 feature 默認關閉 transient 功能

```sh
x theme feature use transient_enable never
```
## 介紹



`theme` 模組用來全局管理所有與 `x` 相關的交互部件的顯示風格。如同 x-cmd 的兼容性一樣，`theme` 可用於 ash, dash, bash, zsh。

`theme` 中所設立的主題，除了影響命令列提示符的顯示，還會影響 x-cmd 所提供的交互部件的配色，例如 x-cmd 常用的表格部件的配色，就會隨着 `theme` 主題顏色變化而調整。



而在命令列顯示增強，已經存在很多很好的方案: oh-my-zsh, oh-my-bash, zinit。

關於為什麼要做這個模組，請看[為何再造輪子](/theme/why.md)。



設計上，相比在功能上追趕上述前輩方案，我更關注的是 `theme` 模組如何感知環境從而實現調整，以給用户最佳體驗。

性能上，我們已經發現在 windows/**MSYS**（例如 git-for-windows）的效率問題，作了一些調整和優化，以保證用户體驗。



## 在環境感知自適應所作的嘗試


1. 當你進入到一個路徑很長的目錄時，prompt 就會變得一塌糊塗，theme 提供的解決方案有如下兩個，各個 theme 根據自身定位 以及 環境感知選擇相應的方式:
   1. 長路徑自動換行 -- 對於所要顯示的當前路徑很長時，theme會把路徑信息獨立成一行，其它信息則在另一行，來保證輸入命令的可視性和舒適性
   2. 路徑只保留最後一級，或者最後兩級，或者根據長度選擇最後兩級還是最後三級
2. 感知是 vscode，還是 gnome （Ubuntu 那個默認深紅色背景的系統終端），還是 apple terminal，根據不同的終端軟件更改主題的行為
3. 通過 htag（host tag，用於標註本地服務器是生產環境還是開發環境，詳情請見 htag `x htag --help`, 對重要的產品環境進行提醒
4. 感知終端是8色，256色，還是真彩色，自動進行顏色調整
5. 根據項目文件夾的類型 （git? node? python?），進行信息的顯隱



## 主題和 `l`



上述的環境感知介紹是設計原則，當前並不是所有 主題方案 都能按照該理念進行實現，當前做得最完善的默認主題方案 `l`。



關於官方 `l` 系列主題的設計，設計的優先級是：


1. 命令交互體驗（協助快速輸入正確的命令，清楚獲得命令結果及結束狀態）
2. 在多種不同默認終端的倖存能力（例如以系統8色進行設計，簡化效果以減少對系統性能的影響）
3. 長時使用的舒適度 優先於 視覺效果



## 自定義主題



在可配置性上，theme 是作了考慮的，但由於當前還在觀察和調整當中，我們建議用户先使用提供的主題。



我們向自定義主題的用户提供三種技術方案:


1. 基於一款主題，通過環境變量改配色。
2. 基於一款主題，通過重新實現某些函數，除了更改配色之外，還能實現部件行為的改變。
3. 重定義主題函數，新寫一個主題，但可以複用官方提供主題部件函數。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x theme ls](/mod/theme/ls.md) | 羅列所有主題 |
| [x theme use](/mod/theme/use.md) | 全局使用命令列提示主題 |
| [x theme unuse](/mod/theme/unuse.md) | 取消設置主題 |
| [x theme try](/mod/theme/try.md) | 僅在當前會話嘗試指定主題 |
| [x theme untry](/mod/theme/untry.md) | 取消 'try' 命令設置的主題 |
| [x theme update](/mod/theme/update.md) | 更新 theme 資源包 |
| [x theme font](/mod/theme/font.md) | 使用 font 模組安裝字體 |
| [x theme current](/mod/theme/current.md) | 顯示當前使用的提示主題 |
| [x theme feature](/mod/theme/feature.md) | 管理當前主題的 feature 功能 |
| [x theme statusline](/mod/theme/statusline.md) | 管理 Claude Code 的狀態欄組件 |
