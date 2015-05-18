

# 第一部分：Http协议

类似于电子邮件的格式：

邮件头：发件人，收件人，标题

内容：邮件正文

客户端和SAE服务器间也有一个标准的沟通格式：http协议
同样分成两部分: 
Headers: 类似于邮件头，
Body ：类似于邮件正文

服务器收到客户端HEADER请求，根据HEADER里的信息，发送Body/网页源代码给客户端，客户端浏览器按接收到的源代码生成网页


# 第二部分：WSGI 接口&Bottle 框架


如上客户端和服务器的交流可以 比喻为 杨子荣/客户端  拜山门/提交Header， 找座山雕/服务器 拿地图/Body 。
Header里的信息就是杨子荣要回答的各种切口
由于切口/header信息非常繁琐，如果都让座山雕/服务器来处理，就太浪费时间了。
所以，要有一个二当家/WSGI接口来专职处理切口/HEADER 

可是二当家/WSGI 只有小学文化/操作语句不够抽象，直接给他布置任务很繁琐，比如：
今天如果从哪里，来了一个谁，敲了门，你就问他干嘛，如果他说要见三爷，那么你就让他给先给名帖....... 
同样的基于WSGI直接写代码，一样很麻烦

为了节省时间，程序员们想出了一个办法：
把任务/接拜帖 分成一个个功能， 先写好每个功能的具体代码/切口说明手册
给WSGI接口/二当家 布置任务时，只要说： 放他进来/准许下载网页， 拖粗去砍了/不准浏览 就可以了。
具体怎么放进来，怎么砍，二当家就照着切口说明手册操作。 
这个说明手册的名字，就是BOTTLE框架


# 第三部分 bottle框架安装流程：

上传bottle.py 文件/切口说明手册 进SAE appliction目录  

建立app.py文件/大当家发布命令用的手谕,如下是代码例子：

 
from bottle import Bottle, run

import sae

app = Bottle()

@app.route('/')
def hello():
    return "Hello, world! - Bottle"

application = sae.create_wsgi_app(app)


语句说明：

from bottle import Bottle, run/ 告诉wsgi去找一个叫bottle的册子，要用到Bottle, run这两页  

app = Bottle() / app就是指Bottle()这一页

application = sae.create_wsgi_app(app) / 踹二当家屁股一脚，现在去照着Bottle干活

# 第四部分 SAE的坑：

## 第一个
bottle对wsgi的具体操作已写入bottle.py，app.py 文档里无需再写
只要用 application = sae.create_wsgi_app(app) 说明并启动wsgi即可

而SAE的说明文档里没有提到这一点
新手不看bottle.py代码没法理解为什么bottle完全依赖wsgi，app.py里又不用写wsgi操作语句
如果看，bottle.py里又有三千多行代码，新手一打开就晕菜了
所以这个坑有点麻烦

## 第二个
Python中默认的编码格式是ASCII格式，所以在没修改编码格式时不能正确打印汉字
如果没修改直接运行python代码就会发现有如下提示 

SyntaxError: Non-ASCII character '\xe4' in file test.py on line 3, but no encoding declared; see http://www.python.org/peps/pep-0263.html for details

解决办法：在需要显示汉字的python文件中，在第一行或者第二行加上注释：#coding: utf-8 , 告诉python本文件内有汉子
更多细节请阅读python官方说明文档：http://www.python.org/dev/peps/pep-0263/
