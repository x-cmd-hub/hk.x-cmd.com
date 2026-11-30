---
url: /mod/hub/file.md
---
# x hub file

文件管理 — 上傳、下載、查看雲端文件

## Examples

列出當前用户雲端 &lt;path&gt; 文件夾下的所有文件

```sh
x hub file ls <path>
```

查看 &lt;username&gt; 用户雲端 &lt;path&gt; 文件內容

```sh
x hub file cat [<username>:]<path>
```

將 https://example.com/example.txt 鏈接為雲端文件 me:demo

```sh
x hub file link https://example.com/example.txt demo
```

上傳本地文件 &lt;local path&gt; 到雲端 &lt;remote path&gt;

```sh
x hub file put <local path> <remote path>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub file ls](#x-hub-file-ls) | 列出當前用户雲端指定文件夾下的所有文件或目錄，默認為根目錄 |
| [x hub file ll](#x-hub-file-ll) | 列出當前用户雲端指定文件夾下的所有文件或目錄，並以表格形式顯示擴展文件元數據。 |
| [x hub file cat](#x-hub-file-cat) | 查看雲端文件內容 |
| [x hub file put](#x-hub-file-put) | 上傳文件到雲端, 默認為私有文件 |
| [x hub file get](#x-hub-file-get) | 下載雲端文件到本地，默認下載到當前目錄 |
| [x hub file link](#x-hub-file-link) | 將一個 url 鏈接轉換為雲端文件 |
| [x hub file which](#x-hub-file-which) | 查看雲端文件的下載地址, 默認緩存 1 小時 |
| [x hub file rm](#x-hub-file-rm) | 刪除雲端文件 |
| [x hub file update](#x-hub-file-update) | 更新本地緩存文件。 |


### x hub file ls

列出當前用户雲端指定文件夾下的所有文件或目錄，默認為根目錄


- **Examples**:

列出當前用户雲端 &lt;path&gt; 文件夾下的所有文件或目錄

```sh
x hub file ls <path>
```

遞歸列出當前用户雲端 &lt;path&gt; 文件夾下的所有文件或目錄，並以表格形式顯示擴展文件元數據

```sh
x hub file ls -R -l <path>
```

列出當前用户雲端根目錄下的所有文件或目錄，並以表格形式顯示擴展文件元數據

```sh
x hub file ls -l
```

- **Usage**:

```sh
x hub file ls <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定文件夾路徑 |


### x hub file ll

列出當前用户雲端指定文件夾下的所有文件或目錄，並以表格形式顯示擴展文件元數據。


- **Usage**:

```sh
x hub file ll
```

### x hub file cat

查看雲端文件內容


- **Usage**:

```sh
x hub file cat <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件路徑 |


### x hub file put

上傳文件到雲端, 默認為私有文件


- **Examples**:

上傳本地文件 example.txt 到雲端 me:example.txt, 並設置為公開文件

```sh
x hub file put --public example.txt
```

上傳本地文件 example.txt 到雲端 me:demo/example.txt

```sh
x hub file put example.txt demo/
```

上傳本地文件 example.txt 到雲端 me:demo

```sh
x hub file put example.txt demo
```

- **Usage**:

```sh
x hub file put|upload [FLAGS] <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 本地文件路徑 |
| `#2` | 雲端文件路徑 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--force`, `-f` | 強制上傳, 即使文件已存在 |
| `--public` | 設置為公開文件 |


### x hub file get

下載雲端文件到本地，默認下載到當前目錄


- **Examples**:

下載雲端文件 me:demo/example.txt 到本地 example.txt, 沒有指定本地文件路徑時, 默認為當前目錄

```sh
x hub file download demo/example.txt
```

下載雲端文件 me:demo/example.txt 到本地 example.txt

```sh
x hub file download demo/example.txt example.txt
```

下載雲端文件 me:demo/example.txt 到本地 /tmp/example.txt, 若本地文件已存在, 則覆蓋

```sh
x hub file download -f demo/example.txt /tmp/
```

- **Usage**:

```sh
x hub file get|download <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 雲端文件路徑 |
| `#2` | 本地文件路徑 |


### x hub file link

將一個 url 鏈接轉換為雲端文件


- **Examples**:

將 https://example.com/example.txt 鏈接為雲端文件 me:demo

```sh
x hub file link https://example.com/example.txt demo
```

- **Usage**:

```sh
x hub file link <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 指定 url 鏈接 (支持 http/https)<br>`http://` &#124; `https://` |
| `#2` | 指定雲端文件路徑 |


### x hub file which

查看雲端文件的下載地址, 默認緩存 1 小時


- **Usage**:

```sh
x hub file which <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` |  |


### x hub file rm

刪除雲端文件


- **Usage**:

```sh
x hub file rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` |  |


### x hub file update

更新本地緩存文件。


- **Usage**:

```sh
x hub file update <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 需要更新的文件名。 |
