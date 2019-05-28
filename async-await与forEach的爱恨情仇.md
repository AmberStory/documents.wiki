## async函数和await关键字
async和await是由ES7提供的函数和关键字，async用于声明一个异步函数，await强制其他异步代码等待promise请求结果返回（相当于then的用法），但不能放在普通函数中使用，只能用在async函数里面使用。<br>
`async function myFunction() {`<br>
`try {`
 `await requestAPromise();`<br>
`} catch(err) {`
 `console.log(err);}`<br>
`}`<br>
await最好放在try中，如果请求出错可以就进行catch捕获。<br>

`async function(db) dbFun{`<br>
`docs = [{},{},{}];`<br>
`docs.forEach(function(doc){`<br>
`await db.post(doc);`<br>
`})`<br>
`}`<br>
报错，因为await用在了普通函数中。

## for循环中使用await
将上述例子修改如下：<br>
`async function(db) dbFun{`<br>
`docs = [{},{},{}];`<br>
`docs.forEach(async function(doc){`<br>
`await db.post(doc);`<br>
`})`<br>
`}`<br>
此时三个db.post(doc)是并发完成的，而不是继发执行。如果想继发执行，写法如下：<br>
`async function(db) dbFun{`<br>
`docs = [{},{},{}];`<br>
`for(let doc in docs){`<br>
`await db.post(doc);`<br>
`})`<br>
`}`<br>

分享原因：
forEach内部实现方法：
`var arr = [1, 2, 3, 4, 5]`<br>
`Array.prototype.forEach = function(fn){`<br>
    `var len = this.length;`<br>
    `for(var i = 0; i < len; i ++){`<br>
        `//将元素传给回调函数`<br>
       ` fn(this[i],i);`<br>
   ` }`<br>
`}`<br>
`arr.forEach(function (ele, index){`<br>
    `console.log(ele, index);`<br>
})`<br>