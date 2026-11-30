---
url: /mod/emoji.md
---
# x emoji

羅列 emoji

## Examples

示例: 以交互式 app 查看所有表情符號

```sh
x emoji
```

示例: 列出所有表情符號

```sh
x emoji ls
```

示例: 列出 smileys/face-smiling 組的表情

```sh
x emoji ls smileys face-smiling
```

示例: 以 CSV 格式列出 smileys 組表情

```sh
x emoji ls smileys --csv
```

示例: 以表格形式列出表情符號

```sh
x emoji ls --table
```

示例: 列出所有表情符號分組

```sh
x emoji ls --group
```

示例: 更新本地 emoji 資源包

```sh
x emoji update
```

示例: 查看 emoji 資源包緩存路徑

```sh
x emoji which
```
## 介紹



emoji 模組用於展示 emoji 表情。


1. 以 tui app 的方式展示 emoji：
    - 用户可以在交互式終端通過搜索 emoji 的關鍵詞來找到相應的 emoji
    - 或者，在分類中通過快捷鍵 f 過濾來查看指定 emoji 的類型
2. 按類別展示 emoji：用户可以使用 `--group` 參數來查看所有 emoji 的分組。



## 結合 theme feature 使用



通過 theme 的 emoji 特性，用户可以在 theme 的 prompt 加上有趣的 emoji
```
# 例如，加入國旗
x theme feature use emoji "🇨🇳 "
```

詳情可以看 [theme 關於 emoji 的介紹](/theme/emoji.md)

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x emoji ls](/mod/emoji/ls.md) | 列出emoji |
| [x emoji update](/mod/emoji/update.md) | 更新本地的 emoji 資源包 |
| [x emoji which](/mod/emoji/which.md) | 查看 emoji 資源包的緩存路徑 |
