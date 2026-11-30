---
url: /mod/webtop.md
---
# x webtop

webtop 模組是基於 docker 命令為 linuxserver/webtop 鏡像提供高級管理功能的封裝模組，旨在簡化用户使用和管理 linuxserver/webtop。

linuxserver/webtop 是一系列基於 linux 系統的 docker 鏡像，由 linuxserver.io 社區構建和維護，能讓用户通過瀏覽器流暢地使用容器的桌面環境。


::: tip
- 交互式環境默認設置了一個別名 alias xwt='x webtop'
- webtop 容器內的管理員用户名為 abc，使用 sudo 權限默認不需要輸入密碼
- 默認情況下，容器只允許來自 localhost 的用户訪問，別的主機無法直接通過 `http://<IP>:<PORT>` 訪問
- linuxserver.io/webtop 參考文檔：https://docs.linuxserver.io/images/docker-webtop/
:::


## Examples

從 webtop 鏡像中創建一個 ubuntu-kde 桌面系統容器

```sh
x webtop run ubuntu-kde
```

從 webtop 鏡像中創建一個 arch-xfce 桌面系統容器

```sh
x webtop run arch-xfce
```

列出所有 webtop 容器

```sh
x webtop ps
```

用瀏覽器打開 webtop 容器的桌面環境

```sh
x webtop open
```

登錄 x-webtop-40000 容器並打開 bash 會話

```sh
x webtop bash x-webtop-40000
```

停止 x-webtop-40000 容器

```sh
x webtop stop x-webtop-40000
```

刪除 x-webtop-40000 容器映射的 HOME 目錄

```sh
x webtop home rm x-webtop-40000
```

強制刪除所有 webtop 容器

```sh
x webtop container rmfa
```

初始化 webtop 模組默認配置

```sh
x webtop init
```
# Webtop 模組介紹



Webtop 模組通過整合開源遠程 Linux 桌面方案 Kasm 和 LinuxServer 提供的 `linuxserver/webtop` 容器鏡像，極大地簡化了 Webtop 的部署和使用。



該模組特別針對中日韓用户進行了優化，並提供了一些增強功能，提高用户體驗。



## 設計場景


- 在本地輕鬆體驗各種 Linux 發行版和桌面環境。
- 在容器化的桌面環境中使用瀏覽器作為主要工作工具。



## 限制及合理期待



因為最近批評聲音比較多，所以先疊個甲，以防止用户對此有更高的期待。


1. 這是容器上安裝的桌面系統，與在虛擬機/物理機上安裝的 Linux 桌面發行版，一定會有很多區別。
2. 因為容器對宿主機安全的保護，因此 snap/flathub/appimage 都不能使用；但仍可以通過系統包管理器來安裝一些桌面軟件；另外，webtop 社區正在採用 proot-app 的方法來解決這個問題。我們在下面的正文會作一些基本介紹。
3. 安裝的軟件，也一定沒有宿主機直接使用的用户體驗好。不過，通過調高 stream quality 到 lossless，加上 kasm 在交互上的改進，已經非常接近原生應用的水平。



由於以上的限制，就我當前的工作流（高度依賴命令列）為例，webtop 實際上提供的價值是有限的，即使每個容器只佔用了不到 750MB-1G的內存，而且待機時CPU佔用率/耗電影響幾乎為零。


1. 對於將容器作為開發環境的用户，webtop 類鏡像將提供一種非命令列控制的備用方案；即使諸如 vscode 的 container 工作區已很好用的情況。
2. 有掛網頁需求的用户；
3. 有些網頁、本地應用構成一個相對獨立的工作流程，此時用户可以在一個容器桌面來封裝這個流程。平時不使用該流程時，可以直接 pause 這個容器。
4. 開發應用時，可直接在找開容器桌面的瀏覽器，以 localhost 方式調試。



如果用户還發現了一些有趣的玩法，歡迎到 github discussion、B站 或者 Youtube 賬號下給我們留言分享。



## 主要功能


- **簡化操作：** 通過 x-cmd 腳本庫提供交互式 TUI 和命令補全功能，提升用户體驗。
- **語言感知：** 根據環境變量, 自動在容器啓動時設置語言
- **多種發行版和桌面環境：** 輕鬆體驗不同的 Linux 發行版和桌面環境。
- **瀏覽器優先：** 針對容器桌面中以瀏覽器為主要工具的使用場景進行了優化。
- **鏡像微調：** 可提供腳本調整基礎鏡像，減少每次的啓動時間.



## 安全性



默認情況下，Webtop 模組僅允許來自 localhost 的訪問，這意味着其他主機無法直接通過 `http://<IP>:<PORT>` 訪問容器桌面。因此，為簡化使用，默認不強制設置容器密碼。



**如果需要限制其他用户的訪問，請使用 `--password {password}` 選項設置密碼。**



## 在容器中安裝其他桌面軟件



