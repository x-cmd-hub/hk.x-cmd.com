---
url: /mod/wkp/cookbook-1.md
---

# x wkp - Wikipedia 搜索與信息提取

`x wkp` 模組提供了一套便捷的命令，用於搜索維基百科並提取信息。它支持多種搜索方式和輸出格式，並允許自定義代理和API端點。

## 初始化配置

首次使用前，建議使用 `init` 命令進行交互式初始化配置：

```bash
x wkp init
```

該命令將引導你設置網絡代理（可選）和API端點（可選）。你也可以使用 `--cfg` 命令手動配置：

```bash
# 設置代理
x wkp --cfg proxy=http://your_proxy:port

# 設置API端點 (可選)
x wkp --cfg endpoint=https://your_api_endpoint
```

查看當前會話配置：

```bash
x wkp --cfg cat
```

清除當前會話配置，恢復默認值：

```bash
x wkp --cfg clear
```

## 搜索維基百科頁面

使用 `search` 命令根據標題搜索維基百科頁面：

```bash
x wkp search OpenAI
```

該命令默認以文本格式輸出搜索結果。你可以使用 `-j` 或 `-y` 參數分別以 JSON 或 YAML 格式輸出：

```bash
# JSON 格式輸出
x wkp search -j OpenAI

# YAML 格式輸出
x wkp search -y OpenAI

# CSV 格式輸出
x wkp search --csv OpenAI

# 使用交互式UI查看
x wkp search --app OpenAI
```

## 獲取頁面摘錄

使用 `extract` 命令獲取指定維基百科頁面的摘錄：

```bash
x wkp extract OpenAI
```

同樣，你可以使用 `-j` 或 `-y` 參數更改輸出格式：

```bash
# JSON 格式輸出
x wkp extract -j OpenAI

# YAML 格式輸出
x wkp extract -y OpenAI
```

## 獲取搜索建議

使用 `suggest` 命令獲取維基百科的搜索建議：

```bash
x wkp suggest OpenAI
```

## 使用 DuckDuckGo 搜索

使用 `ddgo` 命令結合 DuckDuckGo 搜索維基百科：

```bash
x wkp ddgo: OpenAI
```

這將使用 DuckDuckGo 搜索與 "OpenAI" 相關的維基百科信息。

## 打開維基百科頁面

使用 `open` 命令在默認瀏覽器中打開搜索到的維基百科頁面：

```bash
x wkp open OpenAI
```

## 快速搜索並提取

使用 `hop` 命令快速搜索頁面標題並輸出第一個結果的摘錄：

```bash
x wkp hop OpenAI
```

## 會話默認值管理

使用 `--cur` 命令管理當前會話的默認值：

```bash
# 設置代理
x wkp --cur set proxy=http://your_proxy:port

# 設置API端點 (可選)
x wkp --cur set endpoint=https://your_api_endpoint
```

::: tip
x wkp 支持多種輸出格式，包括文本、JSON、YAML、CSV 和交互式 UI
:::

## 總結

`x wkp` 模組提供了一個強大的工具集，用於與維基百科交互。通過靈活的命令和配置選項，你可以輕鬆地搜索、提取和瀏覽維基百科信息。  請訪問我們的主頁瞭解更多信息：[https://x-cmd.com/mod/wkp](https://x-cmd.com/mod/wkp)
