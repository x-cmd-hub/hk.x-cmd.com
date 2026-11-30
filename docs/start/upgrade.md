---
url: /start/upgrade.md
---

# 升級 latest 版本

## 快速上手

```bash
x upgrade
```

或者，重新運行安裝腳本：

```bash
eval "$(curl https://get.x-cmd.com)"
```

## 説明

我們僅發佈經過內部嚴格測試的版本。`latest` 指向的始終是最新穩定版本，安裝腳本會自動下載並更新。

**升級方法：**

::::ol
:::li 使用安裝腳本
`eval "$(curl https://get.x-cmd.com)"` — 此腳本同時支持首次安裝和升級。
:::
:::li 使用 `x upgrade` 命令
該命令會先檢查是否有新版本，如有則執行方法 1。
:::
::::

## 升級不會影響已打開的 Shell

為了保證已打開 Shell 的穩定性和正在運行的 POSIX Shell 腳本的可靠性，升級過程不會刪除已存在的 x-cmd 代碼。已加載舊版本的 Shell 環境不受新版本影響。

::::ol
:::li 場景示例
1. 您已打開一個 Shell (Shell-A)，加載了 `latest` 指向的版本 (例如 v0.1.15)
2. 您執行升級操作，`latest` 更新為 v0.2.0
3. 升級後：
   - Shell-A 繼續使用 x-cmd v0.1.15
   - 新打開的 Shell 將使用 x-cmd v0.2.0
:::
:::li 執行升級命令的 Shell 如何處理？
1. 如果執行升級命令的 Shell 未加載 x-cmd，升級後該 Shell 將加載最新版本
2. 如果執行升級命令的 Shell 已加載 x-cmd，升級後該 Shell 不會立即加載最新版本。系統會在該 Shell 中啓動一個新的 Shell，並加載最新版本的 x-cmd
:::
::::

## [x-cmd 的運行模式](/start/shell.md)

### x-cmd 作為 POSIX Shell 庫

x-cmd 對 POSIX Shell 而言是一個庫，而非外部腳本或命令。因此，熱插拔非常困難。

曾嘗試實現熱插拔，但由於環境變量修改頻繁（用户在使用 Shell 時也會修改環境變量），且需要保持 x-cmd 的高效運行和代碼簡潔易維護，最終放棄了該設計。因此，設計避免在一個 Shell 中加載不同版本的 x-cmd，**確保只加載一次**。

### 對於 Nushell, Elvish, Tcsh, Xonsh, Powershell

對於這些 Shell，x-cmd 更像是一個外部命令；目前沒有鎖定已打開的非 POSIX Shell 中的 x-cmd 版本。

未來，計劃在非 POSIX Shell 環境中鎖定 x-cmd 版本，以提高環境穩定性。
