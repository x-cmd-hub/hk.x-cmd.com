---
url: /mod/env.md
---
# x env

管理和配置用户環境中的軟件包、編程語言運行時及命令列工具，支持多版本切換、臨時使用、環境變量注入及垃圾回收等功能


::: tip
輸入 `x env` 命令來使用 env 模組的交互式 app
:::


## Examples

使用交互式 app 查看和下載軟件

```sh
x env
```

列出 node 的所有可用版本

```sh
x env ls -a node
```

在當前 shell 的會話中使用默認版本的 node

```sh
x env try node
```

在當前用户環境中使用使用默認版本的 node

```sh
x env use node
```

使用交互式 app 刪除已安裝軟件

```sh
x env gc
```

使用 v18.12.0 版的 node 運行 helloworld.js 文件

```sh
x env exec node=v18.12.0 -- node helloworld.js
```
## 介紹



env 模組是建立在 pkg 模組( X 的包管理模組)的基礎上，是一個管理開發環境和依賴項的工具，用來全局管理所有通過 x 下載的所有軟件、插件和語言的版本和環境。

我們注意到當前主流的環境管理工具大部分都是針對某種特定語言，如 node 的 nvm 、 Ruby 的 rvm 、Python 的 pyenv 等

不同的語言需要安裝不同的工具，這增加了許多繁瑣的操作和學習成本。

在此背景下，我們製作了自己的環境管理模組，通過使用 env ，可以同時管理多個不同的語言和軟件。允許開發人員在不同項目之間輕鬆切換環境配置，確保項目之間的隔離性，以及方便地共享項目的依賴項。

在實現 env 模組過程中，我們除了參考了當前主流的環境管理工具，我們還把重點放在如何實現非全局的情況下，快速使用和切換不同的版本， 並結合 advise 模組和 tui 模組做到更好的使用體驗。



## 全局環境與非全局環境的實現方式



全局環境： 我們採用了軟連接的方式，在當前及以後新打開的環境中都使用這個環境, 您可以通過` x env use {candidate}` 或 `x env use {candidate}={version} ` 來使用。

非全局環境：


1. 第一種非全局環境，我們用了添加環境變量的方式，只在當前會話中起效, 您可以通過` x env try {candidate} ` 或 ` x env try {candidate}={version} ` 來使用。
2. 第二種非全局模式是針對某個項目或文件，只有在執行這個項目和文件時才使用特定的環境，採用了記錄和復原的方式，您可以通過` x env exec {candidate}={version} -- {command} ` 來使用。
3. 另外我們還提供了一種把環境變量注入到函數的非全局使用的方式，您可以通過 ` x {candidate} ` 來使用。



## 其它類似的作品（分三大類）


