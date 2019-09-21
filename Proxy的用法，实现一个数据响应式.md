vue3.0 中将会通过 Proxy 来替换原本的 Object.defineProperty 来实现数据响应式。 Proxy 是 ES6 中新增的功能，它可以用来自定义对象中的操作。

```js
const o = {
  a: 1
}
const onWatch = (obj) => {
  const handler = {
    set(target, property, value) {
      console.log(`属性${property}被赋值为${value}`)
      return Reflect.set(target, property, value)
    },
    get(target, property, receiver) {
      console.log(`属性${property}被访问`)
      return Reflect.get(target, property, receiver)
    }
  }
  return new Proxy(obj, handler)
}
```

set和get定义了该对象属性被访问或者被改变时的行为，通过proxy重定义这两个方法可以做到数据响应
* target表示需要取值的目标对象
* property表示需要获取的值的键值
* receiver表示调用时的this值
* value表示将要赋的值

vue之所以要用proxt取代defineProperty主要有几个原因：
* 不能监听数组的变化
* 必须遍历对象的每个属性
* 必须深层遍历嵌套的对象