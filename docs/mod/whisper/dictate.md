---
url: /mod/whisper/dictate.md
---
# x whisper dictate

音頻識別成文字

## Usage

```sh
x whisper dictate [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-f`, `--file` &lt;file dir&gt; |  | 需要識別的音頻文件路徑 |
| `-m`, `--model` &lt;name&gt; |  | 顯式指定模型進行識別 |
| `-o`, `-of`, `--output-file` &lt;name&gt; |  | 將結果輸出到文件中 |
| `-t`, `--threads` &lt;N&gt; |  | 計算期間要使用的線程數 |
| `-p`, `--processors` &lt;N&gt; |  | 計算期間要使用的處理器數 |
| `-ot`, `--offset-t` &lt;N&gt; |  | 時間偏移（毫秒） |
| `-on`, `--offset-n` &lt;N&gt; |  | 段索引偏移 |
| `-d`, `--duration` &lt;N&gt; |  | 要處理的音頻持續時間（毫秒） |
| `-mc`, `--max-context` &lt;N&gt; |  | 要存儲的文本上下文 tokens 的最大數量 |
| `-ml`, `--max-len` &lt;N&gt; |  | 字符段的最大長度 |
| `-bo`, `--best-of` &lt;N&gt; |  | 要保留的最佳候選人數 |
| `-bs`, `--beam-size` &lt;N&gt; |  | 用於光束搜索的光束尺寸 |
| `-wt`, `--word-thold` &lt;N&gt; |  | 單詞時間戳概率閾值 |
| `-et`, `--entropy-thold` &lt;N&gt; |  | 用於解碼器失敗的熵閾值 |
| `-lpt`, `--logprob-thold` &lt;N&gt; |  | 用於解碼器失敗的對數概率閾值 |
| `-l`, `--language` &lt;LANG&gt; |  | 口語語言 |
| `--prompt` &lt;PROMPT&gt; |  | 初始提示 |
| `-oved`, `--ov-e-device` &lt;DNAME&gt; |  | 用於編碼推理的 OpenVINO 設備 |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | 在 CSV 文件中輸出結果 |
| `--json` | 在 JSON 文件中輸出結果 |
| `--txt` | 在文本文件中輸出結果 |
| `--srt` | 在 srt(字幕) 文件中輸出結果 |
| `--karaok` | 輸出用於生成卡拉OK視頻的腳本 |
| `-fp`, `--font-path` | 卡拉 OK 視頻的等寬字體路徑 |
| `-ovtt`, `--output-vtt` | 在 vtt 文件中輸出結果 |
| `-sow`, `--split-on-word` | 拆分為單詞而不是 token |
| `-debug`, `--debug-mode` | 啓用調試模式 |
| `-tr`, `--translate` | 從源語言翻譯為英語 |
| `-di`, `--diarize` | 立體聲音頻分譜 |
| `-tdrz`, `--tinydiarize` | 啓用 tinydiarize（需要 tdrz 模型） |
| `-nf`, `--no-fallback` | 在解碼時不使用温度回退 |
| `-ojf`, `--output-json-full` | 在 JSON 文件中包含更多信息 |
| `-ps`, `--print-special` | 打印特殊 tokens |
| `-pc`, `--print-colors` | 打印顏色 |
| `-pp`, `--print-progress` | 打印進度 |
| `-nt`, `--no-timestamps` | 不打印時間戳 |
| `-dl`, `--detect-language` | 在自動檢測語言後退出 |
| `-ls`, `--log-score` | 記錄 tokens 的最佳解碼器分數 |
| `-ng`, `--no-gpu` | 禁用 GPU |
