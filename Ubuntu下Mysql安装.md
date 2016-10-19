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


安装过程中出现的错误种类：
类型1:

http://blog.chinaunix.net/uid-28384295-id-3447441.html

sudo rpm -ivh MySQL-server-5.6.34-1.el6.x86_64.rpm 
[sudo] password for fuying: 
rpm：RPM should not be used directly install RPM packages, use Alien instead!
rpm：However assuming you know what you are doing...
警告： MySQL-server-5.6.34-1.el6.x86_64.rpm: 头 V3 DSA/SHA1 Signature, 密钥 ID 5072e1f5: NOKEY
错误： 依赖检测失败：
	/bin/sh 被 MySQL-server-5.6.34-1.el6.x86_64 需要。。。


类别2: sudo apt-get install mysql-server mysql-client

但其实安装的是5.5.3版本的，所以需要删除

http://www.jbxue.com/db/14719.html

1，删除mysql

sudo apt-get autoremove --purge mysql-server-5.5

sudo apt-get remove mysql-common

2，清理残留安装软件
 

dpkg -l |grep ^rc|awk '{print $2}' |sudo xargs dpkg -P 

3，清除数据库旧数据
清除旧数据

4. 检查是否在运行

http://www.cnblogs.com/linjiqin/archive/2013/03/04/2942497.html

检查Mysql是否正在运行

sudo netstat -tap | grep mysql
当您运行该命令时，您可以看到类似下面的行：

root@ubuntu:~# sudo netstat -tap | grep mysql
tcp        0      0 localhost.localdo:mysql *:*                     LISTEN   
870/mysqld 
如果服务器不能正常运行，您可以通过下列命令启动它：

sudo /etc/init.d/mysql restart



http://www.tuicool.com/articles/2EfM7f





A RANDOM PASSWORD HAS BEEN SET FOR THE MySQL root USER !
You will find that password in '/home/fuying/.mysql_secret'.

You must change that password on your first connect,
no other statement but 'SET PASSWORD' will be accepted.
See the manual for the semantics of the 'password expired' flag.

Also, the account for the anonymous user has been removed.

In addition, you can run:

  /usr/bin/mysql_secure_installation

which will also give you the option of removing the test database.
This is strongly recommended for production servers.

See the manual for more instructions.

Please report any problems at http://bugs.mysql.com/

The latest information about MySQL is available on the web at

  http://www.mysql.com

Support MySQL by buying support/licenses at http://shop.mysql.com

New default config file was created as /usr/my.cnf and
will be used by default by the server when you start it.
You may edit this file to change server settings




See the manual for more instructions.

You can start the MySQL daemon with:

  cd /usr ; /usr/bin/mysqld_safe &

You can test the MySQL daemon with mysql-test-run.pl

  cd mysql-test ; perl mysql-test-run.pl

Please report any problems at http://bugs.mysql.com/

The latest information about MySQL is available on the web at

  http://www.mysql.com

Support MySQL by buying support/licenses at http://shop.mysql.com

WARNING: Found existing config file /usr/my.cnf on the system.
Because this file might be in use, it was not replaced,
but was used in bootstrap (unless you used --defaults-file)
and when you later start the server.
The new default config file was created as /usr/my-new.cnf,
please compare it with your file and take the changes you need.

fuying@ubuntu2:/usr$ sudo /usr/bin/mysqld_safe &
[1] 20580
fuying@ubuntu2:/usr$ 161019 11:32:38 mysqld_safe Logging to '/var/lib/mysql/ubuntu2.err'.
161019 11:32:39 mysqld_safe Starting mysqld daemon with databases from /var/lib/mysql

fuying@ubuntu2:/usr$ 
fuying@ubuntu2:/usr$ 
fuying@ubuntu2:/usr$ 
fuying@ubuntu2:/usr$ ps -ef|grep mysql
root     20580 15570  0 11:32 pts/0    00:00:00 sudo /usr/bin/mysqld_safe
root     20581 20580  0 11:32 pts/0    00:00:00 /bin/sh /usr/bin/mysqld_safe
mysql    20657 20581  0 11:32 pts/0    00:00:00 /usr/sbin/mysqld --basedir=/usr --datadir=/var/lib/mysql --plugin-dir=/usr/lib64/mysql/plugin --user=mysql --log-error=/var/lib/mysql/ubuntu2.err --pid-file=/var/lib/mysql/ubuntu2.pid
fuying   20756 15570  0 11:33 pts/0    00:00:00 grep --color=auto mysql






