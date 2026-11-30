---
url: /mod/whisper.md
---
# x whisper

使用 whisper.cpp 進行本地 AI 語音識別. 關於 whisper.cpp，請訪問 https://github.com/ggerganov/whisper.cpp


::: tip
- 第一次使用的用户會自動下載 whisper.cpp
:::


## Examples

交互式選擇模型，並將音頻文件識別成文字

```sh
x whisper <audio file>
```

使用 medium 模型進行音頻識別

```sh
x whisper -m medium -f <audio file>
```

將結果保存到 test.srt 字幕文件

```sh
x whisper dictate --srt -o test <audio file>
```

將 srt 字幕嵌入到視頻中

```sh
x whisper merge <srt file> <video file>
```

啓動 WhisperLiveKit 服務器（默認 base 模型）

```sh
x whisper livekit
```

使用 medium 模型自動拉取，開啓説話人識別，識別中文

```sh
x whisper livekit run --model medium --diarization --language zh
```

轉錄音頻文件（無需啓動服務器）

```sh
x whisper livekit transcribe meeting.wav
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x whisper dictate](/mod/whisper/dictate.md) | 音頻識別成文字 |
| [x whisper model](/mod/whisper/model.md) | 管理本地模型 |
| [x whisper merge](/mod/whisper/merge.md) | 將字幕嵌入到視頻中 |
| [x whisper livekit](/mod/whisper/livekit.md) | 使用 WhisperLiveKit 進行實時語音轉寫 |
