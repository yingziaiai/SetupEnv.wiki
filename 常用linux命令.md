inux下命令“ll”是“ls -l"的别名。别名相当于windows里的快捷方式

http://www.cnblogs.com/sophine/archive/2012/04/26/2471188.html
ubuntu下的vi编辑：
:w  保存；
:w  filename 另存为filename；
:wq! 保存退出；
:wq! filename 注：以filename为文件名保存后退出；
:q! 不保存退出；
:x 应该是保存并退出 ，功能和:wq!相同


3.4 光标移动；

当我们按ESC进入Command模式后，我们可以用下面的一些键位来移动光标；

j 向下移动一行；
k 向上移动一行；

h 向左移动一个字符；
l 向右移动一个字符；

ctrl+b  向上移动一屏；
ctrl+f  向下移动一屏；

向上箭头    向上移动；
向下箭头    向下移动；
向左箭头    向左移动；
向右箭头    向右移动；

我们编辑一个文件时，对于 j、k、l和h键，还能在这些动作命令的前面加上数字，比如 3j，表示向下移动3行。

Ubuntu 更改文件夹权限及chmod详细用法 
http://blog.chinaunix.net/uid-21880738-id-1813031.html


http://www.educity.cn/linux/660186.html

ubuntu常用在工作中各类型命令：
1.文件
2.文件夹
3.网络
4.进程
5.查找安装包信息
http://www.linuxidc.com/Linux/2015-03/115605.htm
 ubuntu下如何查看软件安装目录以及安装版本
http://blog.csdn.net/micheal_j/article/details/7386623

Linux系统入门学习：如何在Ubuntu上检查一个软件包是否安装

5.1 要检查特定的包，比如firefox是否安装了，使用这个命令：

dpkg -s firefox

dpkg-query -l firefox

要列出你系统中安装的所有包，输入下面的命令：

dpkg --get-selections

上面的输出可能会非常长，这依赖于你的系统已安装的包。

你同样可以通过grep来过滤割到更精确的包。比如，我想要使用dpkg命令查看系统中安装的gcc包：

dpkg --get-selections | grep gcc

此外，你可以使用“-L”参数来找出包中文件的位置。

dpkg -L gcc-4.8

但这个命令有一个问题就是，如果安装文件很大，但这个命令输出前面的页数就看不到了。



查看Ubuntu应用端口开放状态
netstat -ap
 
查看8080端口，则可以结合grep命令：
 
netstat -ap | grep 8080
 
如查看8888端口，则在终端中输入：
 
lsof -i:8888


可以使用ps命令。它能显示当前运行中进程的相关信息，包括进程的PID

ps -ef|gep mysql

http://blog.csdn.net/cnmilan/article/details/34104713



ubuntu设置开机启动方法：

法一：
http://www.jb51.net/article/74124.htm

1、、软件环境：
Ubuntu 14.04.1 LTS (GNU/Linux 3.13.0-32-generic x86_64)
MySQL 5.6.27 x64
2、方法一
最简单的方法是执行命令：
复制代码 代码如下:

# update-rc.d mysql defaults
 Adding system startup for /etc/init.d/mysql ...
   /etc/rc0.d/K20mysql -> ../init.d/mysql
   /etc/rc1.d/K20mysql -> ../init.d/mysql
   /etc/rc6.d/K20mysql -> ../init.d/mysql
   /etc/rc2.d/S20mysql -> ../init.d/mysql
   /etc/rc3.d/S20mysql -> ../init.d/mysql
   /etc/rc4.d/S20mysql -> ../init.d/mysql
   /etc/rc5.d/S20mysql -> ../init.d/mysql
注意：移除MySQL的开机服务可执行命令update-rc.d mysql remove


当时有一个需求是安装hbase时需要将2.5.2相关的hadoop替换掉原包中2.2.0版本的，于是想要查看包下所有hadoop*的包：
ls -al |grep had*
cp had* path


Ubuntu(Linux) 下 unzip 命令使用详解

http://www.cnblogs.com/daizhuacai/archive/2013/07/06/3174885.html



linux 查看文件前10条记录
head -n 10 filename
head -n10 filename
head -10 filename

linux写脚本，需要ls只显示前10个文件，怎么实现？
ls -1 | sort -u | head -10



用sed截取程序日志中某个时间范围内的文本
http://www.aikaiyuan.com/4202.html