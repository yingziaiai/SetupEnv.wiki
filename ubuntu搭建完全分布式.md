step1：设置3台虚拟机的ip， hostname， SSH无密钥登录
step2：设置3台虚拟机的JDK配置：
Ubuntu14.04安装JDK与配置环境变量
http://jingyan.baidu.com/article/647f0115bb26817f2048a871.html
设置文件夹操作权限
http://www.cnblogs.com/viviwind/archive/2012/08/02/2619451.html
常用方法如下：

sudo chmod 600 ××× （只有所有者有读和写的权限）
sudo chmod 644 ××× （所有者有读和写的权限，组用户只有读的权限）
sudo chmod 700 ××× （只有所有者有读和写以及执行的权限）
sudo chmod 666 ××× （每个人都有读和写的权限）
sudo chmod 777 ××× （每个人都有读和写以及执行的权限）

其中×××指文件名（也可以是文件夹名，不过要在chmod后加-ld）。

解释一下，其实整个命令的形式是
sudo chmod -（代表类型）×××（所有者）×××（组用户）×××（其他用户）

三位数的每一位都表示一个用户类型的权限设置。取值是0～7，即二进制的[000]~[111]。

这个三位的二进制数的每一位分别表示读、写、执行权限。

如000表示三项权限均无，而100表示只读。这样，我们就有了下面的对应：
0 [000] 无任何权限
4 [100] 只读权限
6 [110] 读写权限




http://www.linuxdiyf.com/linux/17355.html
ubuntu 14.04中打开telnet服务步骤


