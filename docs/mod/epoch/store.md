---
url: /mod/epoch/store.md
---
# x epoch store

基於 store 目錄的 epoch 文件操作（write / read / is / rm），支持 --store/--fp 路徑覆蓋


::: info
路徑解析：--fp &lt;path&gt; 覆蓋一切；否則用 &lt;--store&gt;/&lt;key&gt;；默認 --store=$___X_CMD_ROOT_DATA/epoch/store
:::

::: tip
想快速檢查 store 裏的文件是否新鮮？直接 `x epoch store --le 5m <key>`，省略子命令默認就是 is
:::

::: tip
寫入了元數據行（如 key=v version=2）？`read` 只取第一行 epoch，其他行用 `cat` / `tail -n +2` / `awk` 取
:::

::: tip
需要毫秒精度？write 加 --real，文件裏就是 1710000000.123；is 看到小數點自動用毫秒精度
:::


## Examples

示例: 標記 build 產物的寫入時間

```sh
x epoch store write build-artifacts
```

示例: 1 小時內的 build 產物視為新鮮

```sh
x epoch store is --le 1h build-artifacts
```

示例: 讀取 build 時間戳（腳本中可比較）

```sh
x epoch store read build-artifacts
```

示例: 清理 build 標記（缺失不報錯）

```sh
x epoch store rm build-artifacts
```

場景: 軟件包元數據 + 7 天 TTL 完整流程

```sh
x epoch store write pkg-meta && x epoch store is --le 7d pkg-meta
```

場景: 寫完後查看完整文件（含元數據行）

```sh
x epoch store write pkg-meta && cat "$(x epoch store which pkg-meta)"
```

場景: 用户緩存目錄的時間戳 + 1 天 TTL 檢查

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" && x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x epoch store write](#x-epoch-store-write) | 寫入當前 epoch 到 store 下的 &lt;key&gt;（第 1 行是 epoch，後續行是元數據） |
| [x epoch store read](#x-epoch-store-read) | 讀取並打印 store 下的 &lt;key&gt;（只讀第 1 行 epoch） |
| [x epoch store is](#x-epoch-store-is) | 檢查 store 下的 &lt;key&gt; 是否在指定範圍內（必須顯式指定 --le 或 --ge） |
| [x epoch store exist](#x-epoch-store-exist) | 檢查 store 下的 &lt;key&gt; 文件是否存在（走 store 解析，返回 0/1，無輸出） |
| [x epoch store rm](#x-epoch-store-rm) | 刪除 store 下的 &lt;key&gt;（文件缺失不報錯） |
| [x epoch store which](#x-epoch-store-which) | 打印 store 下的 &lt;key&gt; 實際路徑（不做文件操作，僅路徑解析） |


### x epoch store write

寫入當前 epoch 到 store 下的 &lt;key&gt;（第 1 行是 epoch，後續行是元數據）


- **Examples**:

示例: 標記 build 產物的寫入時間

```sh
x epoch store write build-artifacts
```

示例: 用 real 格式寫入（is 自動識別毫秒精度）

```sh
x epoch store write --real build-artifacts
```

示例: 寫入 epoch 後追加元數據行；用 --fp 寫到用户緩存目錄

```sh
x epoch store write --fp "$HOME/.local/cache/myapp.start.epoch" k=v ver=2
```

- **Usage**:

```sh
x epoch store write [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--real` | 寫帶毫秒小數的實數（1710000000.123），is 自動啓用毫秒精度 |
| `--store` &lt;dir&gt; | 覆蓋 store 目錄（默認 $___X_CMD_ROOT_DATA/epoch/store） |
| `--fp` &lt;path&gt; | 顯式指定完整文件路徑（覆蓋 --store + &lt;key&gt;） |


### x epoch store read

讀取並打印 store 下的 &lt;key&gt;（只讀第 1 行 epoch）


- **Examples**:

示例: 讀取 build 產物的時間戳

```sh
x epoch store read build-artifacts
```

示例: 用 --fp 讀取用户緩存目錄的顯式路徑

```sh
x epoch store read --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Usage**:

```sh
x epoch store read [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--store` &lt;dir&gt; | 覆蓋 store 目錄 |
| `--fp` &lt;path&gt; | 顯式指定完整文件路徑 |


### x epoch store is

檢查 store 下的 &lt;key&gt; 是否在指定範圍內（必須顯式指定 --le 或 --ge）


- **Examples**:

示例: 1 小時內的 build 產物視為新鮮

```sh
x epoch store is --le 1h build-artifacts
```

示例: 軟件包元數據在 1 到 5 分鐘之間

```sh
x epoch store is --le 5m --ge 1m pkg-meta
```

示例: 用 --fp 檢查用户緩存目錄的 1 天 TTL

```sh
x epoch store is --le 1d --fp "$HOME/.local/cache/myapp.start.epoch"
```

示例: 緩存存在但超過 1 小時，需要重新生成

```sh
x epoch store is --ge 1h build-artifacts
```

- **Usage**:

```sh
x epoch store is [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--le`, `--in` &lt;duration&gt; | 上限：距今不超過此時間（必填，除非 --ge 已給）；--in 是同義詞 |
| `--ge` &lt;duration&gt; | 下限：距今至少此時間（如 1h 表示"至少 1 小時前"） |
| `--store` &lt;dir&gt; | 覆蓋 store 目錄 |
| `--fp` &lt;path&gt; | 顯式指定完整文件路徑（覆蓋 --store + &lt;key&gt;） |


### x epoch store exist

檢查 store 下的 &lt;key&gt; 文件是否存在（走 store 解析，返回 0/1，無輸出）


- **Examples**:

示例: 緩存文件存在則繼續

```sh
x epoch store exist build-artifacts
```

示例: 緩存存在且超過 1 小時——需要重新生成

```sh
x epoch store exist build-artifacts && x epoch store is --ge 1h build-artifacts
```

- **Usage**:

```sh
x epoch store exist [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--store` &lt;dir&gt; | 覆蓋 store 目錄 |
| `--fp` &lt;path&gt; | 顯式指定完整文件路徑 |


### x epoch store rm

刪除 store 下的 &lt;key&gt;（文件缺失不報錯）


- **Examples**:

示例: 清理 build 標記（缺失不報錯）

```sh
x epoch store rm build-artifacts
```

示例: 用 --fp 刪除用户緩存目錄的顯式路徑

```sh
x epoch store rm --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Usage**:

```sh
x epoch store rm [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--store` &lt;dir&gt; | 覆蓋 store 目錄 |
| `--fp` &lt;path&gt; | 顯式指定完整文件路徑 |


### x epoch store which

打印 store 下的 &lt;key&gt; 實際路徑（不做文件操作，僅路徑解析）


- **Examples**:

示例: 打印 &lt;store&gt;/build-artifacts 的完整路徑

```sh
x epoch store which build-artifacts
```

示例: 用 --store 查看備用目錄的解析路徑

```sh
x epoch store which --store /tmp/alt build-artifacts
```

示例: --fp 直接打印用户緩存目錄的顯式路徑

```sh
x epoch store which --fp "$HOME/.local/cache/myapp.start.epoch"
```

- **Usage**:

```sh
x epoch store which [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--store` &lt;dir&gt; | 覆蓋 store 目錄 |
| `--fp` &lt;path&gt; | 顯式指定完整文件路徑 |
