https://github.com/apache/hadoop/tree/release-2.5.2

http://blog.csdn.net/ssrc0604hx/article/details/41516985
Hadoop源代码分析(完整图文版) part 1

eclipse/intellij idea 远程调试hadoop 2.6.0

http://www.cnblogs.com/yjmyzz/p/how-to-remote-debug-hadoop-with-eclipse-and-intellij-idea.html

其实在mac上使用sqoop时由于涉及到压缩格式snappy,于是试图在mac系统上编译过，但都遇到了各种问题解决了一些但最终都还是没有通过编译，这次又在ubuntu平台上打算编译了：

http://rogerdudler.github.io/git-guide/index.zh.html

http://blog.csdn.net/zhang_red/article/details/25111809


原本参照这个并不成功：
http://www.tuicool.com/articles/2MV7za


借代这个spark源码
http://www.bkjia.com/Linuxjc/960203.html

https://www.iteblog.com/archives/897


源码编译：
下载hadoop源码；
由于之前已经设置好JAVA_HOME, MAVEN_HOME,
然后安装protoc:(http://www.cnblogs.com/hzhida/archive/2012/08/06/2624998.html)
~/.bashrc:

不过安装过程中出现依赖错误：
checking how to run the C++ preprocessor... /lib/cpp
configure: error: C++ preprocessor "/lib/cpp" fails sanity check
See `config.log' for more details.

#sudo apt-get install build-essential
 ./configure --prefix=/home/work /protobuf/  

    make && make install

    编译成功后将export PATH= /home/work /protobuf/bin:$PATH加入到环境变量中

    最后输入  protoc --version命令，如显示libprotoc 2.5.0则安装成功

http://www.tuicool.com/articles/jM7Nn2/

http://www.cnblogs.com/niocai/archive/2011/11/04/2236458.html

mvn package -DskipTests -Pdist,native