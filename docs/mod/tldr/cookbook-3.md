---
url: /mod/tldr/cookbook-3.md
---

# tldr 客户端生態與選擇

x-cmd 提供了多種命令列上的 tldr 視圖，但在可配置性和生態豐富度上，官方的 tlrc 等客户端更具優勢。

## tldr 官方推薦客户端

### tldr 網頁應用

https://tldr.inbrowser.app/

### tlrc：Rust 官方客户端

https://github.com/tldr-pages/tlrc

```bash
x install tlrc
```

```bash
tldr openai
```

### Python 官方客户端

```bash
x pipx tldr openai
```

```bash
pip install tldr

tldr openai
```

### npm 官方客户端

```bash
x npx tldr openai
```

```bash
npm install -g tldr

tldr openai
```

## 如何在上述 tldr 客户端中查看 x-cmd 模組 TLDR

```bash
x tldr --inject tlrc
```

## oh my x 公眾號搜索

```bash
tldr
```
