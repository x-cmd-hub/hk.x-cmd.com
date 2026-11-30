---
url: /pkg/get-started.md
---

# X-CMD Package Get Started

## 目標

X-CMD pkg 體系的引入是為了解決如下幾個問題:

1. 為 X-CMD 模組提供安全、可靠、高效的二進制工具支持
2. 以輕量級的方式，為工程師提供無需特權（root 權限）的二進制工具下載和安裝支持
3. 保證在中國地區網絡的可用性 -- 特地對中國地區進行託管和加速

## `env` 模組

在具體的實現過程，我們把大量的包安裝管理邏輯全部放在了 `pkg` 模組，另外，我們還在 `pkg` 引入很多功能。例如 `sphere` 的概念 ( pkgsphere, 這個名稱靈感來自 biosphere II ), 可以讓用户將 `pkg` 安裝在不同的 `sphere` 內。
<br>用户根據工作需要，選擇激活相應的 `sphere` 環境 -- 這個功能會在日後推出的 [`ws`](/mod/ws.md) 等模組中得到更好的支持。

**正因為 `pkg` 模組相對複雜 -- 我們引入了 [env](/mod/env.md) 模組，`env` 模組的接口和概念相對會更加簡單:**

<div style="white-space: nowrap;">

| 描述 | 命令 |
|-----|------|
| 交互式查看可安裝的 package | [x env](/mod/env.md) |
| 查看已安裝的 package | [x env ls](/mod/env/ls.md) |
| 安裝 package | [x env use](/mod/env/use.md) &lt;package> |
| 卸載 package<br>回收空間 | [x env unuse](/mod/env/unuse.md) &lt;package> <br> [x env gc](/mod/env/gc.md) &lt;package> |
| 僅在當前 Shell 安裝使用 package  | [x env try](/mod/env/try.md) &lt;package> <br> [x env untry](/mod/env/untry.md) &lt;package> |

</div>

## 一般使用

對於常用的 pkg，例如 [jq](/pkg/jq.md) :

1. **直接使用** : 通過 `x jq` 直接運行
2. **全局安裝** : `x env use jq` 後使用 `jq` 命令
3. **臨時安裝** : `x env try jq` 後使用 `jq` 命令 ( 通過改變當前環境變量 PATH 以在當前會話的 Shell 生效 )

## 使用説明

1. 通常來説，用户不需要使用 `env` 或 `pkg` 安裝軟件，用户只需要 `x <軟件名稱>`，x-cmd 就會**按需下載軟件包**，然後直接執行。<br>**但注意並非安裝軟件**，即不能直接以 `<軟件名稱>` 進行使用，這種模式下軟件只能通過 `x <軟件名稱>` 來調用，<u>該模式使用便捷，並且不會污染用户的環境</u>。
2. 用户也可以選擇安裝軟件，同樣以 jq 為例，`x env try jq`，就是將安裝 `jq` 在當前環境，此時用户可以用 `jq` 即 `<軟件名稱>` 來使用軟件。這種方式安裝的軟件，其實是在當前 shell 的環境變量進行修改。但不會影響其它的 shell。
3. 使用 `x env use jq` 這種全局安裝的方式，即將 `jq` 的二進制會加入到 x-cmd 的 bin 目錄（該目錄會在 x-cmd 加載時自動添加到 `$PATH` ），所以此時其它的 shell 都可以進行使用。

上述情況 3 中會存在極少數的例外 -- 要求安裝後使用時<u>還對環境變量有要求的軟件</u>。
<br>例如，早期版本的 Java 環境需要設置 `JAVA_HOME`.
<br>這個時候，只有當前 shell（調用 `x env use` 的 shell ）以及之後新啓動的 shell 環境加載了相關的環境變量，別的 shell 環境只是感知到 Java 的二進制存在，但環境沒有配置 `JAVA_HOME`。這個時候，用户可以重啓對應的 shell 環境，或者使用 `x env boot java`，即可。

上述設計流程複雜，但這是無法避免的。對於大部分用户來説，只需要使用 `x <軟件名稱>` 即可。而需要管理多個版本多個軟件的用户，並且在該軟件還有環境變量要求（並不多）。x-cmd 正確處理的方法是暴露這個問題，並以最高效和清晰的方式部分地解決問題。剩餘需要用户定製和決策的複雜性（靈活性）還是需要用户來把握。

---

**部分 `pkg` 我們甚至會為此提供同名的模組進行增強:**

- 例如，最近我們打算對 jq 進行 AI 增強，因此我們提供了 [jq](/mod/jq.md) 模組
- 用户直接 `x jq` 調用了 jq 模組，jq 模組會使用 x-cmd 的 pkg 體系，按需下載 jq 這個包；在 jq 二進制上，結合 x-cmd 的能力，進行增強
- 如果用户想直接調用原生的 jq，通過安裝 package 直接 `jq` 即可, 如果需要安裝:
  - 可以使用 `x env use jq` 或 `x env try jq`
  - 或者採用 [`x install jq`](/install/jq.md) : x-cmd 將使用 [install](/mod/install.md) 模組竭盡全力協助你找到最適合的安裝方式
