---
url: /mod/osv/vuln.md
---
# x osv vuln

獲取給定漏洞 ID 的漏洞信息

## Examples

獲取 OSV-2020-111 的漏洞信息

```sh
x osv vuln OSV-2020-111
```

獲取 OSV-2020-111 的漏洞信息並輸出為 JSON 格式

```sh
x osv vuln --json OSV-2020-111
```

## Usage

```sh
x osv vuln [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 漏洞 ID |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | 輸出為 YAML 格式 |
| `--json` | 輸出為 JSON 格式 |
