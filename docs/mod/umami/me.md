---
url: /mod/umami/me.md
---
# x umami me

獲取當前用户相關信息

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x umami me ls](#x-umami-me-ls) | 獲取用户信息、團隊、網站列表 |


### x umami me ls

獲取用户信息、團隊、網站列表


- **Examples**:

獲取當前用户信息

```sh
x umami me ls --me
```

獲取用户團隊列表

```sh
x umami me ls --teams
```

獲取用户網站列表

```sh
x umami me ls --websites
```

以 JSON 格式獲取用户信息

```sh
x umami me ls --me --json
```

以 JSON 格式獲取團隊列表

```sh
x umami me ls --teams --json
```

以 JSON 格式獲取網站列表

```sh
x umami me ls --websites --json
```

- **Usage**:

```sh
x umami me ls
```