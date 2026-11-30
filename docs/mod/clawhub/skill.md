---
url: /mod/clawhub/skill.md
---
# x clawhub skill

技能管理（搜索/查看/發佈/刪除/轉移）

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | 瀏覽最新技能列表 |
| [x clawhub skill search](#x-clawhub-skill-search) | 搜索 ClawHub 技能市場 |
| [x clawhub skill get](#x-clawhub-skill-get) | 查看技能詳情 |
| [x clawhub skill versions](#x-clawhub-skill-versions) | 列出技能的所有版本 |
| [x clawhub skill version](#x-clawhub-skill-version) | 查看特定版本詳情 |
| [x clawhub skill scan](#x-clawhub-skill-scan) | 獲取技能安全掃描結果 |
| [x clawhub skill file](#x-clawhub-skill-file) | 獲取技能中的某個文件內容 |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | 獲取技能審核狀態 |
| [x clawhub skill publish](#x-clawhub-skill-publish) | 發佈技能包（需要登錄） |
| [x clawhub skill delete](#x-clawhub-skill-delete) | 刪除/恢復技能（需要登錄） |
| [x clawhub skill rename](#x-clawhub-skill-rename) | 重命名技能 slug（需要登錄） |
| [x clawhub skill merge](#x-clawhub-skill-merge) | 合併兩個技能（需要登錄） |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | 技能所有權轉移管理（需要登錄） |


### x clawhub skill explore

瀏覽最新技能列表


- **Usage**:

```sh
x clawhub skill explore [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--limit`, `-n` | 返回數量（1-200，默認 25） |
| `--sort` | 排序方式（默認 newest） |
| `--cursor` | 分頁游標 |
| `--non-suspicious-only` | 僅返回已審核的技能 |
| `--json` | 以 JSON 格式輸出 |


### x clawhub skill search

搜索 ClawHub 技能市場


- **Usage**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 搜索關鍵詞 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--highlighted-only` | 僅返回高亮/推薦的技能 |
| `--non-suspicious-only` | 僅返回已審核的技能 |


### x clawhub skill get

查看技能詳情


- **Usage**:

```sh
x clawhub skill get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill versions

列出技能的所有版本


- **Usage**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--limit`, `-n` | 每頁數量 |
| `--cursor` | 分頁游標 |


### x clawhub skill version

查看特定版本詳情


- **Usage**:

```sh
x clawhub skill version <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |
| `#2` | 版本號 |


### x clawhub skill scan

獲取技能安全掃描結果


- **Usage**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--version` | 指定版本號 |
| `--tag` | 指定標籤 |


### x clawhub skill file

獲取技能中的某個文件內容


- **Usage**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--filepath` | 文件路徑 |
| `--version` | 指定版本號 |
| `--tag` | 指定標籤 |


### x clawhub skill moderate

獲取技能審核狀態


- **Usage**:

```sh
x clawhub skill moderate <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill publish

發佈技能包（需要登錄）


- **Usage**:

```sh
x clawhub skill publish [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--slug` | 技能 slug |
| `--version` | 版本號 |
| `--archive` | 壓縮包文件路徑 |


### x clawhub skill delete

刪除/恢復技能（需要登錄）


- **Usage**:

```sh
x clawhub skill delete|undelete <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill rename

重命名技能 slug（需要登錄）


- **Usage**:

```sh
x clawhub skill rename <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 當前 slug |
| `#2` | 新 slug |


### x clawhub skill merge

合併兩個技能（需要登錄）


- **Usage**:

```sh
x clawhub skill merge <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標技能 slug |
| `#2` | 源技能 slug |


### x clawhub skill transfer

技能所有權轉移管理（需要登錄）


- **Examples**:

發起技能轉移

```sh
x clawhub skill transfer init my-skill target-user
```

接受技能轉移

```sh
x clawhub skill transfer accept my-skill
```

查看待接收的轉移

```sh
x clawhub skill transfer incoming
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | 發起技能所有權轉移 |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | 接收技能轉移 |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | 拒絕技能轉移 |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | 取消技能轉移 |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | 查看待接收的轉移列表 |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | 查看待發出的轉移列表 |


### x clawhub skill transfer init

發起技能所有權轉移


- **Usage**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |
| `#2` | 目標用户名 |


### x clawhub skill transfer accept

接收技能轉移


- **Usage**:

```sh
x clawhub skill transfer accept <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill transfer reject

拒絕技能轉移


- **Usage**:

```sh
x clawhub skill transfer reject <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill transfer cancel

取消技能轉移


- **Usage**:

```sh
x clawhub skill transfer cancel <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 技能 slug |


### x clawhub skill transfer incoming

查看待接收的轉移列表


- **Usage**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

查看待發出的轉移列表


- **Usage**:

```sh
x clawhub skill transfer outgoing
```