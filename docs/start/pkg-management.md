---
url: /start/pkg-management.md
---

# X-CMD PKG 介紹及橫向對比

X-CMD 的模組除了充分組合利用 POSIX Shell、AWK 以及一系列 Unix 系預裝工具的強大能力，還使用了大量強大的外部工具（如 jq、yq、jj、fzf 等）。

力圖直接以安全、最小環境影響的方式解決這些外部工具依賴的下載和安裝；而不是把這些依賴安裝留給用户，更不希望因此給 root 用户增加麻煩。

最近三年開發期間，調研了多個主流方案。以下對比並非為了得出優劣，僅為引出 pkg 的設計理念、適用場景。

## [`x pkg`](/pkg/.md) 的特點/設計理念

<!-- > [pkg 元數據介紹](/pkg/meta.md) · [pkg 軟件包來源](/pkg/source.md) · [pkg 實現細節](/pkg/impl.md) -->

::::ul
:::li 跨平台支持
在 Windows、Linux、MacOS 上可用（以後增加對 BSD 類系統的支持）
:::

:::li 精簡 pkg 數目和版本
節省精力以實施更多的供應鏈監控：

- 在覆蓋主流開發、系統運維場景前提下，數目儘量少
- 在涵蓋正被維護的主流版本的前提下，軟件版本儘量少
- pkg 沒有覆蓋的軟件和版本，通過引入其它生態來滿足需求
:::

:::li 減少 Overhead
降低下載體積、加載時間、啓動時間的開銷
:::

:::li 最小化環境改變
儘量減少對環境的改變；如果無法避免變化，應顯式説明，以避免引入可能導致 bug 的意外（No surprise）。
:::
::::

## [`x pkg`](/pkg/.md) vs 系統包管理工具

系統包管理工具指 apt、dnf/yum、pacman 等由系統發行廠家提供的包管理工具。

::::ul
:::li 系統包管理的優勢
1. 相對穩定、可靠，與操作系統的集成度最高
2. x-cmd 已以模組形式圍繞日常使用進行了增強：[apt](/mod/apt.md)/[yum](/mod/yum.md)/[dnf](/mod/dnf.md)/[pacman](/mod/pacman.md)
:::
::::

### 系統包管理的限制

::::ul
:::li 需要 root 特權
- 產品級運維場景，有時並不具備使用 root，或者被要求儘量避免使用
- 更新軟件 A 可能順帶更新一系列系統依賴 B、C、D，而這些依賴更新可能導致已有軟件運作異常，增加破壞系統穩定性的變量
- 在運維場景中，曾看到過系統依賴更新所導致的軟件問題，這些問題不巧地發生在交付或客户演示現場
- 為了一個 jq、fzf、traceroute 冒風險改變系統依賴，不值當
- 高風險導致低工作效率
:::

:::li 舊系統版本較舊
以 fzf 為例，2024年10月9日最新版是 <u>0.55.0</u>：

| 系統 | fzf 版本 |
|------|----------|
| ubuntu 22.04 (LTS, 支持至2027) | 0.29.0 |
| ubuntu 24.04 | 0.44.1 |

- 不同軟件在不同定位的系統發行版的更新，是場景定位、發佈/審查成本綜合博弈的結果
- 不同的使用場景，最合適的安裝方式不一樣；順應這種多樣性會帶來使用成本，[x install](/install/.md) 的出現就是要降低這種成本
- 太舊的軟件版本會降低工作效率，也會讓用户重蹈已知的 bug
- 不一致會導致很多潛在的 bug 和使用問題：腳本中間工具出現不支持的參數、用户遇到未知的參數錯誤、參數失效導致難以復現的故障
:::
::::

### 總結

上述工具細節，不是工作中想花時間的地方。x-cmd pkg 只需多佔用 HOME 目錄空間，就能：

- 讓工具版本在一個時間內保持一致
- 在安全前提下，使用較新版本的特性
- 最大程度避免重蹈舊版本的已知 bug

## [`x pkg`](/pkg/.md) vs nix | brew

1. 在 windows 都不可用
2. 雖然使用時並不需要特權，但安裝時需要特權
3. 運維人員沒有 root 特權，或者為了減少對系統依賴的衝擊而被要求儘量避免使用 root 特權；因此自然談不上在運維目標環境中安裝 nix 和 brew
4. 安裝所帶來的 overhead 有點大，不適合在小容器內使用

## [`x pkg`](/pkg/.md) vs [pixi](/mod/pixi.md) | [asdf](/mod/asdf.md) | [pkgx](/mod/pkgx.md)

| feature | pixi | [`x pkg`](/pkg/.md) | asdf |
| --- | --- | --- | --- |
| 開發語言 | rust | posix shell | bash |
| 發佈壓縮體積和依賴 | 10MB | 小於1.5MB | 3.3MB |
| 軟件總數 | 30000+ | 600+ | 800+ |
| alpine容器 | 不少常用工具不能運行 | 除了極少數工具，都能運行 | 不能運行，需要安裝 bash 和 git |
| 生態維護 | conda，商業與社區 | x-cmd 團隊 | 社區 |

