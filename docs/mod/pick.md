---
url: /mod/pick.md
---
# x pick

在終端中創建基於選項的交互式選擇列表


::: tip
zsh 環境有時需要通過 `___X_CMD_PICK_SHBIN_CODE` 指定加載函數命令
:::


## Examples

統計文件信息，並在終端中創建基於所統計內容的交互式選擇列表

```sh
stat `ls | x pick`
```

列舉 "$___X_CMD_ROOT_MOD" 文件目錄下的內容，並在終端中創建基於所列舉內容的交互式選擇列表

```sh
x pick ls "$___X_CMD_ROOT_MOD"
```

在終端中創建基於所列舉內容的交互式選擇列表，且最多可以選擇兩項。使用[Tab]鍵選擇或反選

```sh
ls | x pick --limit 2
```

在終端中創建基於所列舉內容列，並以兩列的方式呈現的交互式選擇列表

```sh
ls | x pick --col 2
```

獲取 ___X_CMD_PICK_DATA 變量裏面的數據列表

```sh
___X_CMD_PICK_DATA="$(ls)"; x pick
```

## Usage

```sh
x pick
```