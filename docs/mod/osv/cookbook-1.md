---
url: /mod/osv/cookbook-1.md
---

# x osv - 開源漏洞掃描與查詢工具

`x osv` 模組是用於與 OSV (Open Source Vulnerabilities) 項目交互的命令列工具。OSV 項目旨在提供一個統一且易於訪問的開源軟件漏洞資料庫，其官網為 [https://osv.dev](https://osv.dev)。`x osv` 幫助開發者和用户輕鬆獲取開源漏洞信息，並集成漏洞掃描工具，從而更好地應對軟件安全問題。

::: tip
OSV 是一個開源漏洞資料庫，支持多種生態系統，包括 PyPI、npm、Go 等
:::

## 查詢漏洞信息

`x osv q` 命令用於查詢給定軟件包和版本的漏洞。你可以指定軟件包名 (`-p` 或 `--pkg`)、版本號 (`-v` 或 `--version`) 或提交哈希值 (`-c` 或 `--commit`) 來進行查詢。

```bash
# 查詢 jq 1.7.1 版本的漏洞
x osv q -p jq -v 1.7.1

# 查詢 OSS-Fuzz 和 jq 的漏洞
x osv q -p OSS-Fuzz,jq

# 查詢特定 commit 的相關漏洞
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## 獲取漏洞詳情

`x osv vuln` 命令用於獲取特定漏洞 ID 的詳細信息。你可以直接輸入漏洞 ID (例如 `OSV-2020-111`，大小寫不敏感)，並可選地使用 `--json` 或 `--yml` 參數指定輸出格式。

```bash
# 獲取 OSV-2020-111 的漏洞信息
x osv vuln OSV-2020-111

# 獲取 OSV-2020-111 的漏洞信息，並以 JSON 格式輸出
x osv vuln --json OSV-2020-111
```

## 列出支持的生態系統

`x osv eco` 命令列出 OSV 支持的所有生態系統。

```bash
x osv eco
```

## 使用 osv-scanner 掃描漏洞

`x osv scanner` 命令使用 `osv-scanner` 工具掃描各種媒介（例如項目目錄、文件等）中的依賴項，並將結果與 OSV 資料庫進行匹配。

```bash
# 掃描項目目錄中的依賴項
x osv scanner project/dir/

# 掃描特定的文件 (例如 requirements.txt, package-lock.json)
x osv scanner --lockfile requirements.txt
```

::: info
`osv scanner fix` 命令 (實驗性功能) 掃描清單和/或鎖文件中的漏洞，並建議修復方案
:::

## 生成 SARIF 報告

`x osv sarif` 命令使用 `osv-scanner` 掃描系統安裝的軟件包或本地項目依賴項，並生成統一的 SARIF (Static Analysis Results Interchange Format) 報告。你可以選擇掃描不同的包管理器 (例如 `dpkg`, `apk`, `pip`, `npm`, `docker`)，並指定輸出格式 (例如 `--json`, `--yml`, `--csv`)。

```bash
# 掃描 dpkg 包並生成 SARIF 報告
x osv sarif dpkg

# 掃描指定目錄下的 npm 項目依賴項並生成 JSON 格式的 SARIF 報告
x osv sarif npm project/dir/ --json

# 掃描指定目錄下的 pip 項目依賴項並生成 SARIF 報告
x osv sarif pip project/dir/
```

::: tip
`x osv sarif auto` 命令 (實驗性功能) 自動掃描系統和項目漏洞 (目前僅支持自動掃描 pip 和 npm 項目)
:::

## 在 osv.dev 網站搜索

`x osv :` 命令 (使用 `:` 作為前綴)  在 osv.dev 網站上搜索指定內容。`x osv ::` 命令 (使用 `::` 作為前綴)  在 osv.dev 網站上搜索指定內容並使用 AI 進行總結。

```bash
# 在 osv.dev 網站搜索 "git" 相關的漏洞
x osv : git

# 在 osv.dev 網站搜索 "git" 並使用 AI 總結
x osv :: git
```

## 總結

`x osv` 提供了一套完整的工具集，用於查詢、掃描和分析開源軟件漏洞。通過結合不同的命令和參數，你可以高效地管理和解決項目中的安全問題。  請訪問 [https://x-cmd.com](https://x-cmd.com) 獲取更多信息。
