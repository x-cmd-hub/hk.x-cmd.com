---
url: /mod/sudo.md
---
# x sudo

封裝 sudo/doas/su，在提升權限執行命令的同時，保持用户的 PATH 和環境變量

在特權進程中可用。


::: tip 回退順序：優先 sudo，不可用則嘗試 doas，最後回退到 su。
當 sudo 認證失敗時，會提示是否切換到 su 方式。
:::

::: tip su 與 sudo 的區別：su 通過 `su <user> -s /bin/sh <script>` 執行，
需要 root 密碼（而非當前用户密碼），且默認切到 root。

使用 --suuser 指定用户；不指定時默認 root。
:::

::: tip 為什麼用 x sudo 而非裸 sudo：例如你用 `x env use jq` 安裝了 jq 到 HOME 下，
`sudo jq` 會因 PATH 被重置而報 "command not found"。x sudo 保持 PATH，

`x sudo jq` 正常執行。任何裝在 HOME 下的軟件（node、python 等）同理。
:::


## Examples

以 root 權限編輯系統 hosts 文件

```sh
x sudo vim /etc/hosts
```

更新軟件包索引（自動選擇 sudo/doas/su）

```sh
x sudo apt update
```

使用 su 以指定用户身份運行

```sh
x sudo --suuser admin whoami
```

以 sudo 執行 x-cmd 命令（保持 PATH）

```sh
x sudo hostname set myhost
```

## Usage

```sh
x sudo <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 要以提升權限運行的命令和參數 |
