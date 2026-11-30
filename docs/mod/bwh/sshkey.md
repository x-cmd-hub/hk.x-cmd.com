---
url: /mod/bwh/sshkey.md
---
# x bwh sshkey

管理 VPS 的 SSH 密鑰。

## Examples

獲取並顯示與當前 VPS 關聯的 SSH 密鑰。

```sh
x bwh sshkey get
```

更新當前 VPS 的 SSH 密鑰。提供新的 SSH 密鑰作為參數。

```sh
x bwh sshkey update <new_sshkey>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh sshkey update](#x-bwh-sshkey-update) | 更新 Hypervisor Vault 中的 VM SSH keys 。 |
| [x bwh sshkey get](#x-bwh-sshkey-get) | 將 SSH keys 存儲在 Hyprovisor Vault 中，以及存儲在計費門户網站中的 keys 。 |


### x bwh sshkey update

更新 Hypervisor Vault 中的 VM SSH keys 。


- **Usage**:

```sh
x bwh sshkey update
```

### x bwh sshkey get

將 SSH keys 存儲在 Hyprovisor Vault 中，以及存儲在計費門户網站中的 keys 。


- **Usage**:

```sh
x bwh sshkey get
```