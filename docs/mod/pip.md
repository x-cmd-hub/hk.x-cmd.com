---
url: /mod/pip.md
---
# x pip

增強型 pip 命令


::: info 繼承 'pip' 參數選項與指令
可查看 https://pip.pypa.io/en/stable/ 官網

可通過 `x pip help` 命令查看更多信息
:::


## Usage

```sh
x pip [SUB_COMMAND] <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `pip` 子命令或參數選項 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pip --nv](#x-pip-nv) | 使用交互式 UI 來選擇需要安裝的應用 |
| [x pip install](#x-pip-install) | 安裝軟件包 |
| [x pip audit](#x-pip-audit) | 掃描 Python 環境中是否存在已知漏洞的包 |


### x pip --nv

使用交互式 UI 來選擇需要安裝的應用


- **Usage**:

```sh
x pip --nv
```

### x pip install

安裝軟件包


- **Usage**:

```sh
x pip install <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 應用程序名 |


### x pip audit

掃描 Python 環境中是否存在已知漏洞的包


- **Usage**:

```sh
x pip audit
```