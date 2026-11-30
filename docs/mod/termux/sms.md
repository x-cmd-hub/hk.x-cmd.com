---
url: /mod/termux/sms.md
---
# x termux sms

手機短信管理.

## Examples

發送短信。

```sh
x termux sms send -n <telephone number> <content>
```

讀取並列出短信內容

```sh
x termux sms ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux sms send](#x-termux-sms-send) | 發送短信。 |
| [x termux sms ls](#x-termux-sms-ls) | 讀取並列出短信內容(默認使用 fzf 美化顯示)。 |


### x termux sms send

發送短信。


- **Usage**:

```sh
x termux sms send <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 短信內容。 |


### x termux sms ls

讀取並列出短信內容(默認使用 fzf 美化顯示)。


- **Usage**:

```sh
x termux sms ls
```