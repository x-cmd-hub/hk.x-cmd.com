---
url: /mod/ossinsight/cfg.md
---
# x ossinsight cfg

管理 ossinsight 模組配置

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ossinsight cfg get](#x-ossinsight-cfg-get) | 獲取配置項 |
| [x ossinsight cfg set](#x-ossinsight-cfg-set) | 設置 OSSInsight 模組配置 |
| [x ossinsight cfg ls](#x-ossinsight-cfg-ls) | 列出當前配置 |


### x ossinsight cfg get

獲取配置項


- **Usage**:

```sh
x ossinsight cfg|--cfg get
```

### x ossinsight cfg set

設置 OSSInsight 模組配置


- **Usage**:

```sh
x ossinsight cfg|--cfg set
```

### x ossinsight cfg ls

列出當前配置


- **Examples**:

查看當前配置

```sh
x ossinsight cfg ls
```

查看端點配置

```sh
x ossinsight cfg get endpoint
```

- **Usage**:

```sh
x ossinsight cfg|--cfg ls
```