---
url: /mod/elv.md
---
# x elv

elvish 是使用 Go 開發的新型 shell，適合希望在命令列中進行復雜數據處理和交互操作的用户。

本模組主要提供在 elvish 上調用 x-cmd 工具集的支持；並增加搜索 elv.sh 官網、免安裝直接使用、LLM 生成 elvish 命令等功能。

## Examples

向 elvish 環境引入 x-cmd 工具集（包含 x 命令、c 命令、@gpt、逗號命令等）

```sh
x elv --setup
```

搜索 elv.sh 網站中關於 alias 的內容，並以交互表格形式展示搜索結果

```sh
x elv : alias
```

啓動 elvish。若本地預先沒有安裝 elvish，則會自動通過 x-cmd pkg 體系安裝並使用 elvish（該過程不會影響您的環境變量或依賴）

```sh
x elv
```

## Usage

```sh
x elv [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `elvish` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x elv setup](#x-elv-setup) | 向 elvish 環境引入 x-cmd 工具集，默認 是 all |
| [x elv ddgo](#x-elv-ddgo) | 在 elv.sh 網站中搜索指定內容 |


### x elv setup

向 elvish 環境引入 x-cmd 工具集，默認 是 all


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x elv setup all](#x-elv-setup-all) | (默認) 一鍵引入 x-cmd 工具集到 elvish 環境（lib 目錄下引入 a.elv 和 x.elv 兩個文件），並修改 $HOME/.config/elvish/rc.elv 文件以引入 x-cmd 工具集 |
| [x elv setup mod](#x-elv-setup-mod) | 僅向 elvish 環境引入 x-cmd 的增強模組（lib 目錄下引入 a.elv 和 x.elv 兩個文件），但不自動在 rc.elv 引入（僅 lib 目錄下引入 a.elv 和 x.elv 兩個文件） |
| [x elv setup rc](#x-elv-setup-rc) | 僅修改 $HOME/.config/elvish/rc.elv 文件以引入 x-cmd 工具集（不會自動引入 lib 目錄下的 a.elv 和 x.elv 兩個文件） |


### x elv setup all

(默認) 一鍵引入 x-cmd 工具集到 elvish 環境（lib 目錄下引入 a.elv 和 x.elv 兩個文件），並修改 $HOME/.config/elvish/rc.elv 文件以引入 x-cmd 工具集


- **Usage**:

```sh
x elv setup|--setup all
```

### x elv setup mod

僅向 elvish 環境引入 x-cmd 的增強模組（lib 目錄下引入 a.elv 和 x.elv 兩個文件），但不自動在 rc.elv 引入（僅 lib 目錄下引入 a.elv 和 x.elv 兩個文件）


- **Usage**:

```sh
x elv setup|--setup mod
```

### x elv setup rc

僅修改 $HOME/.config/elvish/rc.elv 文件以引入 x-cmd 工具集（不會自動引入 lib 目錄下的 a.elv 和 x.elv 兩個文件）


- **Usage**:

```sh
x elv setup|--setup rc
```

### x elv ddgo

在 elv.sh 網站中搜索指定內容


- **Usage**:

```sh
x elv ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 內容 |
