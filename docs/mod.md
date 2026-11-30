---
url: /mod.md
---
# `x <mod>`

> X-CMD 提供的功能模組，通過 `x <mod>` 的方式調用，更多介紹請查看 [get-started](/mod/get-started.md)

## 模組列表

### AI & Agent 🌟

- [x claw 🔥](/mod/claw.md): x-cmd AI 消息機器人
- [x agent 🔥](/mod/agent.md): x-cmd AI Agent 集成工具
- [x skill0 🔥](/mod/skill0.md): 通過方法論、數據/行為最佳約定，用於激發 LLM 潛力的種子 skill 集合及管理工具
- [x skill](/mod/skill.md): Skill 管理
- [x repo](/mod/repo.md): 代碼倉庫管理器（agent 共享）
- [x abox](/mod/abox.md): AI Agent Box - Docker 容器管理模組
- [x slash](/mod/slash.md): Agent Slash Command 管理器
- [x ask](/mod/ask.md): AI 問答助手
- [x gram](/mod/gram.md): 強制終止所有智能體進程，並在打包其記憶數據後清理原始文件
- [x whisper](/mod/whisper.md): 為 whisper.cpp 設計的增強模組
- [x claude](/mod/claude.md): 為 Claude Code 打造的命令列增強模組
- [x codex](/mod/codex.md): 為 Codex 打造的命令列增強模組
- [x openai](/mod/openai.md): 集成 OpenAI API，提供強大的 AI 能力，包括 ChatGPT 對話、文本生成、圖片創作、語音轉換等
- [x gemini](/mod/gemini.md): 使用 Gemini AI 模型
- [x deepseek](/mod/deepseek.md): 使用 DeepSeek AI 模型
- [x moonshot](/mod/moonshot.md): 使用  Moonshot 提供的 AI 服務, moonshot 的大模型叫 kimi
- [x kimi](/mod/kimi.md): 為 kimi-cli 打造的命令列增強模組
- [x zhipu](/mod/zhipu.md): 使用智譜 AI 模型
- [x doubao](/mod/doubao.md): 通過火山方舟平台，接入豆包大模型
- [x mistral](/mod/mistral.md): 使用 Mistral 提供的 AI 服務
- [x grok](/mod/grok.md): 使用 xAI grok 模型
- [x clawhub](/mod/clawhub.md): ClawHub 技能市場客户端
- [x openclaw](/mod/openclaw.md): 為 OpenClaw 打造的命令列增強模組
- [x crush](/mod/crush.md): 為 crush 打造的命令列增強模組
- [x aider](/mod/aider.md): 為 aider 打造的命令列增強模組
- [x lms](/mod/lms.md): LM Studio 命令列
- [x llmf](/mod/llmf.md): 基於 llamafile 零依賴運行本地大語言模型
- [x ollama](/mod/ollama.md): 本地部署大型語言模型的開源框架 ollama 的命令列客户端工具
- [x writer](/mod/writer.md): AI 文本處理模組
- [x jina](/mod/jina.md): 為 jina.ai 打造的命令列工具，提供獲取網頁內容、生成向量數據等等
- [x buse](/mod/buse.md): 為 browser-use 設計的增強模組
- [x openspec](/mod/openspec.md): openspec 命令增強
- [x speckit](/mod/speckit.md): 為 Spec Kit 設計的增強模組

### 基礎庫

