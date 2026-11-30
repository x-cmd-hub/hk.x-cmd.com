---
url: /mod/bwh/--cfg.md
---
# x bwh --cfg

管理配置文件。


::: warning
如果使用了 x bwh --cfg load 命令加載相關文件內容後，在當前終端環境則不能使用 x bwh --cfg cat 命令查看文件內容。
:::


## Examples

設置配置文件中配置項 veid 的值為 1234567，apikey 的值為 private_XXXXXXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXXXXXX
```

獲取文件名為 X 的 profile 文件中 veid 的值，然後輸出到 stdout

```sh
x bwh --cfg get --profile X veid
```

獲取config yml 文件對應字段的值，然後賦值給對應變量並輸出到 stdout

```sh
x bwh --cfg var veid=veid && echo $veid
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh --cfg init](#x-bwh-cfg-init) | 再次設定 VEID 和 API KEY 的值 |
| [x bwh --cfg load](#x-bwh-cfg-load) | 加載指定 config yml 文件生成對應前綴的變量，為空時使用默認 config |
| [x bwh --cfg unload](#x-bwh-cfg-unload) | 取消加載指定 config yml 文件生成對應前綴的變量 |
| [x bwh --cfg reload](#x-bwh-cfg-reload) | 重新加載指定 config yml 文件生成對應前綴的變量，為空時使用默認 config |
| [x bwh --cfg isloaded](#x-bwh-cfg-isloaded) | 判斷帶有指定變量前綴的變量是否已經加載 |
| [x bwh --cfg current](#x-bwh-cfg-current) | 查看當前的配置文件信息 |
| [x bwh --cfg rm](#x-bwh-cfg-rm) | 移除配置文件 |
| [x bwh --cfg cat](#x-bwh-cfg-cat) | 讀取並顯示配置文件 |
| [x bwh --cfg set](#x-bwh-cfg-set) | 設置配置文件中配置項 veid 和 apikey 對應的值 |
| [x bwh --cfg get](#x-bwh-cfg-get) | 獲取配置文件的配置信息 |
| [x bwh --cfg var](#x-bwh-cfg-var) | 設置配置文件的變量 |


### x bwh --cfg init

再次設定 VEID 和 API KEY 的值


- **Examples**:

再次設定 VEID 和 API KEY 的值

```sh
x bwh --cfg init <VEID> <API KEY>
```

- **Usage**:

```sh
x bwh --cfg init <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | veid |
| `#2` | apikey |


### x bwh --cfg load

加載指定 config yml 文件生成對應前綴的變量，為空時使用默認 config


- **Examples**:

加載指定 config yml 文件

```sh
x bwh --cfg load <config yml file>
```

- **Usage**:

```sh
x bwh --cfg load
```

### x bwh --cfg unload

取消加載指定 config yml 文件生成對應前綴的變量


- **Examples**:

取消加載指定 config yml 文件

```sh
x bwh --cfg unload <config yml file>
```

- **Usage**:

```sh
x bwh --cfg unload
```

### x bwh --cfg reload

重新加載指定 config yml 文件生成對應前綴的變量，為空時使用默認 config


- **Examples**:

重新加載指定 config yml 文件

```sh
x bwh --cfg reload <config yml file>
```

- **Usage**:

```sh
x bwh --cfg reload
```

### x bwh --cfg isloaded

判斷帶有指定變量前綴的變量是否已經加載


- **Usage**:

```sh
x bwh --cfg isloaded
```

### x bwh --cfg current

查看當前的配置文件信息


- **Usage**:

```sh
x bwh --cfg current
```

### x bwh --cfg rm

移除配置文件


- **Examples**:

移除名稱為 test 配置文件信息

```sh
x bwh --cfg rm --profile test
```

- **Usage**:

```sh
x bwh --cfg rm <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg cat

讀取並顯示配置文件


- **Examples**:

讀取並顯示配置文件名稱為 demo_config.yml 的內容

```sh
x bwh --cfg cat --config demo_config.yml
```

- **Usage**:

```sh
x bwh --cfg cat
```

### x bwh --cfg set

設置配置文件中配置項 veid 和 apikey 對應的值


- **Examples**:

設置配置文件中配置項 veid 的值為 1234567 和 apikey 的值為 private_XXXX

```sh
x bwh --cfg set veid=1234567 apikey=private_XXXX
```

- **Usage**:

```sh
x bwh --cfg set <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg get

獲取配置文件的配置信息


- **Examples**:

獲取配置文件名稱為 test 的 veid 的值

```sh
x bwh --cfg get --profile test veid
```

- **Usage**:

```sh
x bwh --cfg get <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` |  |


### x bwh --cfg var

設置配置文件的變量


- **Examples**:

設置配置文件 veid 變量的值為 veid 的值並打印到標準輸出 veid 的值

```sh
x bwh --cfg var veid=veid && echo $veid
```

- **Usage**:

```sh
x bwh --cfg var <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` |  |