### 對比説明

::::ul
:::li Alpine 指標
- Alpine 容器的重度用户，因此在 Alpine 容器內的適用性，是一項關鍵設計指標
- 理論上，容器用户不應該直接跑進容器進行運維；但實際測試和開發場景中，這種需求很難避免
:::

:::li Pixi
- Pixi 基於 conda 生態：數量多，質量高
- 採用 Rust 開發：從體積、啓動效率、用户體驗上，都非常出色
- pixi 當前最大的問題是很多常用工具在 Alpine 無法使用（如 jq）
- conda 生態在 OpenBSD、FreeBSD、NetBSD 不可用；而這一直是 x-cmd pkg 的目標
- x-cmd 當前視 pixi 為 pkg 的互補：部分 x-cmd 模組已使用 pixi 上的工具，如 [btop](/mod/btop.md)、[htop](/mod/htop.md)，這些包和工具並沒有在 x-cmd pkg 中引入
:::

:::li pkgx
- 很好的工具，由 Brew 的開發者發起，使用 Typescript 開發
- 包總數在 1500+ 左右
- 最大問題：不能用於 windows 以及 Alpine
- 提供了 pkgx 模組，幫助有興趣的用户快速安裝和啓用，增加了 TUI
:::
::::

### pkg 與上述生態的互補及開發準則

本小節的軟件與 x-cmd pkg 的目標場景和設計理念最為接近，日後的開發準則：

1. 控制 pkg 的管理範圍；pixi/conda 和 pkgx 能夠完美覆蓋的軟件，在下述第2點的前提下，pkg 都不會引入
2. 降低用户的選擇成本：
   - 強化 [x install](/install/.md)，統一工具/包名，所有安裝方法一目瞭然
   - 通過模組包裝綜合評估下認為最好、最快、最安全的使用方式
   - 除非有系統環境影響、安全等顯著因素，儘量不讓用户糾結 xx 包是採用 pkg、pixi 還是 pkgx 更好的問題

### asdf

**有 asdf 珠玉在前，為何當初還要開發 x-cmd pkg**

::::ul
:::li 依賴 bash
asdf 採用 bash 開發，需要環境中有 bash
:::

:::li 依賴 git
asdf 的安裝依賴 git：

- asdf 面向的是開發場景，依賴 git 的技術決策無可厚非
- x-cmd 以運維場景為假設：
  - 在運維機器，很少預裝 git —— 假設的最小化環境是 Alpine 鏡像
  - 2022年沒有找到 git 的 portable 方案和成熟的替代方案 —— 直到 jj 項目以及 pixi 項目的出現；當前 [asdf 模組](/mod/asdf.md)以此解決 git 依賴問題
  - 為了安裝一個可能不到 <u>1MB</u> 的工具軟件而下載安裝 <u>40MB+</u> 的 git，這個 overhead 有點大
:::

:::li 網絡問題
asdf 的元數據以 git 來管理，而軟件包的下載地址不少都在中國地區以外；因此很難對中國地區進行網絡加速。
:::
::::

**x-cmd 提供 [asdf 模組](/mod/asdf.md)**，用於增強 asdf 的使用體驗

1. 提供 TUI，方便用户以交互形式瀏覽和安裝包/工具
2. 當本地環境沒有 git 時，x-cmd 利用 pkg 下載 jj，以此替代 asdf 的 git 依賴：
   - 不會安裝 jj，以減少對環境的影響
   - 如果需要在當前環境直接使用 jj，可以採用 `x env try jj`；如果需要在當前用户空間安裝，則可以採用 `x env use jj`
3. 一旦激活 asdf 模組，x-cmd 會自動加載 asdf 的配置，用户不再需要額外在 shell 配置文件中管理 asdf 的啓動代碼

**asdf 的獨特價值**

asdf 內部實現使用了 nvm/rbenv/pyenv，因此能夠識別其配置文件：

- 上述工具積累了大量的開發者用户
- x-cmd 的 env 工具並不會兼容此類配置文件；asdf 將是一個省心且有效的多合一工具
- 當前，x-cmd 並沒有在除 asdf 模組中使用 asdf 的包和工具

:::details 其他使用方式 {open}
1. 直接使用 `x install asdf` 來安裝 asdf
2. 如果環境沒有 asdf 所依賴的 git，x-cmd 會通過本身包管理系統在不影響全局環境的前提下，安裝一個 git
3. 設計了 asdf 模組，直接使用 `x asdf`，如果本地沒有 asdf 模組，會自動觸發官方的 asdf 安裝
:::

## 其他有趣的方向

::::ul
:::li wasm
- 一直在密切留意 wasm 的進展
- 當前 x-cmd 已加入 [wasmer](/pkg/wasmer.md)、[wasmedge](/pkg/wasmedge.md)、[wasmtime](/pkg/wasmtime.md)
- 當前的 wasm 運行體積不小，而且啓動時間和運行時間仍差強人意
- 跨平台的統一安全模型是 wasm 最重要的亮點 —— 對此充滿期待
:::

