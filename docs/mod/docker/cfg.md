---
url: /mod/docker/cfg.md
---
# x docker cfg

管理與 docker 模組相關的配置文件和偏好設置

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | 清除當前會話的所有默認值，並恢復為配置文件中的默認值 |
| [x docker cfg cat](#x-docker-cfg-cat) | 顯示當前會話中所有默認值 |
| [x docker cfg set](#x-docker-cfg-set) | 設置 docker 模組使用的會話默認值 |


### x docker cfg clear

清除當前會話的所有默認值，並恢復為配置文件中的默認值


- **Usage**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

顯示當前會話中所有默認值


- **Usage**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

設置 docker 模組使用的會話默認值


- **Usage**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | 在鏡像重建期間使用中國鏡像源（enable 或 disable） |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | snap 模式默認使用的鏡像名稱 |


### x docker cfg set refitcnmirror=

在鏡像重建期間使用中國鏡像源（enable 或 disable）


- **Usage**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

snap 模式默認使用的鏡像名稱


- **Usage**:

```sh
x docker cfg|--cfg set snapdefault=
```