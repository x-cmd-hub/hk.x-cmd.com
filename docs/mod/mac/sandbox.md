---
url: /mod/mac/sandbox.md
---
# x mac sandbox

沙盒, 對 macOS 的 sandbox-exec 進行封裝; 用户現在可以採用 `-0|-1|-3|-5|-9` 進行基本權限的設置, 並增刪權限.

## Examples

打開 claudecode，但禁止訪問 "$HOME/.bitcoin"、 "$HOME/.ssh"、 "$HOME/Library"

```sh
x mac sb -9 -d "$HOME/.bitcoin" -d "$HOME/.ssh" -d "$HOME/Library"  claude
```

規則集 9 默認允許所有權限。要阻止 curl 訪問, 您需要指定 --no-net

```sh
x mac sb -9 --no-net curl --head https://x-cmd.com || echo "Successfully stop curl from Internet"
```

規則集 0 默認拒絕所有權限。要運行像 /bin/echo 這樣的命令，您需要指定 --init 併為文件 /bin/echo 執行權限

```sh
x mac sb -0 --init -a x:/bin/echo /bin/echo hi
```

規則集 1 提供了訪問系統 bin 文件夾和運行基本命令（如 echo）的默認權限

```sh
x mac sb -1 /bin/echo hi
```

規則集 3 提供了運行非交互式命令列工具（如 ls）的默認權限

```sh
x mac sb -3 bash -c 'ls ~' || echo "Failed to run ls because premission of home directory is not granted"
```

規則集 3 提供了運行非交互式命令列工具（如 ls）的基本運行權限, 但用户仍需要對目錄進行授權

```sh
x mac sb -3 -a ~ bash -c 'ls ~'
```

規則集 5 提供了運行交互式 CLI 應用程序（如 bash）的默認權限

```sh
x mac sb -5 bash
```

規則集 5 提供了運行終端應用程序（如 `x-cmd ls`）的默認權限

```sh
x mac sb -5 x-cmd ls
```

拒絕寫入 /tmp 目錄。命令 `touch /tmp/test.txt` 應該失敗。

```sh
x mac sb -0 -d w:/tmp touch /tmp/test.txt && echo "Failed to create file" || echo "Successfully denied write access"
```

允許讀取特定文件 `/etc/hosts`。命令 `cat /etc/hosts` 應該成功。

```sh
x mac sb -0 -a r:/etc/hosts cat /etc/hosts
```

拒絕所有對 `/tmp` 的文件系統訪問。命令 `ls /tmp` 應該失敗。

```sh
x mac sb -0 -d /tmp ls /tmp
```

## Usage

```sh
x mac sandbox|sb [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--wd`, `--workdir` |  | 允許訪問指定的工作目錄 |
| `--wf`, `--workfile` |  | 允許訪問指定的工作文件 |
| `--trace` |  | 打印調試信息到指定文件 |
| `-c`, `--code` |  | 添加自定義沙盒規則代碼 |
| `-q` |  | 快速添加沙盒規則代碼（簡寫形式） |
| `-a` |  | 允許對文件或路徑進行操作。格式：`[rwx]:路徑`。`r`讀, `w`寫, `x`執行。`p`文件或子目錄(默認)。例如：`r:/path/to/file` (讀文件), `w:/path/to/dir` (寫目錄), `x:/bin/bash` (執行), `d:/tmp` (目錄及子目錄), `f:/etc/hosts` (特定文件) |
| `-d` |  | 拒絕對文件或路徑進行操作。格式同 -a |
| `-F` |  | 拒絕訪問指定路徑的文件系統 (x-denyfs) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--dryrun` | 僅打印生成的沙盒配置文件，不執行命令 |
| `--pp`, `--print-policy` | 打印生成的沙盒策略 |
| `-9` | 默認允許所有操作 (allow default), 用户可以減少權限以防止意外錯誤或保護隱私信息泄露; 用户可以藉此採用黑名單的思路來構建安全沙盒 |
| `-1` | 使用規則集 1 (x-ruleset-1)，提供訪問系統 bin 文件夾和運行基本命令的權限 |
| `-3` | 使用規則集 3 (x-ruleset-3)，提供運行非交互式命令列工具的權限 |
| `-5` | 使用規則集 5 (x-ruleset-5)，提供運行交互式 CLI 應用程序的權限 |
| `-8` | 使用規則集 8 (x-ruleset-8)，提供訪問粘貼板的權限 |
| `--init` | 允許初始化操作 (x-init) |
| `--all` | 允許所有目錄文件系統訪問 (x-allow-rwx "/") |
| `--allrx` | 允許讀與執行權限 (x-allow-allrx) |
| `--tty` | 允許 TTY 訪問 (x-allow-tty) |
| `--no-tty` | 拒絕 TTY 訪問 (x-deny-tty) |
| `--homebin` | 允許訪問用户的 home bin 目錄 |
| `--sysbin` | 允許訪問系統 bin 目錄 |
| `--home` | 允許訪問用户的 home 目錄 |
| `--no-home` | 禁止訪問用户的 home 目錄 |
| `--pwd` | 允許訪問當前工作目錄 |
| `--no-pwd` | 禁止訪問當前工作目錄 |
| `--ws` | 允許訪問工作區目錄 (最近的帶有 .x-cmd 的目錄) |
| `--no-ws` | 禁止訪問工作區目錄 (最近的帶有 .x-cmd 的目錄) |
| `--fork` | 允許 fork 進程 (x-allow-fork) |
| `--no-fork` | 拒絕 fork 進程 (x-deny-fork) |
| `--net` | 允許網絡訪問 (x-allow-net) |
| `--no-net` | 拒絕網絡訪問 (x-deny-net) |
| `--e` | 允許文件存在性檢查 (x-allow-file-existence-check) |
| `--no-e` | 拒絕文件存在性檢查 (x-deny-file-existence-check) |
| `--ioctl` | 允許 ioctl 操作 (x-allow-ioctl) |
| `--no-ioctl` | 拒絕 ioctl 操作 (x-deny-ioctl) |
| `--pb` | 允許粘貼板訪問 (x-allow-pb) |
| `--no-pb` | 拒絕粘貼板訪問 (x-deny-pb) |
| `--root` | 允許根目錄文件系統訪問 (x-allow-rwx "/") |
| `--no-root` | 拒絕根目錄文件系統訪問 (x-denyfs "/") |
