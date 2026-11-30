---
url: /mod/hub/cookbook-1.md
---

# 不用 U 盤、不用 Git，腳本上雲，x me:script.sh 隨時跑

在家裏寫了一半的腳本，到公司打開終端，直接跑 `x me:dev.sh` 就能繼續。不用 U 盤、不用 Git、不用任何中間介質——只要那台機器能跑 x-cmd，你的腳本就在那兒等着。

這就是 `x hub` 帶來的體驗：腳本上雲，一鍵運行。

## 快速上手

### 第一步：登錄賬號

```bash
x hub login
```

支持 GitHub 或微信登錄，首次使用自動註冊。

### 第二步：上傳腳本

```bash
x hub file put example.sh me:example.sh
```

上傳本地 `example.sh` 到雲端，路徑為 `me:example.sh`（`me:` 代指你的用户名）。

### 第三步：雲端拉取並運行

```bash
x me:example.sh
```

x-cmd 會自動從雲端拉取腳本到本地並執行，體驗和直接運行本地腳本完全一樣。

## 常見問題

### Q: 雲端文件路徑怎麼理解？

`me:example.sh` 中 `me:` 是當前用户名的簡寫，等價於 `你的用户名:example.sh`。如果要給同事跑，需要把 `me` 換成實際用户名（如 `u-123456:example.sh`）。

### Q: 同事沒有 x-cmd 怎麼跑？

讓他裝 x-cmd，一條命令即可：

```bash
eval "$(curl https://get.x-cmd.com)"
```

裝好後就能用 `x u-xxx:script.sh` 跑你分享的腳本了。

### Q: 私有文件和公開文件有什麼區別？

默認上傳是私有文件（只有自己能看到）。如果想分享給別人用，需要在上傳時加 `--public`：

```bash
x hub file put --public example.sh me:example.sh
```

注意：即使設為公開，`x me:script.sh` 也只有你自己能跑。同事想跑你的腳本，仍然需要你把用户名告訴他。
