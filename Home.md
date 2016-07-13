Setup your develop env on MAC.

basic env;-JDK, Server(database, web)
code edit;-eclipse
code management;-maven,git,redmine;jira;agile;nexus;
deployment integration;
plugins:-junit,jenkins,testNG, soapui.

Referred resources:
part1: install the JDK;

1.http://www.cnblogs.com/zhanghaoh/p/3870010.html

2.http://blog.csdn.net/azhou_hui/article/details/46636769

MAC自带ＪＤＫ1.6

* step1: Down load your JDK1.7 from below link:
       http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
* step2: 配置方式为 vim ~/.bash_profile

* step3: 增加或修改:export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_60.jdk/Contents/Home

* step4: 最后重新加载profile:source ~/.bash_profile

Part2: install eclipse

Related resources:

1. http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplersr1

2. http://tech.it168.com/a2010/1013/1113/000001113131_all.shtml

Part3: install maven

1. https://maven.apache.org/download.cgi

2. vim ~/.bash_profile
export MAVEN_HOME=/Applications/Utilities/Develop/apache-maven-3.3.9

export PATH=$PATH:$MAVEN_HOME/bin

export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.7.0_80.jdk/Contents/Home

part4: Link installed maven with eclipse plugin maven.
choose1:maven
resources: http://blog.csdn.net/yhqbsand/article/details/22692057
 add: 

name:maven名字随便取；

Location:http://download.eclipse.org/technology/m2e/releases ,  (参考http://www.eclipse.org/m2e/download/).

等待安装下载安装完毕。

2. 去http://maven.apache.org/download.cgi 下载，apache-maven-3.2.1-bin.tar.gz

解压，打开eclipse property  下面有一个maven，修改User settings  选择解压的maven，修改maven下的repository， 这个就是本地仓库的地址，如果不修改就用默认的地址


choose2:gradle

resources:
http://www.importnew.com/15881.html
http://blog.jobbole.com/72558/
http://blog.csdn.net/jpweb2013/article/details/39673329
Java项目开发环境构建工具 Gradle 使用笔记(简单、基本)：http://yidwo.iteye.com/blog/1848990
gradle入门系列：http://blog.jobbole.com/72558/
Gradle之依赖管理：什么是依赖：http://www.jcodecraeer.com/a/anzhuokaifa/Android_Studio/2015/0129/2375.html


首先，先download最新版本的gradle，网址如下：
http://www.gradle.org/get-started
然后将下载下来的zip包放在你要安装的路径上，我安装在
/usr/local/bin；
然后打开电脑上的.bash_profile文件，输入以下命令：

GRADLE_HOME=/usr/local/bin/gradle-1.8;
export GRADLE_HOME
export PATH=$PATH:$GRADLE_HOME/bin

然后再在console上输入以下命令：
source ~/.bash_profile

这样就安装成功啦，可以通过以下命令来查看是否安装成功。
gradle -version

如果提示没有gradle命令，则有可能是：
1. GRADLE_HOME路径可能不对；
2. 没有执行source ~/.bash_profile

Choose3: install the gradle plugin in eclipse:
resources:
http://www.cnblogs.com/yuefei/p/5145623.html

part5: tomcat server--deployment continuously. 

resources:
http://www.cnblogs.com/goody9807/p/4187080.html

http://tomcat.apache.org/download-80.cgi#8.5.3

http://blog.csdn.net/inter_peng/article/details/42833587

将projectName.war包，复制到Tomcat的webapp下。

配置Tomcat：
进入用户目录，编辑.bash_profile
cd ~/
vim .bash_profile
增加如下：
export PATH=$PATH:/usr/local/apache-tomcat-8.0.9/bin
 
- 设置startup.sh文件的权限
chmod 755 /usr/local/apache-tomcat-8.0.9/bin/*.sh
- 启动tomcat
sh startup.sh
- 测试
可以使用：http://localhost:8080
- 停止tomcat
sh shutdown.sh