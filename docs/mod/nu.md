---
url: /mod/nu.md
---
# x nu

nushell 是由 Rust 驅動的 shell，提供現代風格的用户界面，並且支持強大的數據處理功能。

本模組主要提供在 nushell 上調用 x-cmd 工具集的支持；並增加搜索 nushell.sh 官網、免安裝直接使用、LLM 生成 nushell 命令等功能。

## Examples

修改 'env.nu' 文件，向 nushell 環境引入 x-cmd 工具集（包含 x 命令、c 命令、@gpt、逗號命令等）

```sh
x nu --setup
```

搜索 nushell.sh 網站中關於 alias 的內容，並以交互表格形式展示搜索結果

```sh
x nu : alias
```

啓動 nushell。若本地預先沒有安裝 nushell，則會自動通過 x-cmd pkg 體系安裝並使用 nushell（該過程不會影響您的環境變量或依賴）

```sh
x nu
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x nu setup](#x-nu-setup) | 將 x-cmd 注入 nushell 環境 |
| [x nu ddgo](#x-nu-ddgo) | 使用 DuckDuckGo 在 nushell 網站搜索相關信息 |


### x nu setup

將 x-cmd 注入 nushell 環境


- **Usage**:

```sh
x nu setup|--setup
```

### x nu ddgo

使用 DuckDuckGo 在 nushell 網站搜索相關信息


- **Usage**:

```sh
x nu ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 內容 |
