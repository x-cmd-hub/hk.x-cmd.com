---
url: /mod/ollama.md
---
# x ollama

本地部署大型語言模型的開源框架 ollama 的命令列客户端工具

## Examples

交互式 UI 查看和下載遠程模型

```sh
x ollama la
```

查看本地已下載的模型

```sh
x ollama ls
```

把文件內容翻譯為中文 （使用 alias 的方式）

```sh
@o --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

基於 CentOS 的維基百科內容進行聊天

```sh
x wkp extract CentOS | @o
```

把文件內容翻譯為中文

```sh
x ollama chat request --file ./abstract.cn.md --file ./content.cn.md Translate to chinese
```

安裝 ollama

```sh
x ollama install
```

下載 mistral 模型

```sh
x ollama pull mistral
```
## 介紹

x ollama 模組是本地部署大型語言模型的開源框架 ollama 的命令列客户端工具，由 x-cmd 驅動，主要使用 posix shell, awk 和 curl 來實現。

## Usage

```sh
x ollama [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--help`, `-h` | ollama 幫助 |
| `--version`, `-v` | 顯示版本信息 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ollama init](/mod/ollama/init.md) | 使用交互模式初始化配置 |
| [x ollama --cfg](/mod/ollama/--cfg.md) | 配置選項 |
| [x ollama chat](/mod/ollama/chat.md) | 與模型對話 |
| [x ollama install](/mod/ollama/install.md) | 安裝 ollama |
| [x ollama uninstall](/mod/ollama/uninstall.md) | 卸載 ollama |
| [x ollama serve](/mod/ollama/serve.md) | 啓動 ollama |
| [x ollama create](/mod/ollama/create.md) | 從 Modelfile 創建模型 |
| [x ollama la](/mod/ollama/la.md) | 交互式 UI 查看和下載遠程模型 |
| [x ollama show](/mod/ollama/show.md) | 顯示模型信息 |
| [x ollama run](/mod/ollama/run.md) | 運行模型 |
| [x ollama pull](/mod/ollama/pull.md) | 從註冊表拉取模型 |
| [x ollama push](/mod/ollama/push.md) | 推送模型到註冊表 |
| [x ollama help](/mod/ollama/help.md) | 幫助 |
| [x ollama ls](/mod/ollama/ls.md) | 查看本地已下載的模型 |
| [x ollama cp](/mod/ollama/cp.md) | 複製模型 |
| [x ollama rm](/mod/ollama/rm.md) | 移除模型 |
