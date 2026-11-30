---
url: /mod/humantime.md
---
# x humantime

在秒數和人性化時間格式之間互相轉換。

支持自動識別輸入類型（整數轉為可讀格式，字符串轉為秒數）。

常用於計算緩存過期時間、顯示持續時間等場景。



時間單位：d(天), h(小時), m(分鐘), s(秒)


::: tip **自動模式**: 直接輸入時間，自動識別類型轉換
- 整數（如 3600）→ 轉為可讀格式（1h）
- 字符串（如 2h30m）→ 轉為秒數（9000）



**顯式子命令**: fromsec, tosec, toms, in, auto

**內部函數**: fromsec_, tosec_（返回 x_ 變量，不輸出）



**單位約定**:
- d(天) h(小時) m(分鐘) s(秒) — 全小寫，`m` 永遠是 minute（`x sleep 1m` 不可讓步）
- month 不在 `tosec_` 裏支持 — month 是 calendar 語義（28/29/30/31 天 + 閏年 Feb 29），折成固定秒數是撒謊
- year (`y`) 同理不在 `tosec_` 裏
- 需要 calendar 維度分解時用 `tovar__`（內部函數），month 用 2-char `mo` 表示，**不**借 strftime 的 `m`/`M` — strftime 是 format spec（`%m`=「這個時刻的月份數字」），不是 unit spec（`1m`=「1 個月時長」），借字母是 category error
:::


## Examples

示例: 3600秒轉為可讀格式（自動識別）

```sh
x humantime 3600
```

示例: 2小時30分鐘轉為秒數（自動識別）

```sh
x humantime 2h30m
```

示例: 顯式使用 fromsec 子命令轉時間格式

```sh
x humantime fromsec 86400
```

示例: 1天12小時轉為秒數

```sh
x humantime tosec 1d12h
```

示例: 判斷240秒是否在5分鐘內（返回0表示在範圍內）

```sh
x humantime in 5m 240
```

示例: 無參數時使用當前時間戳（EPOCHSECONDS）

```sh
x humantime
```

示例: 支持小數秒（3661.5秒 = 1h1m1.5s）

```sh
x humantime 3661.5
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x humantime fromsec](/mod/humantime/fromsec.md) | 將秒數轉為可讀時間格式（如 3600 → 1h） |
| [x humantime tosec](/mod/humantime/tosec.md) | 將可讀時間格式轉為秒數（默認整數，帶 --decimal 顯示三位小數） |
| [x humantime toms](/mod/humantime/toms.md) | 將可讀時間格式轉為毫秒數（如 2h30m → 9000000） |
| [x humantime in](/mod/humantime/in.md) | 判斷給定秒數是否在指定時間範圍內 |
| [x humantime auto](/mod/humantime/auto.md) | 自動識別輸入類型並轉換（默認子命令） |
