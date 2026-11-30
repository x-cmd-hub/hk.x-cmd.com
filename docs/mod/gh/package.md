---
url: /mod/gh/package.md
---
# x gh package

GitHub packages 管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh package ls](#x-gh-package-ls) | 羅列所屬空間地址包列表 |
| [x gh package info](#x-gh-package-info) | 輸出軟件包信息 |
| [x gh package rm](#x-gh-package-rm) | 刪除軟件包 |
| [x gh package tag](#x-gh-package-tag) | 軟件包標記管理 |


### x gh package ls

羅列所屬空間地址包列表


- **Examples**:

列出 github 上 google 所屬空間的關於容器的包

```sh
x gh package ls --owner google --package_type container
```

- **Usage**:

```sh
x gh package ls
```

### x gh package info

輸出軟件包信息


- **Examples**:

查看 slo-generator 軟件包的信息

```sh
x gh package info --owner google --package_type container slo-generator
```

- **Usage**:

```sh
x gh package info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包的名稱 |


### x gh package rm

刪除軟件包


- **Examples**:

刪除 slo-generator 軟件包的信息

```sh
x gh package rm --yes --owner google --package_type container slo-generator
```

- **Usage**:

```sh
x gh package rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 包的名稱 |


### x gh package tag

軟件包標記管理


- **Examples**:

列出 slo-generator 所有的標記

```sh
x gh package tag ls --owner google --package_name slo-generator --package_type container
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh package tag ls](#x-gh-package-tag-ls) | 羅列所屬空間地址包標記列表 |
| [x gh package tag info](#x-gh-package-tag-info) | 獲取輸出軟件包標記信息 |
| [x gh package tag rm](#x-gh-package-tag-rm) | 刪除軟件包標記 |


### x gh package tag ls

羅列所屬空間地址包標記列表


- **Usage**:

```sh
x gh package tag ls
```

### x gh package tag info

獲取輸出軟件包標記信息


- **Examples**:

獲取 slo-generator 軟件包的標記， 標記 ID 為 179480285

```sh
x gh package tag info  --owner google --package_name slo-generator --package_type container 179480285
```

- **Usage**:

```sh
x gh package tag info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包標記號 ID (可通過 `x gh package tag ls` 獲取) |


### x gh package tag rm

刪除軟件包標記


- **Examples**:

刪除 slo-generator 軟件包的標記， 標記 ID 為 179480285

```sh
x gh package tag rm  --owner google --package_name slo-generator --package_type container 179480285
```

- **Usage**:

```sh
x gh package tag rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 軟件包標記號 ID (可通過 `x gh package tag ls` 獲取) |
