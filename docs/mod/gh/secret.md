---
url: /mod/gh/secret.md
---
# x gh secret

GitHub secret 管理

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh secret ls](#x-gh-secret-ls) | 羅列 secrets |
| [x gh secret set](#x-gh-secret-set) | 創建或更新 secrets |
| [x gh secret rm](#x-gh-secret-rm) | 移除 secrets |


### x gh secret ls

羅列 secrets


- **Examples**:

羅列 x-cmd 組織 secrets

```sh
x gh secret ls --org x-cmd
```

- **Usage**:

```sh
x gh secret ls
```

### x gh secret set

創建或更新 secrets


- **Examples**:

創建或更新 &lt;org_name&gt; 組織的 action secrets

```sh
x gh secret set --org <org_name> <secret_name>=<secret_value>
```

創建或更新 &lt;owner/repo&gt; 倉庫的 action secrets

```sh
x gh secret set --repo <owner/repo> <secret_name>=<secret_value>
```

從 ".env" 文件導入並設置多個 secrets 給 &lt;owner/repo&gt; 倉庫的 action secrets

```sh
x gh secret set --repo <owner/repo> --file .env
```

- **Usage**:

```sh
x gh secret set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 目標 secrets. &lt;secret_name&gt;=&lt;secret_value&gt; |


### x gh secret rm

移除 secrets


- **Usage**:

```sh
x gh secret rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | secret 的名稱 |
