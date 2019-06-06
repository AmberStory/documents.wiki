## curl
### -v
`-v`参数可以显示一次http通信的整个过程，包括端口连接和http request头信息。<br>
`$ curl -v http://example`
### -b
`-b`参数可以用来指定cookie，也可以用过--cookie来指定cookie的值。<br>
`$ curl -b "token=PS-1YW8oJ65LIc" http://example.com`

### 参考文档
1. https://itbilu.com/linux/man/4yZ9qH_7X.html
1. http://www.ruanyifeng.com/blog/2011/09/curl.html

## gzip
gzip file 可以用来压缩文件 <br>
gzip -dv file 用来解压压缩后的文件 <br>

### 参考文献
1. http://man.linuxde.net/gzip
