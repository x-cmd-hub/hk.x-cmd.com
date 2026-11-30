---
url: /mod/ohmyposh/feature.md
---
# x ohmyposh feature

管理當前主題的 feature 功能

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | 設置全局的主題 feature，如果不指定 terminal 環境，則更改的是默認 terminal 環境的值 |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | 查看全局的 feature 配置文件 |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | 獲取當前環境中指定 feature 的值 |


### x ohmyposh feature use

設置全局的主題 feature，如果不指定 terminal 環境，則更改的是默認 terminal 環境的值


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | 加載默認的 zsh 插件 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x ohmyposh feature use zshplugin

加載默認的 zsh 插件 (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Usage**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 策略<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

查看全局的 feature 配置文件


- **Usage**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

獲取當前環境中指定 feature 的值


- **Usage**:

```sh
x ohmyposh feature get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 特性<br>`zshplugin` |
