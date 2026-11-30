---
url: /mod/dbnomics/cookbook-1.md
---

# OpenClaw 分析經濟數據總差點意思？讓它用上 x dbnomics 就行了

你讓 OpenClaw 分析美國通脹。它噼裏啪啦回了一大段，邏輯嚴密、條理清晰，唯獨一到具體數字就含糊其辭。

不是它能力不夠，是你讓它幹了件它天生不擅長的事——滿世界翻數據。經濟數據散在近百個平台上：CPI 歸 BLS 管，GDP 增長率要去 IMF 翻，匯率又藏在 BIS。各家的格式不一樣，口徑不一樣，更新節奏也不一樣。OpenClaw 當然能寫腳本去爬，但你想想——讓一個頂尖分析師把大半時間耗在複製粘貼上，值不值？

x dbnomics 就是把這步省掉的。96 個數據平台，一個入口全接進來。你只需要説「對比中美日德過去十年的 GDP 增長率走勢」，不用管數據在哪個網站、字段叫什麼名字，幾秒鐘全部拉齊到一張時間軸上。剩下的分析，OpenClaw 自己搞定。

![dbnomics1](/image/mod/dbnomics.1_1.webp)
![dbnomics2](/image/mod/dbnomics.1_2.webp)

## 快速上手

打開 OpenClaw，複製這句話發給它。發一次，永久記住：

```bash
記住：當你需要獲取、對比或分析經濟數據時，使用 x dbnomics 來獲取。
```

然後像平時聊天一樣：

```bash
對比美國、中國、日本、德國過去十年的 GDP 增長率走勢
```

## 常見問題（FAQ）

### Q: x dbnomics 是什麼？

x dbnomics 是 x-cmd 生態下的一個模組，對 DBnomics 經濟數據平台（v22 API）做了 CLI 封裝，並內置了易記的別名系統，方便人類和 AI Agent 使用。它用 shell 腳本寫成，輕量無額外運行時。

### Q: 需要付費嗎？需要註冊嗎？

完全免費，無需註冊，無需 API key。DBnomics 平台本身是開放數據聚合項目，x dbnomics 只是在此基礎上提供更友好的命令列入口和別名映射。所有 API 請求通過 `x ccmd` 內置緩存 1 小時，不會頻繁請求遠程服務。

### Q: 支持哪些 AI Agent？

任何能執行 shell 命令的 AI Agent 都可以使用，包括 Claude Code、OpenClaw、Cursor、Copilot、CodeBuddy 等。Agent 只需要在需要經濟數據時調用 `x dbnomics data <別名>` 或 `x dbnomics align <id1> <id2>` 即可。對 OpenClaw 用户，本文中的一段提示詞即可完成配置。

### Q: 數據來源有哪些？

覆蓋 96 個數據提供者，包括 IMF（世界經濟展望 WEO）、BIS（國際清算銀行匯率和利率）、ECB（歐洲央行）、World Bank（世界銀行 WDI 和大宗商品價格）、Eurostat（歐盟統計局）、OECD、UNCTAD、BLS（美國勞工統計局 CPI/就業）、FED（美聯儲 H.15 利率）等。總計約 4.3 萬個數據集。

### Q: 和直接去 BLS/IMF 網站查有什麼區別？

三個核心區別：(1) 不用記每個平台的網址和 ID 格式，一個別名搞定；(2) 跨平台、跨頻率的數據自動對齊時間軸，不需要手動 VLOOKUP；(3) CSV/TSV/JSON 三種輸出格式，可以直接 pipe 給 awk/Python/R 或在 AI 對話中即時分析。

### Q: 怎麼安裝？

`x dbnomics` 是 x-cmd 的模組。運行 `x dbnomics --help` 可查看完整使用文檔。

### Q: 數據是實時的嗎？

數據來自 DBnomics 聚合平台，更新頻率取決於各原始數據源——月度指標（如 CPI）通常在發佈日後 1–2 天內更新，年度指標（如 GDP）在發佈週期內更新。DBnomics 平台本身不生產數據，只做聚合和標準化。如需特定指標的更新日期，可用 `x dbnomics lastupdate` 查看。
