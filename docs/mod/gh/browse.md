---
url: /mod/gh/browse.md
---
# x gh browse

使用瀏覽器打開 GitHub 資源

## Examples

使用瀏覽器打開當前目錄的 GitHub 倉庫

```sh
x gh browse
```

使用瀏覽器打開指定 &lt;owner&gt;/&lt;repo&gt; GitHub 倉庫

```sh
x gh browse --repo <owner>/<repo>
```

使用瀏覽器打開指定 &lt;owner&gt;/&lt;repo&gt; GitHub 倉庫中編號為 &lt;issue-number&gt; 的issue

```sh
x gh browse --repo <owner>/<repo> <issue-number>
```

## Usage

```sh
x gh browse|b <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | issue 或 pull request 編號 |
