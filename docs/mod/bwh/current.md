---
url: /mod/bwh/current.md
---
# x bwh current

查看或修改當前 VPS 配置。

## Examples

設置當前環境的 VEID。這將更改後續命令將影響的 VPS。

```sh
x bwh current set veid=<new_veid>
```

將當前 VPS 配置（配置文件路徑、配置文件名、VEID、API 密鑰和代理設置）打印到控制台。

```sh
x bwh current print
```

獲取當前 VPS 配置文件的路徑並將其賦值給變量 `x_`。

```sh
`x bwh current get_ config` or `x bwh current config_`
echo "$x_"

```

獲取當前選擇的 VPS 的 VEID。

```sh
x bwh current getor veid
```

設置當前 VPS 的 API 密鑰。

```sh
x bwh current import apikey:=<API KEY>
```

清除當前 VPS 配置變量。

```sh
x bwh current clear
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh current set](#x-bwh-current-set) | 設置當前 VPS 字段的值，用變量存放在當前環境，可以一次設置多個字段。 |
| [x bwh current ls](#x-bwh-current-ls) | 列出當前 VPS 所有的字段對應的值 |
| [x bwh current lsi](#x-bwh-current-lsi) | 列出當前 VPS 所有的字段以及對應的環境變量 |
| [x bwh current get](#x-bwh-current-get) | 獲取當前 VPS 對應字段的值，然後輸出到 stdout |
| [x bwh current get_](#x-bwh-current-get) | 獲取當前 VPS 對應配置文件字段的值，然後賦值給指定變量 `x_`。 |
| [x bwh current getor](#x-bwh-current-getor) | 獲取當前 VPS 對應字段的值，沒有的話取默認值，然後輸出到 stdout |
| [x bwh current print](#x-bwh-current-print) | 展現當前 VPS 的指定參數信息。 |
| [x bwh current import](#x-bwh-current-import) | 獲取當前 VPS 對應字段的值，然後賦值給對應的變量，可以一次賦值多個變量 |
| [x bwh current clear](#x-bwh-current-clear) | 清除指定 config yml 文件，空使用 default config |
| [x bwh current let](#x-bwh-current-let) | TODO |


### x bwh current set

設置當前 VPS 字段的值，用變量存放在當前環境，可以一次設置多個字段。


- **Usage**:

```sh
x bwh current set
```

### x bwh current ls

列出當前 VPS 所有的字段對應的值


- **Usage**:

```sh
x bwh current ls
```

### x bwh current lsi

列出當前 VPS 所有的字段以及對應的環境變量


- **Usage**:

```sh
x bwh current lsi
```

### x bwh current get

獲取當前 VPS 對應字段的值，然後輸出到 stdout


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x bwh current get veid](#x-bwh-current-get-veid) | 查看當前 VPS 的 VEID |
| [x bwh current get apikey](#x-bwh-current-get-apikey) | 查看當前 VPS 的 API Key |
| [x bwh current get config](#x-bwh-current-get-config) | 獲取當前 VPS 的配置文件的路徑 |
| [x bwh current get profile](#x-bwh-current-get-profile) | 查看當前 VPS 環境的配置文件 name 字段的值 |


### x bwh current get veid

查看當前 VPS 的 VEID


- **Usage**:

```sh
x bwh current get veid
```

### x bwh current get apikey

查看當前 VPS 的 API Key


- **Usage**:

```sh
x bwh current get apikey
```

### x bwh current get config

獲取當前 VPS 的配置文件的路徑


- **Usage**:

```sh
x bwh current get config
```

### x bwh current get profile

查看當前 VPS 環境的配置文件 name 字段的值


- **Usage**:

```sh
x bwh current get profile
```

### x bwh current get_

獲取當前 VPS 對應配置文件字段的值，然後賦值給指定變量 `x_`。


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x bwh current get_ config](#x-bwh-current-get-config) | 查看當前 VPS 的配置文件的路徑 |
| [x bwh current get_ profile](#x-bwh-current-get-profile) | 查看當前 VPS 環境的配置文件 name 字段的值 |
| [x bwh current get_ veid](#x-bwh-current-get-veid) | 查看當前 VPS 的 VEID |
| [x bwh current get_ apikey](#x-bwh-current-get-apikey) | 查看當前 VPS 的 API Key |


### x bwh current get_ config

查看當前 VPS 的配置文件的路徑


- **Usage**:

```sh
x bwh current get_ config
```

### x bwh current get_ profile

查看當前 VPS 環境的配置文件 name 字段的值


- **Usage**:

```sh
x bwh current get_ profile
```

### x bwh current get_ veid

查看當前 VPS 的 VEID


- **Usage**:

```sh
x bwh current get_ veid
```

### x bwh current get_ apikey

查看當前 VPS 的 API Key


- **Usage**:

```sh
x bwh current get_ apikey
```

### x bwh current getor

獲取當前 VPS 對應字段的值，沒有的話取默認值，然後輸出到 stdout


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x bwh current getor veid](#x-bwh-current-getor-veid) | 獲取當前 VPS 的 VEID 字段的值，然後輸出到 stdout |
| [x bwh current getor apikey](#x-bwh-current-getor-apikey) | 獲取當前 VPS 的 API Key 字段的值,然後輸出到 stdout |
| [x bwh current getor config](#x-bwh-current-getor-config) | 獲取當前 VPS 的配置文件的路徑,然後輸出到 stdout |
| [x bwh current getor profile](#x-bwh-current-getor-profile) | 獲取當前 VPS 環境的配置文件 name 字段的值,然後輸出到 stdout |


### x bwh current getor veid

獲取當前 VPS 的 VEID 字段的值，然後輸出到 stdout


- **Usage**:

```sh
x bwh current getor veid
```

### x bwh current getor apikey

獲取當前 VPS 的 API Key 字段的值,然後輸出到 stdout


- **Usage**:

```sh
x bwh current getor apikey
```

### x bwh current getor config

獲取當前 VPS 的配置文件的路徑,然後輸出到 stdout


- **Usage**:

```sh
x bwh current getor config
```

### x bwh current getor profile

獲取當前 VPS 環境的配置文件 name 字段的值,然後輸出到 stdout


- **Usage**:

```sh
x bwh current getor profile
```

### x bwh current print

展現當前 VPS 的指定參數信息。


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x bwh current print config](#x-bwh-current-print-config) | 展現當前 VPS 的配置信息文件 |
| [x bwh current print profile](#x-bwh-current-print-profile) | 展現當前 VPS 環境的配置文件 |
| [x bwh current print veid](#x-bwh-current-print-veid) | 展現當前 VPS 的 VEID |
| [x bwh current print apikey](#x-bwh-current-print-apikey) | 展現當前 VPS 的 API Key |
| [x bwh current print proxy](#x-bwh-current-print-proxy) | 展現當前 VPS 的代理信息 |


### x bwh current print config

展現當前 VPS 的配置信息文件


- **Usage**:

```sh
x bwh current print config
```

### x bwh current print profile

展現當前 VPS 環境的配置文件


- **Usage**:

```sh
x bwh current print profile
```

### x bwh current print veid

展現當前 VPS 的 VEID


- **Usage**:

```sh
x bwh current print veid
```

### x bwh current print apikey

展現當前 VPS 的 API Key


- **Usage**:

```sh
x bwh current print apikey
```

### x bwh current print proxy

展現當前 VPS 的代理信息


- **Usage**:

```sh
x bwh current print proxy
```

### x bwh current import

獲取當前 VPS 對應字段的值，然後賦值給對應的變量，可以一次賦值多個變量


- **Usage**:

```sh
x bwh current import
```

### x bwh current clear

清除指定 config yml 文件，空使用 default config


- **Usage**:

```sh
x bwh current clear
```

### x bwh current let

TODO


- **Usage**:

```sh
x bwh current let
```