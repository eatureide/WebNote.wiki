## map
map作用是生成一个新数组，遍历原数组，将每个元素拿出来做一些转换然后放入到新的数组中
```js
const arr = [1,2,3]
arr.map((item) => (item + 1)) // [2, 3, 4]
```

map的回调函数接受三个参数，分别是当前元素，索引，原数组

## filter
filter的作用也是生成一个新数组，在遍历数组的时候将返回值为true的元素放入新数组，我们可以利用这个函数删除一些不需要的元素

```js
const arr = [1, 2, 3, 4, 6]
const newArr = arr.filter((item) => (item < 6))
console.log(newArr) // [1, 2, 3, 4]
```

## reduce
```js
const arr = [1, 2, 3]
let total = 0
for (let i = 0; i < arr.length; i++) {
  total += arr[i]
}
console.log(total) // 6
```

但是如果我们使用 reduce 的话就可以将遍历部分的代码优化为一行代码
```js
const arr = [1, 2, 3]
const sum = arr.reduce((acc, current) => (acc + current), 0)
console.log(sum)
```
* 首先初始值为0，该值会在执行第一次回调函数时作为第一个参数传入
* 回调函数接受四个参数，分别为累计值、当前元素、当前索引、原数组，着重*分析第一个参数
* 在第一次执行回调函数时，当前值和初始值相加得出结果1，该结果会在第二次执行回调函数时当作第一个参数传入
* 所以在第二次执行回调函数时，相加值就是1和2，以此类推，循环结束后得到结果6