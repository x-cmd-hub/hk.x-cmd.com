---
url: /mod/webtop/container.md
---
# x webtop container

管理 webtop 容器

## Examples

從 webtop 鏡像中創建一個 ubuntu-kde 桌面系統容器

```sh
x webtop container run ubuntu-kde
```

列出所有 webtop 容器

```sh
x webtop container ps
```

登錄 x-webtop-40000 容器並打開 bash 會話

```sh
x webtop container bash x-webtop-40000
```

停止 x-webtop-40000 容器

```sh
x webtop container stop x-webtop-40000
```

強制刪除所有 webtop 容器

```sh
x webtop container rmfa
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x webtop container rmfa](#x-webtop-container-rmfa) | 強制刪除所有 webtop 容器 |
| [x webtop container run](#x-webtop-container-run) | 從 webtop 鏡像創建並運行新容器 |
| [x webtop container ps](#x-webtop-container-ps) | 列出所有 webtop 容器 |
| [x webtop container stop](#x-webtop-container-stop) | 停止 webtop 容器 |
| [x webtop container restart](#x-webtop-container-restart) | 重啓 webtop 容器 |
| [x webtop container start](#x-webtop-container-start) | 啓動已停止的 webtop 容器 |
| [x webtop container rm](#x-webtop-container-rm) | 刪除 webtop 容器 |
| [x webtop container pause](#x-webtop-container-pause) | 暫停 webtop 容器內的所有進程 |
| [x webtop container unpause](#x-webtop-container-unpause) | 取消暫停 webtop 容器內的進程 |
| [x webtop container bash](#x-webtop-container-bash) | 登錄 webtop 容器並打開 bash 會話 |
| [x webtop container all](#x-webtop-container-all) | 一鍵處理所有 webtop 容器 |


### x webtop container rmfa

強制刪除所有 webtop 容器


- **Usage**:

```sh
x webtop container|c rmfa
```

### x webtop container run

從 webtop 鏡像創建並運行新容器


- **Examples**:

從 webtop 鏡像中創建一個 ubuntu-kde 桌面系統容器

```sh
x webtop container run ubuntu-kde
```

創建一個 ubuntu-kde 容器並設定 007 為容器的後綴名

```sh
x webtop container run --name 007 ubuntu-kde
```

創建一個 ubuntu-kde 容器並設定使用 40001 端口

```sh
x webtop container run -p 40001 ubuntu-kde
```

- **Usage**:

```sh
x webtop container|c run <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | webtop 鏡像 |


### x webtop container ps

列出所有 webtop 容器


- **Usage**:

```sh
x webtop container|c ps [FLAGS]
```

- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--csv` | 以 CSV 格式輸出 |


### x webtop container stop

停止 webtop 容器


- **Examples**:

停止容器名為 x-webtop-40000 的容器

```sh
x webtop container stop x-webtop-40000
```

停止容器後綴名為 40000 的容器

```sh
x webtop container stop 40000
```

停止容器 ID 為 1c574bbf68f1 的容器

```sh
x webtop container stop --id 1c574bbf68f1
```

停止所有 webtop 容器

```sh
x webtop container stop --all
```

- **Usage**:

```sh
x webtop container|c stop [SUB_COMMAND] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 容器 |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop container stop --all](#x-webtop-container-stop-all) | 停止所有 webtop 容器 |


### x webtop container stop --all

停止所有 webtop 容器


- **Usage**:

```sh
x webtop container|c stop --all|-a
```

### x webtop container restart

重啓 webtop 容器


- **Examples**:

重啓容器名為 x-webtop-40000 的容器

```sh
x webtop container restart x-webtop-40000
```

重啓容器後綴名為 40000 的容器

```sh
x webtop container restart 40000
```

重啓容器 ID 為 1c574bbf68f1 的容器

```sh
x webtop container restart --id 1c574bbf68f1
```

- **Usage**:

```sh
x webtop container|c restart <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 容器 |


### x webtop container start

啓動已停止的 webtop 容器


- **Examples**:

啓動容器名為 x-webtop-40000 的容器

```sh
x webtop container start x-webtop-40000
```

啓動容器後綴名為 40000 的容器

```sh
x webtop container start 40000
```

啓動容器 ID 為 1c574bbf68f1 的容器

```sh
x webtop container start --id 1c574bbf68f1
```

- **Usage**:

```sh
x webtop container|c start <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 容器 |


### x webtop container rm

刪除 webtop 容器


- **Examples**:

刪除容器名為 x-webtop-40000 的容器

```sh
x webtop container rm x-webtop-40000
```

刪除容器後綴名為 40000 的容器

```sh
x webtop container rm 40000
```

刪除容器 ID 為 1c574bbf68f1 的容器

```sh
x webtop container rm --id 1c574bbf68f1
```

- **Usage**:

```sh
x webtop container|c rm <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 容器 |


### x webtop container pause

暫停 webtop 容器內的所有進程


- **Examples**:

暫停 x-webtop-40000 容器內的所有進程

```sh
x webtop container pause x-webtop-40000
```

暫停容器 ID 為 1c574bbf68f1 容器內的進程

```sh
x webtop container pause --id 1c574bbf68f1
```

暫停所有 webtop 容器內的進程

```sh
x webtop container pause --all
```

- **Usage**:

```sh
x webtop container|c pause [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 容器 |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop container pause --all](#x-webtop-container-pause-all) | 所有 webtop 容器 |


### x webtop container pause --all

所有 webtop 容器


- **Usage**:

```sh
x webtop container|c pause --all|-a
```

### x webtop container unpause

取消暫停 webtop 容器內的進程


- **Examples**:

取消暫停 x-webtop-40000 容器內的所有進程

```sh
x webtop container unpause x-webtop-40000
```

取消暫停容器 ID 為 1c574bbf68f1 容器內的進程

```sh
x webtop container unpause --id 1c574bbf68f1
```

取消暫停所有 webtop 容器內的進程

```sh
x webtop container unpause --all
```

- **Usage**:

```sh
x webtop container|c unpause [SUB_COMMAND] <#n>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#n` | 容器 |


- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop container unpause --all](#x-webtop-container-unpause-all) | 所有 webtop 容器 |


### x webtop container unpause --all

所有 webtop 容器


- **Usage**:

```sh
x webtop container|c unpause --all|-a
```

### x webtop container bash

登錄 webtop 容器並打開 bash 會話


- **Examples**:

登錄 x-webtop-40000 容器並打開 bash 會話

```sh
x webtop container bash x-webtop-40000
```

- **Usage**:

```sh
x webtop container|c bash <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 容器 |


### x webtop container all

一鍵處理所有 webtop 容器


- **Examples**:

停止所有 webtop 容器

```sh
x webtop container all stop
```

重啓所有 webtop 容器

```sh
x webtop container all restart
```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x webtop container all pause](#x-webtop-container-all-pause) | 暫停所有 webtop 容器內的進程 |
| [x webtop container all unpause](#x-webtop-container-all-unpause) | 取消暫停所有 webtop 容器內的進程 |
| [x webtop container all start](#x-webtop-container-all-start) | 啓動所有 webtop 容器 |
| [x webtop container all restart](#x-webtop-container-all-restart) | 重啓所有 webtop 容器 |
| [x webtop container all stop](#x-webtop-container-all-stop) | 停止所有 webtop 容器 |


### x webtop container all pause

暫停所有 webtop 容器內的進程


- **Usage**:

```sh
x webtop container|c all pause
```

### x webtop container all unpause

取消暫停所有 webtop 容器內的進程


- **Usage**:

```sh
x webtop container|c all unpause
```

### x webtop container all start

啓動所有 webtop 容器


- **Usage**:

```sh
x webtop container|c all start
```

### x webtop container all restart

重啓所有 webtop 容器


- **Usage**:

```sh
x webtop container|c all restart
```

### x webtop container all stop

停止所有 webtop 容器


- **Usage**:

```sh
x webtop container|c all stop
```