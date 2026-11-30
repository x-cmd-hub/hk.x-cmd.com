---
url: /mod/wttr/--unit.md
---
# x wttr --unit

全局設置温度以及風速所用的單位; 默認使用 adapt（自動感應） 參數

## Examples

服務器根據請求地址採用合適的單位

```sh
x wttr --unit adapt
```

風速採用千米每小時計量單位，温度採用攝氏温度

```sh
x wttr --unit metric
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x wttr --unit adapt](#x-wttr-unit-adapt) | 服務器根據請求地址採用合適的單位 |
| [x wttr --unit uscs](#x-wttr-unit-uscs) | 風速採用英里每小時計量單位，温度採用華氏温度 |
| [x wttr --unit metric](#x-wttr-unit-metric) | 風速採用千米每小時計量單位，温度採用攝氏温度 |
| [x wttr --unit METRIC](#x-wttr-unit-metric) | 風速採用米每秒計量單位，温度採用攝氏温度 |


### x wttr --unit adapt

服務器根據請求地址採用合適的單位


- **Usage**:

```sh
x wttr --unit adapt
```

### x wttr --unit uscs

風速採用英里每小時計量單位，温度採用華氏温度


- **Usage**:

```sh
x wttr --unit uscs
```

### x wttr --unit metric

風速採用千米每小時計量單位，温度採用攝氏温度


- **Usage**:

```sh
x wttr --unit metric
```

### x wttr --unit METRIC

風速採用米每秒計量單位，温度採用攝氏温度


- **Usage**:

```sh
x wttr --unit METRIC
```