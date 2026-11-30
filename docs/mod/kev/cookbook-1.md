---
url: /mod/kev/cookbook-1.md
---

# x kev - 已知被利用漏洞 (KEV) 清單查詢工具

## 簡介

`x kev` 模組是一個命令列工具，用於查詢已知被利用漏洞 (Known Exploited Vulnerabilities, KEV) 清單。該工具提供兩種主要功能：列舉所有 KEV 漏洞以及列舉前 N 個 KEV 漏洞。

## 使用方法

`x kev` 模組支持以下子命令：

### `ls` 命令

列舉 KEV 清單中的所有漏洞。

```bash
x kev ls
```

該命令將輸出 KEV 清單中的所有漏洞信息。

### `top` 命令

列舉 KEV 清單中前 N 個漏洞。

```bash
x kev top <number>
```

其中 `<number>` 表示要列出的漏洞數量。例如，要列出前 100 個漏洞，可以使用以下命令：

```bash
x kev top 100
```

該命令將輸出 KEV 清單中前 N 個漏洞的信息。

## 使用示例

以下是一些 `x kev` 模組的使用示例：

::::ul
:::li 列舉所有 KEV 漏洞
```bash
x kev ls
```
該命令將列出 KEV 清單中的所有漏洞。
:::

:::li 列舉前 100 個 KEV 漏洞
```bash
x kev top 100
```
該命令將列出 KEV 清單中影響最大的前 100 個漏洞。
:::
::::

::: tip
KEV 清單來自 CISA（美國網絡安全和基礎設施安全局），包含了已被確認在野利用的漏洞信息
:::

## 更多信息

請訪問我們的主頁 [https://x-cmd.com](https://x-cmd.com) 獲取更多信息。
