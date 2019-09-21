```js
Function.prototype.myBind = function (context) {
  const arg = [...arguments].slice(1)
  const that = this
  return function f() {
    return that.apply(context, arg.concat(...arguments))
  }
}

function test() {
  console.log(this) // { a: 1 }
  console.log(arguments) // 1,2,3
}

const p = test.myBind({
  a: 1
})(1, 2, 3)
```

* bind与call、apply不同，bind是返回一个函数的
* 这里选择了 apply 的方式实现，但是对于参数需要注意以下情况：因为 bind 可以实现类似这样的代码 f.bind(obj, 1)(2)，所以我们需要将两边的参数拼接起来，于是就有了这样的实现 args.concat(...arguments)