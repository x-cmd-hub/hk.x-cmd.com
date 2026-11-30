---
url: /mod/dbnomics/code.md
---
# x dbnomics code

查看代碼參考表，用於構建動態別名。詳情: x dbnomics code --help

## Examples

國家代碼表（2字母 → IMF WEO 3字母，用於 imf.&lt;cc&gt;.* 別名）

```sh
x dbnomics code region2
```

IMF WEO 指標後綴表（用於 imf.*.&lt;suffix&gt; 別名）

```sh
x dbnomics code weoseries
```

貨幣代碼表（ISO 4217 → BIS pair，用於 bis.&lt;currency&gt; 別名）

```sh
x dbnomics code currency
```

央行利率國家代碼表（用於 bis.rate.&lt;cc&gt; 別名）

```sh
x dbnomics code cbpol
```

經濟聯盟代碼表（用於 imf.&lt;group&gt;.* 別名，如 eu、g7、asean）

```sh
x dbnomics code weoagg
```

## Usage

```sh
x dbnomics code <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 代碼表名稱 (region2, weoseries, currency, cbpol, weoagg)<br>`region2` &#124; `weoseries` &#124; `currency` &#124; `cbpol` &#124; `weoagg` |
