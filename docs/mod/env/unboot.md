---
url: /mod/env/unboot.md
---
# x env unboot

清除 `env boot` 命令注入的環境變量

## Examples

清除 `env boot` 命令為 java 注入的環境變量

```sh
x env unboot java
```

## Usage

```sh
x env unboot <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | pkg 應用及其版本，格式：&lt;軟件包名&gt;=&lt;版本號&gt; |
