在不修改函数的情况下，如何让test正确输出obj的name属性呢？

```js
const obj = {
    name: 'jack'
}

function test () {
    console.log(this.name)
}

```

是的，你可以使用call方法，该方法可以改变函数的上下文：

```js
test.call(obj) //'jack'
```

如果你想更深入了解，发现call其实做了如下操作（不考虑边界情况）：

```js
Function.prototype.myCall = function (context) {
    context = context || window
    context.fn = this
    const args = [...arguments].slice(1)
    const result = context.fn(...args)
    delete context.fn
    return result
}
```

来分析下代码：
- 为context提供默认值，不传的话则是window
- 为context添加fn属性，利用this的特性，把它指向调用它的函数（test）
- 获取参数arguments
- 可以把context.fn(...args)看作是test(...args)，并把它存在一个常量内
- 用完之后删除多出的fn属性
- 返回result


> 可以发现，该函数的核心逻辑无非是利用了this的特性，谁调用谁，this就是谁，为context（即obj参数）添加了fn属性（函数test），所以指向则是参数obj了


apply也差不多，区别在于参数的传递（if部分），其实call与apply的区别就在于参数传递的方式
```js
Function.prototype.myApply = function (context) {
    context = context || window
    context.fn = this
    let result = null
    if (arguments[1]) {
        result = context.fn(...arguments[1])
    } else {
        result = context.fn()
    }
    delete context.fn
    return result
}
```