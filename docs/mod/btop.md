---
url: /mod/btop.md
---
# x btop

btop（https://github.com/aristocratos/btop）是一個資源監控器，

顯示處理器、內存、磁盤、網絡和進程的使用情況和統計信息。

本模組優先使用本地 btop 命令，如果沒有，將通過 pixi（Linux&#124;macOS）

下載並運行，無需安裝，不影響環境和系統依賴。Windows 則通過 scoop 來安裝並使用 btop。



內存分析關鍵功能：
- 預設 1：以進程為中心的視圖，顯示每個進程的詳細內存
- 交互式過濾：按名稱或 PID 過濾進程
- 按內存排序：按 'm' 鍵按內存使用排序
- 快捷鍵：'p' / 'Shift+p' 在 4 種預設視圖間切換
- 幫助面板：按 '?' 查看完整鍵盤快捷鍵


::: tip 【btop 預設視圖快速切換】
btop 提供 4 種預設視圖，通過以下方式切換：


1. 啓動時指定：x btop -p &lt;num&gt;

   -p 0: 默認視圖（顯示所有資源）

   -p 1: 進程優先視圖（適合內存分析）

   -p 2: CPU 優先視圖

   -p 3: 網絡優先視圖


2. 運行時切換：
   - 按 'p'：切換到下一個預設
   - 按 'Shift+p'：切換到上一個預設



【內存分析最佳實踐】


1. 使用 x btop -p 1 啓動（進程優先視圖）
2. 按 'm' 按內存使用排序
3. 輸入進程名過濾（如 'chrome'）
4. 按 '?' 查看更多快捷鍵



常用快捷鍵：

  m     - 按內存排序

  c     - 按 CPU 排序

  n     - 按進程名排序

  /     - 搜索過濾

  f     - 凍結更新

  ?     - 幫助面板

  q     - 退出
:::


## Examples

啓動 btop 查看實時系統資源

```sh
x btop
```

以進程優先視圖啓動（最適合內存分析）

```sh
x btop -p 1
```

顯示 btop 幫助

```sh
x btop -- -h
```

以 CPU 優先預設啓動

```sh
x btop -- --preset 2
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x btop --](/mod/btop/--.md) | 直接運行 btop 命令 |
