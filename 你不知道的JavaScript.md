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
>引擎会在解释JavaScript代码之前首先对其进行编译，编译阶段中的一部分工作就是找到所有的声明，并用合适的作用域将他们关联起来。所以，包括变量在内的所有声明都会在代码被执行前首先被处理。  
---
思考以下代码：<br>
`a = 2;  
var a;  
console.log(a);`
---
打印：2<br>
分析原因：<br>
上述代码的处理顺序实际上是：<br>
`var a;  
a = 2;  
console.log(a);`<br>
因为引擎会先对变量做预解析，然后再赋值。<br>

再来看一组例子:<br>
`foo(); function foo() { console.log(a); var a=1; }`<br>
打印：undefined <br>
分析原因：<br>
上述代码的处理顺序实际上是：<br>
`function foo() { var a; console.log(a); a=1; } foo();`<br>
foo函数声明被提升了，因此可以先调用，再声明。但是函数表达式并不会被提升。<br>

`foo(); var foo = function bar() { ··· }`<br>
打印：TypeError
分析原因：<br>
上述代码的处理顺序实际上是：<br>
`var foo; foo(); foo = function () {}` <br>
虽然foo已经被定义了，但是被没有赋值，foo的值相当于是undefined，当对undefined进行函数调用的时候，会导致非法操作，因此抛出TypeError。<br>

> 注意：函数声明和变量声明都会被提升，但是函数会先被提升，然后才是变量。如果是重复声明的var，则会被忽略，但是如果是重复声明的函数，则后面的声明会覆盖前面的声明。

### undefined、ReferenceError、TypeError
**undefined:** 定义了某个变量，但是却没有赋值，会报undefined，它是JavaScript原始数据类型。<br>
`var a; console.log(a);  //undefined`<br>
**ReferenceError:** 当尝试引用一个未定义的变量时，会报改错。<br>
`console.log(b);  //Uncaught ReferenceError: b is not defined`<br>
**TypeError:** 当传入函数的操作数或参数的类型并非操作符或函数所预期的类型时，将抛出一个 TypeError 类型错误。<br>
`var fn; fn(); //Uncaught TypeError: fn is not a function`<br>