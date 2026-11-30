---
url: /mod/ollama/cookbook-1.md
---

# x ollama - 本地大語言模型運行工具

想要在本地運行大語言模型？Ollama 讓你輕鬆實現！`x ollama` 封裝了 Ollama，提供便捷的本地 AI 體驗。

## 快速上手

```sh
x ollama                # 啓動對話
x ollama chat llama2   # 與 llama2 對話
```

## 核心功能

### 模型管理

```sh
x ollama list           # 列出已下載模型
x ollama pull llama2   # 下載模型
x ollama rm llama2     # 刪除模型
```

### 模型運行

```sh
x ollama run llama2    # 運行模型
x ollama chat          # 對話模式
x ollama generate      # 生成模式
```

### 快捷操作

```sh
x ollama <model> "問題" # 快速問答
```

## 支持的模型

*   Llama 2
*   Mistral
*   Code Llama
*   Orca
*   Vicuna

::: tip
第一次使用需要下載模型，耗時較長。下載完成後，後續使用將非常快速！
:::

## 適用場景

*   本地 AI 體驗
*   隱私敏感場景（數據不離開本地）
*   離線使用
*   開發測試
