---
url: /mod/env/depend.md
---
# x env depend

查看 package 的依賴關係

## Examples

查找已安裝的軟件包中哪些包是依賴於 node

```sh
x env depend dependency node
```

查找 ts-node 軟件包的依賴關係

```sh
x env depend dependent ts-node
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x env depend dependent](#x-env-depend-dependent) | 查找指定軟件包的依賴 |
| [x env depend dependency](#x-env-depend-dependency) | 查找已安裝的軟件包中哪些依賴於指定軟件 |


### x env depend dependent

查找指定軟件包的依賴


- **Usage**:

```sh
x env depend dependent
```

### x env depend dependency

查找已安裝的軟件包中哪些依賴於指定軟件


- **Usage**:

```sh
x env depend dependency
```