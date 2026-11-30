---
url: /start/wen.md
---

# 漫談 X-CMD 之 `文` 義

**從效用上，X 取材於下面五個含義：**

::::ul
:::li Expression
思維的載體，意志的表達
:::
:::li Execution
執行
:::
:::li Extension
人類意志的延伸
:::
:::li Exploration
好奇和探索，是文明發展的核心動力
:::
:::li Cross
各種強大工具所形成的乘法效應
:::
::::

**從含義上 - 人與 X：**

人與 X 構成了 `文` 這個字，也是 x-cmd 團隊的圖騰。X 是工具，人是主體。

<div class="grid grid-cols-4 gap-x-4">
    <div class="flex items-end justify-center"><img src="/image/start/taowen.webp" alt="朱書陶文" /></div>
    <div class="flex items-end justify-center"><img src="/image/start/dazhuan.webp" alt="大篆" /></div>
    <div class="flex items-end justify-center"><img src="/image/start/xiaozhuan.webp" alt="小篆" /></div>
    <div class="flex items-end justify-center"><img src="/image/start/kaishu.webp" alt="楷書" /></div>
    <div class="text-center border rd mt-4 py-2 text-sm">朱書陶文</div>
    <div class="text-center border rd mt-4 py-2 text-sm">大篆</div>
    <div class="text-center border rd mt-4 py-2 text-sm">小篆</div>
    <div class="text-center border rd mt-4 py-2 text-sm">楷書</div>
</div>

## X 與 `文` 圖騰

2019 年，我實現了可以到處運行 TypeScript 和 JavaScript 的 TypeShell（用 [upx](/pkg/upx.md) 壓縮後的 15 兆的單可執行文件），但不久，就發現 [npx](/mod/npx.md) 和 [deno](/pkg/deno.md)，這兩個工具讓我意識到必須要將目標升化為任何的代碼 -- Execute Any script ... 很自然，就以 `x` 為命令。

在這個過程中，我用 TypeScript、Golang、C、Bash 分別嘗試進行實現，最終採用了甚不熟悉的 Shell+ AWK 作為實現的最終方案。經過三年努力，x-cmd 最終成形，已可實用。在這個過程中，`x` 和 `文` 逐漸變成了我們的 `"部落圖騰"`。

結合對 x-cmd 的能力，關於 `x` 這個圖騰，作為 `部落祭師` 的我也有了一些奇奇怪怪的解析。

### 雷神之錘、雲、閃電

::::ol
:::li 強大的執行命令工具 Execution
可以基於 x-cmd ，下載二進制或者腳本，實現任何功能 -- 就好比雷神的錘子。
:::

:::li 由雲計算所帶來本地能力的擴展 Extension
x-cmd 的目標是利用網絡，將雲的能力引進到 terminal。
:::

:::li CROSS 與乘法效應
在開發的過程中，我意識到，各種雲的 CLI 和本地命令工具的組合使用，能夠產生巨大的乘法效應，也符合 Unix 的設計哲學 -- 以文本為聯結載體，小而美的工具組合解決問題。
:::

:::li 雲而生的閃電
雷神之錘最強的能力來自 `雲` 而生的閃電。這個意象，暗合了人在使用 x-cmd 作為粘結所整合本地和雲上的能力，所帶來超強組合能力。
:::
::::

### 朱書文字 與 '文' 字圖騰

::::ol
:::li 考古發現
在不斷思考編程語言、人類語言、文字的過程中，我看到一個有意思的考古發現，[朱書文字](https://zh.wikipedia.org/wiki/%E6%9C%B1%E4%B9%A6%E6%96%87%E5%AD%97)。
:::

:::li 四千年的傳承
雖然朱書文字不是一個成熟的書寫系統，但四千年過去了，陶文中的那個符號（`文`）在後人看來是如此熟悉。
:::

:::li 文明的起點
有趣的是，這個 `文` 字符號，是當今中文考古能認的最早的文字。而文字的出現是人類抽象能力和文明裏程碑事件，標誌着文明的開始。當我們看到 `文字` 這些詞彙，裏面的 `文` 字更讓我們無比感慨。
:::

:::li 人在上，乂在下
細看朱書 `文` 字，可以看到 `人` 在上 `乂` 在下：

- **人在上，不再是天象在上**：人試圖發現並掌握規律
- **關於 '乂'**：單字可以理解為除草（農耕文明），引申為治理之義。但是單以文的字型，根據《説文解字》，則是象。這個其實很形象。因為 `乂` 很像是龜殼的裂紋，例如八卦中的六爻中的 `爻`，也是因此而生
- **象之，紋之，名之，律之**：迷信終究結束，規律不斷迭代。理性之光初現，人類文明開始
:::

:::li 圖騰之兩維
這就是我所取的意象，人與 X，構成了這個圖騰之兩維。
:::

:::li 思維的載體
`文` 不僅是交流，更是思維的載體；文字所序列化的，是文明，是後世人類在大腦中所裝的操作系統。
:::

:::li 陶文中的另外一個字
有意思的是，陶文中的兩個字，既有被解讀為文堯，也有被解讀為文命、文令。

- 堯以文德號令天下是漢儒的美麗傳説，[竹書紀年](https://zh.wikipedia.org/wiki/%E7%AB%B9%E6%9B%B8%E7%B4%80%E5%B9%B4) 雖然不見得完全真實，但所描述的更貼合人性，[陶寺扁壺何以朱書"文令"](https://www.cssn.cn/kgxc/kgxc_kgsb/202308/t20230803_5676783.shtml)
- 另外一個解讀為文易，易這個字，很有趣，有很多想像空間。這也算是先人留給我們的浪漫吧
:::
::::

### 人 x AI

::::ul
:::li 思維的風雲際會
人類思維的風雲際會，總讓人激動不已，只是我們日後不斷見證的是，交流思維的一方，更多的是 LLM/AI。
:::
:::li 人類文明的下一個階段
這是人類文明的下一個階段：人 x AI。
:::
::::

## 最後

風雲變幻之世，人類對未知的乘風破浪，是文明源源不斷的前進動力。這就是 `人` 與 `x` 的故事。這個 x 可以是平白無奇，也可以是精彩紛呈。你來決定。

## 參考

- [文部](https://zh.wikipedia.org/wiki/%E6%96%87%E9%83%A8)
- [朱書文字](https://zh.wikipedia.org/wiki/%E6%9C%B1%E4%B9%A6%E6%96%87%E5%AD%97)
- [陶寺扁壺何以朱書"文令"](https://www.cssn.cn/kgxc/kgxc_kgsb/202308/t20230803_5676783.shtml)
