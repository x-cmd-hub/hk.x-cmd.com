---
url: /mod/free.md
---
# x free

顯示內存概覽 + 前 10 個內存大户（默認智能分組）。Linux 通過 PSS 避免進程共享內存的重複計算；macOS 通過 footprint 獲取準確內存佔用


::: tip 【Linux 內存計算模型】
基本等式：

  total = used + free + buff/cache



各列含義：

  total     : 總物理內存

  used      : 已使用內存 (= total - free - buff/cache)

  free      : 完全空閒內存

  shared    : tmpfs / shm 共享內存（buff/cache 的子集，通常不可回收）

  buff/cache: 文件緩存頁（可回收，但 shared 部分通常不可回收）

  available : 估算可用內存 (≈ free + reclaimable cache，內核自動計算)
:::

::: tip 【macOS 內存模型】
Detail 層字段：

  hardware   : 硬件保留 (= hw.memsize - hw.memsize_usable)

  wired      : 內核保留 (= Pages wired down)，不可交換/壓縮

  compressed : 已壓縮數據 (= Pages occupied by compressor)

  app        : 應用工作集 (= Anonymous - purgeable)

  purgeable  : 可清除緩存 (= Pages purgeable)

  cache      : 文件緩存 (= File-backed pages)

  available  : 空閒內存 (= Pages free + throttled，不含 speculative)



關鍵恆等式（Detail 層 = vm_stat 層）：

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【相關工具】進程級分析：x btop, x btm, x ps；底層數據：m mem, vm_stat
:::


## Examples

顯示內存使用情況（人類可讀格式）

```sh
x free
```

以 CSV 格式輸出（單行，適合處理）

```sh
x free --csv
```

以 TSV 格式輸出，無表頭

```sh
x free --tsv --no-header
```

每 2 秒刷新一次

```sh
x free -s 2
```

每秒刷新，共 10 次

```sh
x free -s 1 -c 10
```

顯示內存概覽 + top 5 內存進程

```sh
x free --top 5
```

不分組，顯示每個進程

```sh
x free --group none
```

按進程名分組

```sh
x free --group cmd
```

顯示所有進程（不限數量）

```sh
x free --top all
```

僅顯示進程名匹配 chrome 的進程

```sh
x free --filter chrome
```

匹配多個關鍵詞，顯示全部

```sh
x free --filter "chrome|node" --top all
```

精確模式，對多進程組做跨進程內存去重（macOS，較慢但準確）

```sh
x free --precise
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x free run](/mod/free/run.md) | 顯示內存使用情況 |
| [x free top](/mod/free/top.md) | 顯示內存佔用 top 進程（等價於 --top） |
