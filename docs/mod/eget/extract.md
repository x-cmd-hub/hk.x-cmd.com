---
url: /mod/eget/extract.md
---
# x eget extract

從本地壓縮包中提取 binary

## Examples

解壓到當前目錄

```sh
x eget extract ./rg-14.1.0.tar.gz
```

解壓到指定目錄

```sh
x eget extract --to /usr/local/bin ./rg-14.1.0.tar.gz
```

按文件名 glob 提取某個文件

```sh
x eget extract -f 'rg*' ./archive.tar.gz
```

解壓全部內容

```sh
x eget extract --all ./archive.tar.gz
```

## Usage

```sh
x eget extract
```