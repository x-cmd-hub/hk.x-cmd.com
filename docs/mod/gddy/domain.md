---
url: /mod/gddy/domain.md
---
# x gddy domain

管理域名

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gddy domain ls](#x-gddy-domain-ls) | 檢索某個 Shopper ID 的域名 |
| [x gddy domain available](#x-gddy-domain-available) | 確定指定域名是否可用(賬號下至少有 20 個域名才能用此 api) |
| [x gddy domain info](#x-gddy-domain-info) | 讀取指定域的詳細信息 |
| [x gddy domain record](#x-gddy-domain-record) | 記錄管理 |


### x gddy domain ls

檢索某個 Shopper ID 的域名


- **Usage**:

```sh
x gddy domain ls
```

### x gddy domain available

確定指定域名是否可用(賬號下至少有 20 個域名才能用此 api)


- **Usage**:

```sh
x gddy domain available <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要檢查可用性的域名 |


### x gddy domain info

讀取指定域的詳細信息


- **Usage**:

```sh
x gddy domain info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 需要檢索其詳細信息的域名 |


### x gddy domain record

記錄管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gddy domain record add](#x-gddy-domain-record-add) | 將指定的 DNS 記錄添加到域名 |
| [x gddy domain record ls](#x-gddy-domain-record-ls) | 使用交互式 UI 檢索指定域名的 DNS 記錄 |
| [x gddy domain record ll](#x-gddy-domain-record-ll) | 檢索指定域名的 DNS 記錄 |
| [x gddy domain record edit](#x-gddy-domain-record-edit) | 使用指定類型和名稱編輯指定域名 |
| [x gddy domain record rm](#x-gddy-domain-record-rm) | 刪除指定類型和名稱的指定域的所有 DNS 記錄 |


### x gddy domain record add

將指定的 DNS 記錄添加到域名


- **Usage**:

```sh
x gddy domain record add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要增加的 DNS 記錄的域名 |


### x gddy domain record ls

使用交互式 UI 檢索指定域名的 DNS 記錄


- **Usage**:

```sh
x gddy domain record ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要檢索其 DNS 記錄的域名 |


### x gddy domain record ll

檢索指定域名的 DNS 記錄


- **Usage**:

```sh
x gddy domain record ll <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要檢索的 DNS 記錄的域名 |


### x gddy domain record edit

使用指定類型和名稱編輯指定域名


- **Usage**:

```sh
x gddy domain record edit <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要修改的 DNS 記錄的域名 |


### x gddy domain record rm

刪除指定類型和名稱的指定域的所有 DNS 記錄


- **Usage**:

```sh
x gddy domain record rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要刪除 DNS 記錄的域名 |
