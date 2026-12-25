---
url: /mod/dns/cookbook-1.md
---

# x dns - 域名系統 (DNS) 管理器

`x dns` 模組提供了一套便捷的命令列工具，用於管理您的域名系統 (DNS) 配置信息。您可以通過簡單的命令查看當前 DNS 配置、列出可用的 DNS 地址以及刷新 DNS 緩存。

## 查看當前 DNS 配置信息

使用 `x dns` 或 `x dns current` 命令可以快速查看當前系統的 DNS 配置信息：

```bash
x dns
```

或者

```bash
x dns current
```

該命令會顯示當前系統正在使用的 DNS 服務器地址等信息。


## 列舉可用的 DNS 地址

使用 `x dns ls` 命令可以列出系統中所有可用的 DNS 地址：

```bash
x dns ls
```

該命令默認以表格顯示結果。您可以使用以下參數以不同的格式輸出結果：

:::::ul
::::li `--json`: 以 JSON 格式輸出結果。
::::
::::li `--yml`: 以 YAML 格式輸出結果。
::::
::::li `--csv`: 以 CSV 格式輸出結果。

例如，要以 JSON 格式輸出結果：

```bash
x dns ls --json
```

::: tip
使用 `--json` 參數可以方便地在腳本中處理結果。
:::
::::
:::::

## 刷新 DNS 緩存

使用 `x dns refresh` 命令可以刷新系統 DNS 緩存：

```bash
x dns refresh
```

此操作可以確保您的系統使用最新的 DNS 記錄。


##  設置 DNS 配置信息 (TODO)

目前 `x dns set` 命令尚在開發中，未來版本將支持設置 DNS 配置信息的功能。


##  更多信息

請訪問我們的主頁以獲取更多信息：[https://x-cmd.com](https://x-cmd.com)


## 示例

以下是一些 `x dns` 命令的示例及其輸出結果 (輸出結果可能因系統而異):

**(假設系統當前使用 8.8.8.8 和 8.8.4.4 作為 DNS 服務器)**

**`x dns` 或 `x dns current`:**

```
Current DNS Servers:
  8.8.8.8
  8.8.4.4
```

**`x dns ls`:**

```
+-----------------+-----------------+
| Name            | Address          |
+-----------------+-----------------+
| Google Public DNS | 8.8.8.8         |
| Google Public DNS | 8.8.4.4         |
| ...             | ...              |
+-----------------+-----------------+
```

**`x dns ls --json`:**

```json
[
  {
    "Name": "Google Public DNS",
    "Address": "8.8.8.8"
  },
  {
    "Name": "Google Public DNS",
    "Address": "8.8.4.4"
  },
  // ...
]
```


**(注意：以上示例輸出僅供參考，實際輸出可能因您的系統配置而異。)**
