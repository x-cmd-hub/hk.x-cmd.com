---
url: /mod/cve/year.md
---
# x cve year

瀏覽指定年份發佈的 CVE

## Examples

流式輸出 2024 年發佈的所有 CVE（原始 TSV）

```sh
x cve year --tsv 2024
```

僅顯示 CVSS 評分 ≥ 9 的 CVE

```sh
x cve year --tsv 2024 --score 9
```

過濾 cve / ghsa / desc 中包含 chromium 的行（不區分大小寫）

```sh
x cve year --tsv 2024 --grep chromium
```

一次輸出三個年份

```sh
x cve year --tsv 2023 2024 2025
```

## Usage

```sh
x cve year
```