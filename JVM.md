深入理解Java虚拟机

http://www.tuicool.com/articles/nAzM7v2

Java垃圾回收机制
http://blog.csdn.net/zsuguangh/article/details/6429592

深入理解java的finalize、GC、close（）的优劣
http://blog.csdn.net/mrleeapple/article/details/48394275

 java垃圾回收的优点：它使得Java程序员在编写程序的时候不再需要考虑内存管理。由于有个垃圾回收机制，Java中的对象不再有"作用域"的概念，只有对象的引用才有"作用域"。垃圾回收可以有效的防止内存泄露，有效的使用可以使用的内存。
 java垃圾回收的原理：  垃圾回收器通常是作为一个单独的低级别的线程运行，不可预知的情况下对内存堆中已经死亡的或者长时间没有使用的对象进行清除和回收，程序员不能实时的调用垃圾回收器对某个对象或所有对象进行垃圾回收。回收机制有分代复制垃圾回收和标记垃圾回收，增量垃圾回收。

垃圾回收的优点和原理 JAVA中的对象是在堆上分配,而在堆上分配存储空间的方式是昂贵的.正是由于GC才使java在堆上的空间分配速度得以于其他语言在堆栈上分配速度相媲美.java对象也不再有作用域的概念.作用域是对于引用而言的.垃圾回收器通常是作为一个单独的低级别的线程运行，不可预知的情况下对内存堆中已经死亡的或者长时间没有使用的对象进行清楚和回收，程序员不能实时的调用垃圾回收器对某个对象或所有对象进行垃圾回收.程序可以用System.gc() 或Runtime.getRuntime().gc() 请求垃圾回收,但并不保证立即执行垃圾回收.GC的工作原理: 引用计数,标记复制"引用计数"是一种简单但速度很慢的垃圾回收技术.所有对象都有一个引用计数器,当有引用连接时计数器加1,当引用离开作用域时或者被置于NULL时,计数器-1,垃圾回收器会在所以包含对象引用的列表上进行遍历,当发现某个对象的引用计数为0时,就释放占用的空间."标记复制"的运行机制,垃圾回收器遍历包含所有引用的列表,当发现存活的对象引用时做上标记,这样当遍历完所有对象引用并做上标记的时候,执行垃圾回收,将没有标记的对象堆空间释放.垃圾回收机制的优点:Java的垃圾回收机制是的程序员不用担心内存空间的分配,减少了内存溢出.但同时也牺牲了一定的性能

http://www.diguage.com/archives/117.html

http://www.importnew.com/13827.html

http://www.cnblogs.com/firstdream/p/5763646.html

垃圾回收优化选项
Option	Description
-Xms	堆内存初始化尺寸
-Xmx	堆内存最大尺寸
-Xmn	新生代（Young Generation）的尺寸
-XX:PermSize	永久代（Permanent Generation）初始化尺寸
-XX:MaxPermSize	永久代（Permanent Generation）最大尺寸

http://www.importnew.com/15802.html－－－垃圾回收性能调优测试