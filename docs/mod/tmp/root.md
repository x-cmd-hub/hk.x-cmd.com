---
url: /mod/tmp/root.md
---
# x tmp root

臨時根目錄管理（默認 get）

## Usage

```sh
x tmp root [SUB_COMMAND] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 子命令（get, get_, set）<br>`get` &#124; `get_` &#124; `set` |
| `#2` | 路徑（僅 set 子命令需要） |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x tmp root get](#x-tmp-root-get) | 獲取當前臨時根目錄 |
| [x tmp root set](#x-tmp-root-set) | 設置臨時根目錄 |


### x tmp root get

獲取當前臨時根目錄


- **Usage**:

```sh
x tmp root get
```

### x tmp root set

設置臨時根目錄


- **Usage**:

```sh
x tmp root set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 新的臨時根目錄路徑 |
