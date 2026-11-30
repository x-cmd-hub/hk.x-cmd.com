---
url: /mod/eget/detect-scoring2.md
---
# x eget detect-scoring2

用 BISCORING（雙向跨平台評分）算法跑 detect，不下載；只選為當前平台設計的 asset


::: tip 與 `detect-test` 同形狀但用 BISCORING 算法：每個 asset 在 6 平台同時算分，目標平台的候選只在「該 asset 跨平台最高分正好落在本平台」時才算真匹配。
對 darwin/amd64 跑 h5i 這種上游沒給 Intel Mac 發 binary 的 case，scoring 會選個 Windows zip（5 分勉強過 threshold），scoring2 正確 fail 讓你知道上游有 gap。

下游 `x eget download` / `resolve` 等的默認算法仍是 scoring；顯式設 `___X_CMD_EGET_DETECT_MODE=scoring2` 才能切到 scoring2。
:::


## Examples

看 h5i 在當前系統的 BISCORING 結果（Intel Mac 上應 fail）

```sh
x eget detect-scoring2 h5i-dev/h5i
```

在 darwin/arm64 上看 BISCORING（應選 aarch64-apple-darwin）

```sh
x eget detect-scoring2 -s darwin/arm64 h5i-dev/h5i
```

## Usage

```sh
x eget detect-scoring2 [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-s`, `--system` |  | 目標平台（默認當前系統） |
| `-t`, `--tag` |  | 指定 release 版本標籤 |
