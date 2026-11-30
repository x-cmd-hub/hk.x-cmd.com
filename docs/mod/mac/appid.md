---
url: /mod/mac/appid.md
---
# x mac appid

列出安裝在 /Applications 目錄的應用程序及其 App ID

## Examples

列出安裝在 /Applications 目錄的應用程序

```sh
x mac appid ls
```

獲取 Docker Desktop 的 APP ID

```sh
x mac appid get Docker.app
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac appid ls](#x-mac-appid-ls) | 列出所有應用的 App ID |
| [x mac appid get](#x-mac-appid-get) | 獲取指定應用的 App ID |


### x mac appid ls

列出所有應用的 App ID


- **Usage**:

```sh
x mac appid ls
```

### x mac appid get

獲取指定應用的 App ID


- **Usage**:

```sh
x mac appid get <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 應用程序名 |
