---
url: /mod/brew.md
---
# x brew

用於 macOS 和 Linux 包管理的增強型 Homebrew 命令封裝。

提供方便的子命令用於安裝、列出軟件包、管理鏡像、代理和分析。

## Examples

示例: 以 TUI 應用方式選擇需要安裝的軟件

```sh
x brew
```

示例: 使用 brew 安裝多個軟件包

```sh
x brew install curl wget git
```

示例: 列出所有已安裝的軟件包

```sh
x brew ls
```

示例: 列出所有可安裝的 Homebrew cask

```sh
x brew lr --casks
```

示例: 設置 Homebrew 使用的清華源

```sh
x brew mirror set tuna
```

示例: 禁用 brew 分析以減少潛在的隱私風險

```sh
x brew analytics off
```
## 介紹



brew 模組致力於增強 brew 用户在命令列中的使用體驗。它額外為用户提供了一些實用的功能，如更改 Homebrew 下載源、代理、查看軟件下載數據。



## 保護隱私，關閉 Homebrew 的 跟蹤分析



Homebrew 默認會[收集用户的使用數據](https://docs.brew.sh/Analytics)（軟件安裝、卸載、更新等操作數據），以便於更好的優化軟件的安裝和使用體驗。對此我們建議用户關閉這個功能，以保護自己的隱私。


```bash
x brew a off
```



## 增強功能


1. `x brew mirror` :  用於管理 Homebrew 鏡像源，可以幫助用户在阿里、清華、中科大等多個鏡像源之間切換。
2. `x brew proxy` : 與 mirror 不同的是，proxy 是用於設置 Homebrew 的代理，可以設置全局代理，也可以設置僅對當前 Shell 有效的代理。
3. `x brew analytics data` :
   - 通過 [Homebrew Formulae](https://formulae.brew.sh/analytics/) 網站作為數據來源，獲取 Homebrew 官方統計的軟件下載量數據。
   - 可以通過 `--json|--csv` 等參數輸出 JSON 或 CSV 格式的數據。
   - 默認情況下會以 TUI 的形式打開 x-cmd 專用的 csv app ，我們會將數據以表格的形式，並默認以下載量從大到小進行排序。
4. `x brew` | `x brew analytics` : 當然，你也可以什麼都不用輸入，直接使用 `x brew` 或 `x brew analytics` 來通過交互式 UI 來選擇需要安裝的應用以及查看應用的下載量數據。

## Usage

```sh
x brew
```