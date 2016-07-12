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

choose2:gradle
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

part5: tomcat server--deployment continuously. 