---
url: /mod/yum/mirror.md
---
# x yum mirror

設置 yum 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x yum mirror ls](#x-yum-mirror-ls) | 列出當前可用的鏡像源 |
| [x yum mirror current](#x-yum-mirror-current) | 獲取當前的鏡像源的 url |
| [x yum mirror set](#x-yum-mirror-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x yum mirror unset](#x-yum-mirror-unset) | 將下載源設置為默認的源。 |


### x yum mirror ls

列出當前可用的鏡像源


- **Usage**:

```sh
x yum mirror|--xmirror ls
```

### x yum mirror current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x yum mirror|--xmirror current
```

### x yum mirror set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x yum mirror|--xmirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x yum mirror unset

將下載源設置為默認的源。


- **Usage**:

```sh
x yum mirror|--xmirror unset
```