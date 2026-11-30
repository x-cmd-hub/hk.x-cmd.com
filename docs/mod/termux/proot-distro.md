---
url: /mod/termux/proot-distro.md
---
# x termux proot-distro

基於 proot 的發行版管理工具，支持一鍵安裝和啓動 Ubuntu、Debian 等 Linux 發行版。

## Examples

查看支持的發行版

```sh
x termux pd ls
```

安裝 Ubuntu 發行版

```sh
x termux pd install ubuntu
```

啓動 Ubuntu 發行版

```sh
x termux pd run ubuntu
```

登錄 Ubuntu 發行版

```sh
x termux pd login ubuntu
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux proot-distro cnpatch](#x-termux-proot-distro-cnpatch) | 我們將創建一個新的 proot-distro 代碼庫，這是對原 termux-proot-distro 的修改版本.

我們使用 aria2 替代 curl 確保可以斷點續傳(併發度控制為 2), 對於中國大陸用户, 部分 github 地址會自動轉換為 Codeberg 地址.

因此用户不需要手動通過 mirror 設置鏡像源.

由於下載會 proot-distro 會檢測鏡像的 hashsum, 以此來保障安全性.

這個命令仍處於實驗階段. |
| [x termux proot-distro install](#x-termux-proot-distro-install) | 安裝指定的發行版。與 proot-distro 的 install 子命令類似，但如果用户執行 x termux patchcn 子命令, 將會執行新的 termux-proot-distro 來進行加速. |
| [x termux proot-distro run](#x-termux-proot-distro-run) | 在指定的發行版中運行命令。類似於 `x termux pg login`，但會自動下載並安裝發行版.

後面會加入更多類似 docker run 的功能.

與 login 類似，創建 proot 容器需要一些時間，如果 Android 設備對 Termux App 有電源優化，可能會導致創建時間波動（我的設備從 2 秒到 10 秒不等，但關閉電源優化後穩定在 2 秒）。 |
| [x termux proot-distro prep](#x-termux-proot-distro-prep) | 準備 proot-distro 運行環境， 一般不需要手動調用.

實現是通過 pkg 來安裝 proot 和 proot-distro, run 子命令內部會自動按需調用. |
| [x termux proot-distro help](#x-termux-proot-distro-help) | 顯示幫助信息 |
| [x termux proot-distro backup](#x-termux-proot-distro-backup) | 備份指定的發行版 |
| [x termux proot-distro list](#x-termux-proot-distro-list) | 列出支持的發行版及其安裝狀態 |
| [x termux proot-distro login](#x-termux-proot-distro-login) | 啓動指定發行版的登錄 shell |
| [x termux proot-distro remove](#x-termux-proot-distro-remove) | 刪除指定的發行版。警告：此命令會銷燬數據！ |
| [x termux proot-distro rename](#x-termux-proot-distro-rename) | 重命名已安裝的發行版。 |
| [x termux proot-distro reset](#x-termux-proot-distro-reset) | 從頭重新安裝指定發行版。警告：此命令會銷燬數據！ |
| [x termux proot-distro restore](#x-termux-proot-distro-restore) | 恢復指定的發行版。警告：此命令會銷燬數據！ |
| [x termux proot-distro clear-cache](#x-termux-proot-distro-clear-cache) | 清除已下載文件的緩存 |
| [x termux proot-distro copy](#x-termux-proot-distro-copy) | 從發行版複製文件或向其複製文件 |
| [x termux proot-distro rootfs](#x-termux-proot-distro-rootfs) | 打印存儲發行版的根目錄。 |
| [x termux proot-distro cd](#x-termux-proot-distro-cd) | 進入指定發行版的根目錄。 |


### x termux proot-distro cnpatch

我們將創建一個新的 proot-distro 代碼庫，這是對原 termux-proot-distro 的修改版本.

我們使用 aria2 替代 curl 確保可以斷點續傳(併發度控制為 2), 對於中國大陸用户, 部分 github 地址會自動轉換為 Codeberg 地址.

因此用户不需要手動通過 mirror 設置鏡像源.

由於下載會 proot-distro 會檢測鏡像的 hashsum, 以此來保障安全性.

這個命令仍處於實驗階段.


- **Usage**:

```sh
x termux proot-distro|pd cnpatch
```

### x termux proot-distro install

安裝指定的發行版。與 proot-distro 的 install 子命令類似，但如果用户執行 x termux patchcn 子命令, 將會執行新的 termux-proot-distro 來進行加速.


- **Usage**:

```sh
x termux proot-distro|pd install|i
```

### x termux proot-distro run

在指定的發行版中運行命令。類似於 `x termux pg login`，但會自動下載並安裝發行版.

後面會加入更多類似 docker run 的功能.

與 login 類似，創建 proot 容器需要一些時間，如果 Android 設備對 Termux App 有電源優化，可能會導致創建時間波動（我的設備從 2 秒到 10 秒不等，但關閉電源優化後穩定在 2 秒）。


- **Examples**:

在 Debian 發行版中運行 ls /bin

```sh
x termux pd run debian ls /bin
```

在 Alpine 發行版中運行 sh

```sh
x termux pd run alpine sh
```

- **Usage**:

```sh
x termux proot-distro|pd run
```

### x termux proot-distro prep

準備 proot-distro 運行環境， 一般不需要手動調用.

實現是通過 pkg 來安裝 proot 和 proot-distro, run 子命令內部會自動按需調用.


- **Usage**:

```sh
x termux proot-distro|pd prep
```

### x termux proot-distro help

顯示幫助信息


- **Usage**:

```sh
x termux proot-distro|pd help
```

### x termux proot-distro backup

備份指定的發行版


- **Usage**:

```sh
x termux proot-distro|pd backup
```

### x termux proot-distro list

列出支持的發行版及其安裝狀態


- **Usage**:

```sh
x termux proot-distro|pd list|ls
```

### x termux proot-distro login

啓動指定發行版的登錄 shell


- **Usage**:

```sh
x termux proot-distro|pd login|l
```

### x termux proot-distro remove

刪除指定的發行版。警告：此命令會銷燬數據！


- **Usage**:

```sh
x termux proot-distro|pd remove|rm
```

### x termux proot-distro rename

重命名已安裝的發行版。


- **Usage**:

```sh
x termux proot-distro|pd rename
```

### x termux proot-distro reset

從頭重新安裝指定發行版。警告：此命令會銷燬數據！


- **Usage**:

```sh
x termux proot-distro|pd reset
```

### x termux proot-distro restore

恢復指定的發行版。警告：此命令會銷燬數據！


- **Usage**:

```sh
x termux proot-distro|pd restore
```

### x termux proot-distro clear-cache

清除已下載文件的緩存


- **Usage**:

```sh
x termux proot-distro|pd clear-cache|clear
```

### x termux proot-distro copy

從發行版複製文件或向其複製文件


- **Usage**:

```sh
x termux proot-distro|pd copy|cp
```

### x termux proot-distro rootfs

打印存儲發行版的根目錄。


- **Usage**:

```sh
x termux proot-distro|pd rootfs
```

### x termux proot-distro cd

進入指定發行版的根目錄。


- **Usage**:

```sh
x termux proot-distro|pd cd
```