- [x tailer](/mod/tailer.md): 消息隊列監聽
- [x service](/mod/service.md): 系統服務管理
- [x worker](/mod/worker.md): Worker 進程管理器
- [x sudo](/mod/sudo.md): 以提升權限執行命令，保持用户級 PATH 和環境變量
- [x os](/mod/os.md): 操作系統信息
- [x is](/mod/is.md): 判斷值是否符合預期
- [x tmp](/mod/tmp.md): 臨時文件和目錄管理
- [x ccmd](/mod/ccmd.md): 命令結果緩存
- [x tee](/mod/tee.md): 重定向輸出到文件和標準輸出（保持 exit code）
- [x str](/mod/str.md): 字符串處理工具
- [x rand](/mod/rand.md): 隨機數據生成器
- [x uuid](/mod/uuid.md): UUID 生成器
- [x assert](/mod/assert.md): 測試斷言模組 - 驗證預期行為
- [x date](/mod/date.md): 日期時間
- [x cron](/mod/cron.md): Cron 定時任務管理
- [x epoch](/mod/epoch.md): Unix 時間戳工具
- [x humantime](/mod/humantime.md): 人性化時間轉換器
- [x timeout](/mod/timeout.md): 在時間限制內運行命令
- [x tmo](/mod/tmo.md): 超時執行命令
- [x sleep](/mod/sleep.md): 睡眠與定時任務
- [x fsiter](/mod/fsiter.md): 文件系統迭代與搜索工具
- [x seq](/mod/seq.md): 輸出或處理數字序列
- [x cutt](/mod/cutt.md): 與 cut 類似, 用於從數據表輸入中選擇行列範圍輸出
- [x line](/mod/line.md): 行處理函數
- [x column](/mod/column.md): 表格對齊工具
- [x bakman](/mod/bakman.md): 備份管理器
- [x root](/mod/root.md): x-cmd 根目錄管理
- [x shortcut](/mod/shortcut.md): 跨 Shell 別名管理器
- [x notify](/mod/notify.md): 發送系統通知

### 終端優化

- [x theme](/mod/theme.md): 更改終端命令列主題
- [x tmux](/mod/tmux.md): 增強型 tmux 命令
- [x advise](/mod/advise.md): 基於 advise jso 生成命令補全
- [x starship](/mod/starship.md): 為 starship 設計的增強模組
- [x ohmyposh](/mod/ohmyposh.md): 為 oh-my-posh 設計的增強模組
- [x font](/mod/font.md): 字體工具集
- [x cd](/mod/cd.md): 增強 cd 命令
- [x hotkey](/mod/hotkey.md): 管理快捷鍵綁定的功能部件
- [x colr](/mod/colr.md): 顏色查找器
- [x pick](/mod/pick.md): 終端中的交互式 GREP 工具
- [x cowsay](/mod/cowsay.md): ASCII 藝術圖片模組

### 系統管理

- [x termux](/mod/termux.md): Termux Android 環境
- [x mac](/mod/mac.md): MacOS 實用功能
- [x ps](/mod/ps.md): 查看進程
- [x neo](/mod/neo.md): 顯示帶 ASCII 藝術 Logo 的系統信息（類 neofetch）
- [x top](/mod/top.md): 帶交互式界面的進程查看器
- [x btop](/mod/btop.md): 系統資源監控器
- [x htop](/mod/htop.md): 為 htop 設計的增強模組
- [x id](/mod/id.md): 顯示用户身份信息
- [x uname](/mod/uname.md): 顯示系統信息
- [x sysctl](/mod/sysctl.md): 為 sysctl 設計的增強模組
- [x uptime](/mod/uptime.md): 顯示系統運行時間和負載平均值
- [x kill](/mod/kill.md): kill 命令增強
- [x last](/mod/last.md): 顯示用户登錄歷史
- [x pb](/mod/pb.md): 跨平台剪貼板工具

### 硬件

- [x hw](/mod/hw.md): 外設硬件聚合概覽
- [x free](/mod/free.md): 顯示內存使用情況
- [x cpu](/mod/cpu.md): CPU 信息、負載統計和檢測
- [x gpu](/mod/gpu.md): GPU 信息、負載統計和顯示器詳情
- [x df](/mod/df.md): 顯示磁盤空間使用情況
- [x smart](/mod/smart.md): smartctl 命令增強
- [x ncdu](/mod/ncdu.md): 為 ncdu 設計的增強模組
- [x disk](/mod/disk.md): 磁盤信息、文件系統使用率和分區列表
- [x wifi](/mod/wifi.md): WiFi 接口信息、網絡掃描和連接管理
- [x usb](/mod/usb.md): USB 設備信息和列表
- [x display](/mod/display.md): 顯示器信息和狀態

