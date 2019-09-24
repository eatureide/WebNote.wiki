## async

一个函数如果加上async，那么函数就会返回一个promise
```js
async function test() {
  return '1'
}
console.log(test()) // Promise {<resolved>: "1"}
```

## await
async就是将函数地返回值用promise.resolved()包裹了下，和then中处理返回值一样，并且await只能配套async使用

```js
async function test() {
  let value = await sleep()
}
```