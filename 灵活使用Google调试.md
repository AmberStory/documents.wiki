## 常用命令
console.log('打印信息');<br>
console.warn('打印警告信息，字体为黄色');<br>
console.dir(element);&nbsp;&nbsp;&nbsp;&nbsp;// 可以快速获取元素的详细信息 <br>
inspect($('#wrapper'));&nbsp;&nbsp;&nbsp;&nbsp;// 获取元素dom结构

## performance调试
### 火焰图
绿线代表首次绘制的时间。<br>
蓝线代表 DOMContentLoaded 事件。<br>
红线代表 load 事件。