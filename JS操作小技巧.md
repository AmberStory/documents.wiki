# string类型数字快速转换为number类型数字
a = '1'; typeof a;&nbsp;&nbsp;//"string"  
a = +a; typeof a;&nbsp;&nbsp;//"number"  
# es6解构并初始化  
const {cityId, cityName} = data || { cityId: 0, cityName: ''}
# 多个条件判断取值，省略if的写法
const url = {
&nbsp;dev: 'http://dev.com',
&nbsp;test: 'http://test.com',
&nbsp;st: 'http://st.com',
&nbsp;}[process.env.NODE_ENV || 'test']
# new Promise中then返回的内容
`a = new Promise((res) => {res('123');});
a.then(data => {console.log(data)})  //123`  