---
url: /mod/advise/man.md
---
# x advise man

管理 x-cmd/advise 和 bash/zsh-completion advise jso 文件

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | 展示當前 x-cmd/advise 和 completion 所支持的補全命令列表 |
| [x advise man update](#x-advise-man-update) | 檢查更新 x-cmd/advise 和 completion 下載包 |
| [x advise man rm](#x-advise-man-rm) | 刪除 x-cmd/advise 或 bash/zsh-completion 中指定的補全文件 |
| [x advise man which](#x-advise-man-which) | 返回 x-cmd/advise 或 bash/zsh-completion 中指定的補全文件路徑 |
| [x advise man load](#x-advise-man-load) | 加載使用 x-cmd/advise 或 bash/zsh-completion 的命令補全 |


### x advise man ls

展示當前 x-cmd/advise 和 completion 所支持的補全命令列表



::: warning
如果 BASH_VERSION 小於 4.2, 則不能使用 bash-completion
:::


- **Usage**:

```sh
x advise man ls
```

### x advise man update

檢查更新 x-cmd/advise 和 completion 下載包


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | 強制更新下載 x-cmd/advise 包 |
| [x advise man update completion](#x-advise-man-update-completion) | 強制更新下載 bash/zsh-completion 包 |
| [x advise man update all](#x-advise-man-update-all) | 強制更新下載 x-cmd/advise 和 bash/zsh-completion 包 |


### x advise man update x-cmd

強制更新下載 x-cmd/advise 包


- **Usage**:

```sh
x advise man update x-cmd
```

### x advise man update completion

強制更新下載 bash/zsh-completion 包


- **Usage**:

```sh
x advise man update completion
```

### x advise man update all

強制更新下載 x-cmd/advise 和 bash/zsh-completion 包


- **Usage**:

```sh
x advise man update all
```

### x advise man rm

刪除 x-cmd/advise 或 bash/zsh-completion 中指定的補全文件


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | 刪除 x-cmd/advise 中指定的補全文件 |
| [x advise man rm completion](#x-advise-man-rm-completion) | 刪除 bash/zsh-completion 中指定的補全文件 |


### x advise man rm x-cmd

刪除 x-cmd/advise 中指定的補全文件


- **Usage**:

```sh
x advise man rm x-cmd <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | x-cmd/advise 補全文件 |


### x advise man rm completion

刪除 bash/zsh-completion 中指定的補全文件


- **Usage**:

```sh
x advise man rm completion <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | bash/zsh-completion 補全文件 |


### x advise man which

返回 x-cmd/advise 或 bash/zsh-completion 中指定的補全文件路徑



::: warning
如果 BASH_VERSION 小於 4.2, 則不能使用 bash-completion
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | 返回 x-cmd/advise 中指定的補全文件路徑 |
| [x advise man which completion](#x-advise-man-which-completion) | 返回 bash/zsh-completion 中指定的補全文件路徑 |


### x advise man which x-cmd

返回 x-cmd/advise 中指定的補全文件路徑



::: tip
使用 `x advise man ls x-cmd` 可以查看有哪些 x-cmd/advise 命令補全
:::


- **Usage**:

```sh
x advise man which x-cmd <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | x-cmd/advise 補全文件 |


### x advise man which completion

返回 bash/zsh-completion 中指定的補全文件路徑



::: tip
使用 `x advise man ls completion` 可以查看有哪些 bash/zsh-completion 命令補全
:::


- **Usage**:

```sh
x advise man which completion <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | bash/zsh-completion 補全文件 |


### x advise man load

加載使用 x-cmd/advise 或 bash/zsh-completion 的命令補全



::: warning
如果 BASH_VERSION 小於 4.2, 則不能使用 bash-completion
:::


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | 加載使用 x-cmd/advise 的命令補全 |
| [x advise man load completion](#x-advise-man-load-completion) | 加載使用 bash/zsh-completion 的命令補全 |
| [x advise man load all](#x-advise-man-load-all) | 加載使用 x-cmd/advise 和 bash/zsh-completion 的命令補全 |


### x advise man load x-cmd

加載使用 x-cmd/advise 的命令補全


- **Usage**:

```sh
x advise man load x-cmd <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | x-cmd/advise 補全文件 |


### x advise man load completion

加載使用 bash/zsh-completion 的命令補全


- **Usage**:

```sh
x advise man load completion
```

### x advise man load all

加載使用 x-cmd/advise 和 bash/zsh-completion 的命令補全


- **Usage**:

```sh
x advise man load all
```