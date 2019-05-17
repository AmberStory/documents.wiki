### 立即执行函数
(function(){···})() 或者(function(){···}())  
立即执行函数只能包含···所代表的作用域，不会污染外部作用域。
### 匿名和具名函数
匿名函数写起来简洁，比如setTime()里我们常使用匿名函数，但是有一下几个缺点：
1. 匿名函数在站追踪中不会显示出有意义的函数名，使调试变得困难；
1. 如果没有函数名，匿名函数引用自身时只能使用过期的arguement.callee（递归中使用arguement.callee会获取到一个不同的this值，所以不推荐使用）；
1. 匿名函数省略了对代码的可读性。  
所以，给函数表达式一个名称是最佳实践。
### 函数作用域
>属于这个函数的全部变量都可以在整个函数范围内使用。<br>
function foo(a){
  var b=1;  
  function bra() {<br>
  // 这里面也可以使用b<br>
  }<br>
}`
### 块级作用域
通常情况下JavaScript不存在块级作用域，像下面这行代码：  
`if(){
  var bar = 2;
  console.log(bra);  //2
}
  congsole.log(bra);  //2
`<br>
在if的内部通过var定义的变量，在外边仍然可以使用。  

es6语法下的块级作用域：  
let关键字将变量绑定在任意作用域中（通常是{···}内部）<br>
`if(){
  let bar = 2;
  console.log(bra);  //2
}
  console.log(bra);  //ReferenceError
`
### 变量提升
>引擎会在解释JavaScript代码之前首先对其进行编译，编译阶段中的一部分工作就是找到所有的声明，并用合适的作用域将他们关联起来。所以，包括变量在内的所有声明都会在代码被执行前首先被处理。<br>
---
思考以下代码：<br>
`a = 2;  
var a;  
console.log(a);`
---
console.log(a);会打印2<br>
分析原因：<br>
上述代码的处理顺序实际上是：<br>
`var a;  
a = 2;  
console.log(a);`<br>
因为引擎会先对变量做预解析，然后再赋值。<br><br><br><br><br><br><br>
### undefined、ReferenceError、TypeError
**undefined:** 定义了某个变量，但是却没有赋值，会报undefined，它是JavaScript原始数据类型。<br>
`var a; console.log(a);  //undefined`<br>
**ReferenceError:** 当尝试引用一个未定义的变量时，会报改错。<br>
`console.log(b);  //Uncaught ReferenceError: b is not defined`<br>
**TypeError:** 当传入函数的操作数或参数的类型并非操作符或函数所预期的类型时，将抛出一个 TypeError 类型错误。<br>
`var fn; fn(); //Uncaught TypeError: fn is not a function`<br>