---
url: /mod/mac/cookbook-2.md
---

# 為 ClaudeCode / OpenClaw 加上沙盒隔離，保護你的 Mac - x-cmd 沙盒使用指南

當你在 Mac 上運行 ClaudeCode、OpenClaw 等 AI 編程助手時，它們會執行各種命令——用户提供的腳本、第三方工具、AI 生成的代碼。沙盒隔離是防止 **AI 執行錯誤命令**（如 `rm -rf /`）和 **惡意腳本盜取數據**（SSH 密鑰、雲憑證）的關鍵手段。

`x mac sb` 對 macOS 原生的 `sandbox-exec` 進行封裝，提供規則集和精細權限控制，讓 AI 編程助手以**最小權限原則**執行命令。

## 快速上手

### 禁止訪問敏感目錄

```bash
# 禁止 claude 訪問 SSH 密鑰、Library 等
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/Library" claude
```

### 防止 AI 誤刪倉庫歷史

```bash
# 禁止 claude 寫入 ~/project/.git 目錄，防止誤刪倉庫歷史
x mac sb -9 -d w:~/project/.git claude
```

### 最小權限運行腳本

```bash
# 僅允許讀取 ~/project 目錄
x mac sb -0 -a r:~/project -a x:/bin/bash bash ~/project/script.sh

# 禁用網絡訪問權限
x mac sb -9 --no-net curl --head https://x-cmd.com
```

## 為什麼需要沙盒？

AI 編程助手面臨兩大風險：

1. **AI 幻覺或被毒害**：執行 `rm -rf /` 類的錯誤命令，或被提示詞注入操縱
2. **惡意腳本**：偷偷上傳用户數據、讀取 SSH 密鑰、雲憑證

x mac sb 通過 sandbox-exec 機制建立安全邊界，即使出現問題也能控制在最小範圍。

## 案例場景

### 案例 1：禁止訪問敏感目錄

**場景**：ClaudeCode 在執行任務時，可能會嘗試訪問用户的 SSH 密鑰、雲憑證等敏感數據。

**解決**：禁止訪問敏感目錄

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" -d "$HOME/.kube" claude
```

這樣 ClaudeCode 可以正常讀寫項目文件，但無法訪問 SSH 密鑰和雲憑證。

### 案例 2：禁止刪除重要文件

**場景**：用户讓 ClaudeCode 清理項目，AI 錯誤地準備刪除 `.git` 目錄。

**解決**：禁止刪除特定目錄

```bash
x mac sb -9 -d w:~/project/.git claude
```

此時 AI 即使執行 `rm -rf .git` 也會失敗，不會丟失版本歷史。

## FAQ

### Q: 運行 ClaudeCode 時，完全禁止網絡會影響正常使用嗎？

會的。ClaudeCode 需要網絡連接來與後端通信。如果完全禁用網絡，AI 將無法工作。

建議採用**黑名單模式**：使用 `-9` 默認允許所有，然後僅禁止敏感目錄：

```bash
x mac sb -9 -d "$HOME/.ssh" -d "$HOME/.aws" claude
```

### Q: 如何防止 AI 執行破壞性的寫操作？

使用 `-d w:目錄` 禁止寫入特定目錄。例如只允許在項目目錄讀取，禁止寫入：

```bash
x mac sb -9 -d w:~/project claude
```

### Q: 規則集 -9 和 -0 有什麼區別？

- `-9`：默認允許所有，用 `-d` 逐個禁止（黑名單模式，適合大多數場景）
- `-0`：默認拒絕所有，用 `-a` 逐個授權（白名單模式，適合高安全要求）

### Q: 可以同時使用規則集和權限選項嗎？

可以。規則集提供基礎權限，權限選項在此基礎上調整。例如：

```bash
x mac sb -3 -a ~ bash -c 'ls ~'
```

規則集 `-3` 提供基礎權限，`-a ~` 額外授權 home 目錄。

### Q: 調試時如何查看生成的沙盒配置？

使用 `--dryrun` 僅打印配置不執行，或 `--pp` 打印完整策略：

```bash
x mac sb --dryrun -9 -d "$HOME/.ssh" claude
```
