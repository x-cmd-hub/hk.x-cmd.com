---
url: /mod/mirror/dnf.md
---
# x mirror dnf

設置 dnf 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror dnf ls](#x-mirror-dnf-ls) | 列出當前可用的鏡像源 |
| [x mirror dnf current](#x-mirror-dnf-current) | 獲取當前的鏡像源的 url |
| [x mirror dnf set](#x-mirror-dnf-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror dnf unset](#x-mirror-dnf-unset) | 將下載源設置為默認的源。 |


### x mirror dnf ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror dnf ls
```

### x mirror dnf current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror dnf current
```

### x mirror dnf set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror dnf set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror dnf unset

將下載源設置為默認的源。


- **Usage**:

```sh
x mirror dnf unset
```