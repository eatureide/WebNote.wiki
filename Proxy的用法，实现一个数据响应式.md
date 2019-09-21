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

如果需要实现一个 Vue 中的响应式，需要我们在 get 中收集依赖，在 set 派发更新，之所以 Vue3.0 要使用 Proxy 替换原本的 API 原因在于 Proxy 无需一层层递归为每个属性添加代理，一次即可完成以上操作，性能上更好，并且原本的实现有一些数据更新不能监听到(数组下标，对象属性变化)，但是 Proxy 可以完美监听到任何方式的数据改变，唯一缺陷可能就是浏览器的兼容性不好了。