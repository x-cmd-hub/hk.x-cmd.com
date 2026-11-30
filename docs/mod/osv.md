---
url: /mod/osv.md
---
# x osv

osv 模組是 OSV（Open Source Vulnerabilities） 項目的 CLI，主要用於獲取開源漏洞信息和集成漏洞掃描工具，以幫助開發者和用户更好地應對軟件的安全問題。

OSV 是一個由 Google 發起的開源項目，旨在提供一個統一和易於訪問的開源軟件漏洞資料庫。其官網為 https://osv.dev 。

## Examples

獲取給定漏洞 ID 的漏洞信息 ( osv-*, cve-* 之類的格式，大小寫不敏感. )

```sh
x osv osv-2020-111
```

掃描系統安裝的軟件包或本地項目的依賴並生成統一的 SARIF 報告

```sh
x osv sarif
```

掃描指定目錄的 pip 項目的依賴生成統一的 SARIF 報告並以 JSON 格式輸出

```sh
x osv sarif pip --json "<project dir>"
```

查詢指定版本軟件的漏洞

```sh
x osv q -p jq -v 1.7.1
```

查詢指定軟件的漏洞

```sh
x osv q -p OSS-Fuzz,jq
```

獲取 OSV-2020-111 的漏洞信息並輸出為 JSON 格式

```sh
x osv vuln --json OSV-2020-111
```

在 osv.dev 網站中搜索 git 相關的漏洞

```sh
x osv : git
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x osv ls](/mod/osv/ls.md) | 列出所有的 Cloud Storage |
| [x osv q](/mod/osv/q.md) | 查詢給定軟件包和版本的漏洞 |
| [x osv eco](/mod/osv/eco.md) | 列出 osv 支持的生態 |
| [x osv scanner](/mod/osv/scanner.md) | 使用 osv-scanner 掃描漏洞 |
| [x osv sarif](/mod/osv/sarif.md) | 採用 osv-scanner 掃描系統安裝的軟件包或本地項目的依賴並生成統一的 SARIF 報告 |
| [x osv vuln](/mod/osv/vuln.md) | 獲取給定漏洞 ID 的漏洞信息 |
| [x osv ddgo](/mod/osv/ddgo.md) | 在 osv.dev 網站中搜索指定內容 |
| [x osv ddgoai](/mod/osv/ddgoai.md) | 在 osv.dev 網站中搜索指定內容並使用 AI 總結 |
