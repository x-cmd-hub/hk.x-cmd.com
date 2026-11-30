---
url: /mod/humantime/tosec.md
---
# x humantime tosec

將可讀時間格式轉為秒數（默認整數，帶 --decimal 顯示三位小數）


::: info
不支持 `mo`（month）和 `y`（year）— 為避免歧義和易於理解，`tosec_` 只處理純時長單位。
:::


## Examples

示例: 2小時30分鐘轉為 9000秒（整數）

```sh
x humantime tosec 2h30m
```

示例: 帶小數輸出 9000.000

```sh
x humantime tosec --decimal 2h30m
```

示例: 1天轉為 86400秒

```sh
x humantime tosec 1d
```

## Usage

```sh
x humantime tosec <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 時間字符串（如 1d, 2h30m, 90s） |
