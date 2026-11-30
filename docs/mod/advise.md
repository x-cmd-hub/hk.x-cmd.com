---
url: /mod/advise.md
---
# x advise

通過 advise jso，提供當前命令的建議（completion、help ...）


::: tip
在交互式終端（zsh &gt; 5.0 或 bash）中，可以使用 Tab 獲取補全信息
:::

::: tip `___X_CMD_ADVISE_DISABLE` 變量為 1，將關閉 advise 命令補全功能
`___X_CMD_ADVISE_WITHOUT_DESC` 變量為 1 可以控制補全時不顯示描述信息

`___X_CMD_LANG` 變量可以控制補全顯示的語言（zh 或 en）
:::

::: tip
當 `___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` 變量設置為 1 時，在非 POSIX SHELL 環境（elv、fish、nu、onsh、tcsh）中設置 x-cmd 會觸發 advise 的注入。
:::


## Examples

示例: 查看 advise 規範文檔（AI 入門必讀）

```sh
x advise spec
```

示例: 查看已加載的 advise jso 文件列表

```sh
x advise ls
```

示例: 查看 tldr 的 advise jso 內容

```sh
x advise cat tldr
```

示例: 為命令加載補全配置

```sh
x advise init tldr tldr/advise.jso
```

示例: 更新所有補全資源包

```sh
x advise man update all
```

示例: 使用 Carapace 作為外部補全工具

```sh
x advise addon use carapace
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x advise ls](/mod/advise/ls.md) | 顯示所有已加載的 advise jso 文件 |
| [x advise rm](/mod/advise/rm.md) | 刪除指定已加載的 advise jso 文件，空默認刪除全部 |
| [x advise which](/mod/advise/which.md) | 返回對應已加載的 advise jso 文件路徑 |
| [x advise cat](/mod/advise/cat.md) | 顯示指定的 advise jso 文件 |
| [x advise init](/mod/advise/init.md) | 使用 advise jso 文件加載命令的補全 |
| [x advise addon](/mod/advise/addon.md) | 選擇是否使用外部工具來進行命令補全 |
| [x advise spec](/mod/advise/spec.md) | 展示 advise spec 文檔 |
| [x advise man](/mod/advise/man.md) | 管理 x-cmd/advise 和 bash/zsh-completion advise jso 文件 |
| [x advise autoload](/mod/advise/autoload.md) | 管理自動加載 x-cmd 命令補全的模式 |
