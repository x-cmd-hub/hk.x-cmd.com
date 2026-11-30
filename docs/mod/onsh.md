---
url: /mod/onsh.md
---
# x onsh

xonsh 是由 Python 驅動的 shell，能支持用户在命令列中混合使用 Python 和 shell 命令。

本模組主要提供在 xonsh 上調用 x-cmd 工具集的支持；並增加搜索 xon.sh 官網、免安裝直接使用、LLM 生成 xonsh 命令等功能。


::: tip 在 xonsh 裏，因為 `@<name>` 會被解釋為 annotation，所以在不提供參數時 ( 例如 `@gemini` )，xonsh 會等待被裝飾的函數。
用户可以輸入 `;` 來避免這個問題，如 `@gemini ;`
:::


## Examples

修改 $HOME/.xonshrc 文件，向 xonsh 環境引入 x-cmd 工具集（包含 x 命令、c 命令、@gpt、逗號命令等）

```sh
x onsh setup
```

搜索 xon.sh 網站中關於 alias 的內容，並以交互表格形式展示搜索結果

```sh
x onsh : alias
```

啓動 xonsh。若本地預先沒有安裝 xonsh，則會自動通過 x-cmd pkg 體系安裝並使用 xonsh（該過程不會影響您的環境變量或依賴）

```sh
x onsh
```

## Usage

```sh
x onsh [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `xonsh` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x onsh setup](#x-onsh-setup) | 修改 $HOME/.xonshrc 文件，向 xonsh 環境引入 x-cmd 工具集 |
| [x onsh ddgo](#x-onsh-ddgo) | 在 xon.sh 網站中搜索指定內容 |


### x onsh setup

修改 $HOME/.xonshrc 文件，向 xonsh 環境引入 x-cmd 工具集


- **Usage**:

```sh
x onsh setup|--setup
```

### x onsh ddgo

在 xon.sh 網站中搜索指定內容


- **Usage**:

```sh
x onsh ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 內容 |
