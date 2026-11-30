---
url: /mod/mirror/cargo.md
---
# x mirror cargo

設置 cargo 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror cargo ls](#x-mirror-cargo-ls) | 列出當前可用的鏡像源 |
| [x mirror cargo current](#x-mirror-cargo-current) | 獲取當前的鏡像源的 url |
| [x mirror cargo set](#x-mirror-cargo-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror cargo unset](#x-mirror-cargo-unset) | 將下載源設置為默認的源。 |


### x mirror cargo ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror cargo ls
```

### x mirror cargo current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror cargo current
```

### x mirror cargo set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror cargo set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror cargo unset

將下載源設置為默認的源。


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x mirror cargo unset ls](#x-mirror-cargo-unset-ls) | 列出當前可以回滾的配置 |


### x mirror cargo unset ls

列出當前可以回滾的配置


- **Usage**:

```sh
x mirror cargo unset ls
```