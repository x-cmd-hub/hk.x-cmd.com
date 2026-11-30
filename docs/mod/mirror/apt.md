---
url: /mod/mirror/apt.md
---
# x mirror apt

設置 apt 的鏡像源

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror apt ls](#x-mirror-apt-ls) | 列出當前可用的鏡像源 |
| [x mirror apt current](#x-mirror-apt-current) | 獲取當前的鏡像源的 url |
| [x mirror apt set](#x-mirror-apt-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror apt unset](#x-mirror-apt-unset) | 復原鏡像配置 |


### x mirror apt ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror apt ls
```

### x mirror apt current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror apt current
```

### x mirror apt set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror apt set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror apt unset

復原鏡像配置


- **Usage**:

```sh
x mirror apt unset
```