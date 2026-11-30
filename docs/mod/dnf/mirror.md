---
url: /mod/dnf/mirror.md
---
# x dnf mirror

設置 dnf 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dnf mirror ls](#x-dnf-mirror-ls) | 列出當前可用的鏡像源 |
| [x dnf mirror current](#x-dnf-mirror-current) | 獲取當前的鏡像源的 url |
| [x dnf mirror set](#x-dnf-mirror-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x dnf mirror unset](#x-dnf-mirror-unset) | 將下載源設置為默認的源。 |


### x dnf mirror ls

列出當前可用的鏡像源


- **Usage**:

```sh
x dnf mirror ls
```

### x dnf mirror current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x dnf mirror current
```

### x dnf mirror set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x dnf mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x dnf mirror unset

將下載源設置為默認的源。


- **Usage**:

```sh
x dnf mirror unset
```