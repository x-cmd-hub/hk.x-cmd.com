---
url: /mod/git/b.md
---
# x git b

增強分支管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git b ls](#x-git-b-ls) | 羅列分支 |
| [x git b mv](#x-git-b-mv) | 重命名分支 |
| [x git b cp](#x-git-b-cp) | 複製分支 |
| [x git b rm](#x-git-b-rm) | 刪除分支 |
| [x git b desc](#x-git-b-desc) | 顯示分支描述 |
| [x git b map](#x-git-b-map) | 選擇集合分支並執行操作 |


### x git b ls

羅列分支


- **Usage**:

```sh
x git b|branch ls
```

### x git b mv

重命名分支


- **Usage**:

```sh
x git b|branch mv <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 舊分支名 |
| `#2` | 新分支名 |


### x git b cp

複製分支


- **Usage**:

```sh
x git b|branch cp <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 源分支名 |
| `#2` | 新分支名 |


### x git b rm

刪除分支


- **Usage**:

```sh
x git b|branch rm <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 分支名 |


### x git b desc

顯示分支描述


- **Usage**:

```sh
x git b|branch desc <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` |  |


### x git b map

選擇集合分支並執行操作


- **Usage**:

```sh
x git b|branch map <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 遠程倉庫的名稱 |
| `#2` | 執行代碼 |
