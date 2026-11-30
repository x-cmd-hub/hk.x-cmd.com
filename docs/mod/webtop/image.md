---
url: /mod/webtop/image.md
---
# x webtop image

管理 webtop 鏡像

## Examples

列出本地所有的 webtop 鏡像

```sh
x webtop img ls
```

拉取 webtop 的 ubuntu-kde 鏡像

```sh
x webtop img pull ubuntu-kde
```

刪除 webtop 的 ubuntu-kde 鏡像

```sh
x webtop img rm ubuntu-kde
```

使用腳本修整 ubuntu-kde 鏡像（修整後的鏡像以 custom 為後綴標識）

```sh
x webtop img refit --script <shel script> ubuntu-kde custom
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop image ls](#x-webtop-image-ls) | 列出 webtop 鏡像 |
| [x webtop image pull](#x-webtop-image-pull) | 拉取 webtop 鏡像 |
| [x webtop image rm](#x-webtop-image-rm) | 刪除 webtop 鏡像 |
| [x webtop image refit](#x-webtop-image-refit) | 修整指定的 webtop 鏡像，如安裝指定字體等 |


### x webtop image ls

列出 webtop 鏡像


- **Usage**:

```sh
x webtop image|img ls
```

### x webtop image pull

拉取 webtop 鏡像


- **Examples**:

拉取 webtop 的 ubuntu-kde 鏡像

```sh
x webtop image pull ubuntu-kde
```

- **Usage**:

```sh
x webtop image|img pull <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop 鏡像 |


### x webtop image rm

刪除 webtop 鏡像


- **Examples**:

刪除 webtop 的 ubuntu-kde 鏡像

```sh
x webtop image rm ubuntu-kde
```

- **Usage**:

```sh
x webtop image|img rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop 鏡像 |


### x webtop image refit

修整指定的 webtop 鏡像，如安裝指定字體等


- **Examples**:

使用 agent.sh 腳本修整 ubuntu-kde 鏡像並以 agent 為鏡像名後綴標識

```sh
x webtop image refit --script "$___X_CMD_ROOT_MOD/webtop/lib/image/agent.sh" ubuntu-kde agent
```

- **Usage**:

```sh
x webtop image|img refit <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop 鏡像 |
| `#2` | 自定義標識符 |
