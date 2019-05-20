### 请求状态码
301：永久重定向；<br>
302：临时重定向；<br>
307：临时重定向；<br>
308：永久重定向。<br>
### location
该字段配合3xx的响应，将提供重定向的URI；
**注意：301和302这两种方法进行跳转的时候，都会将post请求改为test请求；307和308这两种方法进行重定向，禁止改变请求方法。**<br>
### catch-control
no-catch：强制进行服务端校验；
no-store：不对资源进行缓存；
max-age：失效前的最大期限；
## cookie和session
### cookie
Cookie 技术通过在请求和响应报文中写入Cookie信息来控制客户端的状态。<br>
Cookie 会根据从服务器端发送的响应报文内的一个叫做Set-Cookie的首部字段信息，通知客户端保存Cookie。当下次客户端再往该服务器发送请求时，客户端会自动在请求报文中加入Cookie 值后发送出去。<br>

接下来，以client指代客户端，server指代服务端，说明一个 cookie 的整个作用机制：<br>
产生 cookie：client 第一次访问 server，server 在响应头中设置一个 cookie 返回给 client，cookie 的内容为要保存的数据；<br>
保存 cookie：client 在接收到 server 返回的 cookie 后，将 cookie 保存下来,并给cookie一个有效期，过了有效期，cookie 就会失效。<br>
传递 cookie：client 再次访问 server 将会在请求头中带上保存的 cookie，将 cookie 传递到 server；<br>
解析 cookie：server 得到 client 传递的 cookie 之后，会解析 cookie，然后将相应的信息返回给 client；<br>
在 cookie 没有失效之前，cookie 的使用都是围绕2,3,4三部分来进行的，第1步一般只需要进行一次。

参考文献：https://juejin.im/post/5a7c6c415188257a780da590
### 通过Cookie来管理Session
Session 是存储在服务器端的，避免了在客户端Cookie中存储敏感数据。 Session 可以存储在HTTP服务器的内存中，也可以存在内存数据库（如redis）中， 对于重量级的应用甚至可以存储在数据库中。<br>

我们以存储在redis中的Session为例，还是考察如何验证用户登录状态的问题。

用户提交包含用户名和密码的表单，发送HTTP请求。
服务器验证用户发来的用户名密码。
如果正确则把当前用户名（通常是用户对象）存储到redis中，并生成它在redis中的ID。

这个ID称为Session ID，通过Session ID可以从Redis中取出对应的用户对象， 敏感数据（比如authed=true）都存储在这个用户对象中。

设置Cookie为sessionId=xxxxxx|checksum并发送HTTP响应， 仍然为每一项Cookie都设置签名。
用户收到HTTP响应后，便看不到任何敏感数据了。在此后的请求中发送该Cookie给服务器。
服务器收到此后的HTTP请求后，发现Cookie中有SessionID，进行放篡改验证。
如果通过了验证，根据该ID从Redis中取出对应的用户对象， 查看该对象的状态并继续执行业务逻辑。