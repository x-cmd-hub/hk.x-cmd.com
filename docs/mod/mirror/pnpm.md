---
url: /mod/mirror/pnpm.md
---
# x mirror pnpm

設置 pnpm 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror pnpm ls](#x-mirror-pnpm-ls) | 列出當前可用的鏡像源 |
| [x mirror pnpm set](#x-mirror-pnpm-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror pnpm current](#x-mirror-pnpm-current) | 獲取當前的鏡像源的 url |
| [x mirror pnpm unset](#x-mirror-pnpm-unset) | 將下載源設置為默認的源。 |


### x mirror pnpm ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror pnpm ls
```

### x mirror pnpm set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror pnpm set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror pnpm current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror pnpm current
```

### x mirror pnpm unset

將下載源設置為默認的源。


- **Usage**:

```sh
x mirror pnpm unset
```