---
url: /mod/retry/cookbook-2.md
---

# x retry - 所支持的重試對象

因為二進制的 retry 命令只能重試外部命令, 沒有辦法重試在當前 shell 所定義的 shell 函數; `x retry` 模組的<u>設計初衷就是為解決 shell 函數的支持</u>.

但隨着深入使用, 當前仍有一些情況需要支持, 這裏

## 重試，採用 alias 所定義的命令

由於 alias 類似於宏, 需要在函數定義時展開, 因此其執行需要依賴 `eval` 函數.

例如, 我們定義一個 alias:

```sh
alias watch-some-file='[ -f $HOME/somefile ] && echo "some file exists."'
```

如果你直接使用 `x retry watch-some-file`, 則會碰到 `command not found`.

此時, 你可以使用 `x retry eval 'watch-some-file'`

一般來説, **alias 的行為在部分 posix shell 會有點複雜, 我們建議儘量使用函數**.

```sh
watch_some_file(){ [ -f $HOME/somefile ] && echo "some file exists."; }
x retry watch_some_file
```

## 如何傳入環境變量

例如, 待運行的命令需要傳入環境變量

```sh
JAVA_HOME='$HOME/jdk/home' java_run_app
```

**方法一**: 在 retry 前面傳入環境變量

```sh
JAVA_HOME="$HOME/jdk/home" x retry java_run_app
```

8*: 採用 `eval`

```sh
x retry 'eval JAVA_HOME="$HOME/jdk/home" java_run_app'
```

其實, 我們在考慮實現方法三:

```sh
x retry -e JAVA_HOME="$HOME/jdk/home" java_run_app
```

當前, 方法三沒有實現; 因為我們沒有找到必要的使用場景. 如果你遇到不適合方法一和方法二的場景, 請[告訴我們](https://x-cmd.com/start/community).

## 在 nushell ( 或者 fish, pwsh, elvish 等 ) 下重試 nushell ( 或者 fish, pwsh, elvish 等 ) 所定義的函數

當前不支持, 因為在非 posix shell 環境下, x-cmd 是以外部命令方式執行的. nushell 所定義的函數沒有辦法傳遞進去.

不過, 跟 `x cd` 一樣, 我們後面會提供針對性的實現, 從而實現這個功能.