### 文件/存儲

- [x zuz](/mod/zuz.md): 壓縮、解壓文件，以及查看文件內容
- [x ls](/mod/ls.md): ls 命令增強
- [x ll](/mod/ll.md): 列表信息
- [x lsof](/mod/lsof.md): 為 lsof 設計的增強模組
- [x path](/mod/path.md): 處理 PATH 變量
- [x stat](/mod/stat.md): 顯示文件或文件系統狀態
- [x facl](/mod/facl.md): 獲取文件訪問控制列表 (ACL)

### 網絡

- [x gg](/mod/gg.md): Google Gemini AI 搜索工具
- [x ping](/mod/ping.md): 為 ping 設計的增強模組
- [x tping](/mod/tping.md): Ping TCP 端口
- [x hi](/mod/hi.md): 輸出 HTTP 信息
- [x ip](/mod/ip.md): 查詢 ip 地址
- [x arp](/mod/arp.md): 獲取 ARP 緩存表信息
- [x dns](/mod/dns.md): DNS 工具
- [x nets](/mod/nets.md): 為 netstat 設計的增強模組
- [x host](/mod/host.md): 基於 /etc/hosts 文件的 host 表管理
- [x hostname](/mod/hostname.md): 系統主機名管理
- [x route](/mod/route.md): 獲取 ROUTE 表
- [x proxy](/mod/proxy.md): 用於設置代理的工具

### XaaS

- [x ossinsight](/mod/ossinsight.md): ossinsight 的 CLI
- [x umami](/mod/umami.md): umami 的 CLI
- [x mirror](/mod/mirror.md): 用於設置鏡像源的工具
- [x hub](/mod/hub.md): 快速上傳、加密託管並分享腳本
- [x ws](/mod/ws.md): workspace 管理工具

### 資訊

- [x tldr](/mod/tldr.md): 控制台命令的協作備忘單
- [x tlfz](/mod/tlfz.md): TLDR FZF - 使用 fzf 交互式瀏覽 TLDR
- [x man](/mod/man.md): 增強版 man 命令
- [x mankier](/mod/mankier.md): 搜索和瀏覽 ManKier 中的手冊頁
- [x cht](/mod/cht.md): 為開發者準備的速查表
- [x dbnomics](/mod/dbnomics.md): DBnomics 經濟數據 API 客户端
- [x hn](/mod/hn.md): 在命令列交互表格界面瀏覽 Hacker News
- [x se](/mod/se.md): 搜索和瀏覽 Stack Exchange
- [x wkp](/mod/wkp.md): 用於搜索維基百科和獲取文章摘要
- [x ddgo](/mod/ddgo.md): 互聯網搜索引擎 DuckDuckGo 的 CLI 工具
- [x rfc](/mod/rfc.md): 為 RFC 文檔設計的模組
- [x gtb](/mod/gtb.md): 搜索和瀏覽 Project Gutenberg 中的書籍.
- [x coin](/mod/coin.md): 加密貨幣行情查看器 (CoinPaprika 數據源)
- [x coincap](/mod/coincap.md): CoinCap 加密貨幣行情平台信息查看器
- [x ascii](/mod/ascii.md): 處理與 ASCII 相關的任務
- [x wttr](/mod/wttr.md): 查看天氣
- [x emoji](/mod/emoji.md): 羅列 emoji
- [x hua](/mod/hua.md): 品讀中華古詩文

### 日曆

- [x ccal](/mod/ccal.md): 中國農曆
- [x gcal](/mod/gcal.md): GNU gcal 的增強模組
- [x cal](/mod/cal.md): 採用格里曆的 cal 命令

### 數據處理

