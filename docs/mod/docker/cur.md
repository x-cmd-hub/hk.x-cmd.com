---
url: /mod/docker/cur.md
---
# x docker cur

管理 docker 模組的當前會話默認值

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | 設置 docker 模組使用的會話默認值 |


### x docker cur set

設置 docker 模組使用的會話默認值


- **Usage**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | 在鏡像重建期間使用中國鏡像（enable 或 disable） |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | snap 模式默認使用的鏡像名稱 |


### x docker cur set refitcnmirror=

在鏡像重建期間使用中國鏡像（enable 或 disable）


- **Usage**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

snap 模式默認使用的鏡像名稱


- **Usage**:

```sh
x docker cur|--cur set snapdefault=
```