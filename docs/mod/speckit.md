---
url: /mod/speckit.md
---
# x speckit

為 Spec Kit 設計的增強模組，幫助用户快速安裝並使用其核心組件 Specify CLI（命令：specify）。

Spec Kit 是一個用於規範驅動開發（Spec-Driven Development）的工具，它可以引導開發者和 AI 工具規範化 “需求→計劃→任務→實現” 的流程。

這套方法旨在消除“感覺式編程”帶來的不確定性，確保開發過程的每一步都緊扣最初設定的目標，從而實現高度可預測、高質量的產出。

## Examples

在當前目錄初始化（交互式選擇 AI）

```sh
x speckit init
```

初始化 my-project 目錄並指定 AI 為 claude

```sh
x speckit init my-project --ai claude
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x speckit init](/mod/speckit/init.md) | 從最新的模板初始化一個新的 Specify 項目（等同於 `x speckit specify init`） |
| [x speckit check](/mod/speckit/check.md) | 檢查所有必需的工具是否已安裝 |
| [x speckit specify](/mod/speckit/specify.md) | 使用 specify 命令 |