- [x jq](/mod/jq.md): 為 jq 設計的增強模組
- [x yq](/mod/yq.md): 為 yq 設計的增強模組
- [x sed](/mod/sed.md): 為 sed 設計的增強模組
- [x sd](/mod/sd.md): 為 sd 設計的增強模組
- [x grep](/mod/grep.md): 帶交互功能的模式搜索
- [x rg](/mod/rg.md): 為 rg 設計的增強模組
- [x find](/mod/find.md): 默認剪枝噪音目錄的 find 封裝，為 AI Agent 設計。通過控制隱藏目錄，非隱藏目錄，home目錄噪音三個維度管理剪枝。
- [x bfind](/mod/bfind.md): 默認剪枝噪音目錄的 BFS 封裝，淺層優先，為 AI Agent 設計

### 包管理

- [x install](/mod/install.md): 跨平台安裝器，支持軟件、skill 等安裝
- [x uninstall](/mod/uninstall.md): 軟件卸載器
- [x env](/mod/env.md): 環境管理
- [x pkg](/mod/pkg.md): 包管理器
- [x eget](/mod/eget.md): 直連項目官倉取一手可運行二進制、新舊版本隨取；新增裸名一鍵安裝、免 sudo，為中國區內置託管加速
- [x cosmo](/mod/cosmo.md): 運行 cosmo 系列的應用程序
- [x asdf](/mod/asdf.md): 為增強 adsf 而設計的模組
- [x pixi](/mod/pixi.md): 為 pixi 設計的增強模組
- [x pkgx](/mod/pkgx.md): 為 pkgx 設計的增強模組
- [x apt](/mod/apt.md): apt 命令增強
- [x pacman](/mod/pacman.md): pacman 命令增強
- [x aur](/mod/aur.md): 搜索和瀏覽 AUR 中的應用
- [x paru](/mod/paru.md): paru 命令增強
- [x dnf](/mod/dnf.md): dnf 命令增強
- [x yum](/mod/yum.md): yum 命令增強
- [x brew](/mod/brew.md): Homebrew 包管理器封裝
- [x apk](/mod/apk.md): apk 命令增強
- [x scoop](/mod/scoop.md): windows 的軟件包管理工具
- [x choco](/mod/choco.md): 為開源軟件而設計的第三方 Windows 包管理器
- [x winget](/mod/winget.md): 微軟官方推出 windows 的軟件包管理器

### 消息推送

- [x weixin](/mod/weixin.md): 微信機器人
- [x qywx](/mod/qywx.md): 使用 x qywx 發送、監聽企業微信消息。
- [x discord](/mod/discord.md): 使用 Discord 羣機器人發送消息
- [x telegram](/mod/telegram.md): 使用 Telegram 羣機器人發送消息
- [x feishu](/mod/feishu.md): 使用 x feishu 發送、監聽飛書消息。
- [x dingtalk](/mod/dingtalk.md): 使用釘釘羣機器人發送消息

### 多媒體

- [x ffmpeg](/mod/ffmpeg.md): 轉換、操作和流式傳輸多媒體
- [x gm](/mod/gm.md): 為 graphicsmagick 設計的增強模組
- [x pandoc](/mod/pandoc.md): 為 pandoc 設計的增強模組

### 安全與加密 🌟

- [x keyring](/mod/keyring.md): 加密本地 note — 把要複用的密鑰 / 憑證 / 關鍵信息存到 OS 加密庫,系統級保護,跨 session 取用
- [x cve](/mod/cve.md): CVE 命令列接口，由 x-cmd 驅動，通過 curl 從 x-cmd/cve 獲取 CVE 索引。
- [x cwe](/mod/cwe.md): CWE 命令列接口，由 x-cmd 驅動，通過 curl 從 MITRE CWE 拉取數據。
- [x osv](/mod/osv.md): OSV（Open Source Vulnerabilities）項目的 CLI
- [x scorecard](/mod/scorecard.md): 為 OpenSSF scorecard 項目設計的模組
- [x shodan](/mod/shodan.md): Shodan 命令列接口由 x-cmd 驅動，主要使用 posix shell, awk 和 curl 來實現。
- [x kev](/mod/kev.md): KEV 清單（已知被利用的漏洞）
- [x hash](/mod/hash.md): 為文件或管道輸入計算 MD5、SHA1、SHA256、SHA384 和 SHA512 校驗和
- [x hashdir](/mod/hashdir.md): 計算目錄的哈希值（遍歷目錄中所有文件）

