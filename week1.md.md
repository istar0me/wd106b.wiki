### 傳值與傳址
* 傳值(不更改原本內容) : Number, String, Boolean 等非 Object
* 傳址(會更改原本內容) : Object
* 雖然 Array 本質上是 Object，但他會根據對函數內的參數操作來決定
    * 建立新的陣列 : 傳值
    * 修改陣列內的索引 : 傳址

```js
var a = ['original']
console.log(a[0]) // original

function changeParamAry1(paramAry) {
    // 建立新的陣列
    paramAry = ['changed']
    console.log(paramAry[0])
}

function changeParamAry2(paramAry) {
    // 修改陣列內的索引，並非建立一個新的陣列
    paramAry[0] = 'changed'
    console.log(paramAry[0])
}

changeParamAry1(a) // changed
console.log(a[0])  // original
changeParamAry2(a) // changed
console.log(a[0])  // changed
```
* 參考 : [JavaScript中參數的傳值與傳址心得 - 布丁布丁吃什麼？](http://blog.pulipuli.info/2010/09/javascript.html)

### Tim Berners-Lee
* WWW 的創始人
* Web 之父

# 雜記
* 使用 node.js 當後端，搭配 vue.js 框架
* 預計下學期再開一門網站設計進階，主要會講解到關於 vue.js 與 golang
* `console.log` 中的 `%j` 代表要將物件用 json 的格式列印出來