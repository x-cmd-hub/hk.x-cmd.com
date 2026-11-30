---
url: /mod/cve/recent.md
---
# x cve recent

查看最新發布的 CVE

## Examples

顯示最近發佈的 20 條 CVE（默認 N=20）

```sh
x cve recent
```

顯示最近 100 條 CVE

```sh
x cve recent -n 100
```

以原始 TSV 輸出，方便管道

```sh
x cve recent --tsv -n 50
```

## Usage

```sh
x cve recent
```