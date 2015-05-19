#webapp开发记录

##建立 Mobile 项目
安装 html+js --> webapp 部署工具： 一开始以为是 phonegap，后来知道 phonegap 已经卖给 adobe ，核心的开源代码以 cordova 行世。
使用 cordova 直接就可以创建一个 webapp，打开后是 cordova 默认页面，这个页面位于 www/index.html ，因此，剩下的开发工作就聚焦于 index.html。  
cordova的相关概念，安装等写在[这里](https://github.com/cp4/pythoncamp0/blob/master/source/part4/webapp_phonegap.md) phonegap 相关内容已经不再适用，但可以参考，概念上，把phonegap 替换成 cordova 就可以了。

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

##网络访问
实例代码中使用AJAX：
> $.ajax({  
> type: "GET",  
> url: protocol + '//ajax.googleapis.com/ajax/services/feed/load?v=1.0&num=1000&callback=?&q=' + encodeURIComponent(url),
> dataType: 'json',  
> ...  
> })  

AJAX 的异步网络访问控制可以参考[这里](http://www.jb51.net/article/28589.htm)
$ 在 JQuery 中的奇葩用法可以参考[这里](http://www.jb51.net/article/21660.htm)
真正的坑在于，当我把URL修改为 SAE 的地址，访问失败了。Chrome 调试器的错误信息为：
> XMLHttpRequest cannot load http://xxx. No'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'null' is therefore not allowed access.  

涉及所谓的跨域访问的问题，几篇重要的参考资料。[这里](https://developer.mozilla.org/zh-CN/docs/Web/HTTP/Access_control_CORS),[这里](http://www.html5rocks.com/en/tutorials/cors/),[这里](http://twlidong.github.io/blog/2013/12/22/kua-yuan-zi-yuan-gong-xiang-cross-origin-resource-sharing-cors/)  
发现示例地址就没问题，试验发现，如果dataType 不是 json 类型，示例地址也会出错，就是说 json 可以绕开次问题？另外的问题是，用浏览器正常访问一个网页，应该也没有 Access-Control-Allow-Origin ，所以这个问题只存在于AJAX？

一种服务器端解决方法见这里：http://stackoverflow.com/questions/10143093/origin-is-not-allowed-by-access-control-allow-origin
@大猫