---
url: /mod/mirror/pip.md
---
# x mirror pip

設置 pip 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror pip ls](#x-mirror-pip-ls) | 列出當前可用的鏡像源 |
| [x mirror pip set](#x-mirror-pip-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror pip current](#x-mirror-pip-current) | 獲取當前的鏡像源的 url |
| [x mirror pip unset](#x-mirror-pip-unset) | 將下載源設置為默認的源。 |


### x mirror pip ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror pip ls
```

### x mirror pip set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror pip set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror pip current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror pip current
```

### x mirror pip unset

將下載源設置為默認的源。


- **Usage**:

```sh
x mirror pip unset
```