- 不需要特權，在用户目錄下安裝
  - 例子:
    1. x-cmd 中的 pkg/env
    2. [asdf](https://github.com/asdf-vm/asdf)
    3. [scoop](https://github.com/ScoopInstaller/Scoop)
  - 優勢:
    1. 不需要 root 或者 特權模組，這極大改善了 系統安全性
    2. 因為只對當前用户，甚至可以只對當前 shell session 生效，因此，提高了系統的穩定性
    3. 多個版本並存和多軟件組合
  - 劣勢:
    1. 如果有多個用户，同一軟件 會需要在 多個用户分別安裝，佔用存儲較多:
        - pkg/env 後面可以提供額外的流程，在保證安全的前提下，實現一定程度的共享
    2. 由於不依賴系統庫和特定系統，部份軟件 **可能** 在性能或者使用體驗有一定的損失。
    3. 編譯時用的是相對路徑依賴 -- 在大部份傳統動態依賴庫的軟件的編譯上要做一些調整才能適配，這可能帶來一些未知 bug
  - 與 scoop 和 asfd 優勢互補:
    - 在調研 asdf 和 scoop，後，發現這兩者與我們的需求有一定的差異性
    - asdf的優勢:
      - 能夠兼容識別 `.nvm` `.pyenv` 等配置文件 -- x-cmd 的pkg/env 不打算兼容:
        - 工作量有點大
        - 我認為 所有的 配置文件應該收起來，放在一個文件夾上，x-cmd 提供的文件夾是 .x-cmd
        - 但我們也尊重用户已有項目的配置。這個時候，提供 asdf 模組 是我們能為用户提供的最好方案。
      - 有一個生氣勃勃的社區，而且開放式提交:
        - 對於 軟件的來源安全 問題，x-cmd 覺得有必要存在一個 嚴謹安全的方案，而這可以是 x-cmd pkg/env 的價值
        - 當前 x-cmd pkg/env 是自行編譯，或者從來源清楚的軟件官網下載，再重新打包
        - 相比數目，x-cmd 更希望先引入最為常用、用於開發、運維、測試的軟件，並提供安全可靠的版本
        - 因此，我們暫時不會提供開放式提交方式。同時 我們非常樂見 asdf 的成功，同時對做一件同質化事情毫無興趣。
        - 現在的策略是，從 asdf 中挑選持續維護且用户量較大的 pkg，陸續添加到 pkg/env 內。
    - scoop 的優勢:
      - 提供了眾多適用於 windows 的桌面軟件: x-cmd pkg/env提供的大多是跨系統使用的軟件，並優先 linux 系的軟件
      - 有一個生氣勃勃的社區，而且開放式提交:
        - 我們樂見 scoop 社區的成長和成功；不打算重複這方面的 努力
        - 作為我們的支持，x-cmd 引入了 scoop 模組，看後面如何協助提升用户體驗。
    - x-cmd pkg/env 相較之下的優勢:
      - 能夠在 ash 和 dash 使用，因此也能在 alpine 使用
      - 對中國網絡下載進行了優化
      - 其它與 x-cmd 模組結合的特別優勢 （ 某種意義上，pkg 首先是為了 這些 模組及其後面的需求 而生 ）
  - 因此我們引入了這兩個模組，藉助這兩個模組，用户可以快速安裝，快速使用 asdf 和 scoop，我們也加入了 命令補全。
    1. asdf，點擊可查看我們在 asdf 模組上的努力
    2. scoop: 值得一提的是，scoop 採用 powershell 來編寫，用户可以通過 scoop 模組，在 WSL 或者 gitbash 直接調用 scoop 來安裝 windows 類軟件
- 管理器本身安裝需要特權，但 安裝軟件時不需要的:
  1. chocolatey
     - 我們提供了 choco 模組 -- 這是我用的第一個 windows 包管理器（2016年），以此致敬。
  2. nix, guix, brew:
     - nix 和 guix 和 brew 都是 非常成功 和 有影響力的方案，x-cmd 會不斷學習
     - 通過 [proxy 模組](/mod/proxy.md)加強中國區的用户體驗
     - 通過 [install 模組](/install/.md)，可以實現統一常用包的名稱，減輕跨系統開發者的困擾
- 系統自帶包管理器(安裝需要特權):
  - apk, apt, dnf, yum
  - pacman, msys2
  - port/macport
  - apk
  - 這些方案我們都有計劃研究，正如上所述，我們會在 [proxy 模組](/mod/proxy.md) 和 [install 模組](/install/.md) 協助用户更好地使用。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x env try](/mod/env/try.md) | 在當前 shell 會話中臨時使用指定包。底層調用 `x pkg try`。 |
| [x env untry](/mod/env/untry.md) | 從當前 shell 會話中移除指定包。底層調用 `x pkg untry`。 |
| [x env use](/mod/env/use.md) | 將指定包添加到用户環境。底層調用 `x pkg use`。 |
| [x env unuse](/mod/env/unuse.md) | 從用户環境中移除指定包。底層調用 `x pkg unuse`。 |
| [x env upgrade](/mod/env/upgrade.md) | 升級用户環境中的指定包到 'default' 版本。底層調用 `x pkg upgrade`。 |
| [x env boot](/mod/env/boot.md) | 為指定 pkg 應用注入相應環境變量。例如 java 的 JAVA_HOME |
| [x env unboot](/mod/env/unboot.md) | 清除 `env boot` 命令注入的環境變量 |
| [x env gc](/mod/env/gc.md) | 在不影響正在使用的 pkg 或者其依賴的前提下, 卸載pkg(如果在參數中指定), 同時盡力而為地移除未被任何軟件包引用的孤立軟件包以釋放磁盤空間。 |
| [x env --app](/mod/env/--app.md) | 使用交互式 app 查看和安裝軟件 |
| [x env ls](/mod/env/ls.md) | 列出正在使用或可用的候選版本 |
| [x env ll](/mod/env/ll.md) | 顯示所有軟件和語言及其分類 |
| [x env la](/mod/env/la.md) | 列出指定 package 的所有可用版本 |
| [x env depend](/mod/env/depend.md) | 查看 package 的依賴關係 |
| [x env which](/mod/env/which.md) | 顯示已安裝命令的路徑 |
| [x env exec](/mod/env/exec.md) | 使用指定 pkg 應用運行可執行文件 |
| [x env var](/mod/env/var.md) | 備份或恢復環境 |
