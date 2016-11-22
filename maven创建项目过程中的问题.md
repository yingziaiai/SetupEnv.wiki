1. 没有maven dependency:
https://my.oschina.net/JasonZhang/blog/536672?p=1

http://chenzhou123520.iteye.com/blog/1811340


<classpath>
	<classpathentry kind="src" output="target/classes" path="src/main/java"/>
	<classpathentry excluding="**" kind="src" output="target/classes" path="src/main/resources"/>
	<classpathentry kind="con" path="org.eclipse.jdt.launching.JRE_CONTAINER/org.eclipse.jdt.internal.debug.ui.launcher.StandardVMType/jdk1.7.0_45"/>
	<classpathentry kind="con" path="org.eclipse.m2e.MAVEN2_CLASSPATH_CONTAINER"/>
	<classpathentry kind="output" path="target/classes"/>
</classpath>

2. 有部分maven jar包missing

http://www.mamicode.com/info-detail-1099515.html

项目右键maven->update project。

如果还有 missing 的jar，再项目右键maven->update project，但是这次勾选 Force Update ...那一行，再OK。

如果此时依然有 missing的jar，按照 buildpath 提示的 jar包missing 路径，去 maven 本地仓库中对应位置，删掉 该 jar 包的 xxx.lastUpdated 文件，之后，再重新执行 项目右键maven->update project。



build path 中提示src/main/java  missing 
http://blog.csdn.net/micro_hz/article/details/51713948

第二种方法：这是最便利的一种。在项目上右键选择properties，然后点击java build path，在Librarys下，编辑JRE System Library，选择workspace default jre就可以了。
