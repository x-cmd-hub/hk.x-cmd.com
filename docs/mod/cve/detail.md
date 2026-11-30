---
url: /mod/cve/detail.md
---
# x cve detail

從 CVEProject/cvelistV5 拉取完整的原始記錄（受影響產品、CWE、參考鏈接、指標、時間線、ADP）

## Examples

拉取完整上游記錄 — yml 塊：元數據、描述、受影響範圍、CWE、CVSS、參考、時間線、ADP

```sh
x cve detail --yml CVE-2024-0001
```

流式輸出上游原始 JSON

```sh
x cve detail --json CVE-2024-0001
```

每個受影響產品/版本一條 TSV 行

```sh
x cve detail --tsv CVE-2024-0001
```

一次調用拉取多條記錄

```sh
x cve detail CVE-2024-0001 CVE-2026-9999
```

## Usage

```sh
x cve detail
```