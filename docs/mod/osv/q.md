---
url: /mod/osv/q.md
---
# x osv q

查詢給定軟件包和版本的漏洞

## Examples

查詢指定版本軟件的漏洞

```sh
x osv q -p jq -v 1.7.1
```

查詢指定生態指定軟件的漏洞

```sh
x osv q -p OSS-Fuzz,jq
```

查詢指定 commit 的相關漏洞

```sh
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Usage

```sh
x osv q|query [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--pkg` |  | 指定軟件包 |
| `-c`, `--commit` |  | 指定 commit |
| `-v`, `-version` |  | 指定版本 |
