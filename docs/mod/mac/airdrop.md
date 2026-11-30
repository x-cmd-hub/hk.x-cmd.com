---
url: /mod/mac/airdrop.md
---
# x mac airdrop

管理隔空投送（AirDrop）

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac airdrop status](#x-mac-airdrop-status) | 查看當前 AirDrop 的可見性狀態 |
| [x mac airdrop set](#x-mac-airdrop-set) | 設置 AirDrop 的可見性 |


### x mac airdrop status

查看當前 AirDrop 的可見性狀態


- **Usage**:

```sh
x mac airdrop status
```

### x mac airdrop set

設置 AirDrop 的可見性


- **Examples**:

查看當前 AirDrop 的可見性狀態

```sh
x mac airdrop status
```

設置 AirDrop 僅允許聯繫人可見

```sh
x mac airdrop set contacts
```

- **Usage**:

```sh
x mac airdrop set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 可見性模式<br>`everyone` &#124; `contacts` &#124; `off` |
