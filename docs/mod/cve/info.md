---
url: /mod/cve/info.md
---
# x cve info

通過 id 查詢一條或多條 CVE 記錄（本地精簡緩存，僅快速字段）

## Examples

查詢單條 CVE

```sh
x cve info --yml CVE-2024-0001
```

同時查詢多條 CVE；年份文件併發下載

```sh
x cve info --yml CVE-2024-0001 CVE-2023-0567 CVE-2026-15895
```

輸出原始 TSV，方便管道

```sh
x cve info --tsv CVE-2024-0001
```

## Usage

```sh
x cve info
```