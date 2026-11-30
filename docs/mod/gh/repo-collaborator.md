---
url: /mod/gh/repo-collaborator.md
---
# x gh repo collaborator

倉庫成員管理

## Examples

以列表格式羅列倉庫 &lt;owner&gt;/&lt;repo&gt; 的成員

```sh
x gh repo collaborator ls --repo <owner>/<repo>
```

添加 &lt;user&gt; 成員到 &lt;org&gt;/&lt;repo&gt; 之中. 並賦予推送 &lt;push&gt; 權限

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh repo collaborator ls](#x-gh-repo-collaborator-ls) | 交互式表格羅列倉庫成員 |
| [x gh repo collaborator ll](#x-gh-repo-collaborator-ll) | 羅列倉庫成員 |
| [x gh repo collaborator add](#x-gh-repo-collaborator-add) | 添加倉庫成員 |
| [x gh repo collaborator edit](#x-gh-repo-collaborator-edit) | 修改倉庫成員權限 |
| [x gh repo collaborator rm](#x-gh-repo-collaborator-rm) | 移除倉庫成員 |
| [x gh repo collaborator invitation](#x-gh-repo-collaborator-invitation) | 倉庫成員邀請函管理 |


### x gh repo collaborator ls

交互式表格羅列倉庫成員


- **Usage**:

```sh
x gh repo collaborator|c ls
```

### x gh repo collaborator ll

羅列倉庫成員


- **Examples**:

羅列當前用户倉庫 &lt;repo&gt; 中的倉庫成員

```sh
x gh repo collaborator ll --repo <repo>
```

羅列 &lt;org_path&gt;/&lt;repo&gt; 組織倉庫中的倉庫成員

```sh
x gh repo collaborator ll --repo <org_path>/<repo>
```

- **Usage**:

```sh
x gh repo collaborator|c ll
```

### x gh repo collaborator add

添加倉庫成員


- **Examples**:

添加 &lt;user&gt; 成員到 &lt;org&gt;/&lt;repo&gt; 之中. 並賦予推送 &lt;push&gt; 權限

```sh
x gh repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x gh repo collaborator|c add <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |
| `#n` | 用户空間地址 |


### x gh repo collaborator edit

修改倉庫成員權限


- **Examples**:

修改&lt;org&gt;/&lt;repo&gt; 之中的 &lt;user&gt; 成員權限為 push 權限

```sh
x gh repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **Usage**:

```sh
x gh repo collaborator|c edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |


### x gh repo collaborator rm

移除倉庫成員


- **Usage**:

```sh
x gh repo collaborator|c rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 用户空間地址 |
| `#n` | 用户空間地址 |


### x gh repo collaborator invitation

倉庫成員邀請函管理


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x gh repo collaborator invitation ls](#x-gh-repo-collaborator-invitation-ls) | 羅列倉庫或當前用户的邀請函 |
| [x gh repo collaborator invitation edit](#x-gh-repo-collaborator-invitation-edit) | 修改倉庫邀請函權限 |
| [x gh repo collaborator invitation accept](#x-gh-repo-collaborator-invitation-accept) | 接受邀請函 |
| [x gh repo collaborator invitation rm](#x-gh-repo-collaborator-invitation-rm) | 拒絕並刪除邀請函 |
| [x gh repo collaborator invitation cancel](#x-gh-repo-collaborator-invitation-cancel) | 取消倉庫發出的邀請函 |


### x gh repo collaborator invitation ls

羅列倉庫或當前用户的邀請函


- **Usage**:

```sh
x gh repo collaborator|c invitation ls
```

### x gh repo collaborator invitation edit

修改倉庫邀請函權限


- **Usage**:

```sh
x gh repo collaborator|c invitation edit|ed <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 邀請函 ID (可通過 `x gh repo collaborator invitation ls` 獲取) |


### x gh repo collaborator invitation accept

接受邀請函


- **Usage**:

```sh
x gh repo collaborator|c invitation accept <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 邀請函 ID (可通過 `x gh repo collaborator invitation ls` 獲取) |
| `#n` | 邀請函 ID |


### x gh repo collaborator invitation rm

拒絕並刪除邀請函


- **Usage**:

```sh
x gh repo collaborator|c invitation rm <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 邀請函 ID (可通過 `x gh repo collaborator invitation ls` 獲取) |
| `#n` | 邀請函 ID |


### x gh repo collaborator invitation cancel

取消倉庫發出的邀請函


- **Usage**:

```sh
x gh repo collaborator|c invitation cancel <#1> <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 邀請函 ID (可通過 `x gh repo collaborator invitation ls` 獲取) |
| `#n` | 邀請函 ID |
