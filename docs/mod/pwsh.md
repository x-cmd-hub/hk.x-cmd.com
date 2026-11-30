---
url: /mod/pwsh.md
---
# x pwsh

在 WSL2 或 Git Bash 終端中調用 PowerShell，提供系統管理、進程管理、磁盤管理等一站式 Windows 管理能力

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pwsh --repl](#x-pwsh-repl) | 進入 PowerShell 交互模式 |
| [x pwsh computer](#x-pwsh-computer) | 更改計算機狀態 |
| [x pwsh disk](#x-pwsh-disk) | 磁盤管理 |
| [x pwsh ip](#x-pwsh-ip) | IP 地址管理 |
| [x pwsh log](#x-pwsh-log) | 系統日誌管理 |
| [x pwsh perf](#x-pwsh-perf) | 性能管理 |
| [x pwsh part](#x-pwsh-part) | 磁盤分區管理 |
| [x pwsh path](#x-pwsh-path) | 系統路徑管理 |
| [x pwsh ps](#x-pwsh-ps) | 系統進程管理 |
| [x pwsh service](#x-pwsh-service) | 系統後台服務管理 |
| [x pwsh kill](#x-pwsh-kill) | 停止一個或多個正在運行的進程 |
| [x pwsh lsof](#x-pwsh-lsof) | 獲取計算機信息 |
| [x pwsh admin](#x-pwsh-admin) | 使用管理員身份 |
| [x pwsh setup](#x-pwsh-setup) | 將 x-cmd 注入 PowerShell 環境，只能在 Git Bash 環境中使用 |


### x pwsh --repl

進入 PowerShell 交互模式


- **Usage**:

```sh
x pwsh --repl
```

### x pwsh computer

更改計算機狀態


- **Usage**:

```sh
x pwsh computer
```

### x pwsh disk

磁盤管理


- **Usage**:

```sh
x pwsh disk
```

### x pwsh ip

IP 地址管理


- **Usage**:

```sh
x pwsh ip [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-c`, `--csv` | 以 CSV 數據格式顯示 IP 地址數據信息 |
| `-j`, `--json` | 以 JSON 數據格式顯示 IP 地址數據信息 |
| `-l`, `--list` | 以列表形式顯示 IP 地址數據信息 |


### x pwsh log

系統日誌管理


- **Usage**:

```sh
x pwsh log
```

### x pwsh perf

性能管理


- **Usage**:

```sh
x pwsh perf
```

### x pwsh part

磁盤分區管理


- **Usage**:

```sh
x pwsh part
```

### x pwsh path

系統路徑管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x pwsh path import](#x-pwsh-path-import) | 導入 WSL2 子系統路徑信息 |
| [x pwsh path ls](#x-pwsh-path-ls) | 列舉系統路徑信息 |
| [x pwsh path gitbash](#x-pwsh-path-gitbash) | 獲取 Git Bash 的 bash.exe 路徑 |


### x pwsh path import

導入 WSL2 子系統路徑信息


- **Usage**:

```sh
x pwsh path import|import2wsl
```

### x pwsh path ls

列舉系統路徑信息


- **Usage**:

```sh
x pwsh path ls
```

### x pwsh path gitbash

獲取 Git Bash 的 bash.exe 路徑


- **Usage**:

```sh
x pwsh path gitbash [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--unix` | 以 Unix 樣式輸出路徑 |
| `--windows` | 以 Windows 樣式輸出路徑（默認） |


### x pwsh ps

系統進程管理


- **Usage**:

```sh
x pwsh ps
```

### x pwsh service

系統後台服務管理


- **Usage**:

```sh
x pwsh service
```

### x pwsh kill

停止一個或多個正在運行的進程


- **Usage**:

```sh
x pwsh kill
```

### x pwsh lsof

獲取計算機信息


- **Usage**:

```sh
x pwsh lsof
```

### x pwsh admin

使用管理員身份


- **Usage**:

```sh
x pwsh admin
```

### x pwsh setup

將 x-cmd 注入 PowerShell 環境，只能在 Git Bash 環境中使用


- **Usage**:

```sh
x pwsh setup|--setup
```