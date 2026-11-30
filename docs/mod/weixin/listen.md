---
url: /mod/weixin/listen.md
---
# x weixin listen

長輪詢監聽微信消息

## Examples

啓動消息監聽

```sh
x weixin listen poll
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x weixin listen poll](#x-weixin-listen-poll) | 長輪詢獲取新消息 |


### x weixin listen poll

長輪詢獲取新消息


- **Usage**:

```sh
x weixin listen poll [OPTIONS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | 輪詢超時時間（毫秒） |
