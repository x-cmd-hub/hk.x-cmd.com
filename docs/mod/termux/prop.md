---
url: /mod/termux/prop.md
---
# x termux prop

輸出 Termux 詳細的的系統屬性信息(近千項), 基於 getprop 命令信息美化而成.

## Examples

採用 fzf 方式交互查看 Termux 屬性信息, 等同於 -&gt; x termux pp ls

```sh
x termux pp
```

輸出所有 Termux 屬性信息, 並通過 grep 過濾指定屬性

```sh
x termux pp | grep <property>
```

輸出所有 Termux 屬性信息, 並通過正則表達式過濾以 sms 開頭的屬性 等同於 -&gt; x termux pp ls ^sms

```sh
x termux pp ^sms
```

以 JSON 格式輸出所有 Termux 屬性信息, 並通過正則表達式過濾以 sms 開頭的屬性 等同於 -&gt; x termux pp ls -j ^sms

```sh
x termux pp -j ^sms
```

獲取指定 Termux 屬性信息 - gsm.sim.operator.alpha, 等同於 -&gt; getprop gsm.sim.operator.alpha

```sh
x termux pp get gsm.sim.operator.alpha
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x termux prop ls](#x-termux-prop-ls) | 輸出所有 Termux 屬性信息 -&gt; 這是 x termux pp 的默認子命令, |
| [x termux prop get](#x-termux-prop-get) | 獲取指定 Termux 屬性信息, 等同於 getprop 命令. 建議用户不如直接調用 getprop 命令. |


### x termux prop ls

輸出所有 Termux 屬性信息 -&gt; 這是 x termux pp 的默認子命令,


- **Examples**:

輸出所有 Termux 屬性信息, 以 JSON 格式輸出

```sh
x termux pp ls -j
```

- **Usage**:

```sh
x termux prop|pp ls [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 正則表達式, 用於過濾 Termux 屬性信息 |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `-j`, `--json` | 輸出所有 Termux 屬性信息, 以 JSON 格式輸出 |
| `-y`, `--yml` | 輸出所有 Termux 屬性信息, 以 YAML 格式輸出 |


### x termux prop get

獲取指定 Termux 屬性信息, 等同於 getprop 命令. 建議用户不如直接調用 getprop 命令.


- **Usage**:

```sh
x termux prop|pp get
```