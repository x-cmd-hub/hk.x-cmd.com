---
url: /mod/tmux/cookbook-1.md
---

# tmux 配置難、難使用？`x tmux` 降低上手與使用成本

![x tmux](/image/mod/tmux.1_1.webp)

聊 tmux，常掛在嘴邊的賣點是遠程不斷線、一屏多窗格 —— 聽起來很香。可你真要上手時，面對的往往是另一套敍事：prefix 是啥、session 和 window 誰包誰、`.tmux.conf` 從哪抄起。文檔和帖子一篇接一篇，核心動作卻散在各處，熱情容易先涼一半。

我們做 `tmux` 模組的初心很簡單：**消除使用 tmux 門檻** —— 別先把自己逼成「配置專家」，再談用得順手。tmux 值得長期用，但入門不該從「拼完半頁配置」開始。

`x tmux` **先把能日常能幹活那一層配置鋪好**：顏色、鼠標交互、滾動、右鍵菜單、複製、狀態欄這些瑣碎但是必要的需求，替你打一版底；你先用起來，真有其他喜好再慢慢往深處挖。這不是重寫 tmux，而是快速使用 tmux 的捷徑。

## 使用指南

::::ol
:::li 初始化配置
終端執行 **`x tmux --setup`**，然後重啓或新開 tmux，讓配置生效。
:::

:::li 快速進入/創建會話
執行 **`x tmux :會話名`**（如 **`x tmux :asd`**）。
:::

:::li 日常操作
在 tmux 內用鼠標切換窗格、拖分割；需要**彈出菜單**選動作時，先按 <kbd>Control</kbd> + <kbd>b</kbd>（prefix），**再按下** <kbd>b</kbd>
:::

:::li 查幫助與子命令
終端執行 **`x tmux --help`**，或查閲 x-cmd 模組説明，按需組合原生 tmux 參數。
:::
::::

::: tip
想快速試手感：先 **`x tmux --setup`**，再 **`x tmux :隨便起個會話名`**，進去後先按 <kbd>Control</kbd> + <kbd>b</kbd>，**再按下** <kbd>b</kbd> **彈出菜單**。
:::

## tmux 模組解決的問題

::::ul
:::li 配置麻煩？只需運行下面一行命令
```sh
x tmux --setup
```

**手寫或東拼西湊 `.tmux.conf`** 時，**少寫一段，體驗就容易掉檔**；真正磨人的，往往是下面幾塊交互需求配置：

1. **顯示**：真彩色/主題是否和本機終端對齊、狀態欄怎麼展示，否則一進去就發灰、信息看不清。
2. **鼠標與滾動**：能不能點選窗格、拖分割、滾輪跟不跟手；不配好就只能硬背快捷鍵。
3. **複製與系統剪貼板**：選中能否進剪貼板、和終端右鍵粘貼能否接上。
4. **右鍵菜單**：點選常用操作，分屏、新窗口、會話樹，新建或關閉窗口、會話等；換機器、換終端、換 tmux 版本時，這幾條經常要**重新摸索一遍**。

`x tmux --setup` 的作用，就是為你落一份 **最佳實踐配置**：x-cmd 在源碼目錄維護這套配置，並把它接入 `~/.tmux.conf`（沒有則新建）。上面列的幾類問題，在這份配置裏已經按常見用法寫好默認值；你重啓或新開 tmux 後即按該配置運行。若要個性化，再在 `~/.tmux.conf` 裏追加或覆蓋自己的片段即可。
:::

:::li 命令和快捷鍵記不住？常用操作先記這一組鍵就夠

先按 <kbd>Control</kbd> + <kbd>b</kbd>（prefix），**再按下** <kbd>b</kbd>


會打開**彈出菜單**；拆分、新窗口、會話樹等常用操作在裏面選即可，不必先啃完整張快捷鍵表。
![x tmux popup](/image/mod/tmux.1_2.webp)
:::

:::li 總想不起來如何進入會話？只需記住 `x tmux :<會話名>`
以前要先判斷會話在不在：
1. **會話不存在**時得 **`tmux new -s 會話名`**（或 `new-session`）
2. **會話已存在**時得 **`tmux attach -t 會話名`**
3. 中間還常夾雜 `tmux ls` 查看已有會話列表

現在， `x tmux :<會話名>`，例如：

```sh
# 進入 asd 會話，沒有則創建一個名為 asd 的會話
x tmux :asd
```
![x tmux quick_session](/image/mod/tmux.1_3.webp)
:::

:::li 如何安裝 tmux？交給 `x tmux`
`x tmux` 會自動檢測本機有沒有 tmux，沒有就**按需下載**並直接啓動
:::
::::

## FAQ

:::details `x tmux` 和直接裝 tmux 有什麼區別？ {open}
1. `x tmux` 的**上手層**，旨在讓你**儘快拿到一個能用的 tmux**：默認裏把鼠標、彈出菜單、剪貼板與滾輪、狀態欄等**基本交互**先接順
2. 同時提供會話捷徑、別名和菜單，降低記憶成本。**真正跑起來的仍是系統裏的 `tmux` 命令**，官方語法與子命令（如 `attach`、`ls`）你可以繼續照文檔用，沒有被綁進另一套語法裏。
:::

:::details 老用户已有自己的 `.tmux.conf` 怎麼辦？ {open}
可把 x-cmd 提供的內容當**打底**：在自有配置裏該覆蓋覆蓋、該追加追加，與官方 tmux 不衝突。若想撤掉 x-cmd 對應配置的接入，可執行：

```sh
x tmux --clear
```

:::

:::details 複製、鼠標表現和文檔不一致？ {open}
複製到剪貼板、滾輪、右鍵等行為依賴 **tmux 版本、終端和系統**，以你當前環境為準；setup 儘量統一常見場景，仍可能需要本地微調。
:::

:::details 如何在狀態欄中添加符號或箭頭？ {open}
1. 推薦使用 **`x font`** 模組安裝 [Nerd Fonts](https://www.nerdfonts.com/) 字體，並在終端裏把顯示字體設為該字體，更多詳情 => [font 模組](/mod/font.md)
2. 在 `~/.tmux.conf` 中 `# boot up x-cmd` <mark>之上</mark>添加如下配置（保存後重啓或重載 tmux 配置生效）：

```txt{1-10}
___X_CMD_TMUX_RIGHT_ARROW_ICON=''
___X_CMD_TMUX_LEFT_ARROW_ICON=''
___X_CMD_TMUX_RIGHT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_LEFT_HOLLOW_ARROW_ICON=''
___X_CMD_TMUX_SESSION_ICON='  '
___X_CMD_TMUX_UPLOAD_SPEED_ICON=''
___X_CMD_TMUX_DOWNLOAD_SPEED_ICON=''
___X_CMD_TMUX_TIME_ICON='  '
___X_CMD_TMUX_FOLDER_ICON=''
___X_CMD_TMUX_USER_ICON=' '

source-file '/.../x-cmd.tmux.conf' # boot up x-cmd
```
:::
