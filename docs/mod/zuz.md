---
url: /mod/zuz.md
---
# x zuz

該模組支持 tar, gz, xz, 7z, zst, zip, bz2, Z, rar(只支持解壓) 等多種解壓縮格式，優先使用系統軟件，否則自動下載所需軟件 ( 7zip，zstd，etc )


::: tip 因為壓縮和解壓比較常用，因此，x-cmd 提供兩個別名:
- `x zuz z`  -&gt; `x z`
- `x zuz uz` -&gt; `x uz`
:::


## Examples

將指定文件或文件夾壓縮為指定格式的壓縮包

```sh
x z <file name>.<Compression format> <file or folder>
```

將指定壓縮文件解壓到指定目錄，默認為當前目錄

```sh
x uz <Compressed file name> <Target directory>
```

解壓指定文件，解壓後並刪除源文件

```sh
x uzr <Compressed file name>
```

列出 test.tar.gz 文件內部包含的文件

```sh
x zuz ls <Compressed file name>
```
![zuz meme image](https://imgs.xkcd.com/comics/tar.png)

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x zuz z](/mod/zuz/z.md) | 壓縮文件 |
| [x zuz uz](/mod/zuz/uz.md) | 解壓壓縮文件 |
| [x zuz uzr](/mod/zuz/uzr.md) | 解壓文件然後刪除原始文件 |
| [x zuz ls](/mod/zuz/ls.md) | 列出壓縮文件內部包含的文件 |
| [x zuz show](/mod/zuz/show.md) | 查看 zuz 支持的文件格式 |
