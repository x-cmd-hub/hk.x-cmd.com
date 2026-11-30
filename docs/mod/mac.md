---
url: /mod/mac.md
---
# x mac

mac 模組集成了 MacOS 用户需要的各種實用功能，目標是方便用户使用腳本自動化或者遠程管理 MacOS。

## Examples

使用指紋( touchid ) 進行 sudo 驗證, 失敗時將重啓密碼驗證

```sh
x mac tidsudo enable
```

打開 claudecode，但禁止訪問 "$HOME/.bitcoin"、 "$HOME/.ssh"、 "$HOME/Library"

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library" claude
```

啓用別名功能, 不提供參數, 則默認為 m, 以後可以使用 m 代替 x mac

```sh
x mac alias enable
```

顯示系統信息

```sh
x mac info
```

獲取電池信息

```sh
x mac b
```

將輸出音量調整為 24%

```sh
x mac vol set 24
```

測試網絡質量

```sh
x mac net test
```

桌面鎖屏

```sh
x mac lock
```

進入睡眠模式

```sh
x mac sleep
```

忽略警告，強制關機

```sh
x mac shutdown -y
```

清空廢紙簍

```sh
x mac trash empty
```

顯示磁盤列表

```sh
x mac disk ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac info](/mod/mac/info.md) | 顯示系統信息 |
| [x mac mem](/mod/mac/mem.md) | 顯示系統內存使用情況 (基於 vm_stat) |
| [x mac battery](/mod/mac/battery.md) | 獲取電池信息 |
| [x mac alias](/mod/mac/alias.md) | 設置 `x mac` 命令的別名 |
| [x mac note](/mod/mac/note.md) | Apple Notes 的 CLI |
| [x mac re](/mod/mac/re.md) | Apple Reminders 的 CLI |
| [x mac lock](/mod/mac/lock.md) | 桌面鎖屏 |
| [x mac screensave](/mod/mac/screensave.md) | 啓動屏幕保護 |
| [x mac sleep](/mod/mac/sleep.md) | 進入睡眠模式 |
| [x mac restart](/mod/mac/restart.md) | 重啓系統 |
| [x mac logout](/mod/mac/logout.md) | 註銷當前用户 |
| [x mac shutdown](/mod/mac/shutdown.md) | 關機 |
| [x mac sysctl](/mod/mac/sysctl.md) | 快速交互訪問 sysctl 數據 |
| [x mac vol](/mod/mac/vol.md) | 管理輸出音量 |
| [x mac disk](/mod/mac/disk.md) | 管理磁盤 |
| [x mac bluetooth](/mod/mac/bluetooth.md) | 管理藍牙 |
| [x mac proxy](/mod/mac/proxy.md) | 管理 Wi-Fi 的網絡代理（'x mac wifi proxy' 的快捷命令） |
| [x mac wifi](/mod/mac/wifi.md) | 管理 Wi-Fi |
| [x mac net](/mod/mac/net.md) | 管理網絡 |
| [x mac sshd](/mod/mac/sshd.md) | 管理 OpenSSH 服務器 |
| [x mac fw](/mod/mac/fw.md) | 管理防火牆 |
| [x mac ntp](/mod/mac/ntp.md) | 管理網絡時間同步（NTP）功能 |
| [x mac airdrop](/mod/mac/airdrop.md) | 管理隔空投送（AirDrop） |
| [x mac vpn](/mod/mac/vpn.md) | 管理 VPN 連接 |
| [x mac dock](/mod/mac/dock.md) | 管理程序塢 |
| [x mac wallpaper](/mod/mac/wallpaper.md) | 桌面壁紙管理 |
| [x mac launchpad](/mod/mac/launchpad.md) | 啓動台管理 |
| [x mac appid](/mod/mac/appid.md) | 列出安裝在 /Applications 目錄的應用程序及其 App ID |
| [x mac trash](/mod/mac/trash.md) | 管理廢紙簍 |
| [x mac as](/mod/mac/as.md) | 管理 Mac App Store |
| [x mac tidsudo](/mod/mac/tidsudo.md) | 管理指紋 (TouchID) 對 sudo 認證的支持 |
| [x mac systemsetup](/mod/mac/systemsetup.md) | 系統設置 (System Settings) |
| [x mac name](/mod/mac/name.md) | 管理設備的名稱 |
| [x mac lang](/mod/mac/lang.md) | 管理系統語言設置 |
| [x mac sandbox](/mod/mac/sandbox.md) | 沙盒, 對 macOS 的 sandbox-exec 進行封裝; 用户現在可以採用 `-0|-1|-3|-5|-9` 進行基本權限的設置, 並增刪權限. |