為了保護宿主機安全，Webtop 容器的權限受到一定限制，Flathub、Snap 和 AppImage 等應用管理器無法正常使用。



可以通過以下方式安裝軟件：


- **系統包管理器：** 使用系統自帶的包管理器，例如 `apt install flameshot`。
- **proot-apps (實驗性)：** LinuxServer 提供的 [proot-apps](https://github.com/linuxserver/proot-apps) 工具可安裝更多桌面應用（如 `proot-apps install vscode`），但該方案佔用空間較大，計劃在未來改進並提供更完善的支持。





## 重要的 KASM 使用建議



以上內容有相關的演示實圖，請查看本文開始的圖片/視頻演示。



### 提升畫質



默認 `stream quality` 是 `medium`，但由於 webtop 直接在本地主機使用，因此可以不需要考慮帶寬。建議調高至 `extream` 甚至 `lossless` ~



### 開啓 audio


- kasm 支持高質量的音頻同步
- 點開左側的 kasm 的側邊設置欄，
- 此時屏幕上方的中間位置有三個圖標，中間的圖標開啓聲音，第三個圖標則是開啓話筒。



### （對於中日韓用户）輸入法


- 最好的輸入法配置往往是宿主環境的輸入法
- 點開左側的 kasm 的側邊設置欄，
- 找到 IME input mode，點擊打開，此時，就可以在遠程桌面上直接用宿主環境的輸入法



### 使用 Chrome 瀏覽器的 PWA


- kasm 支持 PWA 特性，運用這個特性，可以獲得接近系統原生桌面應用的用户體驗。
- 當用户打開網頁時，URL 欄上的右側，會有一個圖標，將鼠標移上去，會看到諸如 安裝 `40000-ubuntu-kde` 之類的簡介
- 點擊安裝這個 PWA 應用；以後這個應用就可直接打開該 container 的應用；
- 在 macOS上，當前的 `x webtop open` 會嘗試先打開 PWA，如果失敗了，才會以瀏覽器方式 -- 這種方式後面我們會逐漸推廣到 Linux，windows 上。



### 除了 stop，還可以 pause


1. 部分容器不需要使用時，用户可以選擇 stop 這個容器，以減少對cpu和內存的佔用；注意關閉後 桌面中打開的網頁、應用都會關閉
2. 另一種方式則是採用 pause，下次 unpause 時，打開的網頁、應用依舊 ～
3. pause 將釋放cpu佔用，但估計不會對釋放容器的內存佔用；不過，近年 Linux 內存管理優來越來越強，至少不活躍的內存可以會轉移到 swap 或者被壓縮，所以用户可以邊用邊根據場景和硬件情況選擇。



我個人因為開發工作切換頻繁，有三個 webtop 容器忘記關閉了，不知不覺已在後台跑了兩週。在這兩週我並沒有感覺到cpu、內存、用電、發熱方面有異 -- 不過也不排除是我比較遲鈍。



## 高階: 管理容器的 HOME 目錄



**TLDR:**



當你啓動了名為 40000-ubuntu-kde 的容器時，


- `x webtop rm x-webtop-40000` 或者 `docker rm x-webtop-40000` 只會刪除容器，但並**不會**移除容器中的 HOME 目錄 (`/config`)，因為 webtop 模組會在啓動時將創建一個宿主機的本地目錄，將將其該目錄映射為 `/config`。
- 在 `x webtop ps`，我們提供了 `x webtop home cd` 的交互選擇
- 用户可以直接 [`x webtop home -h`](/mod/webtop/home.md) 瞭解更多的 home 管理功能；日後我們會提供諸如備份、克隆等功能。在此之前，用户直接把它按照正常文件夾管理即可 -- 備份，定製，克隆。



如果需要備份或克隆容器環境的 HOME 目錄，需要了解我們的端口、容器名及 HOME 數據映射設計。詳見下文。



### 端口和容器命名規則



**端口規則**:



Webtop 模組引入了一個慣例，每一類的系統-桌面都有一個固定的端口前綴：



例如：


- `400xx` —— ubuntu-kde
- `401xx` —— ubuntu-mate
- `410xx` —— debian-kde
- `411xx` —— debian-mate



假設用户同時啓動的本地容器桌面最多不超過 10 個：


- 第一個 ubuntu-kde 容器的端口為 `40000`，第二個為 `40010`，以此類推。
- 第一個 debian-mate 容器 的端口為 `41100`，第二個為 `41110`。



我們為每個容器預留了九個可供映射的端口 ～



**容器命名** 為 `x-webtop-<PORT>`；打開的網頁標籤/PWA的默認命名則為 `<PORT>-<OS>-<DESKTOP>`；例如 `x-webtop-40000`， 對應的標籤頁名為 `40000-ubuntu-kde`。



因為用户一般都會集中在一種 OS-DESKTOP 組合，因此多使用兩次，就會習慣記住。雖然這個設定犧牲了一定自由度，但也避免了每次創建和操作時想名字的麻煩。後面我們考慮以合適的方式加入標籤的設計。





### HOME 目錄持久化設計


- **默認映射：** 容器的 HOME 目錄（`$HOME` 映射為 `/config`）自動映射到宿主機文件系統。
- **UID 和 GID 保持一致：** 容器用户的 UID 和 GID 與宿主機一致，確保文件權限匹配。



**重啓不丟失 HOME 目錄數據**



除非宿主機的 HOME 數據被顯式刪除，每次重啓容器時，只要容器名相同，上次的 HOME 數據都會自動映射到新容器。這使得以下設置得以保留：


- 桌面配置（如壁紙和主題）
- 已安裝的 x-cmd 和 proot-apps 軟件



### 防衝突和混淆



同一系列的系統/桌面使用相同系列的端口和容器名，確保不同系統/桌面的配置數據不會混雜在一個 HOME 目錄中。



### proot-apps 軟件



proot-apps 是 LinuxServer 提供的 容器桌面軟件管理器。



與 x-cmd 一樣，都是將軟件安裝用户空間中，這樣就不需要特權和修改全局依賴。下次只要加載同樣的 HOME 目錄，軟件就會在。唯一的問題是，proot 的底層技術導致軟件體積非常龐大。



該方案提供軟件體積都比較大，我們正在積極探索和改進相關技術，並計劃在未來提供更完善的支持。





## 其他問題



### 遠程桌面關鍵用户體驗



容器化桌面應用要獲得良好體驗，必須解決以下關鍵問題，而 Kasm 技術在某些方面表現出色：


1. 中文輸入：本地中文輸入法的支持至關重要。
2. 視頻播放流暢度。
3. 音頻播放功能。



問題 1：我是在十一假期期間偶然發現需要在設置中激活中文輸入。



問題 3：我在 Kasm 版本中未找到音頻播放的解決方案，但在 Webtop 鏡像中卻很容易啓用。



### 為什麼不採用 Kasm 鏡像？


- 項目開發策略是先開發 Kasm 模組，再開發 Webtop 模組。
- Kasm 鏡像的設計假設是面向遠程服務器，因此默認需要配置證書、HTTPS 和密碼。而 x-cmd 的應用場景更傾向於本地運行，例如測試、沙盒和開發環境。
- Webtop 提供的鏡像更符合 x-cmd 的本地化應用理念。此外，Webtop 的作者也通過 proot-apps 嘗試解決 Kasm 和 Webtop 都面臨的桌面軟件安裝問題。
- Kasm 模組目前尚未在 x-cmd 的公開版本中發佈，未來會以不同的定位進行開發和發佈。



## 未來計劃


- 容器啓動時自動安裝本地版本的 x-cmd。
- 增加 `clone` 和 `backup` 等子命令。
- 提供安全共享本地桌面的功能。
- 增加更多自定義選項。
- 優化 proot-apps 的空間佔用。
- 支持生成 Docker Compose 文件。
- 提供 Webtop 服務器方案（可能）。



這個版本更加清晰地介紹了 Webtop 模組的功能、安全策略、軟件安裝方法以及未來計劃，同時提供用户體驗導向的實用建議。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop --init](/mod/webtop/--init.md) | 使用交互式表單初始化配置 |
| [x webtop --cfg](/mod/webtop/--cfg.md) | 配置管理 |
| [x webtop --cur](/mod/webtop/--cur.md) | 管理當前會話的 webtop 配置 |
| [x webtop ls](/mod/webtop/ls.md) | 列出 webtop 可用的鏡像 |
| [x webtop open](/mod/webtop/open.md) | 用瀏覽器打開 webtop 容器桌面或查看相關資源網站 |
| [x webtop home](/mod/webtop/home.md) | 管理 webtop 容器映射的 HOME 目錄 |
| [x webtop image](/mod/webtop/image.md) | 管理 webtop 鏡像 |
| [x webtop container](/mod/webtop/container.md) | 管理 webtop 容器 |
| [x webtop run](/mod/webtop/run.md) | 從 webtop 鏡像創建並運行新容器 |
| [x webtop ps](/mod/webtop/ps.md) | 列出所有 webtop 容器 |
| [x webtop stop](/mod/webtop/stop.md) | 停止 webtop 容器 |
| [x webtop restart](/mod/webtop/restart.md) | 重啓 webtop 容器 |
| [x webtop start](/mod/webtop/start.md) | 啓動已停止的 webtop 容器 |
| [x webtop rm](/mod/webtop/rm.md) | 刪除 webtop 容器 |
| [x webtop pause](/mod/webtop/pause.md) | 暫停 webtop 容器內的所有進程 |
| [x webtop unpause](/mod/webtop/unpause.md) | 取消暫停 webtop 容器內的進程 |
| [x webtop bash](/mod/webtop/bash.md) | 登錄 webtop 容器並打開 bash 會話 |
| [x webtop all](/mod/webtop/all.md) | 一鍵處理所有 webtop 容器 |
