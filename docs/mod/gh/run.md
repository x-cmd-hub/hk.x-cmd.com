---
url: /mod/gh/run.md
---
# x gh run

`x gh action run` 的簡寫別名

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh run ls](#x-gh-run-ls) | 交互式表格顯示工作流運行信息 |
| [x gh run ll](#x-gh-run-ll) | 羅列存儲庫的工作流運行信息 |
| [x gh run info](#x-gh-run-info) | 獲取工作流運行信息 |
| [x gh run view](#x-gh-run-view) | 羅列顯示目標工作流運行的作業信息 |
| [x gh run cancel](#x-gh-run-cancel) | 取消工作流運行信息 |
| [x gh run rerun](#x-gh-run-rerun) | 重新運行工作流 |
| [x gh run browse](#x-gh-run-browse) | 使用瀏覽器打開工作流運行的作業 |
| [x gh run log](#x-gh-run-log) | 查看工作流運行日誌 |


### x gh run ls

交互式表格顯示工作流運行信息


- **Examples**:

交互式表格顯示 x-cmd/xx 倉庫的工作流

```sh
x gh action run ls -r x-cmd/xx
```

- **Usage**:

```sh
x gh run ls
```

### x gh run ll

羅列存儲庫的工作流運行信息


- **Examples**:

終端表格顯示 x-cmd/xx 倉庫的工作流

```sh
x gh action run ll -r x-cmd/xx
```

- **Usage**:

```sh
x gh run ll
```

### x gh run info

獲取工作流運行信息


- **Examples**:

顯示 x-cmd/xx 倉庫中運行 ID 9458657731 的詳細信息

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流運行 ID（可通過 `x gh action run ls` 獲取） |


### x gh run view

羅列顯示目標工作流運行的作業信息


- **Examples**:

顯示 x-cmd/xx 倉庫, ID為 9458657731 工作流運行的作業信息

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run view|v <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流運行ID (可通過 `x gh action run ls` 獲取) |


### x gh run cancel

取消工作流運行信息


- **Examples**:

取消 x-cmd/xx 倉庫, ID為 9458657731 工作流運行的作業信息

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run cancel <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流運行ID (可通過 `x gh action run ls` 獲取) |


### x gh run rerun

重新運行工作流


- **Examples**:

重新運行 x-cmd/xx 倉庫, ID為 9458657731 工作流運行的作業信息

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run rerun <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流運行ID (可通過 `x gh action run ls` 獲取) |


### x gh run browse

使用瀏覽器打開工作流運行的作業


- **Examples**:

用瀏覽器打開 x-cmd/xx 倉庫, ID為 9458657731 工作流運行的作業信息

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run browse|b <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流運行ID (可通過 `x gh action run ls` 獲取) |


### x gh run log

查看工作流運行日誌


- **Examples**:

查看 x-cmd/xx 倉庫, ID為 9458657731 工作流運行的運行日誌

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **Usage**:

```sh
x gh run log <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 工作流運行ID (可通過 `x gh action run ls` 獲取) |
