---
url: /mod/cpu.md
---
# x cpu

CPU 工具三種模式：
- "x cpu"（默認 = sum）：靜態信息 + 實時負載，一次看全
- "x cpu info"：僅靜態硬件信息（型號、緩存、ARM 特性等）
- "x cpu stat"：僅實時 CPU 負載（總體 + 每核利用率）

另外支持字節序檢測。跨平台統一輸出。


::: tip
在 Apple Silicon Mac（如 M1/M2/M3）上，前 2 個核（cpu0、cpu1）是能效核 (E-core)，其餘 8 個核是性能核 (P-core)。運行 `x cpu` 或 `x cpu stat` 即可看到每個核的實時負載與歸屬。
:::


## Examples

示例: 顯示完整 CPU 概覽（info + stat）

```sh
x cpu
```

示例: 僅顯示靜態 CPU 硬件信息

```sh
x cpu info
```

示例: 顯示基本 CPU 信息

```sh
x cpu info --simple
```

示例: 僅顯示實時 CPU 負載

```sh
x cpu stat
```

示例: 檢測系統字節序

```sh
x cpu endianness
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cpu sum](/mod/cpu/sum.md) | 先顯示所有靜態硬件字段，再追加實時 CPU 負載統計（等同於直接運行 "x cpu"） |
| [x cpu info](/mod/cpu/info.md) | 僅顯示靜態 CPU 硬件信息——不含負載統計。 |
| [x cpu stat](/mod/cpu/stat.md) | 僅顯示實時 CPU 負載統計——不含硬件信息。 |
| [x cpu endianness](/mod/cpu/endianness.md) | 檢測系統字節序（l 小端，b 大端） |
