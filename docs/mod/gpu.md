---
url: /mod/gpu.md
---
# x gpu

GPU 工具三種模式（sum/info/stat），跨平台統一輸出格式


::: tip
想一次看全 GPU 狀態？直接 `x gpu`，默認合併 info（硬件能力）和 stat（實時負載）
:::

::: tip
寫腳本採集監控數據？`x gpu stat` 只輸出實時利用率/顯存，適合管道解析
:::

::: tip
想看 Metal 能力、顯示器、刷新率這些靜態信息？`x gpu info` 不含利用率
:::

::: tip
macOS 上 info 默認緩存 1 天，加 `--fresh` 強制重跑 system_profiler/ioreg
:::

::: tip
只想要基本字段？`x gpu info --simple` 跳過 Metal API 和 IOKit 擴展字段
:::


## Examples

示例: 顯示完整 GPU 概覽（info + stat）

```sh
x gpu
```

示例: 僅顯示靜態 GPU 硬件信息

```sh
x gpu info
```

示例: 顯示基本 GPU 信息

```sh
x gpu info --simple
```

示例: 強制刷新緩存，重新獲取 GPU 信息

```sh
x gpu info --fresh
```

示例: 僅顯示實時 GPU 負載

```sh
x gpu stat
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gpu sum](/mod/gpu/sum.md) | 將 "x gpu info" 和 "x gpu stat" 合併輸出（等同於直接運行 "x gpu"） |
| [x gpu info](/mod/gpu/info.md) | 僅顯示靜態 GPU 硬件信息——不含利用率統計 |
| [x gpu stat](/mod/gpu/stat.md) | 僅顯示實時 GPU 利用率和內存使用——不含硬件信息 |
