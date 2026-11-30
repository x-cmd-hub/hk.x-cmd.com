---
url: /mod/gl/deploy.md
---
# x gl deploy

部署管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gl deploy list](#x-gl-deploy-list) | 獲取項目中的部署列表 |
| [x gl deploy get](#x-gl-deploy-get) | 獲取指定部署 |
| [x gl deploy add](#x-gl-deploy-add) | 創建一個部署 |
| [x gl deploy edit](#x-gl-deploy-edit) | 更新部署 |
| [x gl deploy rm](#x-gl-deploy-rm) | 刪除部署 |
| [x gl deploy key](#x-gl-deploy-key) | 部署密鑰管理 |


### x gl deploy list

獲取項目中的部署列表


- **Usage**:

```sh
x gl deploy list|ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy get

獲取指定部署


- **Usage**:

```sh
x gl deploy get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy add

創建一個部署


- **Usage**:

```sh
x gl deploy add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy edit

更新部署


- **Usage**:

```sh
x gl deploy edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy rm

刪除部署


- **Usage**:

```sh
x gl deploy rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy key

部署密鑰管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gl deploy key list](#x-gl-deploy-key-list) | 獲取項目的部署密鑰的列表 |
| [x gl deploy key get](#x-gl-deploy-key-get) | 獲取一個部署密鑰 |
| [x gl deploy key add](#x-gl-deploy-key-add) | 為項目創建一個新的部署密鑰 |
| [x gl deploy key edit](#x-gl-deploy-key-edit) | 更新部署秘鑰 |
| [x gl deploy key rm](#x-gl-deploy-key-rm) | 刪除部署秘鑰 |
| [x gl deploy key enable](#x-gl-deploy-key-enable) | 為項目啓用部署密鑰 |


### x gl deploy key list

獲取項目的部署密鑰的列表


- **Usage**:

```sh
x gl deploy key list|ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy key get

獲取一個部署密鑰


- **Usage**:

```sh
x gl deploy key get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy key add

為項目創建一個新的部署密鑰


- **Usage**:

```sh
x gl deploy key add <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy key edit

更新部署秘鑰


- **Usage**:

```sh
x gl deploy key edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy key rm

刪除部署秘鑰


- **Usage**:

```sh
x gl deploy key rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |


### x gl deploy key enable

為項目啓用部署密鑰


- **Usage**:

```sh
x gl deploy key enable <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 經過身份驗證的用户擁有的項目的 ID 或 URL 編碼路徑 |
