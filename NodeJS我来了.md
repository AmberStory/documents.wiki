## url 字符串与 URL 对象
> url 模块提供了两套 API 来处理 URL：一个是旧版本遗留的 API，一个是实现了 WHATWG标准的新 API。<br>

使用 WHATWG 的 API 解析 URL 字符串：<br>
const { URL } = require('url');<br>
const myurl = new URL('http://baidu.com/AmberStory/girl');<br>

使用遗留的 API 解析 URL 字符串：<br>
const url = require('url');<br>
url.parse('http://baidu.com/AmberStory/girl');<br>

遗留的url接口与WHATWG的API：<br>
url.resolve('http://baidu.com/AmberStory/girl', 'a');  // http://baidu.com/AmberStory/a <br>
new URL('a', 'http://baidu.com/AmberStory/girl');  // http://baidu.com/AmberStory/a  <br>

url.resolve('http://baidu.com/AmberStory/girl', '/a');  // http://baidu.com/a <br>
new URL('/a', 'http://baidu.com/AmberStory/girl');  // http://baidu.com/a <br>