## setTimeout

很多人认为setTimeout是延时多久，就多久后执行
其实这个观点是错误的，因为JS是单线程执行的，如果前面的代码影响了性能，就会导致setTimeout不会按期执行。

## setInterval

通常来说不建议使用setInterval，第一，它和setTimeout一样，不能保证再预期的时间执行任务，第二，它存在执行累计的问题。如果定时器执行过程中出现了耗时操作，多个回调函数会在耗时操作结束以后同时执行，这样可能就会带来性能上的问题。

## requestAnimationFrame

如果有循环定时器的需求，其实可以完全可以通过requestAnimationFrame来实现
```js
let count = 0

const animate = () => {
  if (count < 100) {
    ++count
    console.log(count)
    requestAnimationFrame(animate)
  }
}

requestAnimationFrame(animate)
```