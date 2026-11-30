---
url: /mod/tmo.md
---
# x tmo

tmo 模組用於在指定超時時間內執行命令。超時後，目標進程及其所有子進程將被強制終止。

## Examples

10 秒後超時，中斷 sleep 5

```sh
x tmo 10 sleep 5
```

## Usage

```sh
x tmo
```