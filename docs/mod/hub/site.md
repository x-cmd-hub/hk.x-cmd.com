---
url: /mod/hub/site.md
---
# x hub site

AI 站點 — 查詢 Skill 模板，創建和管理 AI 生成的網頁


::: tip Hub Site Phase 2 採用 Page→Entry（增量追加）模型：模板（HTML/CSS）+ 數據（Entry 數組）+ 圖片。
AI Agent 典型流程：
1. 執行 `x hub site skill ls` 獲取可用的 Skill 模板列表
2. 執行 `x hub site skill info <skillId>` 獲取 Skill 的提示詞（content）、entrySchema 和示例 HTML 地址
3. 根據 Skill 的提示詞生成單文件 HTML 頁面（或包含 index.html 的 ZIP 文件）
4. （可選）按照 pageSchema 構造 templateSchema JSON，通過 `--data` 傳入
5. 執行 `x hub site create --skill <skillId> --title <title> [--data <json>] <file>` 創建 Page
6. 讀取輸出中的 Share URL，展示給用户
7. 後續追加內容用 `x hub site entry add`；上傳圖片用 `x hub site media upload`；替換模板用 `x hub site template update`



注意：
- 單個模板/圖片文件最大 5MB；單個 Entry JSON 最大 256KB；ZIP 分享包最大 50MB
- 創建 Page 頻率限制 10/min，Entry/媒體操作 20/min，模板替換 5/min
- Entry 系統字段（entryId/createdAt/updatedAt）由服務端生成，傳入會被忽略
- 模板文件名必須是扁平名，禁止包含 `/`、`\`、`..`
:::

::: tip ZIP 文件要求：如果上傳的是 ZIP 文件，必須包含 index.html 作為入口頁面。
單文件 HTML 直接上傳即可，無需打包為 ZIP。
:::

::: tip `--data` 參數在 `site create` 和 `site template update` 中作為 templateSchema（JSON 字符串），
用於配置頁面模板的元數據，可留空。Entry 的字段使用 `site entry add --field key=value` 傳入，

必須符合 Skill 的 entrySchema 定義。
:::


## Examples

列出所有可用的 Skill 模板

```sh
x hub site skill ls
```

查看 Skill &lt;skillId&gt; 的詳情（含提示詞和 Schema）

```sh
x hub site skill info <skillId>
```

使用 Skill 模板創建站點（Page），上傳 HTML/ZIP 文件

```sh
x hub site create --skill <skillId> --title <title> <file>
```

列出所有站點

```sh
x hub site ls
```

查看站點詳情和條目（Entry）數量

```sh
x hub site info <siteId>
```

為站點 &lt;siteId&gt; 追加一條 Entry

```sh
x hub site entry add <siteId> --field text=<hello>
```

列出站點 &lt;siteId&gt; 的所有 Entry

```sh
x hub site entry ls <siteId>
```

上傳圖片到站點，返回可在 Entry 中引用的相對路徑

```sh
x hub site media upload <siteId> <image>
```

替換站點模板文件（保留所有 Entry 數據）

```sh
x hub site template update <siteId> <file>
```

刪除站點 &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | 查詢可用的 Skill 模板。Skill 是 AI 頁面生成的模板，定義了頁面類型的提示詞（content）、

頁面 schema（pageSchema）和條目 schema（entrySchema）。典型 Skill 包括日記、簡歷、作品集等。

創建 Page 前需要先選擇一個 Skill。 |
| [x hub site create](#x-hub-site-create) | 創建 Page — 上傳 AI 生成的 HTML/ZIP 模板文件並生成分享鏈接。

需要先通過 `x hub site skill ls/info` 選擇一個 Skill 模板。

上傳成功後返回 Page ID 和分享鏈接（shareUrl）。Page 創建後可通過 `site entry add` 追加數據。 |
| [x hub site ls](#x-hub-site-ls) | 列出當前用户的所有 Page，返回 ID、標題、Skill、分享鏈接和最後更新時間 |
| [x hub site info](#x-hub-site-info) | 查看站點詳情，返回：
- 基本信息（ID、標題、Skill、分享鏈接）
- templateSchema：頁面模板配置（創建時傳入，無則不顯示）
- entryCount：當前 Page 的 Entry 總數
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | 刪除站點。軟刪除，分享鏈接將立即失效。此操作不可恢復。 |
| [x hub site template](#x-hub-site-template) | 管理 Page 的模板文件（HTML/CSS 等）。替換模板不會影響已追加的 Entry 數據。 |
| [x hub site entry](#x-hub-site-entry) | 管理 Page 的 Entry（增量數據條目）。每個 Entry 按 Skill 的 entrySchema 約定，

含技能核心字段（如 text、mood、images）和自定義字段；系統字段 entryId/createdAt/updatedAt 由服務端生成。 |
| [x hub site media](#x-hub-site-media) | 管理 Page 的圖片資源。上傳的圖片返回相對路徑，可在 Entry 的 images 字段或模板中引用。

僅允許 jpeg/png/gif/webp（SVG 因 XSS 風險被禁）。 |


### x hub site skill

查詢可用的 Skill 模板。Skill 是 AI 頁面生成的模板，定義了頁面類型的提示詞（content）、

頁面 schema（pageSchema）和條目 schema（entrySchema）。典型 Skill 包括日記、簡歷、作品集等。

創建 Page 前需要先選擇一個 Skill。


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | 列出所有可用的 Skill 模板，返回 Skill ID、名稱、描述和分類 |
| [x hub site skill info](#x-hub-site-skill-info) | 查看 Skill 詳情，返回以下信息：
- content：AI 提示詞，指導如何生成頁面（提供給 AI 模型使用）
- schema：包含 pageSchema（頁面配置）和 entrySchema（Entry 字段約束，含 required、systemFields、properties）
- exampleHtmlUrl：示例 HTML 地址，可作為 AI 生成頁面的風格參考 |


### x hub site skill ls

列出所有可用的 Skill 模板，返回 Skill ID、名稱、描述和分類


- **Examples**:

列出所有可用的 Skill 模板

```sh
x hub site skill ls
```

以 JSON 格式列出所有 Skill 模板

```sh
x hub site skill ls --json
```

- **Usage**:

```sh
x hub site skill ls
```

### x hub site skill info

查看 Skill 詳情，返回以下信息：
- content：AI 提示詞，指導如何生成頁面（提供給 AI 模型使用）
- schema：包含 pageSchema（頁面配置）和 entrySchema（Entry 字段約束，含 required、systemFields、properties）
- exampleHtmlUrl：示例 HTML 地址，可作為 AI 生成頁面的風格參考


- **Examples**:

查看 &lt;skillId&gt; Skill 的詳情（含 AI 提示詞和 Schema）

```sh
x hub site skill info <skillId>
```

- **Usage**:

```sh
x hub site skill info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | Skill ID（從 skill ls 獲取） |


