---
url: /mod/last.md
---
# x last

增強版 `last` 命令，支持多種輸出格式和過濾。

顯示用户登錄/註銷記錄、系統重啓和會話時長。

支持 CSV、JSON、交互式 UI 和樹形視圖格式。



在 TTY 模式下，--all 和 --login 使用交互式選擇器便於查看。

## Examples

交互式查看登錄記錄（TTY 默認）/ CSV 格式（管道）

```sh
x last
```

JSON 格式輸出登錄記錄

```sh
x last --json
```

CSV 格式輸出登錄記錄

```sh
x last --csv
```

僅顯示系統重啓記錄

```sh
x last --reboot
```

樹形視圖顯示登錄記錄（按重啓分組）

```sh
x last --tree
```

僅顯示用户登錄記錄（排除重啓）

```sh
x last --login
```

## Usage

```sh
x last
```