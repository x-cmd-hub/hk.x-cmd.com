---
url: /mod/nano.md
---
# x nano

封裝 nano 編輯器，提供自動按需安裝功能。在 macOS 上檢測到系統自帶的 pico（偽裝為 nano）時， 會自動切換到功能更完整的 GNU nano。支持所有原生 nano 命令列參數。


::: tip 若要將光標定位到文件的特定行，可在文件名前加上帶 '+' 的行號。列號可在逗號後添加。
當文件名為 '-' 時，nano 從標準輸入讀取數據。
:::

::: tip 在 macOS 上，系統自帶的 "nano" 實際上是 pico，無法加載 nanorc 配置文件。
此命令會自動檢測 pico 並下載 GNU nano 直接使用，不影響系統。
:::


## Examples

使用 nano 編輯 myfile.txt 文件

```sh
x nano myfile.txt
```

打開文件並將光標定位到第 10 行

```sh
x nano +10 myfile.txt
```

打開文件並將光標定位到第 10 行第 5 列

```sh
x nano +10,5 myfile.txt
```

打開 nano 相關文檔和資源鏈接菜單

```sh
x nano --open
```

## Usage

```sh
x nano <#n>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#n` | 繼承 `nano` 命令和參數 |
