---
url: /mod/fsiter.md
---
# x fsiter

靈活過濾迭代的文件/目錄搜索工具。

支持深度優先搜索遍歷、文件/目錄過濾、隱藏文件處理。

提供交互式列表和腳本友好查詢功能。



默認行為（無子命令）列出當前目錄的非隱藏項目。


::: tip 這些選項可以組合：--file --hidden 顯示所有文件包括隱藏文件。
--ls 的過濾選項：

--file: 只顯示文件

--folder: 只顯示目錄

--hidden: 包含隱藏文件（以.開頭）

--hidden-only: 只顯示隱藏文件






腳本中可使用內部函數如 --file_, --dir1_ 等
:::


## Examples

示例：列出當前目錄所有非隱藏項目

```sh
x fsiter
```

示例：列出 /tmp 目錄的內容

```sh
x fsiter /tmp
```

示例：顯式列出目錄內容

```sh
x fsiter --ls /home
```

示例：只列出文件（排除目錄）

```sh
x fsiter --ls --file
```

示例：只列出目錄

```sh
x fsiter --ls --folder
```

示例：列出所有項目包括隱藏文件

```sh
x fsiter --ls --hidden
```

示例：只列出隱藏的文件和目錄

```sh
x fsiter --ls --hidden-only
```

示例：列出所有文件包括隱藏文件

```sh
x fsiter --ls --file --hidden
```

示例：列出 /var 中所有目錄包括隱藏目錄

```sh
x fsiter --ls --folder --hidden /var
```

示例：深度優先遍歷 /home/user，打印每個項目（僅直接子項）

```sh
x fsiter --dfs /home/user 0 0 echo
```

示例：帶深度限制的 DFS（最大深度=2，即當前層+往下2層）

```sh
x fsiter --dfs /home/user 0 2 echo
```

示例：統計 /var/log 中的項目數量

```sh
x fsiter --filecount /var/log
```

示例：檢查目錄是否為空

```sh
x fsiter --dirempty /tmp/test && echo "Empty" || echo "Not empty"
```

示例：檢查當前目錄是否存在匹配模式的文件

```sh
x fsiter --exist .bashrc && echo "Found"
```

示例：統計 /etc 中所有文件（包括隱藏文件）數量

```sh
x fsiter --ls --file --hidden /etc | wc -l
```

示例：DFS 深度限制為1，輸出文件內容（當前目錄+一級子目錄）

```sh
x fsiter --dfs . 0 1 cat
```

示例：列出隱藏配置文件並限制數量

```sh
x fsiter --ls --hidden ~/.config | head -20
```

示例：統計 /usr/bin 中的可執行文件數量

```sh
x fsiter --filecount /usr/bin
```

示例：檢查並處理匹配模式的文件

```sh
x fsiter --exist config && cat config*
```

示例：列出日誌文件並顯示詳細信息

```sh
x fsiter --ls --file /var/log | xargs ls -lh
```

示例：計算所有源文件的 MD5

```sh
for f in $(x fsiter --ls --file src); do x hash md5 "$f"; done
```

示例：獲取帶深度限制的文件信息（最大深度=2）

```sh
x fsiter --dfs /home 0 2 stat
```

示例：僅當目錄為空時才刪除

```sh
x fsiter --dirempty ./temp && rmdir ./temp
```

示例：統計隱藏目錄數量

```sh
x fsiter --ls --folder --hidden | wc -l
```

示例：保存文件數量到文件

```sh
x fsiter --filecount . > count.txt && cat count.txt
```

示例：列出當前目錄中所有 .sh 文件

```sh
x fsiter --glob . "*.sh"
```

示例：列出 /etc 中所有 .conf 文件

```sh
x fsiter --glob /etc "*.conf"
```

示例：列出所有 .c 和 .h 文件

```sh
x fsiter --glob . "*.[ch]"
```

示例：列出 src 目錄中以 test_ 開頭的項目

```sh
x fsiter --glob src "test_*"
```

示例：使用 glob 匹配刪除所有 .log 文件

```sh
x fsiter --glob . "*.log" | xargs rm
```

示例：列出 cron/default/ 目錄下的內容（尾部 / 僅匹配目錄）

```sh
x fsiter --glob . "cron/default/"
```

示例：多級 glob - 在 job 的任意子目錄中查找 crontab.tsv

```sh
x fsiter --glob . "job/*/crontab.tsv"
```

示例：多級 glob - 在任意兩層級路徑中查找 crontab.tsv

```sh
x fsiter --glob . "*/*/crontab.tsv"
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x fsiter --ls](/mod/fsiter/--ls.md) | 列出目錄內容（支持過濾選項，無子命令時默認使用） |
| [x fsiter --dfs](/mod/fsiter/--dfs.md) | 深度優先搜索遍歷目錄樹 |
| [x fsiter --filecount](/mod/fsiter/--filecount.md) | 統計目錄中的項目數量 |
| [x fsiter --dirempty](/mod/fsiter/--dirempty.md) | 檢查目錄是否為空（空返回0，非空返回1） |
| [x fsiter --exist](/mod/fsiter/--exist.md) | 檢查當前目錄是否存在匹配模式的文件或目錄 |
| [x fsiter --count_](/mod/fsiter/--count_.md) | 通過 x_ 變量返回匹配文件計數（在當前目錄中搜索 *pattern*） |
| [x fsiter --glob](/mod/fsiter/--glob.md) | 列出指定目錄中匹配 glob 模式的項目 |
| [x fsiter --file_](/mod/fsiter/--file_.md) | 【腳本】獲取所有文件（換行分隔，通過 x_ 返回） |
| [x fsiter --file1_](/mod/fsiter/--file1_.md) | 【腳本】只獲取第一個文件（通過 x_ 返回） |
| [x fsiter --file01_](/mod/fsiter/--file01_.md) | 【腳本】只有存在一個文件時才獲取（通過 x_ 返回） |
| [x fsiter --dir_](/mod/fsiter/--dir_.md) | 【腳本】獲取所有目錄（換行分隔，通過 x_ 返回） |
| [x fsiter --dir1_](/mod/fsiter/--dir1_.md) | 【腳本】只獲取第一個目錄（通過 x_ 返回） |
| [x fsiter --dir01_](/mod/fsiter/--dir01_.md) | 【腳本】只有存在一個目錄時才獲取（通過 x_ 返回） |
