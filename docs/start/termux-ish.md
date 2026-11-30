---
url: /start/termux-ish.md
---

# 在 Termux 和 iSH 中安裝 x-cmd

🎯 本文檔介紹如何在 Android 的 Termux 和 iOS 的 iSH 環境中安裝 `x-cmd`。

:::warning
`x-cmd` 對 Android 的 Termux 和 iOS 的 iSH 的支持仍在開發中。
:::

## 目標

啓動這項工作的原因：

1. 具有挑戰性
2. 部分用户已嘗試並在相關 issue 中反饋問題
3. 這些環境存在更明顯的性能問題，有助於更有效地評估和改進性能

與 BSD 系統類似，大多數使用 Shell 和 AWK 編寫的功能和 TUI 程序都能正常運行。問題主要集中在某些二進制包的兼容性上。

## iOS 的 iSH

iSH 是一個在 iOS 上運行的 Linux shell 環境，可在 App Store 下載。

當前狀態：
- `pkg` 安裝存在問題
- 性能問題較為突出（即使在 iPhone 14 Pro 上）

<div grid="~ cols-2 gap-4">
    <img src="/image/start/ish-xls.webp" alt="x ls" class="rd" grid="col-start-1 col-span-2" />
    <img src="/image/start/ish-xpath.webp" alt="x path" class="rd" />
    <img src="/image/start/ish-xps.webp" alt="x ps" class="rd" />
</div>

## Android 的 Termux

Termux 是一個在 Android 上運行的 Linux shell 環境，可在 Google Play 商店下載。

關於適配 Termux 緊迫性的投票：[More Support on Termux ? | 需要針對 Termux 更多的支持嗎 ?](https://github.com/x-cmd/x-cmd/discussions/218)
