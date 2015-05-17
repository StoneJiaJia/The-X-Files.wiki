#webapp开发记录

##建立 Mobile 项目
安装 html+js --> webapp 部署工具： 一开始以为是 phonegap，后来知道 phonegap 已经卖给 adobe ，核心的开源代码以 cordova 行世。
使用 cordova 直接就可以创建一个 webapp，打开后是 cordova 默认页面，这个页面位于 www/index.html ，因此，剩下的开发工作就聚焦于 index.html。  

##使用JQ Mobile
引入 jq mobile。下载jq mobile，并同时下载jquery.js。安放到www/下，拷贝一个使用了jq mobile的网页，替换成www/index.html，并将内部对jq mobile的引用替换为 www/ 下 jq mobile 和 jq 的实际位置。生成app，可以成功运行。

##引入图表
引入 [highchart](http://www.highcharts.com/)。使用highchart自带的 bar graph 的例子，修改对 highchart 库的引用位置， 替换 www/index.html ，生成 app， 可以运行。 为了展示效果，对其中的js略作修改，改成针对图书的样子，成功运行。

##下拉更新
webapp 上模拟下拉更新的代码最知名的是iscroll，下载试用，无法作用于图表区域。后来发现 [scrollz](https://github.com/zippy1978/jquery.scrollz) 支持 jquery ，也支持 JQ Mobile ，试用后上手也容易。胡乱尝试能够对图表下拉更新，但是网络连接部分涉及 AJAX，稍作修改连接失败。

##支持中文
在index.html <head>中增加
> \<meta http-equiv="Content-Type" content="text/html; charset=utf-8"/> 

手机上中文可以显示了。

##然后
网络通信也许不会太难，但是对图表的进一步定制，看来很不容易。js 基础知识欠缺呀。
