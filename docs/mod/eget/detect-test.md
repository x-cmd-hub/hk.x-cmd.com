---
url: /mod/eget/detect-test.md
---
# x eget detect-test

用 scoring 算法跑 detect（verbose 輸出每個 asset 分數），不下載

## Examples

看 ripgrep 在當前系統的 detect 評分

```sh
x eget detect-test burntsushi/ripgrep
```

看 linux/amd64 下 cli/cli 的評分

```sh
x eget detect-test -s linux/amd64 cli/cli
```

## Usage

```sh
x eget detect-test [OPTIONS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `-s`, `--system` |  | 目標平台（默認當前系統） |
| `-t`, `--tag` |  | 指定 release 版本標籤 |
