#资源
- [**jQuery Mobile 教程**](http://www.w3school.com.cn/jquerymobile/index.asp)
这个教程非常清晰，推荐。
- [**官网Demo**](http://demos.jquerymobile.com/1.4.5/)
- [**官网API**](http://api.jquerymobile.com/)

#学习
怎样引入JQ Mobile框架呢？类似 import 一个python模块，在一个html 文件中可以用如下链接方式
> \<link rel=stylesheet href=jquery.mobile-1.4.5.css>  
> \<script src=jquery-1.11.3.min.js></script>  
> \<script src=jquery.mobile-1.4.5.js></script>

这三个链接缺一不可。值得注意的是： jquery-1.11.3.min.js 这个文件，不是跟随JQ Mobile 文件一起下载的，而需要单独下载。它是JQuery Mobile 所依赖的 JQuery 框架文件。当不指明地址时，这些文件与 html 文件位于同一目录，如果不在相同目录，需要从 html 所在目录写出相对路径。