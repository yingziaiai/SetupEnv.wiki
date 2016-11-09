NIO 入门

http://www.ibm.com/developerworks/cn/education/java/j-nio/j-nio.html

字符与编码
http://www.infoq.com/cn/articles/cf-java-i-o

https://my.oschina.net/u/658658/blog/521016  这个是关于NIO, BIO使用选择，还不错。

http://ifeve.com/tag/nio/ 这个是类似于系列教材篇，理论挖得深专一些


BIO：同步阻塞式IO，服务器实现模式为一个连接一个线程，即客户端有连接请求时服务器端就需要启动一个线程进行处理，如果这个连接不做任何事情会造成不必要的线程开销，当然可以通过线程池机制改善。 
NIO：同步非阻塞式IO，服务器实现模式为一个请求一个线程，即客户端发送的连接请求都会注册到多路复用器上，多路复用器轮询到连接有I/O请求时才启动一个线程进行处理。 
AIO(NIO.2)：异步非阻塞式IO，服务器实现模式为一个有效请求一个线程，客户端的I/O请求都是由OS先完成了再通知服务器应用去启动线程进行处理。


