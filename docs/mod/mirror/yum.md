---
url: /mod/mirror/yum.md
---
# x mirror yum

設置 yum 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror yum ls](#x-mirror-yum-ls) | 列出當前可用的鏡像源 |
| [x mirror yum current](#x-mirror-yum-current) | 獲取當前的鏡像源的 url |
| [x mirror yum set](#x-mirror-yum-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror yum unset](#x-mirror-yum-unset) | 將下載源設置為默認的源。 |


### x mirror yum ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror yum ls
```

### x mirror yum current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror yum current
```

### x mirror yum set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror yum set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror yum unset

將下載源設置為默認的源。


- **Usage**:

```sh
x mirror yum unset
```