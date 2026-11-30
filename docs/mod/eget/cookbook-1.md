---
url: /mod/eget/cookbook-1.md
---
# 2026 最該裝的幾個開源 AI 工具，我用 x eget 全裝上了

2026 年了，AI 寫代碼的工具越來越多了——Claude Code、Codex CLI、OpenCode 這些，已經成了很多開發者的日常。工具是好工具，但用久了會發現一些新問題：token 燒得太快、同時開幾個 agent 管不過來、不知道哪個 agent 在幹什麼。下面我們聊聊專門解決這些痛點的工具：

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```

## rtk：每個用 AI 寫代碼的人都應該裝

[rtk-ai/rtk](https://github.com/rtk-ai/rtk)，6.8 萬 star。

```bash
x eget use rtk
```

簡單説，它是一個 CLI 代理——夾在你的 AI agent 和 shell 之間，把命令輸出壓縮後再送給大模型。

舉個例子，你在 Claude Code 裏讓它幫你排查一個 bug，它可能會反覆跑 `ls`、`cat`、`grep`、`git diff`、`cargo test` 這些命令。每次命令的輸出都會塞進上下文窗口，而大部分輸出其實對大模型來説是冗餘的。rtk 會智能過濾和壓縮這些輸出，官方給的數據是省 60%–90% 的 token。

我自己用的感受是，**token 省多少倒在其次，關鍵是響應變快了**。上下文窗口沒那麼擁擠之後，agent 的回覆明顯更快，也不容易在中途"忘記"前面的上下文。尤其是改 Rust 項目的時候，`cargo test` 的錯誤日誌動輒幾百行，rtk 壓縮後只保留真正有用的那部分，效果很明顯。

它是一個 Rust 寫的單二進制文件，開銷不到 10ms，支持 100 多種命令的過濾規則，基本覆蓋了日常開發會用到的大部分 CLI 工具。

## abtop：你的 agent 們在幹什麼，看一眼就知道

[graykode/abtop](https://github.com/graykode/abtop)，3200+ star。

```bash
x eget use abtop
```

如果你用過 btop 或者 htop，打開 abtop 的界面應該會很親切——同樣的 TUI 風格，只不過它監控的不是系統進程，而是你的 AI agent 會話。

它能自動發現本機正在運行的 Claude Code、Codex CLI 和 OpenCode 會話，然後實時顯示每個 agent 的 token 用量、上下文窗口剩餘比例、速率限制狀態、子進程和佔用的端口。

我最初裝它是因為同時開了三個 Claude Code 窗口——一個在改後端、一個在寫前端、還有一個在修 CI 配置。切來切去很快就搞不清哪個在等我的輸入、哪個卡在速率限制了、哪個已經跑完了。abtop 把所有這些信息彙總在一屏裏，agent 狀態一目瞭然：工作中、等待輸入、被限流、已完成。

## herdr：給 AI agent 用的 tmux

[ogulcancelik/herdr](https://github.com/ogulcancelik/herdr)，1 萬+ star。

```bash
x eget use ogulcancelik/herdr
```

如果説 abtop 是幫你"看到"所有 agent，那 herdr 就是幫你"管好"它們。它是一個終端裏的 agent 多路複用器——你可以把它理解成 tmux 的 agent 版本。

每個 agent 跑在自己的真實終端面板裏（不是模擬的偽終端，所以即使全屏 TUI 也能正確渲染），側邊欄按 🔴 阻塞 / 🟡 工作中 / 🔵 已完成 / 🟢 空閒 來標記每個 agent 的狀態。你可以像用 tmux 一樣分屏、標籤頁、工作區，也支持鼠標拖拽操作。

herdr 最打動我的一點是**會話持久化**——關掉終端、合上筆記本，agent 不會死。後台 server 一直跑着，你可以隨時從另一個終端（甚至手機上通過 ssh）重新接回去，所有 agent 的狀態都還在。對於那種需要跑很久的任務（比如大規模重構），不用提心吊膽怕終端突然斷了。

和其他 agent 管理工具不太一樣的是，herdr 不是一個 GUI app——它是單個 Rust 二進制（大概 10MB），沒有 Electron 外殼，不限制操作系統，不需要註冊賬號，沒有遙測。跑在你的終端裏，跟你用 tmux 的方式一樣自然。

## x eget：安裝開源 AI 工具

你大概注意到了，三個工具的安裝命令長得一模一樣——都是 `x eget use` 接倉庫名。

[x eget](https://x-cmd.com) 做的事情不復雜：從 GitHub / GitLab / Codeberg 的官方 Release 頁面下載作者發佈的預編譯二進制，解壓放到 `~/.local/bin` 下。它解決了一個實際的問題：**很多剛火起來的新工具還沒來得及進 Homebrew 或者 apt，等包管理器收錄可能要幾周甚至幾個月**。x eget 直接從官方 Release 拿，AI 工具發佈當天就讓你能用上最新版。

另外我比較看重的一點是國內網絡環境下 GitHub 下載經常很慢，`x eget` 在下載卡住的時候會自動切到 x-cmd 的加速託管，不用自己配代理或者鏡像。

日常使用就是兩件事：

- `x eget use <repo>` —— 安裝到 `~/.local/bin`
- `x eget upgrade --all` —— 把所有用 x eget 裝的工具一鍵升級到最新版

最重要的是，x eget 是 x-cmd 工具集裏的一個子模組，用純 shell 實現，免 sudo，零依賴，所以不管是在本機、服務器、容器還是 CI 環境裏，都能用起來。

## 總結

上面四個工具就是我目前在用的組合：rtk 省 token、abtop 做監控、herdr 管 agent、x eget 管安裝。如果你還沒用過，趕緊去試試吧。

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```
