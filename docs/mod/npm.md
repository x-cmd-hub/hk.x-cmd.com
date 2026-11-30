---
url: /mod/npm.md
---
# x npm

Node 包管理器


::: info 繼承 'npm' 子命令，選項參數與指令
可查看 https://docs.npmjs.com 官網瞭解

可通過 `x npm help` 命令查看更多信息
:::


## Usage

```sh
x npm [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `npm` 命令和參數 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x npm ddgo](#x-npm-ddgo) | DuckDuckGo 搜索 npm 相關的信息 |
| [x npm ddgoai](#x-npm-ddgoai) | 使用 DuckDuckGo 和 AI 模組總結 npm 的相關內容列表 |
| [x npm install](#x-npm-install) | 安裝 npm 包及其依賴 |


### x npm ddgo

DuckDuckGo 搜索 npm 相關的信息


- **Examples**:

DuckDuckGo 搜索生成 changelog 的 npm 軟件包相關內容

```sh
x npm : gen changelong package
```

- **Usage**:

```sh
x npm ddgo|: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 搜索詞 |


### x npm ddgoai

使用 DuckDuckGo 和 AI 模組總結 npm 的相關內容列表


- **Examples**:

使用 ddgo 與 ai 模組總結關於 npm 的 git hooks 工具內容列表

```sh
x npm :: git hooks tool
```

- **Usage**:

```sh
x npm ddgoai|:: <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標關鍵詞 |


### x npm install

安裝 npm 包及其依賴


- **Usage**:

```sh
x npm install|i [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--nv` | 開啓 npm 依賴交互選擇 |
