## promise

promise翻译过来就是承诺的意思，这个承诺会在未来有一个确切的答复，并且该承诺有三种状态，分别是：
1、等待中（pending）
2、完成了（resolved）
3、失败了（rejected）

这个承诺一旦改变从等待状态变为其它状态就永远不能更改状态了，也就是说一旦状态变为resolved后，就不能再次改变

```js
new Promise((resolve, reject) => {
  resolve('success')
  // 无效
  reject('reject')
})
```

当我们构造promise的时候，构造函数的内部代码是立即执行的
```js
new Promise((resolve, reject) => {
  console.log('promise')
})
console.log('finish')
// promise => finish
```

promise实现了链式调用，也就是说每次调用htn之后返回的都是一个promise，并且是一个全新的promise，原因也是因为状态不可变。如果你在then中使用了return，那么return的值就会被promise.resolve()包装

```js
Promise.resolve(1).then((res) => {
    console.log(res)
    return 2
  })
  .then((res) => {
    console.log(res)
  })
```