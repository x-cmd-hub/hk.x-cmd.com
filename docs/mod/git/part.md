---
url: /mod/git/part.md
---
# x git part

倉庫局部管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git part cl](#x-git-part-cl) | 稀疏克隆 Git 倉庫的最新版本. 只包含頂層目錄的所有文件 |
| [x git part ls](#x-git-part-ls) | `git ls-tree` 的簡寫別名. 羅列樹對象的內容 |
| [x git part set](#x-git-part-set) | `x git part checkout set` 的簡寫別名. 指定設置局部模式 checkout 的文件和目錄 |
| [x git part add](#x-git-part-add) | `x git part checkout add` 的簡寫別名. 添加更新局部模式中 checkout 文件與目錄 |
| [x git part checkout](#x-git-part-checkout) | 局部 checkout 模式管理. 'git sparse-checkout' 的封裝 |


### x git part cl

稀疏克隆 Git 倉庫的最新版本. 只包含頂層目錄的所有文件


- **Usage**:

```sh
x git part cl|clone <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 遠程倉庫 url |


### x git part ls

`git ls-tree` 的簡寫別名. 羅列樹對象的內容


- **Usage**:

```sh
x git part ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定引用. 默認為 HEAD |


### x git part set

`x git part checkout set` 的簡寫別名. 指定設置局部模式 checkout 的文件和目錄


- **Usage**:

```sh
x git part set <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 文件或目錄 |


### x git part add

`x git part checkout add` 的簡寫別名. 添加更新局部模式中 checkout 文件與目錄


- **Usage**:

```sh
x git part add <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 文件或目錄 |


### x git part checkout

局部 checkout 模式管理. 'git sparse-checkout' 的封裝


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x git part checkout init](#x-git-part-checkout-init) | 初始化啓用局部 checkout 模式 |
| [x git part checkout ls](#x-git-part-checkout-ls) | 羅列當前局部模式 checkout 的文件與目錄 |
| [x git part checkout set](#x-git-part-checkout-set) | 設置局部 checkout 模式集合的文件和目錄 |
| [x git part checkout add](#x-git-part-checkout-add) | 往局部 checkout 模式集合增加文件與目錄 |
| [x git part checkout disable](#x-git-part-checkout-disable) | 禁用局部 checkout 模式. 返回到全倉庫模式 |
| [x git part checkout reapply](#x-git-part-checkout-reapply) | 重新應用局部 checkout 模式 |


### x git part checkout init

初始化啓用局部 checkout 模式


- **Usage**:

```sh
x git part checkout|co init
```

### x git part checkout ls

羅列當前局部模式 checkout 的文件與目錄


- **Usage**:

```sh
x git part checkout|co ls
```

### x git part checkout set

設置局部 checkout 模式集合的文件和目錄


- **Usage**:

```sh
x git part checkout|co set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件或目錄名. [ 默認全部文件和目錄 ] |


### x git part checkout add

往局部 checkout 模式集合增加文件與目錄


- **Usage**:

```sh
x git part checkout|co add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件或目錄 |


### x git part checkout disable

禁用局部 checkout 模式. 返回到全倉庫模式


- **Usage**:

```sh
x git part checkout|co disable
```

### x git part checkout reapply

重新應用局部 checkout 模式


- **Usage**:

```sh
x git part checkout|co reapply
```