:::li cosmo
[cosmo](/mod/cosmo.md) 由傳奇工程師 [Justine Tunney](https://justine.lol) 開發，是最近幾年崛起的一個驚人的、完成度相當高的項目。

最近已加入同名模組：
- 集成一些功能，用於解決使用 cosmo 體系時遇到的常見問題
- 自動下載，並提供將 cosmo 應用進行全局和系統安裝的方案
- 提供 TUI 交互應用，以及命令補全

當前 [cosmo](/mod/cosmo.md) 生態已提供超過 100 個常用工具軟件。
:::

:::li 容器與隔離技術
容器（docker、podman、bwrap）以及 chroot/proot：
- 這些工具和技術都非常出色，但只能用在 Linux
- 一直留意 rootless container
- x-cmd 已在模組中有所展現上述這些工具的強大實力
:::
::::

## 使用 [x install](/install/.md) 模組，選擇上述所有安裝方法

1. 起初是為了彙總全部 `curl | sh` 形式的官方安裝腳本，以避免頻繁去搜索相應軟件的官網複製粘貼
2. 後面計劃將所有上述這些工具所能安裝的常用軟件（並非全部），名稱統一，然後整合到 install 模組
3. 直接使用 `x install <軟件名>` 來安裝軟件
4. 安裝時會羅列當前系統適合的安裝方式，由用户選擇合適的方式
5. 工作量不小，正在逐步整理

## 進一步閲讀

- 在線交互查看當前所有收錄的 pkg：[pkg 交互列表](/pkg/.md)
- [install](/install/.md) 用於統一軟件名錄，並羅列相應的數據
- [提交新的 pkg](/pkg/submit.md)

## FAQ

:::details x-cmd 的核心目標 {open}
很多朋友是因為 x-cmd 能夠下載數百個軟件工具而認識 x-cmd，但這並非 x-cmd 的本質和核心目標。

1. 提供一個小型而穩健的 posix-shell 庫，可以在當前絕大多數有 posix-shell 環境下使用
2. 在 1 的基礎上，開發一些傳統命令輕量封裝，以提升用户體驗
3. 可以讓用户一鍵部署自己或者隊友的 python/js 等腳本，自動解決下載以及依賴問題

在 2 和 3 的時候，分別遇到了相關二進制缺失需要安裝的問題。兩年立項時的方案：

1. 如果工具能夠用 shell 和 awk 腳本解決，儘量編寫模組替換
2. 最早提供了靜態編譯下的二進制，計劃精挑細選 50 個功能強大且有代表性的二進制，為此專門設計了 static-build 模組
3. 隨着數目增多，以及 static-build 不能滿足更多需求，兩年前不得不試着開發 pkg 模組
:::

:::details Windows 上的包管理 —— scoop、winget、choco {open}
- 只能在 windows 上使用
- x-cmd 已封裝對應的模組，增加了補全和 TUI 界面
:::

:::details 摘要 {open}
1. x-cmd pkg 的目標是提供官方安全和來源審核，並以透明的方式（github、npm）提供二進制軟件的安裝
   - x-cmd 本來不想做包管理，但因為本身需要在最小化環境以儘量低入侵性方式（只依賴最小化最基本的 posix 命令環境）安裝工具，以這個為目標設計了 pkg
   - x-cmd/pkg 從來沒想過要取代任何現有的第三方包管理工具，更遑論系統包管理工具
   - x-cmd pkg 已有 500 個軟件，雖然仍計劃繼續增加，但不打算變成一個全方位的包管理工具 —— 只提供合乎 x-cmd 用户場景和需求的安裝包
   - 現在 pkg 多了一個目標，就是為 x-cmd 的 LLM 模組提供更多的來自開源軟件的行動力
2. x-cmd 技術本質是一堆 shell 庫，因此採用 `x <mod>` 的形態封裝並增強了現有的包管理工具，例如增加了本地和遠程包信息的查看與交互，可採用開源安全情報（osv、kve、shodan）和工具（osv-scanner、grype）進行漏洞預防，快速設置 proxy 和切換鏡像：
   - 系統包管理：[apt](/mod/apt.md)、[yum](/mod/yum.md)、[dnf](/mod/dnf.md)、[pacman](/mod/pacman.md) ...
   - 開發工具管理：[asdf](/mod/asdf.md)
   - 第三方包管理：[brew](/mod/brew.md)、[scoop](/mod/scoop.md)
   - wasm 體系：[wasmer](/pkg/wasmer.md)、[wasmedge](/pkg/wasmedge.md)、[wasmtime](/pkg/wasmtime.md) 等
   - [cosmo](/mod/cosmo.md) 體系
3. [install](/install/.md)：
   - 起初是為了彙總全部 `curl | sh` 形式的官方安裝腳本
   - 現在計劃將所有上述這些工具所能安裝的常用軟件名稱統一，整合到 install 模組
:::

