---
url: /mod/gh/art.md
---
# x gh art

`x gh action artifact` 的簡寫別名

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | 交互式表格顯示所有者的構建產物 |
| [x gh art ll](#x-gh-art-ll) | 羅列倉庫的構建產物 |
| [x gh art info](#x-gh-art-info) | 獲取輸出構建產物的詳細信息 |
| [x gh art rm](#x-gh-art-rm) | 刪除倉庫的構建產物 |
| [x gh art download](#x-gh-art-download) | 下載倉庫的構建產物 |


### x gh art ls

交互式表格顯示所有者的構建產物


- **Examples**:

交互式界面顯示工作流信息

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Usage**:

```sh
x gh art ls
```

### x gh art ll

羅列倉庫的構建產物


- **Examples**:

終端表格顯示工作流信息

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Usage**:

```sh
x gh art ll
```

### x gh art info

獲取輸出構建產物的詳細信息


- **Examples**:

獲取 x-cmd/xx 倉庫， 工作流 ID 為 1587823767 的構建產物的詳細信息

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Usage**:

```sh
x gh art info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 構建產物 ID (可通過 `x gh action artifact ls` 獲取) |


### x gh art rm

刪除倉庫的構建產物


- **Examples**:

刪除 x-cmd/xx 倉庫， 工作流 ID 為 1587823767 的構建產物

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Usage**:

```sh
x gh art rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 構建產物 ID (可通過 `x gh action artifact ls` 獲取) |


### x gh art download

下載倉庫的構建產物


- **Examples**:

從 x-cmd/xx 倉庫中 下載工作流為 1587823767 的構建產物

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

從 x-cmd/xx 倉庫中 下載工作流為 1587823767 的構建產物到當前路徑中

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **Usage**:

```sh
x gh art download|install <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 構建產物 ID (可通過 `x gh action artifact ls` 獲取) |