### x hub site create

創建 Page — 上傳 AI 生成的 HTML/ZIP 模板文件並生成分享鏈接。

需要先通過 `x hub site skill ls/info` 選擇一個 Skill 模板。

上傳成功後返回 Page ID 和分享鏈接（shareUrl）。Page 創建後可通過 `site entry add` 追加數據。


- **Examples**:

使用 Skill 模板創建 Page，上傳模板文件

```sh
x hub site create --skill <skillId> --title <title> <file>
```

創建 Page 並附帶 templateSchema

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **Usage**:

```sh
x hub site create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 本地 HTML 或 ZIP 文件路徑。單文件 HTML 直接上傳，多文件需打包為 ZIP（需含 index.html）。最大 5MB。 |


### x hub site ls

列出當前用户的所有 Page，返回 ID、標題、Skill、分享鏈接和最後更新時間


- **Examples**:

列出所有站點

```sh
x hub site ls
```

以 JSON 格式列出所有站點

```sh
x hub site ls --json
```

- **Usage**:

```sh
x hub site ls|list
```

### x hub site info

查看站點詳情，返回：
- 基本信息（ID、標題、Skill、分享鏈接）
- templateSchema：頁面模板配置（創建時傳入，無則不顯示）
- entryCount：當前 Page 的 Entry 總數
- createdAt / updatedAt


- **Examples**:

查看站點詳情和 Entry 數量

```sh
x hub site info <siteId>
```

- **Usage**:

```sh
x hub site info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 站點 ID（從 `x hub site ls` 獲取） |