### SSH

- [x ssh](/mod/ssh.md): 為 ssh 設計的增強模組
- [x cowrie](/mod/cowrie.md): 基於 docker 快速啓動 cowrie
- [x endlessh](/mod/endlessh.md): 基於 Docker 快速啓動 endlessh-go
- [x mosh](/mod/mosh.md): 為 mosh 設計的增強模組

### 雲服務

- [x bwh](/mod/bwh.md): BandwagonHost VPS 管理器
- [x gddy](/mod/gddy.md): Godaddy website 命令列管理工具

### Git

- [x gh](/mod/gh.md): 在命令列管理 GitHub 工作
- [x gt](/mod/gt.md): 在命令列管理 Gitee 工作
- [x gl](/mod/gl.md): 在命令列管理 GitLab 工作
- [x tea](/mod/tea.md): 在命令列管理 gitea 工作
- [x cb](/mod/cb.md): Codeberg 輕量級 CLI
- [x fjo](/mod/fjo.md): 在命令列管理 forgejo 工作
- [x git](/mod/git.md): 為 git 設計的增強模組
- [x gitconfig](/mod/gitconfig.md): Git config 管理
- [x githook](/mod/githook.md): Git Hooks 管理

### 容器

- [x docker](/mod/docker.md): 增強型 docker 命令
- [x webtop](/mod/webtop.md): 為 linuxserver/webtop 設計的模組
- [x sb](/mod/sb.md): 在受限環境中安全運行命令，類似 Deno、Docker 的最小權限沙箱（sandbox）
- [x lsio](/mod/lsio.md): 用於查詢 linuxserver.io 構建的 Docker 鏡像

### Shell

- [x nu](/mod/nu.md): 為 nushell 設計的增強模組
- [x elv](/mod/elv.md): 為 elvish 設計的增強模組
- [x fish](/mod/fish.md): 為增強 fish Shell 設計的模組
- [x onsh](/mod/onsh.md): 為 xonsh 設計的增強模組
- [x tcsh](/mod/tcsh.md): 為 tcsh 設計的增強模組
- [x pwsh](/mod/pwsh.md): PowerShell 命令列管理工具 &lt;unstable&gt;

### 編輯器

- [x nano](/mod/nano.md): nano 命令的封裝，自動按需安裝和使用 GNU nano
- [x nanorc](/mod/nanorc.md): nano 語法高亮與配置

### 編程語言

- [x zig](/mod/zig.md): zig 命令增強
- [x lua](/mod/lua.md): lua 增強模組
- [x luarocks](/mod/luarocks.md): luarocks 的增強模組

### Python

- [x python](/mod/python.md): 增強型 python 命令
- [x pip](/mod/pip.md): 增強型 pip 命令

### JS

- [x node](/mod/node.md): 服務端 JavaScript 運行時
- [x npm](/mod/npm.md): Node 包管理器
- [x npx](/mod/npx.md): 從本地或遠程 npm 包運行命令
- [x deno](/mod/deno.md): 一個現代化的 JavaScript 和 TypeScript 運行時
- [x bun](/mod/bun.md): 一個快速的多合一 JavaScript 運行時

### Perl & Raku

- [x perl](/mod/perl.md): 增強型 perl 命令
- [x raku](/mod/raku.md): 增強型 Raku 命令

### Java

- [x java](/mod/java.md): 增強型 java 命令
- [x groovy](/mod/groovy.md): 增強型 groovy 命令
