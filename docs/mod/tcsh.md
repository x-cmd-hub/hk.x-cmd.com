---
url: /mod/tcsh.md
---
# x tcsh

tcsh 具有可編程命令列 completion、命令列編輯和一些其他功能的 C shell。

本模組主要提供在 tcsh 上調用 x-cmd 工具集的支持；並增加 @gpt 與 chatgpt 聊天、LLM 生成 tcsh 命令等功能。

## Examples

修改 $HOME/.tcshrc 文件，向 tcsh 環境引入 x-cmd 工具集（包含 x 命令、c 命令、@gpt、逗號命令等）

```sh
x tcsh setup
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tcsh setup](#x-tcsh-setup) | 將 x-cmd 注入 tcsh 環境 |


### x tcsh setup

將 x-cmd 注入 tcsh 環境


- **Usage**:

```sh
x tcsh setup|--setup
```