---
url: /mod/gh/repo-branch.md
---
# x gh repo branch

倉庫分支管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo branch ls](#x-gh-repo-branch-ls) | 交互式表格顯示倉庫分支 |
| [x gh repo branch ll](#x-gh-repo-branch-ll) | 羅列倉庫分支列表 |
| [x gh repo branch info](#x-gh-repo-branch-info) | 輸出倉庫分支詳細信息 |
| [x gh repo branch ref](#x-gh-repo-branch-ref) | 輸出 Git 資料庫的 branch 引用信息 |
| [x gh repo branch create](#x-gh-repo-branch-create) | 創建倉庫分支 |
| [x gh repo branch default](#x-gh-repo-branch-default) | 設置倉庫默認分支 |
| [x gh repo branch rename](#x-gh-repo-branch-rename) | 倉庫分支重命名 |
| [x gh repo branch rm](#x-gh-repo-branch-rm) | 刪除倉庫分支 |
| [x gh repo branch protection](#x-gh-repo-branch-protection) | 倉庫保護分支管理 |


### x gh repo branch ls

交互式表格顯示倉庫分支


- **Examples**:

用交互式 UI, 列出 x-cmd/x-cmd 倉庫所有的分支

```sh
x gh repo branch ls -r x-cmd/x-cmd
```

用交互式 UI, 列出 x-cmd/x-cmd 倉庫所有受保護的分支

```sh
x gh repo branch ls --protected --repo x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo branch ls
```

### x gh repo branch ll

羅列倉庫分支列表


- **Examples**:

用終端表格, 列出 x-cmd/x-cmd 倉庫所有的分支

```sh
x gh repo branch ll -r x-cmd/x-cmd
```

用終端表格, 列出 x-cmd/x-cmd 倉庫所有受保護的分支

```sh
x gh repo branch ll --protected --repo x-cmd/x-cmd
```

- **Usage**:

```sh
x gh repo branch ll
```

### x gh repo branch info

輸出倉庫分支詳細信息


- **Examples**:

列出 x-cmd/x-cmd 倉庫 main 分支的詳細信息

```sh
x gh repo branch info --repo x-cmd/x-cmd main
```

- **Usage**:

```sh
x gh repo branch info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


### x gh repo branch ref

輸出 Git 資料庫的 branch 引用信息


- **Examples**:

輸出 x-cmd/x-cmd 倉庫的 main 分支的引用信息

```sh
x gh repo branch ref -r x-cmd/x-cmd main
```

- **Usage**:

```sh
x gh repo branch ref <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


### x gh repo branch create

創建倉庫分支


- **Usage**:

```sh
x gh repo branch create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


### x gh repo branch default

設置倉庫默認分支


- **Usage**:

```sh
x gh repo branch default <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


### x gh repo branch rename

倉庫分支重命名


- **Usage**:

```sh
x gh repo branch rename <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支新名稱 |


### x gh repo branch rm

刪除倉庫分支


- **Usage**:

```sh
x gh repo branch rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


### x gh repo branch protection

倉庫保護分支管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh repo branch protection ls](#x-gh-repo-branch-protection-ls) | 羅列保護分支 |
| [x gh repo branch protection info](#x-gh-repo-branch-protection-info) | 獲取保護分支信息 |
| [x gh repo branch protection set](#x-gh-repo-branch-protection-set) | 設置倉庫保護分支 |
| [x gh repo branch protection unset](#x-gh-repo-branch-protection-unset) | 移除倉庫保護分支策略 |


### x gh repo branch protection ls

羅列保護分支


- **Usage**:

```sh
x gh repo branch protection ls
```

### x gh repo branch protection info

獲取保護分支信息


- **Usage**:

```sh
x gh repo branch protection info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


### x gh repo branch protection set

設置倉庫保護分支


- **Usage**:

```sh
x gh repo branch protection set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名稱 |


### x gh repo branch protection unset

移除倉庫保護分支策略


- **Usage**:

```sh
x gh repo branch protection unset <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 分支名 |
