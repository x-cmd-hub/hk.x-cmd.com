---
url: /mod/root/dotconfig.md
---
# x root dotconfig

將 x-cmd 模組配置映射到 ~/.config，方便 chezmoi 等工具進行全局同步

## Examples

激活 dotconfig 鏈接，將配置移動到 ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

查看 dotconfig 鏈接的當前狀態

```sh
x root dotconfig status
```

檢查 dotconfig 是否已激活

```sh
x root dotconfig isactivated
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | 激活 dotconfig 鏈接，將配置目錄移動到 ~/.config/x-cmd-cfg 並創建符號鏈接 |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | 檢查 dotconfig 鏈接是否已激活 |
| [x root dotconfig status](#x-root-dotconfig-status) | 顯示 dotconfig 鏈接的當前狀態 |


### x root dotconfig activate

激活 dotconfig 鏈接，將配置目錄移動到 ~/.config/x-cmd-cfg 並創建符號鏈接


- **Usage**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

檢查 dotconfig 鏈接是否已激活


- **Usage**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

顯示 dotconfig 鏈接的當前狀態


- **Usage**:

```sh
x root dotconfig status
```