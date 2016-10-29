官网：
http://hadoop.apache.org/docs/r2.5.2/

据介绍里面谈到新版本的common功能增加向 Graphite写数据，这是什么意思呢？
https://www.iteblog.com/archives/1206

Graphite 简介

https://my.oschina.net/longniao/blog/85101

对HCFS集群文件系统的分析与改进

http://d.wanfangdata.com.cn/Thesis/Y990816

然后结合最近对代码的感悟，不禁很想问如何按照这个官方文档就能学会利用其ＡＰＩ进行开发呢？
http://www.aboutyun.com/thread-7648-1-1.html

http://www.cnblogs.com/dlutxm/archive/2010/10/16/1852929.html

http://www.cnblogs.com/oraclestudy/articles/5702331.html


看到计算机有向无环图，不仅想到其对应的算法，还想起哪个会用它呢？对，spark
计算 有向无环图

大数据流式计算：关键技术及系统实例

http://www.cnblogs.com/zourui4271/p/4869252.html

http://www.jos.org.cn/html/2014/4/4558.htm


【转】史上最全的“大数据”学习资源整理
http://www.cnblogs.com/raphael5200/p/5497227.html


概念的区别：

jobtracker tasktracker yarn resourcemanager nodemanager

http://dongxicheng.org/mapreduce-nextgen/yarn-mrappmaster-introduction/

Hadoop JobTracker和NameNode运行时参数查看
http://www.cnblogs.com/justinzhang/p/4256229.html

如何查看一个文件在namenode节点中元数据所占的大小

个人对hadoop的理解

http://blog.csdn.net/joeyon1985/article/details/41310521

http://blog.csdn.net/u010554735/article/details/39691229

http://www.cnblogs.com/ywl925/p/3981360.html

1. 什么是MRAppMaster？
我们知道，在MRv1中，JobTracker存在诸多问题，包括存在单点故障，扩展受限等，为了解决这些问题，Apache对MRv1进行了改进，提出了YARN，YARN将JobTracker中的作业控制和资源管理两个功能分开，分别由两个不同的进程处理，进而解决了原有JobTracker存在的问题。经过架构调整之后，YARN已经完全不同于MRv1，它已经变成了一个资源管理平台，或者说应用程序管理框架。运行于YARN之上的计算框架不只限于MapReduce一种，也可以是其他流行计算框架，比如流式计算、迭代式计算等类型的计算框架。为了将一个计算框架运行于YARN之上，用户需要开发一个组件—ApplicationMaster。作为一个开始，YARN首先支持的计算框架是MapReduce，YARN为用户实现好了MapReduce的ApplicationMaster，也就是本文要介绍了MRAppMaster。
2. 相比于JobTracker，MRAppMaster有什么不同？
既然MRAppMaster是由JobTracker衍化而来的，那么是否将JobTracker的代码稍加修改，就变成了MRAppMaster呢，答案是否定的。事实上，YARN仅重用了MRv1中的少许代码，基本可看做重写了MRAppMaster。
YARN采用了新的软件设计思想，包括对象服务化、事件驱动的异步编程模型的。作为YARN的一部分，MRAppMaster的实现也采用了这些设计思想。
下面简要介绍一下MRAppMaster的实现细节。
在正式介绍MRAppMaster之前，我们先回顾一下MRv1的实现。我们都知道，MRv1主要由两种服务组成，即：JobTracker和TaskTracker，而在YARN中，TaskTracker已经由NodeManager代替，因此，我们在此重点分析JobTracker。JobTracker包含资源管理和作业控制两个功能，在YARN中，作业管理由ResourceManager实现，因此，只剩下作业控制这一个功能（由MRAppMaster实现）。MRv1中每个作业由一个JobInProgress控制，每个任务由一个TaskInProgress控制，由于每个任务可能有多个运行实例，因此，TaskInProgress实际管理了多个运行实例Task Attempt，对于每个运行实例，可能运行了一个MapTask或者ReduceTask，另外，每个Map Task或者Reduce Task会通过RPC协议将状态汇报给TaskTracker，再由TaskTracker进一步汇报给JobTracker。
在MRAppMaster中，它只负责管理一个作业，包括该作业的资源申请、作业运行过程监控和作业容错等。MRAppMaster使用服务模型和事件驱动的异步编程模型对JobInProgress和TaskInProgress进行了重写（分别对应JobImpl和TaskImpl），并让Map Task和Reduce Task（Map Task和Reduce Task重用了MRv1中的代码）直接通过RPC将信息汇报给MRAppMaster。此外，为了能够运行于YARN之上，MRAppMaster还要与ResourceManager和NodeManager两个新的服务通信（用到两个新的RPC协议），以申请资源和启动任务，这些都使得MRAppMaster完全不同于JobTracker。
在接下来几篇文章中，我将重点剖析MRAppMaster的内部实现原理。


源码测试实例：
http://www.cnblogs.com/shishanyuan/p/4172806.html
http://www.cnblogs.com/shishanyuan/p/4177908.html

yarn API实例：
hadoop Yarn 编程API

http://www.cnblogs.com/i80386/p/3641093.html

Hadoop MapReduce JAVA API

http://jenmhdn.iteye.com/blog/1668380

 hadoop MapReduce实例解析

http://www.codesky.net/article/201208/171338.html

http://blog.csdn.net/zhangzhaokun/article/details/5597433

http://blog.csdn.net/xuqianghit/article/details/6580253

http://blog.csdn.net/jjp837661103/article/details/41543055


Mongodb Mapreduce 初窥
http://www.cnblogs.com/daizhj/archive/2010/06/10/1755761.html