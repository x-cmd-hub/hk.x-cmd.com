---
url: /mod/shodan/notifier.md
---
# x shodan notifier

通知管理

## Examples

使用交互式用户界面列出通知管理人

```sh
x shodan notifier ls
```

使用終端表格列出通知管理人

```sh
x shodan notifier ll
```

查找默認管理人

```sh
x shodan notifier info default
```

刪除 通知者

```sh
x shodan notifier rm <notifier ID>
```

列出所有的可用的聯繫方式

```sh
x shodan notifier provider
```

增加新的通知方式, 提供的聯繫方式為郵件， 描述是 email, 發送到的郵箱為 x-cmd@x-cmd.com

```sh
x shodan notifier create --provider email --description "offical email" -- x-cmd@x-cmd.com
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x shodan notifier ls](#x-shodan-notifier-ls) | 使用交互式用户界面列出通知管理人 |
| [x shodan notifier ll](#x-shodan-notifier-ll) | 使用終端表格列出通知管理人 |
| [x shodan notifier info](#x-shodan-notifier-info) | 根據 ID 查找管理人信息 |
| [x shodan notifier rm](#x-shodan-notifier-rm) | 刪除 通知者 |
| [x shodan notifier create](#x-shodan-notifier-create) | 增加通知者 |
| [x shodan notifier edit](#x-shodan-notifier-edit) | 編輯 通知者 |
| [x shodan notifier provider](#x-shodan-notifier-provider) | 列出所有的可用的聯繫方式 |


### x shodan notifier ls

使用交互式用户界面列出通知管理人


- **Usage**:

```sh
x shodan notifier ls
```

### x shodan notifier ll

使用終端表格列出通知管理人


- **Usage**:

```sh
x shodan notifier ll
```

### x shodan notifier info

根據 ID 查找管理人信息


- **Usage**:

```sh
x shodan notifier info
```

### x shodan notifier rm

刪除 通知者


- **Usage**:

```sh
x shodan notifier rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 通知者 ID |


### x shodan notifier create

增加通知者


- **Usage**:

```sh
x shodan notifier create [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-p`, `--provider` |  | 通知方式 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-d`, `--description` | 描述 |
| `--` | 聯繫地址 |


### x shodan notifier edit

編輯 通知者


- **Usage**:

```sh
x shodan notifier edit|ed
```

### x shodan notifier provider

列出所有的可用的聯繫方式


- **Usage**:

```sh
x shodan notifier provider
```