### x hub site rm

刪除站點。軟刪除，分享鏈接將立即失效。此操作不可恢復。


- **Examples**:

刪除站點 &lt;siteId&gt;

```sh
x hub site rm <siteId>
```

- **Usage**:

```sh
x hub site rm|delete <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 站點 ID |


### x hub site template

管理 Page 的模板文件（HTML/CSS 等）。替換模板不會影響已追加的 Entry 數據。


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | 替換 Page 的模板文件（保留所有 Entry 數據）。可附帶新的 templateSchema。

FormData 字段名即模板文件名（index.html、style.css 等），禁止包含路徑分隔符。 |


### x hub site template update

替換 Page 的模板文件（保留所有 Entry 數據）。可附帶新的 templateSchema。

FormData 字段名即模板文件名（index.html、style.css 等），禁止包含路徑分隔符。


- **Examples**:

替換站點模板，保留 Entry 數據

```sh
x hub site template update <siteId> <file>
```

替換模板並更新 templateSchema

```sh
x hub site template update --data <json> <siteId> <file>
```

- **Usage**:

```sh
x hub site template update <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 站點 ID |
| `#2` | 新模板 HTML/ZIP 文件路徑（index.html 必填）。最大 5MB。 |


### x hub site entry

管理 Page 的 Entry（增量數據條目）。每個 Entry 按 Skill 的 entrySchema 約定，

含技能核心字段（如 text、mood、images）和自定義字段；系統字段 entryId/createdAt/updatedAt 由服務端生成。


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | 為 Page 追加一條 Entry。通過 `--field key=value` 傳入字段（可重複），

字段需符合 Skill 的 entrySchema。 |
| [x hub site entry ls](#x-hub-site-entry-ls) | 列出 Page 的所有 Entry（按 createdAt 倒序） |
| [x hub site entry update](#x-hub-site-entry-update) | 部分更新一條 Entry（合併到原記錄）。系統字段（entryId/createdAt）不可覆蓋，updatedAt 自動刷新。 |
| [x hub site entry rm](#x-hub-site-entry-rm) | 刪除一條 Entry |


### x hub site entry add

為 Page 追加一條 Entry。通過 `--field key=value` 傳入字段（可重複），

字段需符合 Skill 的 entrySchema。


- **Examples**:

追加一條 text=hello 的 Entry

```sh
x hub site entry add <siteId> --field text=hello
```

追加一條含多字段的 Entry

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **Usage**:

```sh
x hub site entry add|create <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 站點 ID |


### x hub site entry ls

列出 Page 的所有 Entry（按 createdAt 倒序）


- **Examples**:

列出站點所有 Entry

```sh
x hub site entry ls <siteId>
```

以 JSON 格式列出 Entry

```sh
x hub site entry ls --json <siteId>
```

- **Usage**:

```sh
x hub site entry ls|list <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 站點 ID |


### x hub site entry update

部分更新一條 Entry（合併到原記錄）。系統字段（entryId/createdAt）不可覆蓋，updatedAt 自動刷新。


- **Examples**:

更新指定 Entry 的 mood 字段

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **Usage**:

```sh
x hub site entry update <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 站點 ID |
| `#2` | Entry ID |


### x hub site entry rm

刪除一條 Entry


- **Examples**:

刪除指定 Entry

```sh
x hub site entry rm <siteId> <entryId>
```

- **Usage**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 站點 ID |
| `#2` | Entry ID |


### x hub site media

管理 Page 的圖片資源。上傳的圖片返回相對路徑，可在 Entry 的 images 字段或模板中引用。

僅允許 jpeg/png/gif/webp（SVG 因 XSS 風險被禁）。


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | 上傳一張圖片到 Page，返回 imageId 和相對路徑 |


### x hub site media upload

上傳一張圖片到 Page，返回 imageId 和相對路徑


- **Examples**:

上傳圖片並獲取相對路徑

```sh
x hub site media upload <siteId> <image>
```

- **Usage**:

```sh
x hub site media upload|put <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 站點 ID |
| `#2` | 本地圖片文件路徑（jpeg/png/gif/webp），最大 5MB |
