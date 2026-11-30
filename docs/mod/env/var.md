---
url: /mod/env/var.md
---
# x env var

備份或恢復環境

## Examples

恢復備份的 HELLO 環境變量

```sh
x env var recover HELLO
```

恢復所有變量所記錄的環境

```sh
x env var recoverall
```

把當前 node 的 PATH 記錄在叫 np 和 jp 的變量中; 備份版本為 node 的環境

```sh
np=<node_PATH>; jp=<java_PATH> x env var backup np jp
```

恢復 np 和 jp 變量中所記錄的環境

```sh
x env var recover np jp
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x env var backup](#x-env-var-backup) | 備份環境變量 |
| [x env var get_backup](#x-env-var-get-backup) | 查看備份的環境變量的值 |


### x env var backup

備份環境變量


- **Usage**:

```sh
x env var backup
```

### x env var get_backup

查看備份的環境變量的值


- **Usage**:

```sh
x env var get_backup
```