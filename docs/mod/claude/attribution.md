---
url: /mod/claude/attribution.md
---
# x claude attribution

管理 AI 生成內容的署名配置

## Examples

設置默認的 AI 署名信息

```sh
x claude attr use
```

將默認署名設置為指定的 Co-Authored-By 消息

```sh
x claude attr use --msg "Co-Authored-By: deepseek <noreply@x-cmd.com>"
```

在全局環境中設置默認的 AI 署名信息

```sh
x claude attr use -g
```

顯示當前的署名配置

```sh
x claude attr cat
```

顯示全局環境中的署名配置

```sh
x claude attr cat -g
```

移除署名配置

```sh
x claude attr rm
```

移除全局環境中的署名配置

```sh
x claude attr rm -g
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x claude attribution use](#x-claude-attribution-use) | 設置提交署名信息 |
| [x claude attribution rm](#x-claude-attribution-rm) | 移除提交署名配置 |
| [x claude attribution cat](#x-claude-attribution-cat) | 顯示當前署名配置文件內容 |


### x claude attribution use

設置提交署名信息


- **Usage**:

```sh
x claude attribution|attr use|set [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--co`, `--co-author` |  | 指定共同作者名稱 |
| `--msg` |  |  |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-g`, `--global` | 在全局用户環境中設置署名 |


### x claude attribution rm

移除提交署名配置


- **Usage**:

```sh
x claude attribution|attr rm [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-g`, `--global` | 在全局用户環境中移除署名 |


### x claude attribution cat

顯示當前署名配置文件內容


- **Usage**:

```sh
x claude attribution|attr cat [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-g`, `--global` | 顯示全局用户環境中的署名配置 |
