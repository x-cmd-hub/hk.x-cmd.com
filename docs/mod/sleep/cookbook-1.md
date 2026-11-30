---
url: /mod/sleep/cookbook-1.md
---

# 不用寫 Crontab 的週期性任務 | x sleep

每次要週期性執行任務就要去配置 crontab？語法複雜難記，還要擔心格式寫錯？

`x sleep` 是 x-cmd 提供的週期性任務工具，**不用配置 Crontab**，一行命令搞定週期性任務。

## 快速上手

```bash
# 每 5 秒執行命令
x sleep schd -i 5s -- echo "tick"

# 每 5 秒執行命令，執行 10 次後停止
x sleep schd -i 5s -n 10 -- echo "tick"

# 每小時運行備份腳本
x sleep schd -i 1h -- backup.sh
```

- 按 `Ctrl + C` 停止週期性任務。
- 時間格式：`s`（秒）、`m`（分鐘）、`h`（小時）、`d`（天）


## 常用場景

### 場景 1：週期性提醒（每 25 分鐘）

```bash
x sleep schd -i 25m -- say "休息一下"
```

:::tip
macOS 用户：使用 `say` 命令可以語音提醒你休息！
:::

### 場景 2：循環測試（每 10 秒）

```bash
x sleep schd -i 10s -n 5 -- make test
```

`-n 5` 表示執行 5 次後自動停止。

### 場景 3：監控日誌（每秒）

```bash
x sleep schd -i 1s -- tail -n 10 /var/log/system.log
```


## 對比 Crontab

| 需求 | Crontab 寫法 | x sleep schd 寫法 |
|------|--------------|-------------------|
| 每 5 秒 | ❌ 不支持 | `x sleep schd -i 5s cmd` |
| 每分鐘 | `* * * * * cmd` | `x sleep schd -i 1m cmd` |
| 每小時 | `0 * * * * cmd` | `x sleep schd -i 1h cmd` |
| 每天凌晨 | `0 0 * * * cmd` | `x sleep schd -i 1d cmd` |

## 常見問題

### Q: 和 Crontab 有什麼區別？

主要區別：
- **簡單**：不需要記住複雜的時間語法
- **秒級**：Crontab 最小單位是分鐘，schd 支持秒級
- **臨時性**：不需要編輯配置文件，適合臨時任務停止
- **可停止**：隨時 Ctrl+C 停止，Crontab 需要手動刪除

### Q: 關閉窗口任務會停止嗎？

會停止。`x sleep schd` 是前台進程，關閉窗口會自動終止。如果需要後台運行，可以結合 `nohup`：

```bash
nohup x-cmd sleep schd -i 1h -- backup.sh &
```
