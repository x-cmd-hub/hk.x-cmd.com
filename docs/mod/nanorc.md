---
url: /mod/nanorc.md
---
# x nanorc

一鍵配置 nano 語法高亮（支持 126 種文件類型）與推薦設置，可快速啓用、更新或移除


::: tip 命令別名以便快速輸入:
- `x nanorc teardown` -&gt; `x nanorc tdown`
- `x nanorc status` -&gt; `x nanorc cat`
:::


## Examples

設置帶語法高亮的 nano 編輯器

```sh
x nanorc setup
```

移除 nano 配置

```sh
x nanorc tdown
```

列出已安裝的語法文件

```sh
x nanorc ls
```

更新語法文件到最新版

```sh
x nanorc update
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x nanorc setup](#x-nanorc-setup) | 設置 nano 語法高亮和配置 |
| [x nanorc tdown](#x-nanorc-tdown) | 移除 nano 配置和語法高亮文件 |
| [x nanorc update](#x-nanorc-update) | 更新 nano 語法高亮文件到最新版本 |
| [x nanorc ls](#x-nanorc-ls) | 列出已安裝的 nano 語法高亮文件 |
| [x nanorc status](#x-nanorc-status) | 顯示 nano 配置狀態和內容 |


### x nanorc setup

設置 nano 語法高亮和配置


- **Examples**:

下載並配置 nano 語法高亮文件

```sh
x nanorc setup
```

- **Usage**:

```sh
x nanorc setup
```

### x nanorc tdown

移除 nano 配置和語法高亮文件


- **Examples**:

清理所有由 setup 安裝的 nano 配置文件

```sh
x nanorc tdown
```

- **Usage**:

```sh
x nanorc tdown|teardown
```

### x nanorc update

更新 nano 語法高亮文件到最新版本


- **Examples**:

下載最新的語法高亮文件

```sh
x nanorc update
```

- **Usage**:

```sh
x nanorc update
```

### x nanorc ls

列出已安裝的 nano 語法高亮文件


- **Examples**:

顯示所有已安裝的 nanorc 文件

```sh
x nanorc ls
```

- **Usage**:

```sh
x nanorc ls
```

### x nanorc status

顯示 nano 配置狀態和內容


- **Examples**:

顯示 ~/.nanorc 狀態及是否啓用了 x-cmd 風格

```sh
x nanorc status
```

- **Usage**:

```sh
x nanorc status
```