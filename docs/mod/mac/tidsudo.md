---
url: /mod/mac/tidsudo.md
---
# x mac tidsudo

管理指紋 (TouchID) 對 sudo 認證的支持

## Examples

使用指紋 (TouchID) 進行 sudo 認證，失敗時將回退到密碼驗證

```sh
x mac tidsudo enable
```

查看當前指紋 (TouchID) 認證狀態

```sh
x mac tidsudo status
```

禁用指紋 (TouchID) 進行 sudo 認證，恢復為僅使用密碼驗證

```sh
x mac tidsudo disable
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | 查看當前是否啓用了指紋 (TouchID) 進行 sudo 認證 |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | 使用指紋 (TouchID) 進行 sudo 認證，失敗時將回退到密碼驗證 |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | 禁用指紋 (TouchID) 進行 sudo 認證，恢復為僅使用密碼驗證 |


### x mac tidsudo status

查看當前是否啓用了指紋 (TouchID) 進行 sudo 認證


- **Usage**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

使用指紋 (TouchID) 進行 sudo 認證，失敗時將回退到密碼驗證


- **Usage**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

禁用指紋 (TouchID) 進行 sudo 認證，恢復為僅使用密碼驗證


- **Usage**:

```sh
x mac tidsudo disable
```