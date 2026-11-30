---
url: /mod/ccal.md
---
# x ccal

ccal 模組是專為中文用户設計的終端日曆工具，支持農曆、節氣和傳統節日的顯示。

它以簡潔的方式呈現公曆與農曆對照日曆，並提供干支紀年、黃曆宜忌、六曜等信息，

適合查閲每日黃曆或節日安排。



AI Agent 友好：
- 結構化輸出（YML/TSV/CSV），專為 AI 解析和工具集成設計
- 豐富的調休放假數據：節假日、調休上班、週末安排
- 離線優先：農曆數據本地打包，無需調用外部 API
- 精確的農曆日期轉換，支持閏月
- 全年放假計劃支持，助力日程規劃類 Agent


::: tip 輸出模式自動檢測：
- TTY (終端): 彩色表格輸出
- Pipe/非TTY: YML 或 TSV 格式輸出（AI 可解析）

可通過 --yml&#124;--tsv&#124;--csv&#124;--tty 強制指定格式
:::


## Examples

交互式查看日曆，等同於 'x ccal fz'

```sh
x ccal
```

查看 2026 年 5 月 9 號的日曆

```sh
x ccal info --yml 2026-05-09
```

查看今天的日曆

```sh
x ccal t
```

列出 2026 年 5 月的月數據

```sh
x ccal ls --yml 2026-05
```

列出 2026 年的年數據

```sh
x ccal ls --yml 2026
```

查看 2026 年 5 月 9 號前後7天

```sh
x ccal around --yml 2026-05-09
```

查看 2026 年 5 月起的放假和週末安排

```sh
x ccal tiaoxiu --yml 2026-05-01
```

查看未來30天放假安排

```sh
x ccal tiaoxiu -n 30
```

查看 2026 年全年放假

```sh
x ccal tiaoxiu -n 365 2026-01
```

只顯示假期和調休日，排除普通週末休息

```sh
x ccal tiaoxiu --hide-plain-rest -n 30
```

交互式查看每月的節氣、放假、調休上班日期

```sh
x ccal fzm
```

## Usage

```sh
x ccal [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cfg` | 管理日曆中星期的命名、黃曆宜忌是否顯示等配置 |
| `--cur` | 當前會話 ccal 默認值管理 |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ccal fz](/mod/ccal/fz.md) | 使用 fzf 交互式查看日曆，可快速跳轉到指定日期或節日 |
| [x ccal fzm](/mod/ccal/fzm.md) | 交互式查看每月的節氣、放假、調休上班日期 |
| [x ccal fzy](/mod/ccal/fzy.md) | 交互式查看每年的傳統節日日期、生肖、閏月 |
| [x ccal around](/mod/ccal/around.md) | 查看指定日期前後7天（共15天）的日曆數據。



提供數據：日期、農曆、值星、星期、節氣、休息/工作(休/工)、宜、忌、假日 |
| [x ccal tiaoxiu](/mod/ccal/tiaoxiu.md) | 查看從指定日期開始的放假安排。



輸出字段：日期、星期、休息/工作(假/工/休)、原因
- 假 = 假日（法定假日或假期相鄰週末）
- 工 = 工作日（調休上班）
- 休 = 休息日（普通週末） |
| [x ccal info](/mod/ccal/info.md) | 查看指定日期的詳細日曆信息，默認為當日。



提供字段：日期、農曆、農曆月大小、值星、星期、干支、節氣、下個節氣、假日、休息/工作、宜、忌 |
| [x ccal ls](/mod/ccal/ls.md) | 以多種格式列出日曆數據（按日/周/月/年查看）。



提供的數據：
- 日/月視圖: 日期、農曆、值星、星期、節氣、休息/工作(休/工)、宜、忌、假日
- 月彙總: 年月、節氣列表、調休放假、調休上班
- 年視圖: 生肖、閏月、春節、清明、端午、中秋 |
| [x ccal update](/mod/ccal/update.md) | 更新 ccal 資源包 |
| [x ccal datadir](/mod/ccal/datadir.md) | 顯示 ccal 資源數據的本地路徑與下載地址；若未安裝，則提示安裝方式與下載地址 |
