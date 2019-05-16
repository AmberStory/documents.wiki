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
  function bra() {
  // 这里面也可以使用b
}
}`
### 块级作用域
通常情况下JavaScript不存在块级作用域，像下面这行代码：  
`if(){
  var bar = 2;
  console.log(bra);  //2
}
  congsole.log(bra);  //2
`<br>
if内部通过var定义的变量，在外边仍然可以使用。  
***
正在的块级作用域：let关键字将变量绑定在任意作用域中（通常是{···}内部）<br>
`if(){
  let bar = 2;
  console.log(bra);  //2
}
  congsole.log(bra);  //ReferenceError
`