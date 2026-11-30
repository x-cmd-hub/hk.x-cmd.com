---
url: /mod/os.md
---
# x os

查看操作系統信息，包括系統名稱、架構、發行版、運行時間、

平均負載等。同時提供 hostname、cpu endianness、path 等相關模組的快捷方式。


::: tip name_、arch_、uname_、uptime_ 變體通過 x_ 變量返回值，用於高效腳本編寫。
getname_、getarch_ 變體繞過緩存直接檢測。
:::

::: tip 'x os is' 支持的參數：linux、darwin、win、wsl、termux、gitbash、sunos、
freebsd、openbsd、aix。其中 wsl 判斷 WSL 環境（檢測 WSL_INTEROP），

termux 判斷 Termux 安卓終端環境，gitbash 判斷 Git Bash 環境（檢測 MSYSTEM），

其餘與系統名稱匹配（win 涵蓋 CYGWIN/MSYS/MINGW/Windows）。
:::


## Examples

示例：顯示當前操作系統名稱

```sh
x os name
```

示例：顯示當前系統架構

```sh
x os arch
```

測試：判斷系統是否為 Linux（返回 0/1）

```sh
x os is linux
```

測試：判斷是否運行在 WSL 環境中

```sh
x os is wsl
```

示例：顯示系統運行時間

```sh
x os uptime
```

示例：顯示系統平均負載

```sh
x os loadavg
```

示例：顯示操作系統發行版信息

```sh
x os release
```

示例：顯示短主機名（通過 hostname 模組）

```sh
x os hostname --short
```

示例：顯示系統字節序（通過 cpu 模組）

```sh
x os endianness
```

示例：列出 PATH 變量（通過 path 模組）

```sh
x os path
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x os name](/mod/os/name.md) | 顯示當前操作系統名稱 |
| [x os name_](/mod/os/name_.md) | 通過 x_ 變量返回系統名稱（帶緩存，用於腳本） |
| [x os getname_](/mod/os/getname_.md) | 通過 x_ 變量返回系統名稱（無緩存，直接檢測） |
| [x os arch](/mod/os/arch.md) | 顯示當前系統架構 |
| [x os arch_](/mod/os/arch_.md) | 通過 x_ 變量返回系統架構（帶緩存，用於腳本） |
| [x os getarch_](/mod/os/getarch_.md) | 通過 x_ 變量返回系統架構（無緩存，直接檢測） |
| [x os uname](/mod/os/uname.md) | 顯示當前 uname 值 |
| [x os uname_](/mod/os/uname_.md) | 通過 x_ 變量返回 uname（帶緩存，用於腳本） |
| [x os is](/mod/os/is.md) | 判斷系統是否匹配指定類型，返回 0 或 1 |
| [x os lsname](/mod/os/lsname.md) | 列出所有支持的操作系統名稱 |
| [x os lsarch](/mod/os/lsarch.md) | 列出所有支持的架構名稱 |
| [x os lsuname](/mod/os/lsuname.md) | 列出所有支持的 uname 值 |
| [x os release](/mod/os/release.md) | 顯示系統發行版詳細信息 |
| [x os rname](/mod/os/rname.md) | 顯示系統發行版名稱 |
| [x os uptime](/mod/os/uptime.md) | 顯示系統運行時間（秒） |
| [x os uptime_](/mod/os/uptime_.md) | 通過 x_ 變量返回系統運行時間秒數（帶緩存，用於腳本） |
| [x os loadavg](/mod/os/loadavg.md) | 顯示系統平均負載（1分鐘、5分鐘、15分鐘） |
| [x os hostname](/mod/os/hostname.md) | 顯示系統主機名（hostname 模組快捷方式） |
| [x os path](/mod/os/path.md) | 列出 PATH 環境變量（path 模組快捷方式） |
| [x os cpu](/mod/os/cpu.md) | 顯示 CPU 信息（cpu 模組快捷方式） |
