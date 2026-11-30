---
url: /mod/mirror/npm.md
---
# x mirror npm

設置 npm 的鏡像源

## Examples

列出可用的 npm 鏡像源

```sh
x mirror npm ls
```

獲取 npm 當前使用的鏡像源 url

```sh
x mirror npm current
```

設置 npm 使用阿里雲鏡像源

```sh
x mirror npm set npmmirror
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mirror npm ls](#x-mirror-npm-ls) | 列出當前可用的鏡像源 |
| [x mirror npm set](#x-mirror-npm-set) | 設置鏡像源，從當前的鏡像源中選擇一個然後進行設置 |
| [x mirror npm current](#x-mirror-npm-current) | 獲取當前的鏡像源的 url |
| [x mirror npm unset](#x-mirror-npm-unset) | 將下載源設置為默認的源 |


### x mirror npm ls

列出當前可用的鏡像源


- **Usage**:

```sh
x mirror npm ls
```

### x mirror npm set

設置鏡像源，從當前的鏡像源中選擇一個然後進行設置


- **Usage**:

```sh
x mirror npm set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 鏡像源的名稱 |


### x mirror npm current

獲取當前的鏡像源的 url


- **Usage**:

```sh
x mirror npm current
```

### x mirror npm unset

將下載源設置為默認的源


- **Usage**:

```sh
x mirror npm unset
```