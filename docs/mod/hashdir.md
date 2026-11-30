---
url: /mod/hashdir.md
---
# x hashdir

通過遞歸遍歷所有文件和子目錄來計算目錄內容的加密哈希。

輸出包含每個文件的哈希值和相對路徑，可用於驗證目錄完整性

或檢測隨時間的變化。



默認算法為 MD5（如果不指定）。


::: tip 輸出格式："&lt;哈希&gt; &lt;相對路徑&gt;"
目錄只列出路徑（無哈希值）

文件按字母順序排序以保證輸出一致性
:::


## Examples

示例：計算目錄內容的 MD5 哈希（默認算法）

```sh
x hashdir /path/to/dir
```

示例：計算目錄的 MD5 哈希

```sh
x hashdir --md5 /path/to/dir
```

示例：計算目錄的 SHA1 哈希

```sh
x hashdir --sha1 /path/to/dir
```

示例：計算目錄的 SHA256 哈希

```sh
x hashdir --sha256 /path/to/dir
```

示例：計算目錄的 SHA384 哈希

```sh
x hashdir --sha384 /path/to/dir
```

示例：計算目錄的 SHA512 哈希

```sh
x hashdir --sha512 /path/to/dir
```

示例：保存目錄哈希到文件以便後續比較

```sh
x hashdir --sha1 ./project > project.sha1
```

示例：比較當前目錄哈希與預期值

```sh
x hashdir --md5 /path/to/dir | diff - expected.md5
```

示例：創建基線哈希用於版本控制

```sh
x hashdir --md5 /path/to/dir > baseline.md5 && git add baseline.md5
```

示例：計算 web 目錄的 SHA512 哈希

```sh
x hashdir --sha512 /var/www
```

示例：計算配置目錄的哈希

```sh
x hashdir --sha256 /etc/nginx
```

示例：列出當前目錄哈希並按文件名排序

```sh
x hashdir --md5 . | sort
```

示例：計算並保存備份目錄哈希

```sh
x hashdir --sha1 /backup/data | tee backup.sha1
```

示例：比較源碼和分發目錄

```sh
x hashdir --md5 ./src --md5 ./dist | diff -q - <(echo "Different")
```

示例：在 git 中跟蹤目錄變化

```sh
x hashdir --sha256 . > hash.txt && git diff hash.txt
```

## Usage

```sh
x hashdir [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--md5` |  | 使用 MD5 算法計算目錄哈希（默認） |
| `--sha1` |  | 使用 SHA1 算法計算目錄哈希 |
| `--sha256` |  | 使用 SHA256 算法計算目錄哈希 |
| `--sha384` |  | 使用 SHA384 算法計算目錄哈希 |
| `--sha512` |  | 使用 SHA512 算法計算目錄哈希 |
