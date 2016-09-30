通过环境的搭建以及小Demo的运行，可以看出之前配置的方式都是在本地以一个线程形式运行着的进程。进而初步了解hadoop在这种情况下的运行流程与机制：

首先，要

$ sbin/hadoop-daemon.sh start datanode

$ sbin/hadoop-daemon.sh start namenode


在yarn上时

$ sbin/yarn-daemon.sh start resourcemanager 

$ sbin/yarn-daemon.sh start nodemanager 

那么在之前的三中搭建的环境下的运行原理流程图如上：

http://192.168.2.104:19888/jobhistory/job/job_1474948460665_0001
监控ＨＤＦＳ文件系统
http://fuyingdemacbook-air.local:50070/
