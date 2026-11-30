---
url: /mod/plwr/cookbook-1.md
---

# 如何對網頁截圖

最近我需要在社交媒體分享一些有趣的網站, 但由於部分網站無法正確識別站外鏈接, 另外也可以讓用户可以快速查看重點, 同時也方便作為筆記 ~ 就需要一種方便的方法將某網頁導出為圖片進行分享 ~

我們將為大家帶來三種不同的場景下, 將 webpage 轉換為圖片的對應方法

## x-cmd 命令列方案: `x plwr shot`

這是基於 playwrigt 方案進行

## 最簡單的辦法 -- 瀏覽器插件

如果你不需要批量處理, 那麼採用瀏覽器插件的方法將是最簡單的方案.

我當前使用的是 GoFullPage

另外, 瀏覽器插件方案可以充分根據你的瀏覽器偏好( 例如代理 ), 相比之下 `x plwr shot` 的方案並沒有採用你當前瀏覽器配置.

注意, 當你採用任何瀏覽器插件方案前, 請謹慎處理其權限要求 ~

## 其它線上的轉換方案

注意, 下列工具網頁都有廣告, 並且注意隱私 ~

- [freeconvert](https://www.freeconvert.com/webpage-to-jpg): 有高級的參數配置
- [i2img](https://www.i2img.com/url-to-image): 支持 800px, 1280px, 1440px, 可以控制 jpeg, png, webp

或者, 你可以自行搜索:

- 用DuckduckGo [搜索 webpage to picture](https://duckduckgo.com/?q=webpage+to+picture)
- 用Bing [搜索 webpage to picture](https://www.bing.com/search?q=webpage+to+picture)


## 其它的未採納解決方案

注意, 這些方案未採納並非不行或者不好, 僅僅我還未做實驗, 而且從項目質量上並沒有進一步探討.

我認為這個方案一定需要一個 html 沉浸, 因此需要一個主流的、大眾的瀏覽器框架. 過舊的或者非大眾的方案, 會在一些細節會有問題.

因此, 我並沒有在基於 qt webkit 的 CutyCapt

https://superuser.com/questions/280552/how-can-i-render-a-website-as-an-image-from-the-shell
