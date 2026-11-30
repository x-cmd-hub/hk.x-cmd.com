---
url: /mod/uptime.md
---
# x uptime

增強版 `uptime` 命令，提供結構化 YAML 輸出。

顯示系統運行時間、當前登錄用户數和負載平均值（1/5/15分鐘）。

支持原生 uptime、busybox 和 cosmo（Windows）後端。



負載平均值反映系統繁忙程度——等待 CPU 或 I/O 的進程數。

三個數值分別表示短期（1分鐘）、中期（5分鐘）和長期（15分鐘）趨勢。


::: tip Windows 系統默認沒有 uptime 命令，x uptime 會自動使用 cosmo 二進制實現。
使用 `x cosmo -h` 查看 cosmo 更多信息。
:::


## Examples

以 YAML 格式顯示系統運行時間和負載（默認）

```sh
x uptime
```

顯示原始 uptime 命令輸出

```sh
x uptime --raw
```

顯示系統運行秒數

```sh
x uptime get
```

顯示開機以來累計空閒秒數（所有核心總和）

```sh
x uptime idle
```

顯示運行時間、核心數和空閒百分比

```sh
x uptime summary
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x uptime get](/mod/uptime/get.md) | 打印系統運行時間（秒） |
| [x uptime get_](/mod/uptime/get_.md) | 內部接口，通過變量 x_ 返回運行秒數 |
| [x uptime idle](/mod/uptime/idle.md) | 打印開機以來累計空閒秒數（所有核心總和） |
| [x uptime idle_](/mod/uptime/idle_.md) | 內部接口，通過變量 x_ 返回空閒秒數 |
| [x uptime summary](/mod/uptime/summary.md) | 顯示系統運行時間、CPU 核心數和空閒百分比 |
