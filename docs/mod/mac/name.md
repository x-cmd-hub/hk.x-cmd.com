---
url: /mod/mac/name.md
---
# x mac name

管理設備的名稱

## Examples

獲取當前 macOS 設備的名稱信息

```sh
x mac name get
```

將設備名稱設置為 "MyMac"

```sh
x mac name set MyMac
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x mac name get](#x-mac-name-get) | 獲取當前的主機名信息，如計算機名、主機名、本地主機名等 |
| [x mac name set](#x-mac-name-set) | 設置 macOS 設備的名稱，應用於計算機名、主機名、本地主機名和 NetBIOS 名稱 |


### x mac name get

獲取當前的主機名信息，如計算機名、主機名、本地主機名等


- **Usage**:

```sh
x mac name get
```

### x mac name set

設置 macOS 設備的名稱，應用於計算機名、主機名、本地主機名和 NetBIOS 名稱


- **Usage**:

```sh
x mac name set <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 需要設置的新名稱 |
