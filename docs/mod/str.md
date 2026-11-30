---
url: /mod/str.md
---
# x str

高性能字符串處理模組，提供豐富的字符串操作功能。

支持大小寫轉換、修剪、分割、替換、編碼解碼、哈希計算等。

底層模組，不支持子命令級別的 help。


::: tip 這是底層高性能模組，所有 TLDR 示例放在根級別。
支持管道輸入和參數輸入兩種方式。
:::

::: info `split` 系列通過 `eval` 將結果寫回調用方的 shell 數組變量，因此僅在
bash/zsh 中可用，不支持 dash/sh 等無數組語法的 shell。

調用形式：x str split &lt;delim&gt; &lt;array_name&gt; &lt;&lt;&lt; &lt;string&gt;

最後一個參數為目標數組名；推薦使用 here-string 形式以保證跨 shell 一致。
:::


## Examples

示例: 將字符串轉為大寫

```sh
x str upper hello
```

示例: 管道方式將字符串轉為小寫

```sh
echo "Hello World" | x str lower
```

示例: 去除字符串兩端空白

```sh
x str trim "  hello  "
```

示例: 去除字符串開頭空白

```sh
x str triml "  hello"
```

示例: 去除字符串結尾空白

```sh
x str trimr "hello  "
```

示例: 取索引 1-3 的子串（結果: bc）

```sh
x str slice abcdef 1:3
```

示例: 取除最後一個字符外的子串（結果: abcde）

```sh
x str slice abcdef 0:-1
```

示例: 取除最後兩個字符外的子串（結果: abcd）

```sh
x str slice abcdef 0:-2
```

示例: 從索引 2 取到末尾（結果: cdef）

```sh
x str slice abcdef 2:
```

示例: 從開頭取到索引 3（結果: abc）

```sh
x str slice abcdef :3
```

示例: 取最後 3 個字符（結果: def）

```sh
x str slice abcdef -3:
```

示例: 取倒數第 5 到倒數第 2 個字符（結果: bcd）

```sh
x str slice abcdef -5:-2
```

示例: 從第 2 位取 3 個字符，C 風格（結果: cde）

```sh
x str substr abcdef 2 3
```

示例: 用 here-string 分割字符串，結果寫入數組 arr

```sh
x str split "," arr <<<a,b,c
```

示例: 分割後遍歷輸出數組元素

```sh
x str split "," arr <<<a,b,c; echo "${arr[@]}"
```

示例: 按冒號分割並逐行輸出各段

```sh
x str split ":" parts <<<"path:to:file"; printf '%s\n' "${parts[@]}"
```

示例: 替換第一個匹配

```sh
x str replace "hello world" world bash
```

示例: 替換所有匹配

```sh
x str replace_all "a,b,a" a x
```

示例: 用逗號連接多個字符串

```sh
x str join "," a b c
```

示例: 計算字符串長度

```sh
x str len hello
```

示例: 檢查是否以 he 開頭

```sh
x str startswith "hello" "he"
```

示例: 檢查是否以 lo 結尾

```sh
x str endswith "hello" "lo"
```

示例: Base64 編碼

```sh
x str base64 hello
```

示例: Base64 解碼

```sh
x str unbase64 aGVsbG8=
```

示例: 計算 MD5 哈希

```sh
x str md5 hello
```

示例: 計算 SHA256 哈希

```sh
x str sha256 hello
```

示例: 將 DOS 換行符轉為 Unix

```sh
x str dos2unix file.txt
```

示例: 將 Unix 換行符轉為 DOS

```sh
x str unix2dos file.txt
```

示例: 重複字符 10 次

```sh
x str repeat "*" 10
```

示例: 查找子串位置

```sh
x str indexof "hello world" world
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x str upper](/mod/str/upper.md) | 將字符串轉為大寫 |
| [x str lower](/mod/str/lower.md) | 將字符串轉為小寫 |
| [x str trim](/mod/str/trim.md) | 去除字符串兩端空白字符 |
| [x str triml](/mod/str/triml.md) | 去除字符串開頭空白字符 |
| [x str trimr](/mod/str/trimr.md) | 去除字符串結尾空白字符 |
| [x str split](/mod/str/split.md) | 按分隔符分割字符串 |
| [x str replace](/mod/str/replace.md) | 替換第一個匹配的子串 |
| [x str replace_all](/mod/str/replace_all.md) | 替換所有匹配的子串 |
| [x str md5](/mod/str/md5.md) | 計算 MD5 哈希值 |
| [x str sha256](/mod/str/sha256.md) | 計算 SHA256 哈希值 |
| [x str base64](/mod/str/base64.md) | Base64 編碼 |
| [x str unbase64](/mod/str/unbase64.md) | Base64 解碼 |
| [x str join](/mod/str/join.md) | 使用分隔符連接多個字符串 |
| [x str len](/mod/str/len.md) | 計算字符串長度 |
| [x str slice](/mod/str/slice.md) | 截取字符串片段（索引從 0 開始）。兩種風格：
- slice: Python 風格，用冒號分隔起止位置（如 1:3、0:-1），負數索引從末尾計數
- substr: C 風格，參數為起始位置和長度（如 substr str 2 3） |
| [x str startswith](/mod/str/startswith.md) | 檢查字符串是否以指定前綴開頭 |
| [x str endswith](/mod/str/endswith.md) | 檢查字符串是否以指定後綴結尾 |
| [x str indexof](/mod/str/indexof.md) | 查找子串在字符串中的位置索引 |
| [x str repeat](/mod/str/repeat.md) | 重複字符串指定次數 |
| [x str work](/mod/str/work.md) | 字符串批量處理工作框架 |
| [x str ml](/mod/str/ml.md) | 多行文本處理（wrap、trim 等多行操作） |
| [x str regex](/mod/str/regex.md) | 正則表達式匹配 |
| [x str dos2unix](/mod/str/dos2unix.md) | 將 DOS/Windows 換行符轉換為 Unix 換行符 |
| [x str unix2dos](/mod/str/unix2dos.md) | 將 Unix 換行符轉換為 DOS/Windows 換行符 |
