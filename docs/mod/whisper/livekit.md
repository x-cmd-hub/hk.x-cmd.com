---
url: /mod/whisper/livekit.md
---
# x whisper livekit

使用 WhisperLiveKit 進行實時語音轉寫

## Examples

啓動 WhisperLiveKit 服務器（默認 base 模型）

```sh
x whisper livekit
```

自動拉取模型並啓動服務器（默認：base）

```sh
x whisper livekit run
```

使用 medium 模型自動拉取，開啓説話人識別，識別中文

```sh
x whisper livekit run --model medium --diarization --language zh
```

轉錄音頻文件（無需啓動服務器）

```sh
x whisper livekit transcribe meeting.wav
```

轉錄音頻並生成 srt 字幕文件

```sh
x whisper livekit transcribe --format srt podcast.mp3 -o podcast.srt
```

## Usage

```sh
x whisper livekit|lk [OPTIONS] [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | 音頻文件（可選） |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--with` |  | 額外的依賴項，比如 mlx-whisper,voxtral-mlx,translation |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `-m`, `--model` | 使用的 Whisper 模型 |
| `--diarization` | 啓用説話人識別 |
| `-l`, `--language` | 語言代碼 |
| `--backend` | 使用的後端 |
| `--port` | 服務器端口 |
