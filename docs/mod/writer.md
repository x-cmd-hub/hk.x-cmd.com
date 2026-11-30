---
url: /mod/writer.md
---
# x writer

使用 AI 模型來處理文本

## Examples

使用 AI 翻譯成中文

```sh
echo hello world | @zh
```

使用 AI 翻譯成中文

```sh
@zh hello world
```

使用 AI 翻譯成西語

```sh
x writer tran -f ./txt  -c  "Translate to spanish"
```

生成中文文本摘要

```sh
cat ./txt | @zh abs
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x writer init](/mod/writer/init.md) | 使用交互模式初始化代理配置 |
| [x writer --cfg](/mod/writer/--cfg.md) | 配置管理，可管理 AI 模型、默認風格 |
| [x writer abs](/mod/writer/abs.md) | 編寫文本摘要 |
| [x writer refine](/mod/writer/refine.md) | 精煉文本 |
| [x writer expand](/mod/writer/expand.md) | 擴展文本 |
| [x writer tran](/mod/writer/tran.md) | 翻譯文本 |
| [x writer explain](/mod/writer/explain.md) | 解釋文本 |
| [x writer polish](/mod/writer/polish.md) | 優化改寫文本，使句式更工整友好 |
