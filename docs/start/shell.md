---
url: /start/shell.md
---

# X-CMD 在 POSIX 與非 POSIX Shell 上的運行模式

🎯 本文檔介紹 x-cmd 在 `dash`、`bash`、`zsh`、`fish`、`nushell`、`elvish` 等 Shell 上的運行模式。

## POSIX Shell

x-cmd 採用 `POSIX` 兼容的 Shell 語法，以最輕量/高效的方式在大多數系統上運行。

:::tip 關於 POSIX 標準的説明
本文采用 Posix Shell 和 Non-Posix Shell 兩種方式來區分，是讓用户更容易理解的闡述方式，不討論 Posix Shell 的標準性。
:::

在開發過程中，x-cmd 旨在利用主流 `POSIX Shell` 實現的共性。例如，`local` 關鍵字雖未列入 POSIX 標準規範，但除了 `KSH AJM 93` (ksh 的變種) 之外，大多數 POSIX Shell 都支持。因此，為了提升工程化能力和運行效率，x-cmd 選擇了廣泛使用 local，並放棄了在 KSH AJM 93 以庫方式運行的可能性。

## 兩種運行方式

::::ul
:::li 庫函數模式
直接在 Shell 上以函數方式運行 x-cmd。

**優勢：**
- **低啓動開銷**：x-cmd 的代碼直接在當前 Shell 進程中執行，無需額外啓動新進程
- **狀態共享便捷**：x-cmd 的應用模組所做的改動可以通過 Shell 變量直接傳遞，無需進程間通訊
:::

:::li 外部命令模式
在 Shell 上啓動 `POSIX Shell` 作為運行時使用 x-cmd。

對於 `非 POSIX Shell`，由於不能直接運行 x-cmd 的代碼，需要藉助系統 shell 以外部命令方式調用。

**實際體驗：**
- 系統 shell (/bin/sh) 啓動速度和運行速度都很快，x-cmd 嚴格按照惰性加載組織，延遲很低
- x-cmd 的應用場景絕大多數是 TUI 應用（如 `x ollama`, `x gh`, `x ls`），外部命令模式一樣可以充分展現能力
- 與網絡延遲相比，進程啓用開銷微乎其微
:::
::::

## POSIX Shell -- 默認採用庫函數模式

在 bash, dash, ash, zsh 中，x-cmd 默認以 **庫函數模式** 運行。

::::ul
:::li Bash
`Bash` 是最常見的 `POSIX Shell`，廣泛應用於 Linux 及類 Unix 環境。

**Bash 4/5**
- 主流 Linux 發行版及 WSL 均默認提供 Bash 4 或 Bash 5
- `Git for Windows` 自 2023 年起默認使用 Bash 5
- `cosmo` 生態中的 Bash 也是 Bash 5

**Bash 3**
- MacOS 默認的 `/bin/sh` 仍基於 Bash 3，由於 GPLv3 許可證限制，短期內不太可能升級
- x-cmd 在代碼上已作了相應的規避和適配
:::

:::li Zsh
MacOS 與 Kali Linux 都預裝 `zsh` 並設為默認 Login Shell，具備強大的交互能力和豐富的擴展特性。

zsh 的行為與 bash, ash, dash 有不少區別，x-cmd 也一直審時度勢，揚長避短。
:::

:::li Dash
Debian 及其衍生發行版（Ubuntu、Kali、Manjaro 等）默認將 `dash` 作為 `/bin/sh`。dash 是輕量級 Shell 的典型代表，運行速度極快，但缺少部分高級特性。
:::

:::li Ash
`BusyBox` 和 `Alpine` 默認使用的 Shell，在 Docker 及輕量級 Linux 發行版中被廣泛使用，是最小化 Linux 系統的首選 Shell。
:::
::::

## 非 POSIX Shell -- 默認採用外部命令模式

x-cmd 以**外部命令模式**支持以下 Shell，並根據各自的設計特點做了相應調整：

::::ul
:::li [nushell](/start/nushell.md)
採用數據驅動的管道設計，其數據處理模式非常優秀，與 x-cmd 的數據流理念高度契合。
:::
:::li [elvish](/start/elvish.md)
擁有 `Lisp` 風格的函數式 Shell，獨特且創新。
:::
:::li [xonsh](/start/xonsh.md)
結合 Python 語法的 Shell，既具備 Shell 特性，又能直接運行 Python 代碼。
:::
:::li [fish](/start/fish.md)
設計取捨相當優秀，默認提供豐富的補全和高效交互體驗。
:::
:::li [tcsh](/start/tcsh.md)
FreeBSD 默認的 Login Shell，以 Word 為基礎的數據流處理方式獨具特色。
:::
:::li [powershell](/start/powershell.md)
Windows 預裝的 Shell，支持對象管道傳遞。瞭解更多 [模組](/mod/.md)
:::
::::

## FAQ

:::details Ksh 的支持情況 {open}
x-cmd 目前對 Ksh（KornShell），特別是 PD Ksh（OpenBSD 默認 Shell）的支持有限。

- 由於 Ksh 93 不支持 `local` 關鍵字，其兼容性問題對代碼影響較大，短期內不作為支持重點
- KSH AJM 93u 由於函數變量作用域的問題，x-cmd 不太可能以函數模式進行支持，但會以外部命令模式兼容
- 尚未在 OpenBSD 進行過全面測試，也未移植 PKG 系統至 OpenBSD 和 FreeBSD，因此 PD Ksh 適配暫不優先處理

如有需求，可[提交 Issue 或郵件反饋](/start/community.md)。
:::
