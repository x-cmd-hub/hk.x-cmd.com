---
url: /mod/advise/autoload.md
---
# x advise autoload

管理自動加載 x-cmd 命令補全的模式


::: tip auto: 自動加載（默認）。在加載 'x-cmd/advise' 和 'bash/zsh-completion' 之前，會檢測當前環境是否已加載 'bash/zsh-completion' 和 'carapace'，避免被 'x-cmd' 補全功能覆蓋；
all: 全部加載，加載 'x-cmd' 相關的命令補全，以及 'x-cmd/advise' 和 'bash/zsh-completion' 的命令補全；

x: 僅加載 'x-cmd' 相關命令的補全，不加載 'x-cmd/advise' 和 'bash/zsh-completion' 的命令補全；

never: 禁用所有 'x-cmd' 的命令補全功能。
:::


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x advise autoload get](#x-advise-autoload-get) | 獲取當前命令補全自動加載的模式, (默認為 auto) |
| [x advise autoload set](#x-advise-autoload-set) | 設置當前命令補全自動加載的模式 |


### x advise autoload get

獲取當前命令補全自動加載的模式, (默認為 auto)


- **Usage**:

```sh
x advise autoload get
```

### x advise autoload set

設置當前命令補全自動加載的模式


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise autoload set auto](#x-advise-autoload-set-auto) | 自動加載（默認）。在加載 'x-cmd/advise' 和 'bash/zsh-completion' 之前，會檢測當前環境是否已加載 'bash/zsh-completion' 和 'carapace'，避免被 'x-cmd' 補全功能覆蓋 |
| [x advise autoload set all](#x-advise-autoload-set-all) | 全部加載，加載 'x-cmd' 相關的命令補全，以及 'x-cmd/advise' 和 'bash/zsh-completion' 的命令補全 |
| [x advise autoload set x](#x-advise-autoload-set-x) | 僅加載 'x-cmd' 相關命令的補全，不加載 'x-cmd/advise' 和 'bash/zsh-completion' 的命令補全 |
| [x advise autoload set never](#x-advise-autoload-set-never) | 禁用所有 'x-cmd' 的命令補全功能 |


### x advise autoload set auto

自動加載（默認）。在加載 'x-cmd/advise' 和 'bash/zsh-completion' 之前，會檢測當前環境是否已加載 'bash/zsh-completion' 和 'carapace'，避免被 'x-cmd' 補全功能覆蓋


- **Usage**:

```sh
x advise autoload set auto
```

### x advise autoload set all

全部加載，加載 'x-cmd' 相關的命令補全，以及 'x-cmd/advise' 和 'bash/zsh-completion' 的命令補全


- **Usage**:

```sh
x advise autoload set all
```

### x advise autoload set x

僅加載 'x-cmd' 相關命令的補全，不加載 'x-cmd/advise' 和 'bash/zsh-completion' 的命令補全


- **Usage**:

```sh
x advise autoload set x
```

### x advise autoload set never

禁用所有 'x-cmd' 的命令補全功能


- **Usage**:

```sh
x advise autoload set never
```