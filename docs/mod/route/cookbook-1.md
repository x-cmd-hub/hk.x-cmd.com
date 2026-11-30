---
url: /mod/route/cookbook-1.md
---

# x route - 查看路由表

`x route` 命令用於查看系統的路由表信息。它提供多種輸出格式，方便用户根據需要選擇合適的展示方式。

## 快速上手

最簡單的使用方法是直接運行 `x route` 命令：

```bash
x route
```

這將以默認格式（通常是表格形式）顯示路由表信息。

## 輸出格式選項

`x route` 命令支持多種輸出格式，可以通過以下選項進行指定：

::::ul
:::li `-c` 或 `--csv`
以 CSV (Comma Separated Values) 格式輸出路由表。CSV 格式方便導入到電子表格軟件中進行處理和分析
```bash
x route --csv
```
:::

:::li `-t` 或 `--tsv`
以 TSV (Tab Separated Values) 格式輸出路由表。TSV 格式與 CSV 類似，但使用製表符作為分隔符
```bash
x route --tsv
```
:::

:::li `-r` 或 `--raw`
以原始數據形式輸出路由表。這將顯示路由表信息的原始數據結構，適合進行編程處理
```bash
x route --raw
```
:::
::::

## 示例

以下是一些 `x route` 命令的示例及其輸出：

**默認輸出 (表格形式):**

```bash
x route
```

**(假設輸出結果)**

```
Destination     Gateway         Genmask         Flags Metric Ref Use Iface
0.0.0.0         192.168.1.1     0.0.0.0         UG    0      0   0   eth0
192.168.1.0     0.0.0.0         255.255.255.0   U     0      0   0   eth0
10.0.0.0        10.0.0.1        255.255.0.0     UG    100    0   0   eth1
```

**CSV 輸出:**

```bash
x route --csv
```

**(假設輸出結果)**

```csv
Destination,Gateway,Genmask,Flags,Metric,Ref,Use,Iface
0.0.0.0,192.168.1.1,0.0.0.0,UG,0,0,0,eth0
192.168.1.0,0.0.0.0,255.255.255.0,U,0,0,0,eth0
10.0.0.0,10.0.0.1,255.255.0.0,UG,100,0,0,eth1
```

**原始數據輸出:**

```bash
x route --raw
```

**(假設輸出結果 -  具體格式取決於底層實現，此處僅為示例)**

```json
[
  {"Destination": "0.0.0.0", "Gateway": "192.168.1.1", ...},
  {"Destination": "192.168.1.0", "Gateway": "0.0.0.0", ...},
  ...
]
```

## 注意事項

::: tip
- 該命令依賴於操作系統提供的路由表信息獲取接口。
- 輸出格式的具體內容可能因操作系統而異。
:::
