---
url: /mod/cd/--relm.md
---
# x cd --relm

relm 管理


::: tip relm name=[ws&#124;git&#124;nm&#124;lm]，這幾個別名已被佔用
:ws   指向當前 .x-cmd workspace 根目錄

  :git  指向當前 .git 目錄

  :nm   指向當前 .node_modules 目錄

  :lm   指向當前 .lua_modules 目錄
:::


## Examples

列出環境已定義的所有 relm 值

```sh
c -r ls
```

獲取名稱為 git 的 relm 目錄

```sh
c -r get git
```

使用 relm 自定義路徑的別名，並跳轉到對應的目錄

```sh
c -r set t /path/to/directory
c :t

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cd --relm ls](#x-cd-relm-ls) | 列出預定義和自定義的 relm |
| [x cd --relm set](#x-cd-relm-set) | 設置自定義的 relm 目錄 |
| [x cd --relm get](#x-cd-relm-get) | 獲取指定的 relm 目錄 |
| [x cd --relm rm](#x-cd-relm-rm) | 刪除指定的 relm 目錄 |
| [x cd --relm cd](#x-cd-relm-cd) | 去到指定的 relm 目錄 |


### x cd --relm ls

列出預定義和自定義的 relm


- **Usage**:

```sh
x cd --relm|-r ls
```

### x cd --relm set

設置自定義的 relm 目錄


- **Usage**:

```sh
x cd --relm|-r set <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Relm 名字 |
| `#2` | 文件夾路徑 |


### x cd --relm get

獲取指定的 relm 目錄


- **Usage**:

```sh
x cd --relm|-r get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Relm 名字 |


### x cd --relm rm

刪除指定的 relm 目錄


- **Usage**:

```sh
x cd --relm|-r rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Relm 名字 |


### x cd --relm cd

去到指定的 relm 目錄


- **Usage**:

```sh
x cd --relm|-r cd <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Relm 名字 |
