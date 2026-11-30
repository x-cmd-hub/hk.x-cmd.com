---
url: /mod/hub/rag.md
---
# x hub rag

RAG 知識庫 — 搜索、上傳、管理個人知識庫文檔

## Examples

在知識庫中搜索問題答案（默認搜索 mod + 個人知識庫）。

```sh
x hub rag ask <question>
```

僅搜索 x-cmd 官方模組文檔。

```sh
x hub rag ask <question> --scope mod
```

上傳文件並加入 AI 檢索索引（消耗 token）。

```sh
x hub rag upload <file>
```

列出已上傳的知識庫文件。

```sh
x hub rag list
```

查看當月 RAG token 用量。

```sh
x hub rag quota
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub rag ask](#x-hub-rag-ask) | 在知識庫中搜索問題答案。默認搜索 mod 和個人知識庫，可通過 --scope 指定範圍。 |
| [x hub rag upload](#x-hub-rag-upload) | 上傳文件並加入 AI 檢索索引，按文件大小消耗 token（約 1 字節 = 1 token）。上傳後需等 AutoRAG 下個同步週期（最長 1 小時）才能被搜到。token 配額不足時整個上傳被拒絕。 |
| [x hub rag list](#x-hub-rag-list) | 列出已上傳的個人知識庫文件（平鋪展示所有文件）。 |
| [x hub rag delete](#x-hub-rag-delete) | 刪除知識庫中的指定文件或目錄（目錄整體遞歸刪除）。已消耗的索引 token 不退還。 |
| [x hub rag quota](#x-hub-rag-quota) | 查看當月 RAG token 用量、剩餘額度與重置時間。 |


### x hub rag ask

在知識庫中搜索問題答案。默認搜索 mod 和個人知識庫，可通過 --scope 指定範圍。


- **Usage**:

```sh
x hub rag ask <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要搜索的問題。 |


### x hub rag upload

上傳文件並加入 AI 檢索索引，按文件大小消耗 token（約 1 字節 = 1 token）。上傳後需等 AutoRAG 下個同步週期（最長 1 小時）才能被搜到。token 配額不足時整個上傳被拒絕。


- **Usage**:

```sh
x hub rag upload|put <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要上傳的文件路徑。 |


### x hub rag list

列出已上傳的個人知識庫文件（平鋪展示所有文件）。


- **Usage**:

```sh
x hub rag list|ls
```

### x hub rag delete

刪除知識庫中的指定文件或目錄（目錄整體遞歸刪除）。已消耗的索引 token 不退還。


- **Usage**:

```sh
x hub rag delete|rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要刪除的文件名或目錄路徑。 |


### x hub rag quota

查看當月 RAG token 用量、剩餘額度與重置時間。


- **Usage**:

```sh
x hub rag quota
```