---
url: /mod/eget/assetfit.md
---
# x eget assetfit

per-asset 視角 —— 每個 asset 打一個 fit 標籤（platform slot 或 runtime slot）


::: tip 每個 asset 一行，fit 列是單一 label（不是 `+` 連接的多 label）。
三種 label 形式：
  - `platform/<os>/<arch>` —— 單一平台（如 `platform/darwin/arm64`）
  - `platform/<os>/universal` —— 真正跨 arch 的 fat/universal binary（文件名含 `universal` 關鍵字或同時含兩個 arch token）
  - `runtime/<type>` 或 `runtime/<type>/<arch>` —— 包/解釋器格式（rpm/deb/dmg/whl/jar/pex/wasm 等）

與 `x eget fit` 關係：fit 是 per-slot 視角（每 slot 一 asset），assetfit 是 per-asset 視角（每 asset 一 label）。同一個 release 在兩邊能看到不同切片。

yml 默認是 flat array（每 asset 一行），跟 tsv 字段一致；`--verbose` 走 envelope `eget/collectedAt/assets[]`。

給 stat 工具的"asset-level coverage"統計用：哪些項目發哪些 runtime、哪些項目有 universal binary、等等。
:::


## Examples

ripgrep 每個 asset 標 fit (platform slot)

```sh
x eget assetfit BurntSushi/ripgrep
```

7zip 含 .msi / .tar.xz，每 asset 標 platform 或 runtime

```sh
x eget assetfit ip7z/7zip
```

quickjs-ng 含 .wasm (標 runtime/wasm)

```sh
x eget assetfit quickjs-ng/quickjs
```

flat array yml（跟 tsv 字段一致）

```sh
x eget assetfit --yml quickjs-ng/quickjs
```

envelope yml（eget/collectedAt + assets[]）

```sh
x eget assetfit --yml --verbose quickjs-ng/quickjs
```

## Usage

```sh
x eget assetfit [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-t`, `--tag` | 指定 release 版本標籤 |
| `--pre-release` | 允許預發佈版本（無 --tag 時生效） |
| `--verbose` | yml 走 envelope (eget/collectedAt + assets[]) 而非 flat array |
