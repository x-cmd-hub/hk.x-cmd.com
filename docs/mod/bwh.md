---
url: /mod/bwh.md
---
# x bwh

通過命令列管理您的 BandwagonHost VPS 服務器。
## 介紹



bwh 模組是由 x-cmd 團隊基於 BandwagonHost API 使用 Shell 與 AWK 封裝 BandwagonHost CLI 模組，旨在以輕便高效的方式管理 BandwagonHost 平台 的 VPS 服務器。



## 主要特點


- 作為 x-cmd 的模組之一，bwh 模組提供開箱即用的完整功能以及友好的命令列補全。
- bwh 模組在命令設計遵循 x-cmd CLI 的設計理念，從而保持與其它 x-cmd CLI 的使用一致性。
- 使用 x-cmd 的 TUI 體系，提供一致且易用的命令列交互界面。
- 對返回的信息進行篩選整合後，轉換成可讀性更好的呈現方式，提升用户體驗。

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh current](/mod/bwh/current.md) | 查看或修改當前 VPS 配置。 |
| [x bwh --cfg](/mod/bwh/--cfg.md) | 管理配置文件。 |
| [x bwh sshkey](/mod/bwh/sshkey.md) | 管理 VPS 的 SSH 密鑰。 |
| [x bwh iso](/mod/bwh/iso.md) | 管理 VPS 的 ISO 鏡像。 |
| [x bwh privateip](/mod/bwh/privateip.md) | 管理 VPS 的私有 IP 地址。 |
| [x bwh info](/mod/bwh/info.md) | 查看 VPS 的詳細信息。 |
| [x bwh start](/mod/bwh/start.md) | 啓動 VPS。 |
| [x bwh stop](/mod/bwh/stop.md) | 停止 VPS。 |
| [x bwh restart](/mod/bwh/restart.md) | 重啓 VPS。 |
| [x bwh kill](/mod/bwh/kill.md) | 強制停止無響應的 VPS。謹慎使用！ |
| [x bwh unsuspend](/mod/bwh/unsuspend.md) | 取消因違反策略而被暫停的 VPS 的暫停狀態。需要 `record_id`。 |
| [x bwh clonefromexternalserver](/mod/bwh/clonefromexternalserver.md) | 從外部來源克隆服務器。 |
| [x bwh sethostname](/mod/bwh/sethostname.md) | 設置 VPS 的新主機名。 |
| [x bwh setptr](/mod/bwh/setptr.md) | 為 VPS 的 IP 地址設置新的 PTR（反向 DNS）記錄。 |
| [x bwh resetrootpassword](/mod/bwh/resetrootpassword.md) | 生成並設置 VPS 的新 root 密碼。 |
| [x bwh reinstall](/mod/bwh/reinstall.md) | 重新安裝 VPS 的操作系統。 |
| [x bwh sh](/mod/bwh/sh.md) | 在 VPS 上執行 shell 命令或腳本。 |
| [x bwh snapshot](/mod/bwh/snapshot.md) | 管理 VPS 的快照。 |
| [x bwh backup](/mod/bwh/backup.md) | 管理 VPS 的備份。 |
| [x bwh migrate](/mod/bwh/migrate.md) | 將您的 VPS 遷移到其他位置。 |
| [x bwh policyviolation](/mod/bwh/policyviolation.md) | 管理策略違規。 |
