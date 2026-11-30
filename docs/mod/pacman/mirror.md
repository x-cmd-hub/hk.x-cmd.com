---
url: /mod/pacman/mirror.md
---
# x pacman mirror

顯示或更改 pacman 當前使用的鏡像

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x pacman mirror ls](#x-pacman-mirror-ls) | 列出當前可用的鏡像源 |
| [x pacman mirror current](#x-pacman-mirror-current) | 獲取當前的鏡像源的 url |
| [x pacman mirror set](#x-pacman-mirror-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x pacman mirror unset](#x-pacman-mirror-unset) | 復原鏡像配置 |


### x pacman mirror ls

列出當前可用的鏡像源


- **Usage**:

```sh
x pacman mirror ls
```

### x pacman mirror current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x pacman mirror current
```

### x pacman mirror set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x pacman mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x pacman mirror unset

復原鏡像配置


- **Usage**:

```sh
x pacman mirror unset
```