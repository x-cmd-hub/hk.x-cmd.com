---
url: /mod/git/sp.md
---
# x git sp

主要為優化中國地區訪問 Bitbucket、Codeberg、GitHub、GitLab 而設, 包括配置短名和設定代理

## Examples

對 github,gitlab,codeberg,bitbucket 設置 http, https, socks5 代理，地址為 localhost:9999；這是最為常用的場景

```sh
x git sp setup localhost:9999

```

查看當前服務提供商的配置狀態

```sh
x git sp status

```

清除 setup 設置的內容

```sh
x git sp cleanup
```

配置短名和使用 http、SSH 協議設置代理

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x git sp setup](#x-git-sp-setup) | 初始化配置服務提供商短名和設定代理 |
| [x git sp cleanup](#x-git-sp-cleanup) | 清除 setup 設置的內容 |
| [x git sp status](#x-git-sp-status) | 查看當前服務提供商的配置狀態 |


### x git sp setup

初始化配置服務提供商短名和設定代理


- **Examples**:

對 github,gitlab,codeberg,bitbucket 設置 http, https, socks5 代理，地址為 localhost:9999；這是最為常用的場景

```sh
x git sp setup localhost:9999

```

設置短名和使用 http、SSH 協議設置代理

```sh
x git sp setup --http socks5://localhost:9999 --ssh localhost:9999

```

- **Usage**:

```sh
x git sp setup [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--http` |  | 使用 http 協議設置代理 |
| `--ssh` |  | 使用 SSH 協議設置代理 |
| `--proxy` |  | 同時使用 http 和 SSH 協議設置代理 |


### x git sp cleanup

清除 setup 設置的內容


- **Usage**:

```sh
x git sp cleanup
```

### x git sp status

查看當前服務提供商的配置狀態


- **Usage**:

```sh
x git sp status
```