---
url: /mod/winget/mirror.md
---
# x winget mirror

管理 winget 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x winget mirror set](#x-winget-mirror-set) | 設置 winget 的鏡像源 |
| [x winget mirror unset](#x-winget-mirror-unset) | 取消設置的鏡像源 |
| [x winget mirror ls](#x-winget-mirror-ls) | 列出 winget 所有可用鏡像源 |
| [x winget mirror current](#x-winget-mirror-current) | 顯示 winget 當前鏡像源 |


### x winget mirror set

設置 winget 的鏡像源


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x winget mirror set ustc](#x-winget-mirror-set-ustc) | 設置 USTC 鏡像源，它將替換 “ustc” 源 |


### x winget mirror set ustc

設置 USTC 鏡像源，它將替換 “ustc” 源


- **Usage**:

```sh
x winget mirror set ustc
```

### x winget mirror unset

取消設置的鏡像源


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x winget mirror unset ustc](#x-winget-mirror-unset-ustc) | 重置 USTC 鏡像源 |
| [x winget mirror unset all](#x-winget-mirror-unset-all) | 強制重置所有鏡像源 |


### x winget mirror unset ustc

重置 USTC 鏡像源


- **Usage**:

```sh
x winget mirror unset ustc
```

### x winget mirror unset all

強制重置所有鏡像源


- **Usage**:

```sh
x winget mirror unset all
```

### x winget mirror ls

列出 winget 所有可用鏡像源


- **Usage**:

```sh
x winget mirror ls
```

### x winget mirror current

顯示 winget 當前鏡像源


- **Usage**:

```sh
x winget mirror current
```