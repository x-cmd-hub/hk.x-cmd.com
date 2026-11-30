---
url: /mod/mirror/pacman.md
---
# x mirror pacman

設置 pacman 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror pacman ls](#x-mirror-pacman-ls) | 列出當前可用的鏡像源 |
| [x mirror pacman current](#x-mirror-pacman-current) | 獲取當前的鏡像源的 url |
| [x mirror pacman set](#x-mirror-pacman-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror pacman unset](#x-mirror-pacman-unset) | 復原鏡像配置 |


### x mirror pacman ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror pacman ls
```

### x mirror pacman current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror pacman current
```

### x mirror pacman set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror pacman set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror pacman unset

復原鏡像配置


- **Usage**:

```sh
x mirror pacman unset
```