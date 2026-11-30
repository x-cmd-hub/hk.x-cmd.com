---
url: /mod/shortcut/set.md
---
# x shortcut set

設置短名和指向的命令字符串

## Examples

設置 xd 為指向執行 `x docker` 的短名

```sh
x shortcut set --x-cmd docker xd
```

設置 m 為指向執行 `x mac` 的短名

```sh
x shortcut set --x-cmd mac m
```

設置 ll 為指向執行 `ls -lah` 的短名

```sh
x shortcut set --cmd 'ls -lah' ll
```

設置 dps 為指向執行 `x docker ps` 的短名

```sh
x shortcut set --x-cmd 'docker ps' dps
```

設置 gs 為指向執行 `git status` 的短名

```sh
x shortcut set --cmd 'git status' gs
```

設置 gl 為指向執行 `git log --oneline -20` 的短名

```sh
x shortcut set --cmd 'git log --oneline -20' gl
```

設置 xd 的 advise 補全文件

```sh
x shortcut set --advise x-advise://docker/advise.jso xd
```

在 openai 類別下設置 chat 短名

```sh
x shortcut set --category openai --x-cmd openai chat
```

## Usage

```sh
x shortcut set [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--platform` |  | 限制短名只在指定平台生效 |
| `--cmd` |  | 指定短名執行的命令，不可與 "--x-cmd" 同時使用 |
| `--x-cmd` |  | 指定短名執行的 x-cmd 模組命令，不可與 "--cmd" 同時使用 |
| `--category` |  | 指定短名的類別 |
| `--advise` |  | 指定短名指向的 advise 補全文件 |
| `--status` |  | 指定短名的狀態 |
