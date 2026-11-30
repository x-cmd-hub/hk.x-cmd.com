---
url: /mod/claw/log.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> log

查看網關服務日誌（按時間線排序）


::: tip 日誌包含所有 IM 平台的消息處理和心跳記錄。
默認顯示最近 50 條日誌，並接入實時 tail。

支持多行日誌條目（如 Agent 輸出）。

默認會隱藏 `D|claw:` 的 debug 日誌，使用 --debug 可顯示全部。

心搏日誌帶有 [HB] 前綴，便於區分。
:::


## Examples

場景: 實時查看最近 50 條日誌，排查最近的消息處理或心跳問題

```sh
x claw log
```

場景: 查看最近 30 分鐘的日誌

```sh
x claw log --since 30m
```

場景: 查看最近 100 條日誌條目

```sh
x claw log --last 100
```

場景: 查看完整歷史日誌

```sh
x claw log --all
```

場景: 查看完整日誌，包括 claw debug 信息

```sh
x claw log --debug
```

## Usage

```sh
x claw log [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--since` |  | 只輸出指定時間以來的日誌 |
| `--last` |  | 只輸出最近 N 個頂層日誌條目 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | 輸出完整歷史日誌（默認只顯示最近 50 條） |
| `--debug` | 顯示 claw 模組的 debug 日誌（默認隱藏） |
