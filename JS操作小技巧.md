## string类型与number类型互转
a = '1'; typeof a;&nbsp;&nbsp;//"string"  
a = +a; typeof a;&nbsp;&nbsp;//"number"<br>
b = 1; typeof b; &nbsp;&nbsp;//"number"<br>
b = 1+""; typeof b; &nbsp;&nbsp;//"string"
## es6解构并初始化  
const {cityId, cityName} = data || { cityId: 0, cityName: ''}
## 多个条件判断取值，省略if的写法
const url = {
&nbsp;dev: 'http://dev.com',
&nbsp;test: 'http://test.com',
&nbsp;st: 'http://st.com',
&nbsp;}[process.env.NODE_ENV || 'test']
## new Promise中then返回的内容
`a = new Promise((res) => {res('123');});
a.then(data => {console.log(data)})  //123`  
## replace快速给匹配字符串添加标签等
$&：插入匹配的子串。<br>
`str = 'hello';`<br>
`reg = /hell/;`<br>
`str.replace(reg, '<span>$&</span>');`<br>
// `<span>`hell`</span>o`<br>
$'(应该是朝右下方的点)：插入当前匹配的子串左边的内容<br>
$n(n是0-9的数字)：插入正则中第n个括号匹配到的内容<br>
`str = 'hello word';` <br>
`reg = /(hello) (word)/;` <br>
`str.replace(reg, '$2$1');` <br>
// wordhello