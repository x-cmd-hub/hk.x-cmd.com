---
url: /mod/cve/repo.md
---
# x cve repo

管理 CVEProject/cvelistV5 的完整本地克隆（舊接口）

## Examples

將 CVEProject/cvelistV5 克隆或拉取到本地緩存

```sh
x cve repo update
```

cd 進入本地 cvelistV5 克隆（若不存在則創建）

```sh
x cve repo cd
```

從本地克隆打印指定 CVE id 的原始 JSON

```sh
x cve repo info CVE-2024-0001
```

打印本地克隆下所有 CVE JSON 文件路徑

```sh
x cve repo all
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x cve repo update](#x-cve-repo-update) | 若本地無 cvelistV5 克隆則克隆，否則執行 git pull |
| [x cve repo cd](#x-cve-repo-cd) | 確保本地克隆存在後 cd 進去 |
| [x cve repo info](#x-cve-repo-info) | 從本地克隆打印指定 CVE id 的原始 JSON |
| [x cve repo all](#x-cve-repo-all) | 列出本地克隆下所有 CVE JSON 文件路徑 |


### x cve repo update

若本地無 cvelistV5 克隆則克隆，否則執行 git pull


- **Usage**:

```sh
x cve repo update
```

### x cve repo cd

確保本地克隆存在後 cd 進去


- **Usage**:

```sh
x cve repo cd
```

### x cve repo info

從本地克隆打印指定 CVE id 的原始 JSON


- **Usage**:

```sh
x cve repo info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | CVE id，例如 CVE-2024-0001 |


### x cve repo all

列出本地克隆下所有 CVE JSON 文件路徑


- **Usage**:

```sh
x cve repo all
```