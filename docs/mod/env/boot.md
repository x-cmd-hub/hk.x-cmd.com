---
url: /mod/env/boot.md
---
# x env boot

為指定 pkg 應用注入相應環境變量。例如 java 的 JAVA_HOME

## Examples

為 java 注入環境變量，例如 JAVA_HOME

```sh
x env boot java
```

## Usage

```sh
x env boot <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | pkg 應用及其版本，格式：&lt;軟件包名&gt;=&lt;版本號&gt; |
