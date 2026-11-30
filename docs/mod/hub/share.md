---
url: /mod/hub/share.md
---
# x hub share

管理雲端文件的分享鏈接（默認為創建）。

當文件名以 .zip 結尾時，後端自動解壓並創建多文件分享；其他文件按單文件分享處理。

## Examples

為雲端文件 me:demo/example.txt 創建永久分享鏈接

```sh
x hub share demo/example.txt
```

為雲端文件 me:demo/example.txt 創建有效期為 1 小時的分享鏈接

```sh
x hub share --expires 3600 demo/example.txt
```

為雲端文件 me:demo/example.txt 創建帶密碼保護的分享鏈接

```sh
x hub share --password <password> demo/example.txt
```

直傳本地文件 ./local.txt 創建分享（文件不入雲端文件庫）

```sh
x hub share --file ./local.txt
```

直傳本地圖片並以 album/photo.jpg 作為 URL 展示路徑

```sh
x hub share --file ./photo.jpg --path album/photo.jpg
```

為雲端 zip 文件創建多文件分享鏈接（後端按 .zip 後綴自動解壓）

```sh
x hub share <path/to/archive.zip>
```

直傳本地 site.zip 並自動解壓，創建多文件分享鏈接

```sh
x hub share --file ./site.zip
```

直傳本地 zip，指定 main.html 作為入口，並強制覆蓋已存在的同名目錄

```sh
x hub share --file ./site.zip --entry main.html --force
```

## Usage

```sh
x hub share [SUB_COMMAND] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 雲端文件路徑（引用模式） |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x hub share ls](#x-hub-share-ls) | 列出所有分享鏈接 |
| [x hub share rm](#x-hub-share-rm) | 刪除分享鏈接 |
| [x hub share update](#x-hub-share-update) | 更新分享鏈接設置 |


### x hub share ls

列出所有分享鏈接


- **Examples**:

列出所有分享鏈接

```sh
x hub share ls
```

以 JSON 格式列出所有分享鏈接

```sh
x hub share ls --json
```

列出指定空間下的分享鏈接

```sh
x hub share ls --space <name>
```

- **Usage**:

```sh
x hub share ls
```

### x hub share rm

刪除分享鏈接


- **Examples**:

刪除分享鏈接 &lt;fileId&gt;

```sh
x hub share rm <fileId>
```

- **Usage**:

```sh
x hub share rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件 ID |


### x hub share update

更新分享鏈接設置


- **Examples**:

設置分享鏈接 &lt;fileId&gt; 需要登錄才能訪問

```sh
x hub share update --require-login <fileId>
```

重新設置分享鏈接 &lt;fileId&gt; 的有效期為 1 小時

```sh
x hub share update --expires 3600 <fileId>
```

為分享鏈接 &lt;fileId&gt; 設置訪問密碼

```sh
x hub share update --password <password> <fileId>
```

移除分享鏈接 &lt;fileId&gt; 的訪問密碼

```sh
x hub share update --remove-password <fileId>
```

- **Usage**:

```sh
x hub share update <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件 ID |
