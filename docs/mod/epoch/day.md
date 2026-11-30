---
url: /mod/epoch/day.md
---
# x epoch day

獲取當前整數日序號（epoch/86400，同一日內多次調用結果一致）

## Examples

示例: 當前日序號(整數)

```sh
x epoch day
```

示例: 用日序號做路徑分段(適合按天歸檔)

```sh
mkdir -p "$HOME/data/$(x epoch day)"
```

## Usage

```sh
x epoch day|day_
```