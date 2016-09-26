http://archive.apache.org/dist/hadoop/

http://hadoop.apache.org/docs/r2.5.2/hadoop-project-dist/hadoop-common/SingleCluster.html

http://www.cnblogs.com/aijianiula/p/3842581.html

现记录自己配置过程中遇到的问题，至于java的环境配置在前面已有：
ＭＡＣ中ＳＳＨ使用：

http://blog.csdn.net/ljfrocky/article/details/46280455

安装hadoop 2.5.2版本：

Hadoop三种安装模式:讲述这几种模式之间的区别
http://blog.csdn.net/liumm0000/article/details/13408855


当安装伪分布式时
配置core-site.xml, hdfs-site.xml后执行 ssh localhost 测试as below:

fuyingdeMacBook-Air:hadoop-2.5.2 fuying$ ssh localhost
ssh: connect to host localhost port 22: Connection refused
fuyingdeMacBook-Air:hadoop-2.5.2 fuying$ ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa
Generating public/private dsa key pair.
Created directory '/Users/fuying/.ssh'.
Your identification has been saved in /Users/fuying/.ssh/id_dsa.
Your public key has been saved in /Users/fuying/.ssh/id_dsa.pub.
The key fingerprint is:
e2:d5:c6:d9:e3:07:e8:09:51:cd:52:21:12:b8:ee:4e fuying@fuyingdeMacBook-Air.local
The key's randomart image is:
+--[ DSA 1024]----+
|       .o.o+o.   |
|      .  o..o    |
|       ..  .     |
|      .  + +     |
|     .. S * +    |
|     ..o + o o   |
|     .E   o . .  |
|     ..      .   |
|     ..          |
+-----------------+
fuyingdeMacBook-Air:hadoop-2.5.2 fuying$ 