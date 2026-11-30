---
url: /mod/sleep/schd.md
---
# x sleep schd

按指定間隔定時執行命令

## Usage

```sh
x sleep schd [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 間隔時間（如 5s、1m、2h 格式）<br>`1s` &#124; `5s` &#124; `10s` &#124; `1m` &#124; `5m` ... |
| `#2` | 要執行的命令 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-i`, `--interval` | 執行間隔（默認 5s） |
| `-n` | 執行次數（默認 0 = 無限） |
