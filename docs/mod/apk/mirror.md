---
url: /mod/apk/mirror.md
---
# x apk mirror

設置 apk 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apk mirror ls](#x-apk-mirror-ls) | 列出當前可用的鏡像源 |
| [x apk mirror current](#x-apk-mirror-current) | 獲取當前的鏡像源的 url |
| [x apk mirror set](#x-apk-mirror-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x apk mirror unset](#x-apk-mirror-unset) | 將下載源設置為默認的源 |


### x apk mirror ls

列出當前可用的鏡像源


- **Usage**:

```sh
x apk mirror ls
```

### x apk mirror current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x apk mirror current
```

### x apk mirror set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x apk mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x apk mirror unset

將下載源設置為默認的源


- **Usage**:

```sh
x apk mirror unset
```