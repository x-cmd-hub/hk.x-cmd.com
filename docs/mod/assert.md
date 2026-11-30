---
url: /mod/assert.md
---
# x assert

測試斷言工具，用於驗證測試結果是否符合預期。



所有斷言失敗時返回非0退出碼。

項目地址：https://github.com/x-bash/assert


::: tip 測試最佳實踐：
1. 命令成功用 'x assert -- [ test ]'
2. 預期失敗用 'x assert ! cmd'
3. 變量加引號: 'x assert === "$a" "$b"'
4. 否定檢查用 ^: 'x assert is-file ^nonexist'
5. 變量泄漏檢測: 'x assert var save' → 調用函數 → 'x assert var cmp'
:::


## Examples

測試: 驗證命令成功返回0

```sh
x assert true [ 1 -eq 1 ]
```

測試: 驗證命令失敗返回非0

```sh
x assert ! false
```

測試: 忽略stderr，驗證命令成功

```sh
x assert exit-0 noisy_cmd
```

測試: 批量驗證多個值都是整數

```sh
x assert is-int 1 2 3 4 5
```

測試: 批量驗證多個浮點數

```sh
x assert is-float 3.14 2.718 0.5
```

測試: 批量驗證多個正整數(&gt;0)

```sh
x assert is-positive 42 100 999
```

測試: 批量驗證多個變量已設置

```sh
x assert is-set HOME PATH USER
```

測試: 批量驗證多個變量未設置(^否定)

```sh
x assert is-set ^UNDEFINED ^NOTSET ^EMPTY
```

測試: 驗證多值全等(3個及以上)

```sh
x assert === "$a" "$b" "$c" "$d"
```

測試: 驗證值在多個選項中(多候選)

```sh
x assert == "$status" pending running completed failed
```

測試: 複雜正則匹配

```sh
x assert =~ "$str" "^[a-zA-Z0-9_]+$"
```

測試: glob匹配多pattern(4個及以上)

```sh
x assert =- "$file" "*.yml" "*.yaml" "*.json" "*.toml"
```

測試: 批量驗證多個文件存在

```sh
x assert is-file /etc/passwd /etc/hosts /etc/resolv.conf
```

測試: 批量驗證多個目錄存在

```sh
x assert is-folder /tmp /var /home
```

測試: 批量驗證多個文件不存在(^否定)

```sh
x assert is-file ^nonexist1 ^nonexist2 ^nonexist3
```

測試: 驗證stdout輸出(heredoc)

```sh
x assert stdout echo hi <<EOF
hi
EOF

```

測試: 驗證stdout輸出(pipe)

```sh
echo expected | x assert stdout cat
```

測試: 驗證stderr輸出

```sh
x assert stderr grep pattern file <<EOF
pattern
EOF

```

測試: 驗證自定義退出碼

```sh
x assert return-42 mycmd
```

測試: 保存變量快照

```sh
x assert var save
```

測試: 對比快照(檢測變量泄漏)

```sh
x assert var cmp
```

測試: 檢測函數是否意外修改全局變量

```sh
myfunc() { local x=1; y=2; }
x assert var save
myfunc
x assert var cmp

```

測試: 允許新增my_func_result變量(+聲明)

```sh
x assert var save
my_func
x assert var cmp +my_func_result

```

測試: 允許修改count和status變量(:聲明)

```sh
x assert var save
process_data
x assert var cmp :count :status

```

測試: 驗證命令以特定退出碼失敗

```sh
x assert exit-42 false
```

測試: 組合多個斷言進行復雜驗證

```sh
x assert is-file /etc/passwd /etc/hosts && x assert is-folder /tmp /var
```

## Usage

```sh
x assert [FLAGS] [SUB_COMMAND]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--`, `true` | 期待命令執行成功(返回0)。示例: x assert -- [ -f file ] |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x assert set-errexit](/mod/assert/set-errexit.md) | 開啓錯誤退出模式：斷言失敗時直接退出腳本 |
| [x assert unset-errexit](/mod/assert/unset-errexit.md) | 關閉錯誤退出模式 |
| [x assert var](/mod/assert/var.md) | 變量快照：save保存快照, cmp對比變化(+新增/-刪除/:修改), print打印快照 |
| [x assert is-nonempty](/mod/assert/is-nonempty.md) | 期待文件非空(大小&gt;0) |
| [x assert is-int](/mod/assert/is-int.md) | 期待是整數。支持多值檢查 |
| [x assert is-float](/mod/assert/is-float.md) | 期待是浮點數 |
| [x assert is-positive](/mod/assert/is-positive.md) | 期待是正整數(&gt;0)。注意: 0不是正數 |
| [x assert is-eq](/mod/assert/is-eq.md) | 期待兩個值相等 |
| [x assert is-set](/mod/assert/is-set.md) | 期待變量已設置。用^var檢查未設置 |
| [x assert is-exsited](/mod/assert/is-exsited.md) | 期待文件/文件夾存在 |
| [x assert is-file](/mod/assert/is-file.md) | 期待是普通文件 |
| [x assert is-folder](/mod/assert/is-folder.md) | 期待是文件夾 |
| [x assert is-pipe](/mod/assert/is-pipe.md) | 期待是命名管道(FIFO) |
| [x assert is-socket](/mod/assert/is-socket.md) | 期待是socket文件 |
| [x assert is-link](/mod/assert/is-link.md) | 期待是符號鏈接 |
| [x assert is-readable](/mod/assert/is-readable.md) | 期待文件可讀 |
| [x assert is-writable](/mod/assert/is-writable.md) | 期待文件可寫 |
| [x assert is-executable](/mod/assert/is-executable.md) | 期待文件可執行 |
| [x assert ===](/mod/assert/===.md) | 期待所有值相等 |
| [x assert ==](/mod/assert/==.md) | 期待第一個值匹配後續列表中的某一項 |
| [x assert =-](/mod/assert/=-.md) | 期待值匹配case模式(glob語法) |
| [x assert ==-](/mod/assert/==-.md) | 期待生成的值包含在所提供的值中(大小寫不敏感) |
| [x assert stdout](/mod/assert/stdout.md) | 期待命令stdout等於stdin提供的內容（heredoc方式） |
| [x assert stderr](/mod/assert/stderr.md) | 期待命令stderr等於stdin提供的內容 |
| [x assert ypart](/mod/assert/ypart.md) | 期待yml內容包含或等於預期內容 |
