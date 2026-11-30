---
url: /mod/feishu/login.md
---
# x feishu login

掃描二維碼登錄創建飛書機器人


::: tip 飛書機器人登錄（x feishu login）
用途：通過掃描飛書 App 中的二維碼，創建並配置智能機器人

該命令會獲取 app_id 和 app_secret 並自動保存到配置

登錄成功後可直接使用智能機器人功能



自動檢測運行環境：

  終端交互環境 - 自動進入阻塞模式，等待用户掃碼後保存配置

  非終端環境（Agent/管道） - 自動進入非阻塞模式，返回二維碼和 session 後退出



Agent 使用流程：
  1. x feishu login         - 獲取二維碼
  2. x feishu login --check  - 查詢登錄狀態，掃碼成功後自動保存配置
:::


## Examples

掃描二維碼登錄創建飛書機器人

```sh
x feishu login
```

查詢登錄狀態（Agent 模式）

```sh
x feishu login --check
```

## Usage

```sh
x feishu login
```