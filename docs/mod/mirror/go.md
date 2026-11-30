---
url: /mod/mirror/go.md
---
# x mirror go

設置 go 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror go ls](#x-mirror-go-ls) | 列出當前可用的鏡像源 |
| [x mirror go current](#x-mirror-go-current) | 獲取當前的鏡像源的 url |
| [x mirror go set](#x-mirror-go-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror go unset](#x-mirror-go-unset) | 將下載源設置為默認的源。 |


### x mirror go ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror go ls
```

### x mirror go current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror go current
```

### x mirror go set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror go set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror go unset

將下載源設置為默認的源。


- **Usage**:

```sh
x mirror go unset
```