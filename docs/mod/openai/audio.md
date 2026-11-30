---
url: /mod/openai/audio.md
---
# x openai audio

語音和文字互相轉換

## Examples

將文本轉為語音

```sh
x openai audio generate --input "hello x-cmd" --model tts-1 --voice alloy
```

使用 whisper-1 模型識別語音，並翻譯成英文

```sh
x openai audio translate --model whisper-1 test.mp3
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x openai audio generate](#x-openai-audio-generate) | 將文本轉換為語音 |
| [x openai audio transcribe](#x-openai-audio-transcribe) | 將音頻轉錄為輸入語言 |
| [x openai audio translate](#x-openai-audio-translate) | 將音頻翻譯成英文 |


### x openai audio generate

將文本轉換為語音


- **Usage**:

```sh
x openai audio generate
```

### x openai audio transcribe

將音頻轉錄為輸入語言


- **Usage**:

```sh
x openai audio transcribe <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要轉錄的音頻文件路徑 |


### x openai audio translate

將音頻翻譯成英文


- **Usage**:

```sh
x openai audio translate <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | 要翻譯的音頻文件路徑 |
