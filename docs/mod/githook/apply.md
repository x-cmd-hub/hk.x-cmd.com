---
url: /mod/githook/apply.md
---
# x githook apply

根據 githook yml 配置文件，在當前的 .git 目錄下生成 githook 執行文件，並在當前 git 倉庫中激活

## Usage

```sh
x githook apply <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 用户可指定 githook yml 配置文件的路徑。默認為 .x-cmd/git/hook.yml |
