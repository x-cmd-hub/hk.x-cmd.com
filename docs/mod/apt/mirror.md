---
url: /mod/apt/mirror.md
---
# x apt mirror

設置 apt 的鏡像源

## Examples

設置 apt 鏡像源為清華大學鏡像源（TUNA）

```sh
x apt mirror set tuna
```

列出當前可用的鏡像源

```sh
x apt mirror ls
```

復原鏡像配置

```sh
x apt mirror unset
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x apt mirror ls](#x-apt-mirror-ls) | 列出當前可用的鏡像源 |
| [x apt mirror current](#x-apt-mirror-current) | 獲取當前的鏡像源的 url |
| [x apt mirror set](#x-apt-mirror-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x apt mirror unset](#x-apt-mirror-unset) | 復原鏡像配置 |


### x apt mirror ls

列出當前可用的鏡像源


- **Usage**:

```sh
x apt mirror ls
```

### x apt mirror current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x apt mirror current
```

### x apt mirror set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x apt mirror set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x apt mirror unset

復原鏡像配置


- **Usage**:

```sh
x apt mirror unset
```