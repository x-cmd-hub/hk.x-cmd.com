---
url: /mod/mirror/gem.md
---
# x mirror gem

設置 gem 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror gem ls](#x-mirror-gem-ls) | 列出當前可用的鏡像源 |
| [x mirror gem current](#x-mirror-gem-current) | 獲取當前的鏡像源的 url |
| [x mirror gem set](#x-mirror-gem-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror gem unset](#x-mirror-gem-unset) | 將下載源設置為默認的源。 |


### x mirror gem ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror gem ls
```

### x mirror gem current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror gem current
```

### x mirror gem set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror gem set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror gem unset

將下載源設置為默認的源。


- **Usage**:

```sh
x mirror gem unset
```