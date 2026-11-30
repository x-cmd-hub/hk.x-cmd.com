---
url: /mod/osv/sarif.md
---
# x osv sarif

採用 osv-scanner 掃描系統安裝的軟件包或本地項目的依賴並生成統一的 SARIF 報告

## Examples

掃描 apt 安裝的軟件包並生成統一的 SARIF 報告

```sh
x osv sarif dpkg
```

掃描指定目錄的 npm 項目的依賴並生成統一的 SARIF 報告

```sh
x osv sarif npm project/dir/
```

掃描指定目錄的 pip 項目的依賴生成統一的 SARIF 報告並以 JSON 格式輸出

```sh
x osv sarif pip project/dir/ --json
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x osv sarif auto](#x-osv-sarif-auto) | 自動掃描系統和項目的漏洞（當前僅支持自動掃描 pip 和 npm 項目） |
| [x osv sarif dpkg](#x-osv-sarif-dpkg) | 掃描 dpkg 系的包 |
| [x osv sarif apk](#x-osv-sarif-apk) | 掃描 apk 系的包 |
| [x osv sarif docker](#x-osv-sarif-docker) | 掃描 docker image |
| [x osv sarif pip](#x-osv-sarif-pip) | 掃描 pip 項目 |
| [x osv sarif npm](#x-osv-sarif-npm) | 掃描 npm 項目 |


### x osv sarif auto

自動掃描系統和項目的漏洞（當前僅支持自動掃描 pip 和 npm 項目）


- **Usage**:

```sh
x osv sarif auto
```

### x osv sarif dpkg

掃描 dpkg 系的包


- **Usage**:

```sh
x osv sarif dpkg
```

### x osv sarif apk

掃描 apk 系的包


- **Usage**:

```sh
x osv sarif apk
```

### x osv sarif docker

掃描 docker image


- **Usage**:

```sh
x osv sarif docker [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | docker 鏡像名 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--all` | 掃描所有 docker image |


### x osv sarif pip

掃描 pip 項目


- **Usage**:

```sh
x osv sarif pip [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 項目路徑 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | 以 YAML 格式輸出 |
| `--json` | 以 JSON  格式輸出 |
| `--csv` | 以 CSV 格式輸出 |


### x osv sarif npm

掃描 npm 項目


- **Usage**:

```sh
x osv sarif npm [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 項目路徑 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--yml` | 以 YAML 格式輸出 |
| `--json` | 以 JSON  格式輸出 |
| `--csv` | 以 CSV 格式輸出 |
