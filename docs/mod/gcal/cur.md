---
url: /mod/gcal/cur.md
---
# x gcal cur

當前會話默認值管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gcal cur set](#x-gcal-cur-set) | 設置當前會話的默認值，包括國家碼和日曆類型 |


### x gcal cur set

設置當前會話的默認值，包括國家碼和日曆類型


- **Usage**:

```sh
x gcal cur|--cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gcal cur set cc=](#x-gcal-cur-set-cc) | 節假日日曆的默認國家碼 |
| [x gcal cur set type=](#x-gcal-cur-set-type) | 日曆格式類型 |


### x gcal cur set cc=

節假日日曆的默認國家碼


- **Usage**:

```sh
x gcal cur|--cur set cc=
```

### x gcal cur set type=

日曆格式類型


- **Usage**:

```sh
x gcal cur|--cur set type=
```