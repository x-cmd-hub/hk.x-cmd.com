---
url: /mod/osv/scanner.md
---
# x osv scanner

使用 osv-scanner 掃描漏洞

## Examples

使用 osv-scanner 掃描 Python,Node.js 等項目

```sh
x osv scanner project/dir/
```

使用 osv-scanner 掃描特定文件以檢查其中的軟件包，如 requirements.txt、package-lock.json

```sh
x osv scanner --lockfile requirements.txt
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x osv scanner scan](#x-osv-scanner-scan) | 掃描各種介質的依賴關係並將其與 OSV 資料庫進行匹配 |
| [x osv scanner fix](#x-osv-scanner-fix) | [實驗] 掃描清單和/或鎖文件以查找漏洞並提出修復建議 |


### x osv scanner scan

掃描各種介質的依賴關係並將其與 OSV 資料庫進行匹配


- **Usage**:

```sh
x osv scanner scan
```

### x osv scanner fix

[實驗] 掃描清單和/或鎖文件以查找漏洞並提出修復建議


- **Usage**:

```sh
x osv scanner fix
```