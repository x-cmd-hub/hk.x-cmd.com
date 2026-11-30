---
url: /mod/cwe/info.md
---
# x cwe info

通過 id 查詢一條或多條 CWE 完整記錄（描述、關聯弱點、緩解措施、後果等）

## Examples

以 YAML 塊輸出 CWE-79（XSS）的完整記錄

```sh
x cwe info CWE-79
```

裸 id 形式（`CWE-` 前綴可選）

```sh
x cwe info 79
```

一次查詢多個 CWE id

```sh
x cwe info CWE-79 CWE-89 CWE-1004
```

每個 id 輸出一個 JSON 行

```sh
x cwe info CWE-79 --json
```

僅輸出標準 id（適合管道）

```sh
x cwe info CWE-79 --raw
```

## Usage

```sh
x cwe info
```