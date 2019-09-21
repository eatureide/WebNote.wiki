```js
Function.prototype.myBind = function (context) {
  const arg = [...arguments].slice(1)
  const that = this
  return function f() {
    return that.apply(context, arg.concat(...arguments))
  }
}
```

* 11