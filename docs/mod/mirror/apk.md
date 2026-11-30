---
url: /mod/mirror/apk.md
---
# x mirror apk

設置 apk 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror apk ls](#x-mirror-apk-ls) | 列出當前可用的鏡像源 |
| [x mirror apk current](#x-mirror-apk-current) | 獲取當前的鏡像源的 url |
| [x mirror apk set](#x-mirror-apk-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror apk unset](#x-mirror-apk-unset) | 將下載源設置為默認的源 |


### x mirror apk ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror apk ls
```

### x mirror apk current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror apk current
```

### x mirror apk set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror apk set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror apk unset

將下載源設置為默認的源


- **Usage**:

```sh
x mirror apk unset
```