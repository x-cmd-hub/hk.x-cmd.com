---
url: /mod/seq.md
---
# x seq

生成數字序列，功能與 GNU seq 相同，但採用緊湊的冒號分隔範圍語法（`start:step:end`），並支持對每個元素調用 shell 命令或注入函數。



與 GNU seq 的差異：
- 使用 `:` 作為範圍分隔符——`x seq 1:10` 代替 `seq 1 10`
- 支持 shell 調用——傳入 shell 表達式、`eval` 命令或函數名來處理每個數字
- 支持 awk 內聯代碼——用 `{ ... }` 調用 awk 進行迭代和處理
- 默認純 shell 循環——無外部進程開銷，適合小範圍數據


::: tip
在 awk 模式中，循環變量為 `e`。例如 `{ print e ** 2; }` 打印平方。
:::

::: tip
使用 `awk` 前綴可傳入完整的 awk 程序（含 BEGIN/END 塊）：`x seq awk 1:10 '...'`。
:::

::: tip
範圍語法：`end` → 1 到 end；`start:end` → start 到 end（自動步長）；`start:step:end` → 完全控制。
:::

::: tip
遞減序列自動檢測：`x seq 10:1` 生成 10, 9, …, 1（步長自動變為 -1）。
:::

::: tip
默認使用純 shell 循環（不調用外部命令）——小範圍數據避免進程啓動開銷。大數據量或複雜處理請用 `{ ... }` awk 模式。
:::

::: tip
遞減序列自動檢測（如 `x seq 10:1` 生成 10 到 1）。GNU seq 需顯式指定負步長（`seq 10 -1 1`），`seq 10 1` 無輸出。BSD seq 與 `x seq` 一樣自動推斷方向。
:::


## Examples

輸出 1 到 10（等同於 `seq 1 10`）。

```sh
x seq 10
```

輸出 5 到 10。

```sh
x seq 5:10
```

遞減輸出 10 到 1（自動步長 -1）。

```sh
x seq 10:1
```

以步長 5 輸出 0, 5, 10, …, 50。

```sh
x seq 0:5:50
```

使用 awk 內聯代碼輸出 1 到 10 的平方。

```sh
x seq 1:10 '{ print e ** 2; }'
```

使用 shell 算術表達式輸出平方。

```sh
x seq 1:10 '"$((e**2))"'
```

用零填充輸出 001 到 010。

```sh
x seq 1:10 eval 'printf "%03d\n" "$e"'
```

使用 shell 函數處理每個數字。

```sh
pow(){ printf "%s\n" "$((e**2))"; }; x seq 1:10 pow
```

完整 awk 模式帶 BEGIN 塊——迭代時累加 A。

```sh
x seq awk 1:10 '{ print (A+=10) "\t" e }; BEGIN{ A=1; }'
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x seq awk](/mod/seq/awk.md) | 使用 `x seq awk <range> '<awk-body>'` 運行完整的 awk 程序。迭代由 awk 內部驅動。awk 主體需定義 `iter(e)` 函數體（默認：`{ print e; }`）。可包含 BEGIN/END 塊用於初始化和收尾。 |
