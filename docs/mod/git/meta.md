---
url: /mod/git/meta.md
---
# x git meta

git 元信息獲取器

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git meta info](#x-git-meta-info) | 輸出當前 git 存儲庫的元信息 |
| [x git meta size](#x-git-meta-size) | 輸出當前 git 元數據大小 |
| [x git meta id](#x-git-meta-id) | 輸出對象哈希 id |
| [x git meta branch](#x-git-meta-branch) | 輸出當前分支名 |
| [x git meta tag](#x-git-meta-tag) | 輸出當前 HEAD 對應的 Git 標籤名稱 |
| [x git meta name](#x-git-meta-name) | 輸出元配置名稱 |
| [x git meta owner](#x-git-meta-owner) | 輸出配置的遠程倉庫所有者 |
| [x git meta path](#x-git-meta-path) | 輸出配置的遠程倉庫路徑 |
| [x git meta url](#x-git-meta-url) | 輸出配置的遠程倉庫 url |
| [x git meta root](#x-git-meta-root) | 輸出元根路徑 |
| [x git meta config](#x-git-meta-config) | 輸出配置內容 |
| [x git meta sizetop](#x-git-meta-sizetop) | 輸出 git 元數據大小 |
| [x git meta lastfetch](#x-git-meta-lastfetch) | 輸出上次拉取時間 |
| [x git meta lastmodified](#x-git-meta-lastmodified) | 輸出上次修改時間 |
| [x git meta sincelastfetch](#x-git-meta-sincelastfetch) | 輸出當前時間與上次拉取時間的間隔 |
| [x git meta sincelastmodified](#x-git-meta-sincelastmodified) | 輸出當前時間與上次修改時間的間隔 |
| [x git meta isclean](#x-git-meta-isclean) | 輸出判斷倉庫是否沒有更改 |
| [x git meta commit](#x-git-meta-commit) | 輸出所有 commit |
| [x git meta blob](#x-git-meta-blob) | 輸出 blob 對象 |


### x git meta info

輸出當前 git 存儲庫的元信息


- **Usage**:

```sh
x git meta info
```

### x git meta size

輸出當前 git 元數據大小


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x git meta size -H](#x-git-meta-size-h) | 輸出可讀更好的 git 元數據大小 |


### x git meta size -H

輸出可讀更好的 git 元數據大小


- **Usage**:

```sh
x git meta size -H
```

### x git meta id

輸出對象哈希 id


- **Usage**:

```sh
x git meta id <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定對象. 默認為 HEAD |


### x git meta branch

輸出當前分支名


- **Usage**:

```sh
x git meta branch
```

### x git meta tag

輸出當前 HEAD 對應的 Git 標籤名稱


- **Usage**:

```sh
x git meta tag
```

### x git meta name

輸出元配置名稱


- **Usage**:

```sh
x git meta name
```

### x git meta owner

輸出配置的遠程倉庫所有者


- **Usage**:

```sh
x git meta owner
```

### x git meta path

輸出配置的遠程倉庫路徑


- **Usage**:

```sh
x git meta path
```

### x git meta url

輸出配置的遠程倉庫 url


- **Usage**:

```sh
x git meta url
```

### x git meta root

輸出元根路徑


- **Usage**:

```sh
x git meta root
```

### x git meta config

輸出配置內容


- **Usage**:

```sh
x git meta config
```

### x git meta sizetop

輸出 git 元數據大小


- **Usage**:

```sh
x git meta sizetop
```

### x git meta lastfetch

輸出上次拉取時間


- **Usage**:

```sh
x git meta lastfetch
```

### x git meta lastmodified

輸出上次修改時間


- **Usage**:

```sh
x git meta lastmodified
```

### x git meta sincelastfetch

輸出當前時間與上次拉取時間的間隔


- **Usage**:

```sh
x git meta sincelastfetch
```

### x git meta sincelastmodified

輸出當前時間與上次修改時間的間隔


- **Usage**:

```sh
x git meta sincelastmodified
```

### x git meta isclean

輸出判斷倉庫是否沒有更改


- **Usage**:

```sh
x git meta isclean
```

### x git meta commit

輸出所有 commit


- **Usage**:

```sh
x git meta commit
```

### x git meta blob

輸出 blob 對象


- **Usage**:

```sh
x git meta blob
```