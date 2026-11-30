---
url: /mod/tldr/cookbook-2.md
---

# AI 時代的 tldr

如今，藉助大語言模型（LLM）來查詢、生成命令的方案已非常豐富。

例如，x-cmd 提供的 [co 模組 `alias ,=co`）](/mod/co.md) 或 [`@gemini`](/mod/gemini.md)，都可以實現智能命令生成：

```bash
, 創建 gitlab repo
```

```bash
@gemini 創建 gitlab repo
```

## 避免 LLM 幻覺，結合 TLDR 更可靠

對於部分冷門或複雜命令，LLM 可能會出現“幻覺”生成錯誤命令。這時，可以將 TLDR 的權威內容作為知識補充，提供給 LLM，提升生成準確性。

```bash
x tldr gh-issue | @gemini -p "創建所有 label 為 beginner 的 issue"
```

## 作為知識庫，快速篩選和了解相關命令

TLDR 也是極佳的命令知識庫。你可以用模糊搜索快速篩選和了解相關命令：

```bash
x tldr fz
```

## 藉助搜索引擎，拓展模糊查找能力

還可以結合搜索引擎，進一步提升模糊查找體驗：

```bash
x tldr bing
```
