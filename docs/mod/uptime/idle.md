---
url: /mod/uptime/idle.md
---
# x uptime idle

打印開機以來累計空閒秒數（所有核心總和）


::: tip
Linux 直接讀 /proc/uptime；macOS 通過 Python 調用 Mach API host_processor_info 精確獲取
:::


## Usage

```sh
x uptime idle
```