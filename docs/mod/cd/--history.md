---
url: /mod/cd/--history.md
---
# x cd --history

歷史記錄管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cd --history ls](#x-cd-history-ls) | 列出所有的歷史路徑 |
| [x cd --history top](#x-cd-history-top) | 添加指定路徑到歷史記錄最前面 |
| [x cd --history rm](#x-cd-history-rm) | 刪除歷史記錄中指定路徑 |
| [x cd --history head](#x-cd-history-head) | 將歷史記錄中的前幾行打印到標準輸出 |
| [x cd --history clear](#x-cd-history-clear) | 清空歷史記錄 |
| [x cd --history trim](#x-cd-history-trim) | 修剪歷史，去除無效的路徑記錄 |
| [x cd --history which](#x-cd-history-which) | 獲取當前歷史記錄文件位置 |


### x cd --history ls

列出所有的歷史路徑


- **Usage**:

```sh
x cd --history ls
```

### x cd --history top

添加指定路徑到歷史記錄最前面


- **Usage**:

```sh
x cd --history top <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件夾路徑 |


### x cd --history rm

刪除歷史記錄中指定路徑


- **Usage**:

```sh
x cd --history rm <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 文件夾路徑 |


### x cd --history head

將歷史記錄中的前幾行打印到標準輸出


- **Usage**:

```sh
x cd --history head <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 行數 |


### x cd --history clear

清空歷史記錄


- **Usage**:

```sh
x cd --history clear
```

### x cd --history trim

修剪歷史，去除無效的路徑記錄


- **Usage**:

```sh
x cd --history trim
```

### x cd --history which

獲取當前歷史記錄文件位置


- **Usage**:

```sh
x cd --history which
```