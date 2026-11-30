---
url: /mod/whisper/model.md
---
# x whisper model

管理本地模型

## Examples

查詢模型存儲位置

```sh
x whisper model which <model name>
```

將 base 模型導出到 model/test 目錄

```sh
x whisper model export base model/test
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x whisper model ls](#x-whisper-model-ls) | 列出所有可下載模型 |
| [x whisper model which](#x-whisper-model-which) | 查詢模型存儲位置 |
| [x whisper model download](#x-whisper-model-download) | 下載指定模型 |
| [x whisper model export](#x-whisper-model-export) | 導出指定模型 |
| [x whisper model import](#x-whisper-model-import) | 導入指定模型 |
| [x whisper model rm](#x-whisper-model-rm) | 移除指定模型 |


### x whisper model ls

列出所有可下載模型


- **Usage**:

```sh
x whisper model ls [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json` | 以 JSON 格式輸出 |
| `--csv` | 以 CSV 格式輸出 |


### x whisper model which

查詢模型存儲位置


- **Usage**:

```sh
x whisper model which <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |


### x whisper model download

下載指定模型


- **Usage**:

```sh
x whisper model download <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |


### x whisper model export

導出指定模型


- **Usage**:

```sh
x whisper model export <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |
| `#2` | 文件路徑 |


### x whisper model import

導入指定模型


- **Usage**:

```sh
x whisper model import <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件路徑 |
| `#2` | 模型名稱 |


### x whisper model rm

移除指定模型


- **Usage**:

```sh
x whisper model rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 模型名稱 |
