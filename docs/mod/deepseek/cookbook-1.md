---
url: /mod/deepseek/cookbook-1.md
---

# x deepseek - 命令列集成 DeepSeek AI 服務

## 獲取 DeepSeek 的 API KEY

對於新用户，`DeepSeek` 免費提供了價值 `10` 元人民幣的 `API` 額度，供您體驗其 AI 服務。

::: tip
註冊並登錄 DeepSeek 賬號後，你可以在 https://platform.deepseek.com/api_keys 獲取 API Key
:::

註冊並登錄 `DeepSeek` 賬號後，你可以在 [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) 獲取 `DeepSeek API Key`。

獲取方法如下：

::::ol
:::li 訪問 API Keys 頁面
訪問 [https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys) 網頁
:::

:::li 創建新的 API Key
點擊網頁左側菜單的 `API keys` 選項 -> 點擊 `Create new API key` 按鈕
![deepseek.api_key_1.webp](/image/mod/deepseek.api_key_1.webp)
:::

:::li 填寫名稱並創建
在彈出的表單中填寫 `Name` -> 點擊 `Create API key` 按鈕
![deepseek.api_key_2.webp](/image/mod/deepseek.api_key_2.webp)
:::

:::li 複製 API Key
創建成功後，點擊 `Copy` 按鈕將 `API keys` 複製到剪貼板
![deepseek.api_key_3.webp](/image/mod/deepseek.api_key_3.webp)
:::
::::

::: warning
請妥善保管您的 API Key，避免泄露
:::

## 初始化 x-cmd 的 deepseek 配置

`x-cmd` 提供了便捷的命令來配置 `DeepSeek` 服務，並在命令列中直接訪問 `DeepSeek` 的 `AI` 功能。

運行以下命令，即可快速為您完成配置：

```sh
x deepseek init
```

![init.webp](/image/mod/deepseek.init.webp)

運行該命令後，您將看到一個 TUI 配置界面。在此界面中，您只需將獲取的 `DeepSeek API Key` 粘貼到指定位置，然後移動到 `execute` 處按下回車鍵即可完成初始化配置。

## 使用 DeepSeek AI 服務

`x-cmd` 提供 `@ds` 命令在命令列中使用 `DeepSeek` 的 `AI` 服務。

::::ul
:::li 獲取即時幫助和答案
```sh
@ds "一條命令：更改文件的所有者"
```
![deepseek.chat_1](/image/mod/deepseek.chat_1.cn.webp)
:::

:::li 解讀代碼文件
```sh
@ds -f ./code.py "檢查代碼是否存在潛在問題"
```
![deepseek.chat_2](/image/mod/deepseek.chat_2.cn.webp)
:::

:::li 分析命令運行結果
```sh
jq --help | @ds
jq --help | @ds "如何提取JSON文件中指定字段的值"
```
![deepseek.chat_3](/image/mod/deepseek.chat_3.cn.webp)
:::
::::

您可以通過上述方式將 `DeepSeek AI` 集成到工作流中，以便在開發工作中隨時隨地使用 `DeepSeek AI`。

---

[更多] 如果想進一步瞭解 deepseek 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/deepseek
