---
url: /mod/hotkey/cookbook-1.md
---

# 不會寫命令？按 Ctrl+X 讓 AI 幫你

每次在終端敲命令，是不是經常遇到這些情況：

- 命令參數太複雜，記不住怎麼寫？
- 輸錯命令滿屏 error，不知道哪裏有問題？
- 百度搜索半天，還是不確定正確寫法？

**按 Ctrl+X，AI 幫你搞定！** 這是 x-cmd 提供的終端 AI 助手功能，只需按一下快捷鍵，描述你的需求，AI 就能給你正確的命令。

## 快速上手

```bash
# 配置 AI 助手
x hotkey co init

# 將 AI 助手與 Ctrl+X 快捷鍵綁定
x hotkey use co
```

啓用後，**在任何命令執行出錯或不會寫時，按 Ctrl+X 即可喚醒 AI 助手**。

## 應用場景

### 場景 1：命令不會寫

你想刪除三天前修改的文件，但不記得 `find` 命令的參數。按 **Ctrl+X** 呼出 AI 助手，然後輸入你的需求：

```
🤖: 我想刪除三天前修改的文件
```

AI 馬上給你正確的命令：

```bash
find . -mtime +3 -type f -exec rm {} \;
```

### 場景 2：錯誤信息看不懂

你運行 `docker` 命令，結果滿屏英文錯誤，看得頭皮發麻：

```
$ docker run nginx
docker: Error response from daemon: driver failed programming external connectivity on endpoint web:
Error starting userland proxy: listen tcp4 0.0.0.0:80: bind: address already in use.
```

按 **Ctrl+X** 呼出 AI，把錯誤信息貼給它：

```
🤖: 這個錯誤是什麼意思？怎麼解決？
```

AI 立刻分析錯誤原因並給出解決方案：

```
端口 80 被佔用，需要先停止佔用端口的進程，或者使用其他端口：
docker run -p 8080:80 nginx
```

**再也不用複製錯誤信息去百度搜了！**

### 場景 3：跨平台命令

你在公司用 macOS，回家用 Linux 服務器，某些命令參數不一樣：

```
$ tar -I pigz -cf archive.tar.gz folder/
tar: unrecognized option '-I'
```

按 **Ctrl+X** 呼出 AI，描述你的問題：

```
🤖: 這個命令在 macOS 上為什麼不能用？
```

AI 知道當前是 macOS，給出兼容寫法：

```
macOS 上沒有 pigz，使用系統自帶的 gzip 即可：
tar -czvf archive.tar.gz folder/
```

## 對比瀏覽器搜索

| 場景 | 瀏覽器搜索 | 按 Ctrl+X |
|------|----------|-----------|
| 查命令寫法 | 搜"linux 刪除三天前文件命令"，翻n條結果，對比哪個靠譜 | 描述需求，AI 直接給答案 |
| 解決報錯 | 複製錯誤信息 → 粘貼搜索 → 找Blog → 對比解決方案 | 把錯誤貼給 AI → 秒得解決方案 |
| 查參數用法 | 搜"tar 命令參數" → 看長篇 man 手冊 | 問 AI → 簡單易懂的中文解釋 |

**效率提升**：

- 不用切換窗口（瀏覽器 ↔ 終端）
- 不用翻廣告和垃圾內容
- AI 認識你的系統，給出的答案更精準

## 常見問題

### Q: 按 Ctrl+X 沒反應？

- 首先運行 `x hotkey use co` 啓用功能
- Bash 3.x 需要按兩次 Ctrl+X，Bash 4.x/Zsh 按一次即可
- 確保當前終端是 Bash 或 Zsh

### Q: 需要配置 API 密鑰嗎？

需要的。首次使用會引導你配置 AI 提供商（OpenAI、Claude 等）的 API 密鑰。

### Q: 支持哪些 AI 提供商？

支持主流 AI 服務：OpenAI、Claude、DeepSeek、Gemini、通義千問等。

