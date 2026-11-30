---
url: /mod/eget/download.md
---
# x eget download

下載並安裝 binary —— 這是 x eget 的默認行為，可省略子命令直接 `x eget <repo>`

## Examples

下載默認 binary 到當前目錄

```sh
x eget BurntSushi/ripgrep
```

下載到指定目錄

```sh
x eget --to ~/.local/bin BurntSushi/ripgrep
```

下載指定版本

```sh
x eget --tag v2.42.1 cli/cli
```

交叉下載其他平台

```sh
x eget --system linux/amd64 cli/cli
```

僅下載到 tmp，不解壓安裝

```sh
x eget --download-only cli/cli
```

## Usage

```sh
x eget download [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--to` |  | 安裝目錄（默認當前目錄） |
| `-t`, `--tag` |  | 指定版本標籤 |
| `-s`, `--system` |  | 指定目標平台（如 linux/amd64、darwin/arm64） |
| `--speed-limit` |  | 速度兜底閾值（字節/秒），低於此速度持續 N 秒則斷開走 mirror（默認 50000） |
| `--speed-time` |  | 持續低速多少秒後斷開走 mirror（默認 5） |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--download-only` | 僅下載壓縮包到 tmp，不解壓 |
| `--source` | 下載源碼 tarball 而非預編譯 binary |
| `--pre-release` | 允許預發佈版本 |
| `--forge` | 指定 forge（github / gitlab / codeberg） |
| `-q`, `--quiet` | 靜默模式 |
| `--no-verify` | 跳過 SHA-256 校驗 |
| `--no-mirror` | 禁用 eget 加速託管，下載全程直連 |
