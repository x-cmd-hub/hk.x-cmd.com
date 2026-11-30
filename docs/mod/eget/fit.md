---
url: /mod/eget/fit.md
---
# x eget fit

按 platform/runtime slot 輸出每個槽的最佳 asset（per-slot 路由）


::: tip 每行一個 slot：`platform/<os>/<arch>`（6 個：darwin/linux/win × arm64/x64）
加 `runtime/<type>`（cross-platform：pex whl jar pyz js sh py crate wasm）

加 `runtime/<type>/<x64|arm64>`（OS-bound：rpm deb dmg msi apk appimage flatpak snap pkg.tar.zst .node）。

空槽不輸出（項目沒發對應平台 asset 時該行不出現）。每個 runtime slot 選 smallest asset（self-contained / noarch 通常最小）。

評分：platform/* 走 BISCORING（0-100+，threshold=5），runtime/* 固定 0（runtime 不參與跨平台評分）。

是 `x eget assetfit` 的"反向" —— assetfit 是 per-asset 視角（每個 asset 一個 label），fit 是 per-slot 視角（每個 slot 一個 asset）。

獨立診斷，不影響 `download` / `use` / `snap` / `resolve` 實際選 asset。
:::


## Examples

ripgrep 在 6 平台 + runtime slot 的最佳 asset

```sh
x eget fit BurntSushi/ripgrep
```

h5i 缺哪些平台 (empty slot 是不輸出)

```sh
x eget fit h5i-dev/h5i
```

yml 輸出（含 collectedAt 包裝，給 stat 工具聚合用）

```sh
x eget fit --yml BurntSushi/ripgrep
```

## Usage

```sh
x eget fit [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-t`, `--tag` | 指定 release 版本標籤 |
| `--pre-release` | 允許預發佈版本（無 --tag 時生效） |
