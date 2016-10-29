http://blog.sina.com.cn/s/blog_5ddc071f0101phi5.html
Servlet 时需要用到两个用于所有 Servlet 的基本软件包：javax.servlet 和 javax.servlet.http。下面主要介绍javax.servlet.提供的Servletj以及avax.servlet.http提供的HTTP Servlet 应用编程接口。

Tomcat源码解读：我们发起的HTTP请求如何到达Servlet的 - 螺 丝 钉
http://www.tuicool.com/articles/AZb2ai


HttpServlet的service方法
Servlet容器调用自身的方法解析HTTP请求信息。
1：Web客户向Servlet容器发出HTTP请求；
2：Servlet容器解析Web客户的HTTP请求；
3：Servlet容器创建一个HttpRequest对象，在这个对象中封装了HTTP请求信息；
4：Servlet容器创建一个HttpResponse对象；
5：Servlet容器调用HttpServlet的service方法，把HttpRequest和HttpResponse对象作为service方法的参数传给HttpServlet对象；
6：HttpServlet调用HttpRequest的有关方法，获取HTTP请求信息；
7：HttpServlet调用HttpResponse的有关方法，生成响应数据；
8：Servlet容器把HttpServlet的响应结果传给Web客户。



servlet, genericServlet, HttpServlet联系？

关于servlet接口中定义的init(), service()等流程就是一种模板模式；
Java设计模式之模板方法模式（Template Method）

http://blog.csdn.net/jason0539/article/details/45037535

Tomcat源码分析 HTTP消息处理（从connector到servlet）－－特别是其中一张架构图![](http://img.blog.csdn.net/20131023103706437?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvbGl1cWkwNjIy/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)
http://blog.csdn.net/liuqi0622/article/details/12967909