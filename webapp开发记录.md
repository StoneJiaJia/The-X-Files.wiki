#webapp开发记录

##开头
安装 html+js --> webapp 部署工具： 一开始以为是 phonegap，后来知道 phonegap 已经卖给 adobe ，核心的开源代码以 cordova 行世。
使用 cordova 直接就可以创建一个 webapp，打开后是 cordova 默认页面，这个页面位于 www/index.html ，因此，剩下的开发工作就聚焦于 index.html。  

引入 jq mobile。下载jq mobile，并同时下载jquery.js。安放到www/下，拷贝一个使用了jq mobile的网页，替换成www/index.html，并将内部对jq mobile的引用替换为 www/ 下 jq mobile 和 jq 的实际位置。生成app，可以成功运行。

引入 highchart。使用highchart自带的 bar graph 的例子，修改对 highchart 库的引用位置， 替换 www/index.html ，生成 app， 可以运行。 为了展示效果，对其中的js略作修改，改成针对图书的样子，成功运行。

##然后
开始比较有挑战的工作：网络接口，下拉更新，越发感觉不懂基本语言原理，难以前进了。
