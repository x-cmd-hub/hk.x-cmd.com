---
url: /mod/theme/feature.md
---
# x theme feature

管理當前主題的 feature 功能

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x theme feature use](#x-theme-feature-use) | 設置全局的主題 feature，如果不指定 terminal 環境，則更改的是默認 terminal 環境的值 |
| [x theme feature try](#x-theme-feature-try) | 設置當前 terminal 環境的主題 feature |
| [x theme feature reload](#x-theme-feature-reload) | 重新加載當前環境的 feature 配置 |
| [x theme feature cat](#x-theme-feature-cat) | 查看全局的 feature 配置文件 |
| [x theme feature get](#x-theme-feature-get) | 獲取當前環境中指定 feature 的值 |


### x theme feature use

設置全局的主題 feature，如果不指定 terminal 環境，則更改的是默認 terminal 環境的值



::: tip 自定義 symbol topic 時，symbol 的格式為 (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP 可以是任意單個字符
e.g. symbol --custom /$/$/%/
:::


- **Examples**:

設置全局的主題 feature 默認啓用 transient 功能

```sh
x theme feature use transient_enable always
```

設置全局的主題 feature 默認關閉 transient 功能

```sh
x theme feature use transient_enable never
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x theme feature use transient_enable](#x-theme-feature-use-transient-enable) | 啓動 transient 功能 |
| [x theme feature use transient_cwd](#x-theme-feature-use-transient-cwd) | 啓動 transient cwd 功能，不同目錄會有提示 |
| [x theme feature use transient_time](#x-theme-feature-use-transient-time) | 啓動 transient time 功能，將在 transient ps1 顯示時間 |
| [x theme feature use symbol](#x-theme-feature-use-symbol) | 選擇 symbol 特性 |
| [x theme feature use emoji](#x-theme-feature-use-emoji) | 選擇 emoji 特性 |
| [x theme feature use zshplugin](#x-theme-feature-use-zshplugin) | 加載默認的 zsh 插件 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature use exectime](#x-theme-feature-use-exectime) | 記錄命令的執行時間，只有部分主題支持改功能 |


### x theme feature use transient_enable

啓動 transient 功能


- **Usage**:

```sh
x theme feature use transient_enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_cwd

啓動 transient cwd 功能，不同目錄會有提示


- **Usage**:

```sh
x theme feature use transient_cwd <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use transient_time

啓動 transient time 功能，將在 transient ps1 顯示時間


- **Usage**:

```sh
x theme feature use transient_time <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use symbol

選擇 symbol 特性


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x theme feature use symbol --topic](#x-theme-feature-use-symbol-topic) | 選擇已有的 symbol topic |
| [x theme feature use symbol --custom](#x-theme-feature-use-symbol-custom) | 自定義 symbol topic |


### x theme feature use symbol --topic

選擇已有的 symbol topic


- **Usage**:

```sh
x theme feature use symbol --topic|-t <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | topic 名稱<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature use symbol --custom

自定義 symbol topic


- **Usage**:

```sh
x theme feature use symbol --custom|-c <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | symbol string |


### x theme feature use emoji

選擇 emoji 特性


- **Examples**:

使用 coffee emoji 用於當前主題

```sh
x theme feature try emoji ☕
```

使用 curl 獲取天氣 emoji 用於當前主題

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Usage**:

```sh
x theme feature use emoji [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 自定義 emoji<br>`undefined` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x theme feature use emoji --topic](#x-theme-feature-use-emoji-topic) | 選擇已有的 emoji topic |


### x theme feature use emoji --topic

選擇已有的 emoji topic


- **Usage**:

```sh
x theme feature use emoji --topic|-t <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | topic 名稱 |


### x theme feature use zshplugin

加載默認的 zsh 插件 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Usage**:

```sh
x theme feature use zshplugin <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature use exectime

記錄命令的執行時間，只有部分主題支持改功能


- **Usage**:

```sh
x theme feature use exectime <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try

設置當前 terminal 環境的主題 feature



::: tip 自定義 symbol topic 時，symbol 的格式為 (&lt;SEP&gt;&lt;root symbol&gt;&lt;SEP&gt;&lt;user symbol&gt;&lt;SEP&gt;&lt;workspace symbol&gt;&lt;SEP&gt;), SEP 可以是任意單個字符
e.g. symbol --custom /$/$/%/
:::


- **Examples**:

設置當前 terminal 環境的主題 feature 默認啓用 transient 功能

```sh
x theme feature try transient_enable always
```

設置當前 terminal 環境的主題 feature 默認關閉 transient 功能

```sh
x theme feature try transient_enable never
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x theme feature try transient_enable](#x-theme-feature-try-transient-enable) | 啓動 transient 功能 |
| [x theme feature try transient_cwd](#x-theme-feature-try-transient-cwd) | 啓動 transient cwd 功能，不同目錄會有提示 |
| [x theme feature try transient_time](#x-theme-feature-try-transient-time) | 啓動 transient time 功能，將在 transient ps1 顯示時間 |
| [x theme feature try symbol](#x-theme-feature-try-symbol) | 選擇 symbol 特性 |
| [x theme feature try emoji](#x-theme-feature-try-emoji) | 選擇 emoji 特性 |
| [x theme feature try zshplugin](#x-theme-feature-try-zshplugin) | 加載默認的 zsh 插件 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |
| [x theme feature try exectime](#x-theme-feature-try-exectime) | 記錄命令的執行時間，只有部分主題支持改功能 |


### x theme feature try transient_enable

啓動 transient 功能


- **Usage**:

```sh
x theme feature try transient_enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_cwd

啓動 transient cwd 功能，不同目錄會有提示


- **Usage**:

```sh
x theme feature try transient_cwd <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try transient_time

啓動 transient time 功能，將在 transient ps1 顯示時間


- **Usage**:

```sh
x theme feature try transient_time <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try symbol

選擇 symbol 特性


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x theme feature try symbol --topic](#x-theme-feature-try-symbol-topic) | 選擇已有的 symbol topic |
| [x theme feature try symbol --custom](#x-theme-feature-try-symbol-custom) | 自定義 symbol topic |


### x theme feature try symbol --topic

選擇已有的 symbol topic


- **Usage**:

```sh
x theme feature try symbol --topic|-t <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | topic 名稱<br>`byzantine` &#124; `sumer` &#124; `egypt` &#124; `china` &#124; `dao` ... |


### x theme feature try symbol --custom

自定義 symbol topic


- **Usage**:

```sh
x theme feature try symbol --custom|-c <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | symbol string |


### x theme feature try emoji

選擇 emoji 特性


- **Examples**:

使用 coffee emoji 用於當前主題

```sh
x theme feature try emoji ☕
```

使用 curl 獲取天氣 emoji 用於當前主題

```sh
x theme feature try emoji "$( curl -s "wttr.in/?format=%c" )"
```

- **Usage**:

```sh
x theme feature try emoji [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 自定義 emoji<br>`undefined` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x theme feature try emoji --topic](#x-theme-feature-try-emoji-topic) | 選擇已有的 emoji topic |


### x theme feature try emoji --topic

選擇已有的 emoji topic


- **Usage**:

```sh
x theme feature try emoji --topic|-t <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | topic 名稱 |


### x theme feature try zshplugin

加載默認的 zsh 插件 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Usage**:

```sh
x theme feature try zshplugin <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature try exectime

記錄命令的執行時間，只有部分主題支持改功能


- **Usage**:

```sh
x theme feature try exectime <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x theme feature reload

重新加載當前環境的 feature 配置


- **Usage**:

```sh
x theme feature reload
```

### x theme feature cat

查看全局的 feature 配置文件


- **Usage**:

```sh
x theme feature cat
```

### x theme feature get

獲取當前環境中指定 feature 的值


- **Usage**:

```sh
x theme feature get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 特性<br>`transient_enable` &#124; `transient_cwd` &#124; `transient_time` &#124; `symbol` &#124; `emoji` ... |
