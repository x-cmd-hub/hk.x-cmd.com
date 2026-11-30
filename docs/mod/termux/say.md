---
url: /mod/termux/say.md
---
# x termux say

調用系統語音引擎朗讀指定文本。

## Examples

朗讀輸入的文本內容

```sh
x termux say <read content>
```

使用2倍速朗讀輸入的文本內容

```sh
x termux say -r 2 <read content>
```

指定使用媒體音頻流輸出朗讀聲音

```sh
x termux say -s MUSIC <read content>
```

## Usage

```sh
x termux say
```