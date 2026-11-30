---
url: /mod/shortcut/compile.md
---
# x shortcut compile

將短名配置編譯生成指定 Shell 的代碼文件

## Examples

編譯生成 bash 專用別名代碼

```sh
x shortcut compile bash
```

編譯生成 zsh 專用別名代碼

```sh
x shortcut compile zsh
```

編譯生成 fish 專用別名代碼

```sh
x shortcut compile fish
```

編譯生成 nu 專用別名代碼

```sh
x shortcut compile nu
```

編譯生成 xonsh 專用別名代碼

```sh
x shortcut compile xonsh
```

編譯生成 elvish 專用別名代碼

```sh
x shortcut compile elvish
```

編譯生成所有 Shell 的別名代碼

```sh
x shortcut compile all
```

## Usage

```sh
x shortcut compile <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Shell 名稱或 'all'<br>`all` &#124; `bash` &#124; `zsh` &#124; `posixshell` &#124; `fish` ... |
