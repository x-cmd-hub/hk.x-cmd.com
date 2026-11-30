---
url: /mod/tee.md
---
# x tee

執行命令並將其輸出同時寫入標準輸出和文件。

與傳統管道 tee 不同，此方式通過命名管道技術保持命令的 exit code

和環境變量修改。

## Examples

示例: 編譯並記錄日誌(保持 exit code，可用於 CI 判斷)

```sh
x tee output.txt -- make build
```

示例: 部署並記錄(失敗時 exit code 可被捕獲)

```sh
x tee deploy.log -- ./deploy.sh
```

示例: 運行測試並保存結果(保留測試失敗狀態)

```sh
x tee results.txt -- pytest tests/
```

示例: 多命令組合(使用 eval 包裝 shell 操作符)

```sh
x tee -a build.log -- eval 'make clean && make'
```

示例: 同時捕獲 stdout 和 stderr 到文件

```sh
x tee /tmp/build.log -- make 2>&1
```

## Usage

```sh
x tee
```