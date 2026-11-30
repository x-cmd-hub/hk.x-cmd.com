---
url: /mod/ffmpeg.md
---
# x ffmpeg

本模組優先使用環境中的 ffmpeg 命令。

若當前環境沒有 ffmpeg 命令，將使用 pixi 模組快速安裝並以不影響當前環境的方式調用 ffmpeg。

## Examples

將視頻從 mp4 格式轉換為 avi 格式

```sh
x ffmpeg -i test.mp4 test.avi
```

提取視頻的音頻並保存為 MP3 格式

```sh
x ffmpeg -i test.mp4 -vn test.mp3
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x ffmpeg --](/mod/ffmpeg/--.md) | 直接運行 ffmpeg 命令 |
