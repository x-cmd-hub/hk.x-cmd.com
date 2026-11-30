---
url: /mod/mac/note.md
---
# x mac note

Apple Notes 的 CLI


::: tip
若首次運行出現權限問題，可前往系統設置的【隱私與安全性】&gt;【自動化】，將終端（Terminal）或所使用的運行環境（如 iTerm、x、Alfred 等）勾選允許訪問“備忘錄”。
:::


## Examples

添加一個名為 note1 的備忘錄

```sh
x mac note add note1
```

打開名為 note1 的備忘錄

```sh
x mac note open note1
```

刪除名為 note1 的備忘錄

```sh
x mac note rm note1
```

列出所有 Apple Notes 的備忘錄

```sh
x mac note ls
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac note ls](#x-mac-note-ls) | 列出所有 Apple Notes 的備忘錄 |
| [x mac note get](#x-mac-note-get) | 獲取指定備忘錄的詳細信息 |
| [x mac note open](#x-mac-note-open) | 打開指定名稱的備忘錄 |
| [x mac note open_new](#x-mac-note-open-new) | 打開一個新的空白備忘錄 |
| [x mac note add](#x-mac-note-add) | 添加一個新的備忘錄 |
| [x mac note add_folder](#x-mac-note-add-folder) | 添加一個新的文件夾 |
| [x mac note rm](#x-mac-note-rm) | 刪除指定名稱的備忘錄 |
| [x mac note rm_folder](#x-mac-note-rm-folder) | 刪除指定名稱的文件夾 |


### x mac note ls

列出所有 Apple Notes 的備忘錄


- **Usage**:

```sh
x mac note ls
```

### x mac note get

獲取指定備忘錄的詳細信息


- **Examples**:

獲取標題為 “note1” 備忘錄的詳細信息

```sh
x mac re get "note1"
```

- **Usage**:

```sh
x mac note get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 備忘錄標題 |


### x mac note open

打開指定名稱的備忘錄


- **Examples**:

打開名為 note1 的備忘錄

```sh
x mac note open note1
```

- **Usage**:

```sh
x mac note open|open_note <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 備忘錄名稱 |


### x mac note open_new

打開一個新的空白備忘錄


- **Usage**:

```sh
x mac note open_new
```

### x mac note add

添加一個新的備忘錄


- **Examples**:

添加一個名為 note1 的備忘錄

```sh
x mac note add note1
```

在 x-cmd 文件夾中添加一個名為 note1 的備忘錄

```sh
x mac note add x-cmd note1
```

在 x-cmd 文件夾的 mac 子文件夾中添加一個名為 note1 的備忘錄

```sh
x mac note add x-cmd mac note1
```

- **Usage**:

```sh
x mac note add <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 父文件夾名稱 |
| `#2` | 子文件夾名稱 |
| `#3` | 備忘錄名稱 |


### x mac note add_folder

添加一個新的文件夾


- **Examples**:

添加一個名為 x-cmd 的文件夾

```sh
x mac note add_folder x-cmd
```

在 x-cmd 文件夾中添加一個名為 mac 的子文件夾

```sh
x mac note add_folder x-cmd mac
```

- **Usage**:

```sh
x mac note add_folder <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件夾名稱 |
| `#2` | 子文件夾名稱 |


### x mac note rm

刪除指定名稱的備忘錄


- **Examples**:

刪除名為 note1 的備忘錄

```sh
x mac note rm note1
```

刪除 x-cmd 文件夾中名為 note1 的備忘錄

```sh
x mac note rm x-cmd note1
```

刪除 x-cmd 文件夾下 mac 子文件夾中名為 note1 的備忘錄

```sh
x mac note rm x-cmd mac note1
```

- **Usage**:

```sh
x mac note rm <#1> <#2> <#3>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 父文件夾名稱 |
| `#2` | 子文件夾名稱 |
| `#3` | 備忘錄名稱 |


### x mac note rm_folder

刪除指定名稱的文件夾


- **Examples**:

刪除 x-cmd 文件夾

```sh
x mac note rm_folder x-cmd
```

刪除 x-cmd 文件夾的 mac 子文件夾

```sh
x mac note rm_folder x-cmd mac
```

- **Usage**:

```sh
x mac note rm_folder <#1> <#2>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 文件夾名稱 |
| `#2` | 子文件夾名稱 |
