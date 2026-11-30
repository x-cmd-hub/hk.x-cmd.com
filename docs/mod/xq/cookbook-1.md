---
url: /mod/xq/cookbook-1.md
---

# xq - 你的XML和HTML瑞士軍刀

在處理XML和HTML數據時，常常會遇到格式雜亂、難以提取特定信息等難題。xq，這款強大的命令列工具，就像你的瑞士軍刀一樣，能幫你輕鬆應對各種挑戰！它能格式化凌亂的代碼，精準提取所需數據，甚至還能將數據轉換成易於使用的JSON格式。讓我們一起快速上手，體驗xq的強大功能吧！

`x xq` 模組會自動為你準備好xq工具，並提供交互式repl等便捷功能。

## 格式化XML和HTML：讓代碼賞心悦目

xq最令人稱道的功能之一就是它強大的格式化能力。它能將雜亂無章的XML和HTML代碼變得井然有序，提高可讀性和可維護性。

**格式化XML文件：**

只需一條簡單的命令：

```bash
x xq <你的XML文件路徑>
```

將`<你的XML文件路徑>`替換成你的XML文件路徑即可。xq會自動幫你美化XML代碼，並以清晰的格式顯示出來。

**格式化HTML文件：**

對於HTML文件，只需添加`-m`參數：

```bash
x xq -m <你的HTML文件路徑>
```

同樣，將`<你的HTML文件路徑>`替換成你的HTML文件路徑。

**處理管道中的XML數據：**

如果你的XML數據來自管道，例如：

```bash
x html testdata 301 | x xq
```

xq也能完美處理，直接將管道輸出的XML數據格式化。

## XPath和CSS選擇器：精準提取所需數據

xq的真正威力在於它強大的數據提取能力。你可以使用XPath和CSS選擇器，像外科醫生一樣精準地提取目標數據。

**XPath選擇器：**

- 提取所有名為"body"的節點的文本內容：

```bash
x html testdata 301 | x xq -x "//body"
```

- 提取所有"h1"節點的"code"屬性的值：

```bash
x html testdata 301 | x xq -x "//h1/@code"
```

**CSS選擇器：**

- 使用CSS選擇器"body > center"提取內容：

```bash
x html testdata 301 | x xq -q "body > center"
```

- 提取匹配CSS選擇器"head > center"的節點的"attr"屬性的值：

```bash
x html testdata 301 | x xq -q "head > center" -a attr
```

- 提取包含標籤的"head"節點內容：

```bash
x html testdata 301 | x xq -n -q "head"
```

## JSON輸出：與其他工具無縫銜接

xq不僅能提取數據，還能將提取的數據轉換成JSON格式，方便你與其他工具和工作流程無縫銜接。

```bash
x html testdata 301 | x xq -j
```

這條命令會將處理後的XML/HTML數據轉換成JSON結構。你可以使用`--compact`和`-d`（設置最大深度）等選項來調整JSON輸出的格式。

## 高級選項：掌控細節

xq還提供一些高級選項，讓你能更精細地控制它的行為：

- `-c|--color`:  啓用彩色輸出，讓結果更醒目。
- `--no-color`: 禁用彩色輸出。
- `--indent <number>`: 設置縮進空格數，控制代碼的排版。
- `--tab`: 使用製表符進行縮進。
- `-e|--extract <selector>`: 提取單個節點，更精準地定位目標數據。

::: tip
xq 支持 XPath 和 CSS 選擇器，可以精準提取 XML/HTML 中的數據
:::

## 總結：告別XML/HTML處理難題

xq是一款功能強大、靈活易用的XML和HTML處理工具。它集格式化、數據提取和JSON轉換於一身，是每個開發者和數據科學家的得力助手。趕快動手試試這些示例，探索xq的更多功能，告別XML/HTML處理的煩惱吧！
