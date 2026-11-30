---
url: /mod/gh/action-artifact.md
---
# x gh action artifact

構建產物管理

## Examples

羅列倉庫的構建產物

```sh
x gh action artifact ls --repo <owner/repo>
```

從 &lt;owner/repo&gt; 倉庫中 下載 &lt;artifact_id&gt; 構建產物

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

從 &lt;owner/repo&gt; 倉庫中 下載 &lt;artifact_id&gt; 構建產物到當前路徑中

```sh
x gh action artifact download --repo <owner/repo> --output . <artifact_id>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x gh action artifact ls](#x-gh-action-artifact-ls) | 交互式表格顯示所有者的構建產物 |
| [x gh action artifact ll](#x-gh-action-artifact-ll) | 羅列倉庫的構建產物 |
| [x gh action artifact info](#x-gh-action-artifact-info) | 獲取輸出構建產物的詳細信息 |
| [x gh action artifact rm](#x-gh-action-artifact-rm) | 刪除倉庫的構建產物 |
| [x gh action artifact download](#x-gh-action-artifact-download) | 下載倉庫的構建產物 |


### x gh action artifact ls

交互式表格顯示所有者的構建產物


- **Examples**:

交互式界面顯示工作流信息

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Usage**:

```sh
x gh action artifact ls
```

### x gh action artifact ll

羅列倉庫的構建產物


- **Examples**:

終端表格顯示工作流信息

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Usage**:

```sh
x gh action artifact ll
```

### x gh action artifact info

獲取輸出構建產物的詳細信息


- **Examples**:

獲取 x-cmd/xx 倉庫， 工作流 ID 為 1587823767 的構建產物的詳細信息

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Usage**:

```sh
x gh action artifact info <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 構建產物 ID (可通過 `x gh action artifact ls` 獲取) |


### x gh action artifact rm

刪除倉庫的構建產物


- **Examples**:

刪除 x-cmd/xx 倉庫， 工作流 ID 為 1587823767 的構建產物

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Usage**:

```sh
x gh action artifact rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 構建產物 ID (可通過 `x gh action artifact ls` 獲取) |


### x gh action artifact download

下載倉庫的構建產物


- **Examples**:

從 x-cmd/xx 倉庫中 下載工作流為 1587823767 的構建產物

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

從 x-cmd/xx 倉庫中 下載工作流為 1587823767 的構建產物到當前路徑中

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **Usage**:

```sh
x gh action artifact download|install <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 構建產物 ID (可通過 `x gh action artifact ls` 獲取) |
