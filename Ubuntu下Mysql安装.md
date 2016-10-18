mysql版本基本有三种类型：deb, tar.gz. rpm

uname -a
如果有x86_64的是64位，没打印64的就是32位

http://blog.csdn.net/lzh4188521/article/details/12359995

sudo apt-get install (http://jingyan.baidu.com/article/425e69e6bbc6c7be14fc1640.html)

sudo rpm ***.rpm

下载ＲＰＭ地址：
http://dev.mysql.com/downloads/mysql/5.6.html#downloads
http://ftp.ntu.edu.tw/pub/MySQL/Downloads/MySQL-5.5/

安装方式有两种：

rpm安装方式：
http://blog.csdn.net/u010257584/article/details/51320542

http://blog.csdn.net/superchanon/article/details/8546254/

step1:检查mysql是否安装
    
    rpm -qa | grep -i mysql 

若已安装，则删除

rpm -e mysql-libs-5.1.61-4.el6.x86_64 --nodeps

［可见已经安装了库文件，应该先卸载，不然会出现覆盖错误。注意卸载时使用了--nodeps选项，忽略了依赖关系］


step2:安装

rpm -ivh MySQL-server-5.6.26-1.linux_glibc2.5.x86_64.rpm  

rpm -ivh MySQL-client-5.6.26-1.linux_glibc2.5.x86_64.rpm  

设置Mysql:
1.设置用户名用分组与权限

用户名密码：
启动mysql服务器
service mysql start  

设置初始密码 
more /root/.mysql_secret  

建立用户组及用户(http://blog.itpub.net/26148431/viewspace-1623902/)

groupadd mysql

useradd -g mysql mysql

允许远程登录设置

修改字符集和数据存储路径

设置开机自启动

允许远程登录


