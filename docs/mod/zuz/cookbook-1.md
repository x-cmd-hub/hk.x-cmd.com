---
url: /mod/zuz/cookbook-1.md
---

# x zuz (1) - 多功能、跨格式的壓縮與解壓工具

## 將指定文件或目錄打包成壓縮包

在日常使用中，我們常常需要將文件或目錄打包成壓縮包，但不同的壓縮格式需要使用不同的工具來處理，而這些工具的命令格式往往不統一。

因此，`x-cmd` 設計了 `x zuz` 模組。它是一個多功能、跨格式的壓縮與解壓工具，目標是讓用户不再需要記住不同壓縮格式的各種命令，只需使用一條簡單的命令可輕鬆完成所有任務。

`x z` 是 `x zuz compress` 命令的簡寫，用於將指定文件或目錄打包並生成指定格式的壓縮包。

::: tip
使用 `x z` 命令進行壓縮
:::

- 例如，將 `setup.log` 文件壓縮為 `zip` 格式：

    ```sh
    x z log.zip setup.log
    ```

- 例如，將 `setup.log` 文件和 `bin/` 目錄一起打包為 `tar.gz` 格式：

    ```sh
    x z example.tar.gz setup.log bin/
    ```

<!-- [image] x z 命令打包 zip 和 tar.gz 包的輸出 -->
![x z](/image/mod/zuz.1_1.webp)

無論是單個文件還是多個文件或目錄，通過 `x z` 命令，用户無需擔心使用哪種壓縮工具或命令選項，只需指定目標壓縮格式、源文件或目錄，即可自動為你完成相應的壓縮任務。

## 查看 zuz 模組支持的壓縮包格式

`x zuz` 模組支持多種壓縮格式，涵蓋了常見的壓縮和解壓需求。你可以通過以下命令查看當前支持的壓縮和解壓格式：

```sh
x zuz show
```

<!-- [image] x zuz show 命令的輸出 -->
![x zuz show](/image/mod/zuz.1_2.webp)

:::: ul
::: li **支持的壓縮格式**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`

:::
::: li **支持的解壓格式**

- `tar`, `tar.gz`, `tar.Z`, `tar.xz`, `tar.zst`, `tbz`
- `gz`, `bz2`, `xz`, `tgz`, `zst`, `zip`, `rar`, `7z`, `lha`, `lzh`, `Z`

:::
::::

## 在不解壓的情況下，列出壓縮包內部包含的文件

為了方便檢查壓縮包內容、確保文件完整性或快速查找某個文件，`x zuz` 模組支持在不解壓整個包的情況下列出壓縮包內的文件。

例如，列出 `log.zip` 和 `example.tar.gz` 壓縮包內的文件：

```sh
x zuz ls log.zip
x zuz ls example.tar.gz
```

<!-- [image] x zuz ls 命令的輸出 -->
![x zuz ls](/image/mod/zuz.1_3.webp)

---
[更多] 如果想進一步瞭解 zuz 模組，請瀏覽 x-cmd 官網 - x-cmd.com/mod/zuz

